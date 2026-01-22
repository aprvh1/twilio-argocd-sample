# Structure 2: OCI-Based ArgoCD Application

This structure demonstrates a GitOps approach where Helm charts are published as OCI artifacts that bundle chart and image versions together. Harness GitOps updates the `targetRevision` in ArgoCD Application manifests to push changes. Environment-specific configuration is managed via separate values.yaml files.

## Directory Structure

```
structure-2-oci-source/
├── charts/
│   └── my-app/                          # Helm chart (published to OCI registry)
│       ├── Chart.yaml                   # Chart version = Image version
│       ├── values.yaml                  # Default/base values
│       └── templates/
│           ├── deployment.yaml
│           └── service.yaml
└── argocd-applications/
    ├── dev/
    │   ├── application.yaml             # ArgoCD App - targetRevision updated by Harness
    │   └── values.yaml                  # Dev environment configuration
    ├── staging/
    │   ├── application.yaml
    │   └── values.yaml                  # Staging environment configuration
    └── prod/
        ├── application.yaml
        └── values.yaml                  # Production environment configuration
```

## How It Works

### Bundled OCI Artifacts
The Helm chart is packaged and pushed to an OCI registry. Each chart version corresponds to a specific image version, bundling them together:

```
oci://myregistry.io/helm-charts/my-app:1.2.3
  └── Contains: Helm chart v1.2.3 + configures image:1.2.3
```

### ArgoCD Application with Multiple Sources
Each environment has an ArgoCD Application that uses **multiple sources**:
1. **OCI Source**: The Helm chart from the OCI registry
2. **Git Source**: Environment-specific values.yaml files

```yaml
# argocd-applications/dev/application.yaml
spec:
  sources:
    # Source 1: OCI Helm chart
    - repoURL: oci://myregistry.io/helm-charts/my-app
      targetRevision: "1.2.3"  # <-- Harness updates this
      chart: my-app
      helm:
        valueFiles:
          - $values/argocd-applications/dev/values.yaml

    # Source 2: Git repo with values files
    - repoURL: https://github.com/myorg/gitops-repo.git
      targetRevision: main
      ref: values
```

### Environment Values Files
Environment-specific configuration lives in separate values.yaml files:

```yaml
# argocd-applications/dev/values.yaml
replicaCount: 1
resources:
  limits:
    cpu: 250m
    memory: 128Mi
env:
  ENVIRONMENT: "development"
  LOG_LEVEL: "debug"
```

## Single Update Path for Deployments

Harness GitOps updates only the `targetRevision` field to deploy new versions:

**Before:**
```yaml
targetRevision: "1.2.3"
```

**After:**
```yaml
targetRevision: "1.3.0"
```

The new OCI artifact contains both the updated chart templates AND the new image version - they are bundled together atomically.

## Visual Workflow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         SINGLE BUNDLED PATH                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────────┐                                                       │
│  │ CI Pipeline      │                                                       │
│  │                  │                                                       │
│  │ 1. Build Image   │     ┌──────────────────┐     ┌──────────────────┐    │
│  │ 2. Update Chart  │────▶│ Harness GitOps   │────▶│ ArgoCD           │    │
│  │    versions      │     │                  │     │                  │    │
│  │ 3. Package as    │     │ Update           │     │ 1. Pull OCI      │    │
│  │    OCI artifact  │     │ targetRevision   │     │ 2. Apply values  │    │
│  │ 4. Push to       │     │ in application   │     │ 3. Deploy to K8s │    │
│  │    registry      │     │ manifest         │     │                  │    │
│  └──────────────────┘     └──────────────────┘     └──────────────────┘    │
│                                                                             │
│  Chart + Image bundled together = Atomic versioning                         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Harness GitOps Workflow

### Step-by-Step Process

1. **CI Pipeline Builds and Packages**
   ```bash
   # Build and push container image
   docker build -t myregistry.io/my-app:1.3.0 .
   docker push myregistry.io/my-app:1.3.0

   # Update Chart.yaml and values.yaml with new version
   yq -i '.version = "1.3.0"' charts/my-app/Chart.yaml
   yq -i '.appVersion = "1.3.0"' charts/my-app/Chart.yaml
   yq -i '.image.tag = "1.3.0"' charts/my-app/values.yaml

   # Package and push Helm chart as OCI artifact
   helm package ./charts/my-app
   helm push my-app-1.3.0.tgz oci://myregistry.io/helm-charts
   ```

2. **Harness GitOps Updates Application**
   - Harness receives notification of new OCI artifact
   - Updates `targetRevision` in the ArgoCD Application manifest
   - Commits change to Git repository

3. **ArgoCD Syncs New Version**
   - ArgoCD detects Application manifest change
   - Pulls the new chart version from OCI registry
   - Applies environment-specific values from values.yaml
   - Deploys the bundled chart + image to the cluster

## Configuration Examples


## Environment-Specific Configuration

Environment configuration is managed through values.yaml files, NOT inline in the Application:

```
argocd-applications/
├── dev/
│   ├── application.yaml    # Points to OCI chart + references values.yaml
│   └── values.yaml         # Dev-specific: low resources, debug logging
├── staging/
│   ├── application.yaml
│   └── values.yaml         # Staging-specific: medium resources, info logging
└── prod/
    ├── application.yaml
    └── values.yaml         # Prod-specific: high resources, warn logging, ingress
```

### Example Values Files

**Dev (argocd-applications/dev/values.yaml):**
```yaml
replicaCount: 1
resources:
  limits:
    cpu: 250m
    memory: 128Mi
env:
  ENVIRONMENT: "development"
  LOG_LEVEL: "debug"
```

**Production (argocd-applications/prod/values.yaml):**
```yaml
replicaCount: 3
resources:
  limits:
    cpu: 1000m
    memory: 512Mi
env:
  ENVIRONMENT: "production"
  LOG_LEVEL: "warn"
ingress:
  enabled: true
  hosts:
    - host: myapp.example.com
```

### Updating Environment Configuration

To update environment-specific settings (without deploying a new version):
1. Edit the values.yaml file for the target environment
2. Commit and push to Git
3. ArgoCD detects the change and syncs

This is **separate** from version deployments - you can tune environment settings independently.

## Comparison: OCI Bundle vs Separate Paths (Structure 1)

| Aspect | Structure 1 (Env Overlays) | Structure 2 (OCI Bundle) |
|--------|---------------------------|-------------------------|
| **Deployment Update** | values.yaml (image.tag) | Application (targetRevision) |
| **Chart Update** | Chart.yaml (dependency version) | Same as deployment (bundled) |
| **Versioning** | Chart and image separate | Chart = Image version |
| **Atomicity** | Two commits possible | Single atomic version |
| **Rollback** | Must coordinate versions | Single version to revert |
| **Env Config** | values.yaml per env | values.yaml per env |
| **Registry** | Image + Helm repo | Single OCI registry |

## Advantages of This Structure

1. **Atomic Deployments**: Chart + image always in sync - no version mismatch possible
2. **Simplified Versioning**: One version number represents the complete deployment unit
3. **Clean Rollbacks**: Revert to any previous bundle with a single change
4. **Reduced Coordination**: No need to track chart/image compatibility matrix
5. **Single Registry**: OCI registry stores both chart and image artifacts
6. **Flexible Env Config**: values.yaml files allow environment tuning without new releases
7. **GitOps Native**: Standard ArgoCD multi-source Application pattern

## Considerations

- **CI Complexity**: Build pipeline must package both image and chart together
- **Coupled Releases**: Cannot update chart templates without new image (by design)
- **Storage**: Each release stores full chart (minor overhead)
- **Registry Support**: Requires OCI-compatible registry (most modern registries support this)


## Promotion Strategy

| Environment | Chart/Image Version | Notes |
|-------------|---------------------|-------|
| dev         | 1.3.0               | Latest release |
| staging     | 1.2.0               | Testing before prod |
| prod        | 1.1.0               | Stable, proven version |

Promotion is simply updating the `targetRevision` in each environment's application.yaml.
