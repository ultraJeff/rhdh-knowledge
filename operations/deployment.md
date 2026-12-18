# RHDH Deployment Notes

## Operator Deployment

RHDH is deployed via the RHDH operator. Subscription channel: `fast-2.1` (2.y ships only to versioned `fast-X.Y` channels). See [upgrade-1.10-to-2.1.md](upgrade-1.10-to-2.1.md) for the 1.10 → 2.1 migration.

## Key Config Files

Managed by ArgoCD as the `developer-hub` application:

- `app-config-production.yaml` — main Backstage config (ConfigMap)
- `dynamic-plugins.yaml` — OCI-based dynamic plugin loading (ConfigMap)
- `rbac-policies.yaml` — RHDH RBAC policies (ConfigMap)

ConfigMaps use these annotations/labels:
```yaml
annotations:
  rhdh.redhat.com/backstage-name: developer-hub
  argocd.argoproj.io/sync-wave: "2"
labels:
  rhdh.redhat.com/ext-config-sync: "true"
```

2.1 alternative: put the plugin list inline in the Backstage CR (`spec.application.dynamicPlugins`, same format as the ConfigMap). One resource instead of two, with CRD schema validation on apply.

## Dynamic Plugin Cache

By default `dynamic-plugins-root` is an `emptyDir`, so every pod start re-downloads every plugin. Replace it with a PVC named `dynamic-plugins-root` to cache them. The installer writes a `dynamic-plugin-config.hash` per plugin and skips unchanged ones.

```yaml
spec:
  deployment:
    patch:
      spec:
        template:
          spec:
            volumes:
              - $patch: replace          # required, or you get a second volume
                name: dynamic-plugins-root
                persistentVolumeClaim:
                  claimName: dynamic-plugins-root
```

- Per plugin: `pullPolicy: IfNotPresent` (default, reuse cache) or `Always` (re-check digest; use for moving tags). `forceDownload` is the older equivalent; `pullPolicy` wins.
- Several replicas on one shared PVC can serve temporary 404s after a config change. Fix: `spec.deployment.kind: StatefulSet` with a `volumeClaimTemplates` entry for `dynamic-plugins-root` (one cache per pod). Delete the old Deployment yourself when switching kinds.

## Secrets Management

Recommended: External Secrets Operator (ESO) syncing from Vault or another secrets manager.

Common secrets needed:
- Auth provider credentials (Keycloak / OIDC clientId, clientSecret)
- Session secret (`auth.session.secret`, required by OIDC-based providers)
- ArgoCD credentials (username, password, URL)
- GitHub/GitLab PAT and app credentials
- AAP token
- Registry auth

## Gotchas

- Scaffolder secrets: `scaffolder.defaultEnvironment.secrets` values are used in templates as `${{ environment.secrets.* }}`. That's upstream Backstage, not RHDH-specific. `${{ secrets.* }}` is a different thing: secrets the user enters in the template form.
- Never guess dynamic plugin OCI tags from npm versions — query the GHCR API
- `policyFileReload: true` enables hot-reload of RBAC CSV
- Corporate proxy (2.1): set `NODE_USE_ENV_PROXY=1` on the backend alongside `HTTP_PROXY` / `HTTPS_PROXY` / `NO_PROXY`.
- The 2.1 operator adds default-deny NetworkPolicies; plain-HTTP egress (e.g. the Orchestrator data index) needs an extra policy. See [upgrade-1.10-to-2.1.md](upgrade-1.10-to-2.1.md#default-deny-networkpolicies).

## Post-Upgrade Checklist

After OCP minor version upgrades:
1. Check operator subscription channels for `ResolutionFailed`
2. Delete stale CSVs from old versions
3. Verify StorageClass default annotation
4. Check image pruner CronJob for failures

## Docs

- [RHDH 2.1: Troubleshoot authentication issues (includes the cached-plugins 404 / StatefulSet fix)](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/troubleshoot-con_troubleshoot_authentication_issues)
- [RHDH 2.1 release notes: new features](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/whats_new-new_features_and_enhancements)
- [RHDH 1.10 — Dynamic plugin configuration](https://docs.redhat.com/en/documentation/red_hat_developer_hub/1.10/html-single/configuring_plugins_in_red_hat_developer_hub/index)
