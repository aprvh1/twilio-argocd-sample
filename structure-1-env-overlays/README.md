# Structure 1: Environment-Specific Helm Chart Overlays

This structure demonstrates a GitOps approach where a base Helm chart is used as a dependency by environment-specific charts. Harness GitOps updates **both** values files and Chart.yaml dependencies to push changes through two separate paths.

## Directory Structure

```
structure-1-env-overlays/
├── charts/
│   └── base-app/                    # Global base Helm chart (versioned separately)
│       ├── Chart.yaml               # version: 1.0.0
│       ├── values.yaml
│       └── templates/
│           ├── deployment.yaml
│           └── service.yaml
└── environments/
    ├── dev/
    │   ├── Chart.yaml               # dependencies[].version updated by Harness
    │   └── values.yaml              # image.tag updated by Harness
    ├── staging/
    │   ├── Chart.yaml
    │   └── values.yaml
    └── prod/
        ├── Chart.yaml
        └── values.yaml
```

## How It Works

### Base Chart
The `charts/base-app/` directory contains the reusable Helm chart with all Kubernetes templates. This chart is versioned independently and published to a Helm repository.

### Environment Overlays
Each environment directory contains:
- **Chart.yaml**: Declares `base-app` as a dependency with a specific version
- **values.yaml**: Environment-specific configuration including the container image tag

## Two Separate Update Paths

This structure has **two independent update paths** that Harness GitOps manages:

### Path 1: Image Tag Updates (values.yaml)

When a new container image is built and pushed, Harness updates the `image.tag` in the environment's `values.yaml`:

```yaml
# environments/dev/values.yaml
base-app:
  image:
    repository: myregistry.io/my-app
    tag: "dev-abc1234"  # <-- Harness updates this when new image is pushed
```

**Triggered by:** New container image pushed to registry

**What changes:** `environments/<env>/values.yaml` → `base-app.image.tag`

### Path 2: Chart Version Updates (Chart.yaml)

When the base Helm chart is updated (templates, default values, etc.), Harness updates the dependency version in each environment's `Chart.yaml`:

```yaml
# environments/dev/Chart.yaml
apiVersion: v2
name: my-app-dev
version: 1.0.0

dependencies:
  - name: base-app
    version: "1.2.0"  # <-- Harness updates this when base chart changes
    repository: "https://my-helm-repo.example.com"
```

**Triggered by:** New base chart version published to Helm repository

**What changes:** `environments/<env>/Chart.yaml` → `dependencies[0].version`

## Visual Workflow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           TWO SEPARATE PATHS                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  PATH 1: IMAGE UPDATES                                                      │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐                  │
│  │ CI: Build    │───▶│ Harness:     │───▶│ ArgoCD:      │                  │
│  │ Push Image   │    │ Update       │    │ Deploy new   │                  │
│  │ to Registry  │    │ values.yaml  │    │ image        │                  │
│  └──────────────┘    │ (image.tag)  │    └──────────────┘                  │
│                      └──────────────┘                                       │
│                                                                             │
│  PATH 2: CHART UPDATES                                                      │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐                  │
│  │ CI: Package  │───▶│ Harness:     │───▶│ ArgoCD:      │                  │
│  │ Push Chart   │    │ Update       │    │ Deploy new   │                  │
│  │ to Helm Repo │    │ Chart.yaml   │    │ chart        │                  │
│  └──────────────┘    │ (dep version)│    └──────────────┘                  │
│                      └──────────────┘                                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Example: Complete Update Scenario

### Scenario 1: New Application Code (Image Only)

Developer pushes code change → CI builds image `v1.2.4` → Harness updates:

```yaml
# environments/dev/values.yaml (CHANGED)
base-app:
  image:
    tag: "v1.2.4"  # Updated from v1.2.3

# environments/dev/Chart.yaml (UNCHANGED)
dependencies:
  - name: base-app
    version: "1.0.0"  # Same chart version
```

### Scenario 2: Chart Template Change (Chart Only)

DevOps updates deployment template → CI publishes chart `1.1.0` → Harness updates:

```yaml
# environments/dev/values.yaml (UNCHANGED)
base-app:
  image:
    tag: "v1.2.4"  # Same image

# environments/dev/Chart.yaml (CHANGED)
dependencies:
  - name: base-app
    version: "1.1.0"  # Updated from 1.0.0
```

### Scenario 3: Both Changes (Coordinated Release)

Major release with app + chart changes → Two separate commits or combined:

```yaml
# environments/dev/values.yaml
base-app:
  image:
    tag: "v2.0.0"  # New major version

# environments/dev/Chart.yaml
dependencies:
  - name: base-app
    version: "2.0.0"  # Matching chart version
```

## Promotion Strategy

Environments can be at different versions for both image and chart:

| Environment | Chart Version | Image Tag | Notes |
|-------------|---------------|-----------|-------|
| dev         | 1.2.0         | dev-abc123 | Latest everything |
| staging     | 1.1.0         | v1.5.0    | Stable chart, testing new image |
| prod        | 1.1.0         | v1.4.2    | Proven stable combination |

## Advantages of This Structure

1. **Independent Versioning**: Update image without changing chart, or vice versa
2. **Flexible Rollbacks**: Roll back image or chart independently
3. **Environment-Specific Progression**: Each env can be at different versions
4. **Clear Audit Trail**: Git history shows exactly what changed (image vs chart)
5. **Granular Control**: Different pipelines for different change types

## Considerations

- **Coordination Required**: Major releases may need both updates synchronized
- **Version Matrix**: Must track which image versions work with which chart versions
- **Two Pipelines**: Separate automation for image vs chart updates
- **Dependency Resolution**: `helm dependency update` needed after Chart.yaml changes
