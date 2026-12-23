# RHDH Orchestrator Setup

The Orchestrator enables approval workflows, multi-step provisioning, and automated governance in RHDH. It's powered by **OpenShift Serverless Logic** (the CRDs still use the `sonataflow.org` API group).

Version notes: RHDH 2.1 validates Orchestrator 2.1.0 with **OpenShift Serverless Logic 1.39.2** and **OpenShift Serverless 1.37.1**. See [upgrade-1.10-to-2.1.md](../operations/upgrade-1.10-to-2.1.md) for 1.10 → 2.1 issues (empty workflow list, data index endpoints).

## Prerequisites

1. **Install the OpenShift Serverless and OpenShift Serverless Logic operators** from OperatorHub:

```yaml
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: serverless-operator
  namespace: openshift-operators
spec:
  channel: stable
  installPlanApproval: Automatic
  name: serverless-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
---
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: logic-operator
  namespace: openshift-operators
spec:
  channel: stable
  installPlanApproval: Automatic
  name: logic-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
```

2. **Deploy the SonataFlowPlatform** in an infrastructure namespace (e.g., `sonataflow-infra`):

```yaml
apiVersion: sonataflow.org/v1alpha08
kind: SonataFlowPlatform
metadata:
  name: sonataflow-platform
  namespace: sonataflow-infra
spec:
  persistence:
    postgresql:
      secretRef:
        name: sonataflow-psql-postgresql
        userKey: postgres-username
        passwordKey: postgres-password
      serviceRef:
        name: sonataflow-psql-postgresql
        namespace: sonataflow-infra
        databaseName: sonataflow
        port: 5432
  services:
    dataIndex:
      enabled: true
    jobService:
      enabled: true
```

> **Don't skip `persistence`.** Without it, the operator runs the in-memory Data Index, and any Data Index restart empties the RHDH workflow list. See [sonataflow-workflows.md](sonataflow-workflows.md#ephemeral-data-index-loses-workflows-on-restart). The Postgres instance and its secret have to exist first. The names above are examples.

> **Naming note:** The product is "OpenShift Serverless Logic" but CRDs still use `sonataflow.org/v1alpha08` with kinds `SonataFlow` and `SonataFlowPlatform`.

## Running Workflows as a Non-Admin (2.1)

In 2.1, the Orchestrator page sits in the collapsible **Administration** sidebar group, and non-admins don't get that group at all. The page itself still works for them: a user with `orchestrator.workflow` (read) and `orchestrator.workflow.use` (update) can open `/orchestrator` directly and run workflows. Only the sidebar link is hidden, and the frontend hides it without checking any Orchestrator permission.

The supported self-service path is a **Self-Service template** that calls the `orchestrator:workflow:run` scaffolder action (from `scaffolder-backend-module-orchestrator`):

```yaml
metadata:
  annotations:
    orchestrator.io/workflows: '["greeting"]'   # renders the Workflows tab on this entity
spec:
  type: workflow
  steps:
    - id: runWorkflow
      action: orchestrator:workflow:run
      input:
        workflow_id: greeting          # required
        target_entity: ${{ parameters.targetEntity }}   # optional, kind:namespace/name
        parameters:                    # the workflow's input data
          language: ${{ parameters.language }}
  output:
    links:
      - title: Open workflow run
        url: ${{ steps.runWorkflow.output.instanceUrl }}
      - title: Open Workflows tab
        url: ${{ steps.runWorkflow.output.catalogEntityUrl }}
      - title: View all workflows
        url: ${{ steps.runWorkflow.output.orchestratorWorkflowsUrl }}
```

How it behaves (from the 2.1 plugin code):
- **The action runs as the user**, using their credentials. They need `orchestrator.workflow.use`, not just scaffolder permissions.
- **The Choose button is disabled while the workflow is unavailable.** The frontend links the template to a workflow using the first `orchestrator:workflow:run` step's `workflow_id`. If there isn't one, it falls back to the first ID in the `orchestrator.io/workflows` annotation.
- **Without `target_entity`, the output links point at the template itself.** The entity "Workflows" tab only renders on entities annotated with `orchestrator.io/workflows` (a JSON array), so annotate the template, or pass a `target_entity` that has the annotation. Otherwise the "Open Workflows tab" link lands on a missing tab.
- The template form doesn't come from the workflow. Copy the workflow's input schema (`dataInputSchema`) into the template's `parameters` yourself, and keep the two in sync.
- Docs: [Configure a catalog entity picker for Orchestrator workflows](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/extend-configure_a_catalog_entity_picker_for_orchestrator_workflows).

## RHDH Plugins (GA in 2.1)

All four ship in the RHDH 2.1 catalog as `generally-available` from `registry.access.redhat.com`. Use `{{inherit}}` (or `ref://<name>`), not ghcr tags.

```yaml
plugins:
  - package: oci://registry.access.redhat.com/rhdh/red-hat-developer-hub-backstage-plugin-orchestrator:{{inherit}}
    enabled: true
  - package: oci://registry.access.redhat.com/rhdh/red-hat-developer-hub-backstage-plugin-orchestrator-backend:{{inherit}}
    enabled: true
    pluginConfig:
      orchestrator:
        dataIndexService:
          url: http://sonataflow-platform-data-index-service.sonataflow-infra
  - package: oci://registry.access.redhat.com/rhdh/red-hat-developer-hub-backstage-plugin-orchestrator-form-widgets:{{inherit}}
    enabled: true
  - package: oci://registry.access.redhat.com/rhdh/red-hat-developer-hub-backstage-plugin-scaffolder-backend-module-orchestrator:{{inherit}}
    enabled: true
    pluginConfig:
      orchestrator:
        dataIndexService:
          url: http://sonataflow-platform-data-index-service.sonataflow-infra
```

- The shipped default entries carry their own `pluginConfig`, which sets `dataIndexService.url` without the namespace. Override it in `pluginConfig` as above.
- **No frontend wiring.** The 2.1 frontend is a New Frontend System plugin and registers its page and entity tab itself. The 1.x `dynamicRoutes` / `mountPoints` / `entityTabs` block no longer works; delete it. Customize via `app.extensions`.
- Sidebar: Orchestrator lives under the collapsible **Administration** group, not as a top-level item.
- Optional: `red-hat-developer-hub-backstage-plugin-orchestrator-backend-module-loki` (GA) for workflow logs from Loki.

## App-Config

```yaml
orchestrator:
  dataIndexService:
    url: http://sonataflow-platform-data-index-service.sonataflow-infra
  sonataflow:
    baseUrl: http://sonataflow-platform-data-index-service.sonataflow-infra
```

## NetworkPolicy (2.1 operator)

The 2.1 operator creates default-deny `backstage-netpol-<cr>-*` policies that allow egress only for DNS, 443/6443, PostgreSQL and Redis. The data index is plain HTTP on port 80, so the Orchestrator times out until you add an egress policy. See [upgrade-1.10-to-2.1.md](../operations/upgrade-1.10-to-2.1.md#default-deny-networkpolicies).

## RBAC

```yaml
permission:
  rbac:
    pluginsWithPermission:
      - orchestrator   # lists the Orchestrator permissions in the RBAC UI
```

```csv
# View and run all workflows
p, role:default/plugins, orchestrator.workflow, read, allow
p, role:default/plugins, orchestrator.workflow.use, update, allow
# Admin views (2.1 docs)
p, role:default/workflow-admin, orchestrator.workflowAdminView, read, allow
p, role:default/workflow-admin, orchestrator.instanceAdminView, read, allow
```

- `orchestrator.workflow` (read): list/view workflows and instances. Missing it shows an **empty** workflow list, not an error.
- `orchestrator.workflow.use` (update): run or abort.
- `orchestrator.workflowAdminView` (read): definition editor and instance variables.
- `orchestrator.instanceAdminView` (read): see every user's instances.
- Per workflow: `orchestrator.workflow.<workflowId>` (read) and `orchestrator.workflow.use.<workflowId>` (update). Generic permissions take precedence; you can't grant generic access and deny one ID. Per-workflow permissions are visible in the RBAC UI but can only be edited via CSV or the REST API.

## Docs

- [RHDH 2.1: Manage Orchestrator plugin permissions using RBAC policies](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/secure-proc_manage_orchestrator_plugin_permissions_using_rbac_policies)
- [Orchestrator community](https://rhdhorchestrator.io) (workflow examples; may lag the product)
