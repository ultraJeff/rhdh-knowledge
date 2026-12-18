# Tekton CI in RHDH

Scope: How RHDH surfaces Tekton pipeline data on entity pages. Not a Tekton setup guide.

## Plugin

Community plugin (not in the Red Hat catalog). The 2.1 build needs the `!backstage-community-plugin-tekton` suffix:

```yaml
plugins:
  - package: 'oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/backstage-community-plugin-tekton:bs_1.54.9__4.0.5!backstage-community-plugin-tekton'
    enabled: true
```

The 2.1 build is a New Frontend System plugin and registers its CI tab itself. Delete any 1.x `dynamicPlugins.frontend` wiring.

## RBAC

```csv
p, role:default/plugins, tekton.view.read, read, allow
```

## How It Works

The Tekton plugin reads PipelineRun and TaskRun resources from the Kubernetes API (via the Kubernetes backend plugin). It shows pipeline status, history, and logs on entity pages.

## Prerequisites

- Kubernetes backend plugin enabled and configured
- `customResources` configured for Tekton CRDs:

```yaml
kubernetes:
  customResources:
    - group: tekton.dev
      apiVersion: v1
      plural: pipelineruns
    - group: tekton.dev
      apiVersion: v1
      plural: taskruns
```

## Entity Annotation

Components need the appropriate annotation to link to their Tekton pipelines. The Tekton plugin discovers PipelineRuns by matching labels on the cluster.
