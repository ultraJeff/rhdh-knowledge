# Recommended RHDH Dynamic Plugins (RHDH 2.1)

Names below are image names. Support levels come from the plugin catalog shipped with RHDH 2.1 (Dec 2026). "Community" means not in the Red Hat catalog; it comes from `ghcr.io/redhat-developer/rhdh-plugin-export-overlays` with a pinned `bs_1.54.9__*` tag.

## Authentication (required in 2.1)

No auth provider ships in the image. Enable the module for each provider you configure under `auth.providers`.

| Plugin | Support |
|--------|---------|
| `backstage-plugin-auth-backend-module-oidc-provider` | GA |
| `backstage-community-plugin-auth-backend-module-keycloak-provider` | GA |
| `backstage-community-plugin-auth-backend-module-pingfederate-provider` | GA |
| `backstage-plugin-auth-backend-module-github-provider` | GA |
| `backstage-plugin-auth-backend-module-gitlab-provider` | GA |
| `backstage-plugin-auth-backend-module-microsoft-provider` | GA |
| `backstage-plugin-auth-backend-module-guest-provider` | GA (dev/testing only) |

Okta: see [authentication/okta-oidc.md](../authentication/okta-oidc.md).

## Software Templates (Scaffolder Actions)

| Plugin | Purpose | Support |
|--------|---------|---------|
| `backstage-plugin-scaffolder-backend-module-github` | `publish:github` | GA |
| `backstage-plugin-scaffolder-backend-module-gitlab` | `publish:gitlab`, `gitlab:repo:push` | Tech Preview |
| `roadiehq-scaffolder-backend-module-http-request` | `http:backstage:request` | GA |
| `roadiehq-scaffolder-backend-module-utils` | `roadiehq:utils:jsonata`, `:merge`, `:serialize:yaml` | Community |
| `roadiehq-scaffolder-backend-argocd` | `argocd:create-resources` | Community |
| `backstage-community-plugin-scaffolder-backend-module-kubernetes` | Kubernetes scaffolder actions | GA |

## Orchestrator

All GA in 2.1. See [orchestrator/setup.md](../orchestrator/setup.md).

| Plugin | Purpose |
|--------|---------|
| `red-hat-developer-hub-backstage-plugin-orchestrator` | Frontend UI |
| `red-hat-developer-hub-backstage-plugin-orchestrator-backend` | Backend API |
| `red-hat-developer-hub-backstage-plugin-orchestrator-form-widgets` | Custom form widgets |
| `red-hat-developer-hub-backstage-plugin-scaffolder-backend-module-orchestrator` | Scaffolder-orchestrator bridge |
| `red-hat-developer-hub-backstage-plugin-orchestrator-backend-module-loki` | Workflow logs from Loki (optional) |

## CI/CD Visibility

| Plugin | Purpose | Support |
|--------|---------|---------|
| `backstage-community-plugin-argocd` + `-argocd-backend` | Argo CD status on entity pages | Community |
| `backstage-community-plugin-tekton` | Tekton PipelineRun/TaskRun visibility | Community |
| `backstage-community-plugin-topology` | OpenShift topology view | GA |
| `backstage-plugin-kubernetes` + `-kubernetes-backend` | K8s resource viewer | GA |

## Identity & Access

| Plugin | Purpose | Support |
|--------|---------|---------|
| `backstage-community-plugin-catalog-backend-module-keycloak` | Keycloak user/group sync | GA |
| `backstage-plugin-catalog-backend-module-ldap` | LDAP user/group sync | GA |
| `backstage-plugin-catalog-backend-module-msgraph` | Entra ID user/group sync | GA |
| `backstage-plugin-catalog-backend-module-github` | GitHub catalog discovery | GA |
| `backstage-plugin-catalog-backend-module-github-org` | GitHub org user/group sync | GA |
| `backstage-plugin-catalog-backend-module-gitlab` | GitLab catalog discovery | GA |
| `backstage-plugin-catalog-backend-module-gitlab-org` | GitLab org user/group sync | GA |
| `backstage-community-plugin-rbac` | RBAC management UI | GA |

## Notifications

| Plugin | Purpose | Support |
|--------|---------|---------|
| `backstage-plugin-notifications` + `-notifications-backend` | In-app notifications | Tech Preview |
| `backstage-plugin-signals` + `-signals-backend` | Real-time signals | GA |

## Image Registries

| Plugin | Purpose | Support |
|--------|---------|---------|
| `backstage-community-plugin-quay` | Quay image registry | Community |
| `backstage-community-plugin-nexus-repository-manager` | Nexus repository manager | Community |

## Not working on 2.1 (Dec 2026)

- **AAP** (`automation-portal` 2.2/2.3): built for Backstage 1.49.4. Catalog module crashes backend startup; frontends are OFS-only. See [aap-integration.md](aap-integration.md).
- **MTA**: no 2.1 build.
- **ACS**: OFS-only frontend; installs but renders nothing. See [acs-integration.md](acs-integration.md).

## Plugin Loading (2.1)

- **Supported plugins**: `oci://registry.access.redhat.com/rhdh/<name>:{{inherit}}` or `ref://<name>`. The tag comes from the shipped `dynamic-plugins.default.yaml`. The 1.x `./dynamic-plugins/dist/...-dynamic` wrappers are gone.
- **Community plugins**: `oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/<name>:bs_1.54.9__<version>`. Since 2.1.1 the curated list is the Optional Extras catalog (`ghcr.io/redhat-developer/rhdh-plugin-export-overlays/plugin-catalog-index:2.1`); otherwise read `spec.dynamicArtifact` from `workspaces/*/metadata/*.yaml` on the overlays `release-2.1` branches.
- **Red Hat product plugins** (Ansible) use `oci://registry.redhat.io/...`.
- Use `enabled: true|false`. `disabled:` is deprecated (removal planned for 2.3).
- 2.1 also accepts the plugin list inline in the Backstage CR (`spec.application.dynamicPlugins`).
- Frontend plugins must support the New Frontend System or they don't appear. No `dynamicPlugins.frontend` wiring; customize via `app.extensions`. To check an image, read the `io.backstage.dynamic-packages` manifest annotation for `@backstage/FrontendPlugin` features.
- Find community tags: `skopeo list-tags docker://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/<name>`. Never guess from npm versions.
- Don't enable plugins you're not ready to configure.

## Argo CD Plugin Notes

The community Argo CD plugins (ghcr, `bs_1.54.9`) replace the old Roadie Argo CD plugin and the 1.x `backstage-community-plugin-redhat-argocd` wrapper; neither exists in 2.1, so drop any stale entries for them.

The Roadie Argo CD scaffolder action is still the way to get `argocd:create-resources` in templates.

## Template GitOps Flow

```
RHDH Template -> fetch:template -> publish:github/gitlab (source + gitops repos)
             -> argocd:create-resources (creates ArgoCD App + AppProject)
             -> ArgoCD syncs gitops repo -> cluster
```

Each ArgoCD app needs a unique AppProject name (`default` fails). `CreateNamespace=false` is hardcoded in the Roadie plugin, so gitops repos should include Namespace manifests.
