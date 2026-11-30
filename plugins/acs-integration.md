# RHDH + Red Hat Advanced Cluster Security (ACS)

## ACS plugin status on RHDH 2.1 (Nov 2026)

`@backstage-community/plugin-acs` is **Old Frontend System only**: no `/alpha`
or NFS `createFrontendPlugin` export, in either the RHDH 2.1 overlay build or
upstream `main`.

- 2.1 artifact: `oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/backstage-community-plugin-acs:bs_1.54.9__0.3.0` (community support)
- RHDH 2.1 release notes: "Plugins without NFS support do not appear in the application." Installing it does nothing visible.
- To check any plugin image: read the `io.backstage.dynamic-packages` manifest annotation (base64 JSON). NFS plugins show `features: {".": "@backstage/FrontendPlugin"}` (or `"./alpha"`). The ACS image shows `features: None`.
- No upstream NFS work in `backstage/community-plugins` `workspace/acs` as of Nov 2026.

## Options on 2.1

1. **NFS wrapper plugin**: a small custom frontend plugin that registers an
   `entity-content` extension rendering `EntityACSContent` from the legacy
   package (via `@backstage/core-compat-api`), exported with
   `@red-hat-developer-hub/cli` and pushed to an internal registry. Untested.
2. **Multi-Source Security Viewer** (`backstage-community-plugin-multi-source-security-viewer`,
   2.1 build `bs_1.54.9__1.0.3`, NFS-ready). Shows `roxctl image scan` /
   `image check` / `deployment check` results from Tekton or GitHub Actions
   pipeline runs. Needs pipelines that run ACS tasks.
3. Request NFS support upstream.

## Plugin config (once it renders)

From the upstream README:

```yaml
proxy:
  endpoints:
    '/acs':
      target: ${ACS_API_URL}
      headers:
        authorization: 'Bearer ${ACS_API_KEY}'
acs:
  acsUrl: ${ACS_API_URL}
```

Entity annotation: `acs/deployment-name: <deployment>` (comma-separated for several).

## ACS 5.0 install notes (Operator)

- `spec.central.persistence` is an unused legacy field since 4.6; configure
  storage and resources under `spec.central.db`.
- With `scannerV4.scannerComponent: Disabled`, the 5.0 operator deployed **no
  scanner at all**. Enable Scanner V4 (it can be demo-sized: 1 indexer, 1 matcher).
- SecuredCluster: `admissionControl.dynamic` is removed. Use `enforcement`,
  `bypass` and `failurePolicy`; `listenOn*` and `timeoutSeconds` are deprecated.
  Collector: `CORE_BPF`.
- A cluster registration secret (CRS) is the preferred way to register secured
  clusters. Without roxctl:
  `POST https://<central>/v1/cluster-init/crs {"name": "..."}` with admin basic
  auth; base64-decode `.crs` and `oc apply -n stackrox -f -`. The default
  validity is ~24h, which is enough because it's only used for first registration.
