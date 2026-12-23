# Upgrading RHDH 1.10 → 2.1 (Operator + GitOps)

What it actually took to move a real Operator-based, Argo CD-managed RHDH instance from 1.10.7 to 2.1.0 (Backstage 1.49.4 → 1.54.9). Done November 2026 on OpenShift 4.22.

2.1 is a major release. Expect a full maintenance window: the instance is down from "stop RHDH" until the first 2.1 pod is Ready.

## Pre-flight

- **Assess first.** The [rhdh-upgrade-helper](https://github.com/redhat-developer/rhdh-users-agent-plugin#rhdh-upgrade-helper) agent skill (`npx skills add redhat-developer/rhdh-users-agent-plugin --skill rhdh-upgrade-helper -a claude-code -g`) maps each plugin to its 2.1 artifact using the shipped `plugin-catalog-index` image. It got the plugin mapping right; it can't tell you whether third-party plugin *code* still loads (see AAP below).
- Platform minimum: OpenShift 4.19+.
- Operator `skipRange` now requires the previous minor: you must be on **1.10.z** to get 2.1.
- The generic `fast` channel is deprecated. 2.y ships only to `fast-X.Y` (e.g. `fast-2.1`).

## Order of operations (GitOps with Argo self-heal)

Argo `selfHeal` reverts any `oc patch` to managed resources, so every stop/start goes through Git.

1. **Subscription → `installPlanApproval: Manual`** (own commit). With Automatic, changing the channel starts the upgrade immediately. That leaves no window to back up the DB.
2. **Stop RHDH:** add `spec.deployment.patch.spec.replicas: 0` to the Backstage CR.
3. **Back up:** `pg_dumpall -U postgres` from `backstage-psql-<cr>-0`, the CR YAML, Secret `backstage-psql-secret-<cr>`, and a CSI VolumeSnapshot of `data-backstage-psql-<cr>-0`.
4. **Stop the DB:** `oc scale sts backstage-psql-<cr> --replicas=0`. The DB StatefulSet is operator-owned, not in Git, so Argo leaves it alone and the operator doesn't reset replicas.
5. **Commit all 2.1 config + `channel: fast-2.1`** (see below). A `RequiresApproval` InstallPlan appears.
6. **Rename the flavour `lightspeed` → `intelligent-assistant` before approving.** The 2.1 operator hard-fails reconcile on the old name (`flavour 'lightspeed' not found in default-config/flavours`). That also blocks the DB image change.
7. **Approve the InstallPlan.** Wait for CSV `Succeeded` and for the DB StatefulSet image to show `rhel10/postgresql-18`.
8. **Recreate the DB on PG18:** delete the PVC, scale the StatefulSet to 1, then `SHOW server_version` → 18.x.
9. **Start RHDH:** remove the `replicas: 0` patch.

## Breaking changes that hit us

### Local PostgreSQL 15 → 18
- The operator's local DB image changes to `rhel10/postgresql-18`. A PG15 data dir crash-loops on it.
- **Option A: recreate (we did this).** RHDH re-ingests the catalog from config and providers. You lose UI-created RBAC roles, UI-registered locations, scaffolder history, notifications and user settings. Check first:
  - RBAC: `SELECT source, count(*) FROM "role-metadata" GROUP BY source;` in `backstage_plugin_permission`. Only `csv-file`/`configuration` rows means nothing to lose.
  - UI locations: `SELECT target FROM locations WHERE type='url';` in `backstage_plugin_catalog`. Ours were all rediscovered by the GitHub org discovery provider.
- **Option B: keep PG15.** Set `RELATED_IMAGE_postgresql=registry.redhat.io/rhel9/postgresql-15@sha256:<1.10 digest>` in Subscription `spec.config.env`. This is cluster-wide, and `rhel10/postgresql-15` does not exist.
- The recreated PVC defaults to **1Gi** (it was 5Gi).

### Plugin wrappers removed
- Every `./dynamic-plugins/dist/...` path is gone. Supported plugins move to `oci://registry.access.redhat.com/rhdh/<name>:{{inherit}}`. `{{inherit}}` only works if the image has an entry in the shipped `dynamic-plugins.default.yaml`. Drop the `-dynamic` suffix:
  ```yaml
  - package: oci://registry.access.redhat.com/rhdh/backstage-plugin-catalog-backend-module-github:{{inherit}}
    enabled: true
  ```
- Orchestrator plugins are GA now: use the registry.access.redhat.com images, not ghcr.
- Community plugins: bump `bs_1.49.4__*` → `bs_1.54.9__*` tags from the `rhdh-plugin-export-overlays` `release-2.1` branch (`workspaces/*/metadata/*.yaml` → `spec.dynamicArtifact`). Tekton's ref now carries a `!backstage-community-plugin-tekton` suffix.
- Default entries can bring their own `pluginConfig`. For example, the orchestrator default sets `dataIndexService.url` without the namespace. The dynamic-plugins config loads *before* app-config, but set it explicitly in `pluginConfig` anyway.
- Remove stale disabled entries for plugins that no longer exist (e.g. the old Argo CD wrappers).
- `disabled:` is deprecated (removal in 2.3). Use `enabled: true|false`.

### New Frontend System (OFS removed)
- `dynamicPlugins.frontend` wiring (`mountPoints`, `dynamicRoutes`, `entityTabs`, `appIcons`, `menuItems`) is dead.
- **No custom sidebar links.** Sidebar entries come only from plugins' `page:*` extensions. The 2.1 "Customize the sidebar menu items" docs page still shows `dynamicPlugins.frontend.default.main-menu-items`, but that key is removed (see the docs' old-to-new key mapping), and a `default.<name>` item with `to: /orchestrator` never rendered in testing.
- **Duplicate "Home" in the sidebar.** 2.1 loads both the community `page:home` and the RH `page:homepage`. Workaround from [rhdh-plugins#5039](https://github.com/redhat-developer/rhdh-plugins/pull/5039): `app.extensions: [ - page:home: false, - page:homepage: { config: { path: /, title: Home } } ]`.
- **`app.extensions` is an array, so yours replaces RHDH's built-in list.** RHDH's `app-config.yaml` sets `page:home` and `home-page-widget:search/search-bar: false`, and `app-config.dynamic-plugins.yaml` sets four `addon:techdocs/*` entries. Copy them into your list (check with `cat /opt/app-root/src/app-config*.yaml` in the backend container) and re-check on each upgrade.
- 2.1 builds of Argo CD, Tekton, Quay, Nexus, GitHub Issues, GitHub PRs and Orchestrator all ship NFS feature exports and auto-register their pages, cards and tabs. Just delete the wiring.
- Customize through `app.extensions` in app-config (`entity-card:*`, `entity-content:*`, `page:*`, `config.filter` instead of `if:`).
- **Sidebar moves:** Orchestrator is no longer a top-level item. It lives under the collapsible **Administration** group at the bottom of the sidebar, as the plugin's own 2.1 e2e tests expect. Nav items you lack permission for are hidden. Non-admins don't see the Administration group at all, even with full Orchestrator permissions, though `/orchestrator` still works for them if they go there directly. Give them Self-Service templates that call `orchestrator:workflow:run`; see [Running Workflows as a Non-Admin](../orchestrator/setup.md#running-workflows-as-a-non-admin-21).
- To check a community image for NFS support, read the `io.backstage.dynamic-packages` manifest annotation (base64 JSON) and look for `features: {".": "@backstage/FrontendPlugin"}` or `"./alpha"`.

### Orchestrator shows no workflows
- 2.1 validates Orchestrator 2.1.0 with **OSL 1.39.2** and OpenShift Serverless 1.37.1.
- Symptom: Orchestrator → Workflows is empty. The backend log shows `Error fetching data index swf results ... (/ProcessDefinitions[0]/source) : Cannot invoke "String.endsWith(String)" because "endpoint" is null`.
- Cause: the 2.1 backend requests each definition's `source`. The Data Index can only resolve it with the workflow's registered `endpoint`, and that was `null`. Definitions registered before the ephemeral Data Index last restarted lose their endpoint. The 1.10 plugin never asked for `source`, so this stayed hidden.
- Check from the RHDH pod: `node -e 'fetch("http://sonataflow-platform-data-index-service.sonataflow-infra/graphql",{method:"POST",headers:{"content-type":"application/json"},body:JSON.stringify({query:"{ ProcessDefinitions { id endpoint serviceUrl } }"})}).then(r=>r.text()).then(console.log)'`
- Fix: restart the workflow deployments (`oc rollout restart deploy/<workflow> -n sonataflow-infra`) so they re-publish their definitions with `kogito.service.url` as the endpoint. Workflows with a valid endpoint list fine even while others fail.
- An orphan stub can remain afterwards (we had `namespace-approval` version `1.0.0`, no name, `endpoint: null`, next to the live `1.0` record). It only adds backend log errors; the UI showed every workflow.
- Clean fix, in this order: restart the Data Index (`deploy/sonataflow-platform-data-index-service`; the ephemeral variant comes back with zero definitions), **then** restart every workflow. Each one re-registers with its endpoint and no orphans remain. This wipes the Orchestrator run history kept in the ephemeral Data Index.

### Auth providers no longer built in
- Add the provider modules explicitly:
  ```yaml
  - package: oci://registry.access.redhat.com/rhdh/backstage-plugin-auth-backend-module-oidc-provider:{{inherit}}
    enabled: true
  - package: oci://registry.access.redhat.com/rhdh/backstage-plugin-auth-backend-module-github-provider:{{inherit}}
    enabled: true
  ```
- Auxiliary provider: replace `disableIdentityResolution: true` with `signIn: { resolvers: [] }`.
- The upstream OIDC module doesn't include `oidcSubClaimMatchingKeycloakUserId`; that resolver comes with the Keycloak auth module. We set `emailMatchingUserEntityProfileEmail` explicitly.
- **Deferred:** the 2.1 docs say to move Keycloak (and PingFederate) off `auth.providers.oidc` onto the dedicated `keycloak` / `pingfederate` providers, with new redirect URIs (`/api/auth/keycloak/handler/frame`) and `signInPage: keycloak`. We kept Keycloak on `oidc` for the upgrade; it still works. See [keycloak-oidc.md](../authentication/keycloak-oidc.md).
- Remove `ENABLE_AUTH_PROVIDER_MODULE_OVERRIDE` from the CR / Helm values if present.
- **GitHub / GitLab sign-in:** the default resolver is now `userIdMatchingUserEntityAnnotation`, which needs the `github.com/user-id` / `gitlab.com/user-id` annotations written by the 2.1 org providers. Full re-sync of users and groups after upgrading. We use GitHub only as an auxiliary provider, so this didn't bite.
- 2.1 **ignores unverified emails** at sign-in, so Keycloak users need `emailVerified=true`.
- Guest login is no longer automatic in development mode. Install the guest provider module and configure `auth.providers.guest` if you need it.

### Lightspeed → Intelligent Assistant
- RBAC: `lightspeed.chat.{read,create,update,delete}` → `p, role:default/<role>, intelligent-assistant.chat, use, allow`. The old names are ignored silently.
- Flavour rename (see step 6).
- Llama Stack is gone. The sidecar reads `lightspeed-stack.yaml` (LCORE), and the operator default **ships vLLM commented out**. `ENABLE_VLLM` no longer does anything. Fix: a ConfigMap holding a copy of the default with the vLLM provider uncommented, mounted into the sidecar:
  ```yaml
  extraFiles:
    configMaps:
      - name: intelligent-assistant-stack-config
        key: lightspeed-stack.yaml
        mountPath: /app-root
        containers:
          - lightspeed-core
  ```
  `VLLM_URL` must end in `/v1`. The operator's old `backstage-files-<cr>-llama-stack-config` ConfigMap is left behind and unused.
- Verify from inside the sidecar: `oc exec deploy/backstage-<cr> -c lightspeed-core -- python3 -c '...urlopen("http://127.0.0.1:8080/v1/models")...'` should list a `vllm` provider model. If only `sentence-transformers` models show, call `$VLLM_URL/models` from the same container. A 503 there usually means the OpenShift router has no route for that host, i.e. the model endpoint moved.

### Default-deny NetworkPolicies
- The 2.1 operator creates `backstage-netpol-<cr>-*` policies. Allowed egress: DNS, 443/6443, PostgreSQL, Redis. **Plain HTTP is blocked**, which caused timeouts to `sonataflow-platform-data-index-service.sonataflow-infra:80`.
- Add your own egress policy. Use `matchExpressions` in `podSelector`, otherwise kustomize `commonLabels` injects labels into `matchLabels` and the selector stops matching:
  ```yaml
  spec:
    podSelector:
      matchExpressions:
        - {key: rhdh.redhat.com/app, operator: In, values: [backstage-<cr>]}
    policyTypes: [Egress]
    egress:
      - ports: [{port: 80, protocol: TCP}, {port: 8080, protocol: TCP}]
  ```

## Other 2.1 breaking changes (didn't affect us; check your instance)

From the 2.1 release notes ("Removed features"):
- **TechDocs MkDocs plugin allowlist.** Only built-ins run (`techdocs-core`, `search`, `material/search`, `redirects`, `group`, `material/group`); others are stripped with a warning, and `markdown_extensions` are sanitized harder. Allowlist trusted ones via `techdocs.generator.mkdocs.dangerouslyAllowAdditionalPlugins`.
- **`dynamic-home-page` renamed to `homepage`.** The old name no longer resolves. The homepage plugins are GA in 2.1.
- **Scorecard config moved** from `scorecard.plugins` to `scorecard.metricProviders` (provider IDs now `<plugin>.<metric>`, thresholds annotations use the full metric ID). Aggregation cards move to `app.extensions`.
- **Global Floating Action Button removed** (deprecated since 1.9). Use the Global Header plugin.
- Remove `APP_CONFIG_app_packageName=app-next` and `ENABLE_STANDARD_MODULE_FEDERATION=true` if you set them to try NFS on 1.x.
- Images rebased on **RHEL 10** (10.3 from 2.1.1).

## Plugins with no 2.1 build (as of Nov 2026)

- **AAP self-service automation portal** (`automation-portal:2.2` and `:2.3`, 2.3.4 is the latest as of Dec 2026). All of it is built for Backstage 1.49.4. **Disable every Ansible entry on 2.1:**
  - **No tag passes the 2.1 image-signature check.** The 2.1 `install-dynamic-plugins` policy (`/etc/containers/policy.json`) requires a Red Hat GPG signature on all `registry.redhat.io` images. Every `automation-portal` tag fails with `Source image rejected: A signature was required, but no signature exists`, so the init container crash-loops and the new pod never starts. The old pod keeps serving because its plugins were installed under 1.10. This only shows up on the first plugin reinstall after the upgrade (any dynamic-plugins change).
  - The **catalog backend module crashes the whole backend at startup** (`Invalid backend feature at module "rhaap" ... catalogProcessing ... received undefined`). RHDH never becomes Ready. Disable it.
  - The frontends (`ansible-plugin-backstage-rhaap`, `-self-service`) are Scalprum/OFS-only bundles, so the Ansible page and the AAP scaffolder field extensions don't render.
  - New-frontend support (Backstage 1.54.9) is in upstream `ansible/ansible-backstage-plugins` **v2.4.0-beta.1** (Dec 14, PR #1015), but it isn't published as an image. RHDH 2.1-compatible AAP plugins are tracked in [ANSTRAT-2456](https://redhat.atlassian.net/browse/ANSTRAT-2456) and the 2.4 release in [ANSTRAT-2652](https://redhat.atlassian.net/browse/ANSTRAT-2652). Re-enable on the 2.4 release and drop the OFS `dynamicPlugins.frontend` wiring.
  - While disabled, `rhaap:launch-job-template` is gone, so any template using it fails.
- **MTA**: not in the 2.1 catalog or the `release-2.1` overlays, and ghcr has no `bs_1.5x` tags. Disabled.

## Verification

- CSV `rhdh-operator.v2.1.0` Succeeded; pod 3/3 (backend, `lightspeed-core`, sidecars).
- Init container `install-dynamic-plugins` exits 0. If the backend stays at readiness 503, grep the backend log for `startup failed`: one bad backend module fails the whole process.
- `curl https://<route>/.backstage/health/v1/readiness` → `{"status":"ok"}`; `/api/auth/oidc/start?env=production` → 302.
- Catalog repopulates (Users/Groups from the Keycloak provider, Components from GitHub discovery).

## Docs

- [Migrate from RHDH 1.10 to 2.1](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/migrate-migrate_from_rhdh_1_10_to_rhdh_2_1)
- [Upgrade the local PostgreSQL database for Operator deployments](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/migrate-upgrade_the_local_postgresql_database_for_operator_deployments)
- [Permission changes from 1.10 to 2.1](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/migrate-ai_permissions_mapping_from_1_x_to_2_1)
- [OFS → NFS configuration key mapping](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/migrate-old_frontend_system_to_new_frontend_system_configuration_key_mapping)
- [Configure the Intelligent Assistant (Operator)](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/integrate-proc_configure_by_using_the_operator)
- [RHDH 2.1 release notes](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/whats_new-red_hat_developer_hub_release_notes)
