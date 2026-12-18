# RHDH RBAC Configuration

## Enable RBAC

```yaml
permission:
  enabled: true
  rbac:
    policies-csv-file: /opt/app-root/src/rbac-policies.csv
    policyFileReload: true
    admin:
      users:
        - name: user:default/<admin-user>
    pluginsWithPermission:
      - catalog
      - scaffolder
      - permission
      - orchestrator
```

With RBAC enabled, everything is **denied by default** until a policy allows it (e.g. the catalog Create button disappears).

## RBAC UI Plugin

RHDH 2.1 (`generally-available`):

```yaml
plugins:
  - package: oci://registry.access.redhat.com/rhdh/backstage-community-plugin-rbac:{{inherit}}
    enabled: true
```

## Policy CSV Format

Two line types:
- `p` lines: assign permissions to roles
- `g` lines: assign users/groups to roles

## Example Policies

```csv
# ----- Role: read-only catalog access -----
p, role:default/viewer, catalog.entity.read, read, allow
p, role:default/viewer, catalog.location.read, read, allow

# ----- Role: template execution -----
p, role:default/developer, catalog.entity.read, read, allow
p, role:default/developer, catalog.location.read, read, allow
p, role:default/developer, scaffolder.action.execute, use, allow
p, role:default/developer, scaffolder.template.parameter.read, read, allow
p, role:default/developer, scaffolder.template.step.read, read, allow
p, role:default/developer, scaffolder.task.create, create, allow
p, role:default/developer, scaffolder.task.cancel, use, allow
p, role:default/developer, scaffolder.task.read, read, allow
p, role:default/developer, catalog.location.create, create, allow

# ----- Role: platform engineer (full catalog management) -----
p, role:default/platformengineer, catalog.entity.create, create, allow
p, role:default/platformengineer, catalog.entity.refresh, update, allow
p, role:default/platformengineer, catalog.entity.delete, delete, allow
p, role:default/platformengineer, catalog.location.create, create, allow
p, role:default/platformengineer, catalog.location.delete, delete, allow

# ----- Role: plugin visibility -----
p, role:default/plugins, topology.view.read, read, allow
p, role:default/plugins, tekton.view.read, read, allow
p, role:default/plugins, argocd.view.read, read, allow
p, role:default/plugins, kubernetes.proxy, use, allow
p, role:default/plugins, orchestrator.workflow, read, allow
p, role:default/plugins, orchestrator.workflow.use, update, allow
p, role:default/plugins, quay.view.read, read, allow

# ----- Role: Intelligent Assistant (2.1; replaces lightspeed.*) -----
p, role:default/ai_users, intelligent-assistant.chat, use, allow
p, role:default/ai_users, intelligent-assistant.notebooks, use, allow
p, role:default/ai_users, intelligent-assistant.mcp.tools, use, allow
p, role:default/ai_users, intelligent-assistant.skills, use, allow

# ----- Role: admin plugins -----
p, role:default/admin_plugins, kubernetes.clusters.read, read, allow
p, role:default/admin_plugins, kubernetes.resources.read, read, allow
p, role:default/admin_plugins, extensions.plugin.configuration.read, read, allow
p, role:default/admin_plugins, extensions.plugin.configuration.write, create, allow
p, role:default/admin_plugins, extensions.plugin.configuration.delete, delete, allow

# ----- Assign groups to roles -----
g, group:default/rhdh-developers, role:default/viewer
g, group:default/rhdh-developers, role:default/developer
g, group:default/rhdh-developers, role:default/plugins
g, group:default/rhdh-platform-team, role:default/viewer
g, group:default/rhdh-platform-team, role:default/developer
g, group:default/rhdh-platform-team, role:default/platformengineer
g, group:default/rhdh-platform-team, role:default/plugins
```

## Key Gotchas

### Orchestrator Permission Names (Changed in RHDH 1.9+)

The permission name is `orchestrator.workflow` with action `read` — NOT `orchestrator.workflow.read` as a single permission name. Similarly, `orchestrator.workflow.use` with action `update`.

Per-workflow permissions: `orchestrator.workflow.<workflowId>` with action `read`, and `orchestrator.workflow.use.<workflowId>` with action `update`. 2.1 adds `orchestrator.workflowAdminView` and `orchestrator.instanceAdminView` (both `read`). See [orchestrator/setup.md](../orchestrator/setup.md#rbac).

### Intelligent Assistant permissions (2.1 breaking change)

`lightspeed.chat.{read,create,update,delete}`, `lightspeed.notebooks.use` and `lightspeed.mcp.{read,manage}` became `intelligent-assistant.chat`, `.notebooks`, `.mcp.tools` (plus new `.skills`), all with the single `use` action. 2.1 **silently ignores** the old names and CRUD verbs.

### pluginsWithPermission

Tells the RBAC **Web UI** which plugins' permissions to list (alternatively, use the RBAC REST API permissions endpoint). It does **not** decide what's enforced: with RBAC enabled, unlisted plugins are still deny-by-default. Defaults to `catalog`, `scaffolder`, `permission`; add others you want to manage in the UI (e.g. `orchestrator`, `scorecard`).

### Best Practices

- Assign roles to **groups**, not individual users
- `policyFileReload: true` lets you update the CSV in a ConfigMap without restarting the pod
- Always verify permission names against official docs — they change between versions

## Docs

- [RHDH 2.1: Enable the RBAC plugin](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/secure-proc_enable_and_give_access_to_the_role_based_access_control_rbac_feature)
- [RHDH 2.1: Permission changes from 1.10 to 2.1](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/migrate-ai_permissions_mapping_from_1_x_to_2_1)
- [RHDH 2.1: Orchestrator RBAC](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/secure-proc_manage_orchestrator_plugin_permissions_using_rbac_policies)
