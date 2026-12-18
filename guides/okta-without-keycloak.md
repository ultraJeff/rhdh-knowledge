# Guide: Okta Sign-in on RHDH 2.1 Without Keycloak

How to set up Okta sign-in on RHDH 2.1 when the Keycloak broker option is off the table and Okta is fed by an LDAP directory. Written Dec 2026. Technical background: [authentication/okta-oidc.md](../authentication/okta-oidc.md), [catalog-providers/okta.md](../catalog-providers/okta.md).

## The framing

Two separate problems:
- **Sign-in:** authenticating against Okta.
- **Catalog:** User and Group entities must exist in RHDH before anyone can sign in. Okta login does not create them. RBAC also hangs off catalog groups.

## Recommended setup (all GA / supported)

Okta handles sign-in. RHDH reads users and groups directly from the LDAP directory that feeds Okta.

| Concern | Recommendation |
|---|---|
| Sign-in | Generic **OIDC** auth provider pointed at Okta (`backstage-plugin-auth-backend-module-oidc-provider`) |
| Catalog users/groups | **LDAP** catalog provider (`ldapOrg`, `backstage-plugin-catalog-backend-module-ldap`), pointed at the LDAP directory behind Okta |
| Login → catalog user | `emailMatchingUserEntityProfileEmail` (Okta email must equal LDAP `mail`) |
| RBAC | Roles assigned to the synced LDAP groups |

**Evidence for "supported":** the plugin catalog shipped with RHDH 2.1 (`registry.access.redhat.com/rhdh/plugin-catalog-index`, extracted to `/extensions/catalog-entities/packages/` in the pod; read from a running 2.1.0 instance, Dec 2026) marks these as `support: generally-available`:
- `backstage-plugin-catalog-backend-module-ldap` (0.12.8, Backstage 1.54.9)
- `backstage-plugin-auth-backend-module-oidc-provider`
- `backstage-plugin-catalog-backend-module-msgraph`

That catalog has no Okta package. The 2.1 docs also document LDAP provisioning and say it works with any auth provider. The docs don't list support levels, so the catalog metadata is the authoritative source.

If Okta is fed from Entra ID instead of LDAP, swap the LDAP provider for Microsoft Graph (`microsoftGraphOrg`). Same pattern.

## Things to confirm first

1. Is the LDAP directory reachable from the OpenShift cluster (`ldaps://`, port 636), and is there a read-only bind account for RHDH?
2. Is LDAP `mail` the same value Okta puts in the `email` claim? If not, which attribute matches? This picks the resolver and the `ldapOrg` `map` settings.
3. Directory type (Active Directory vs OpenLDAP/389-DS), base DNs and object classes. These decide the `map` block and filters.
4. Which LDAP groups should drive RHDH RBAC? Scope `groups` with a base DN or filter, not the whole tree.
5. How strict is the support requirement? This decides whether Option B is acceptable.

## Option B: native Okta auth provider (community)

- [backstage.io/docs/auth/okta/provider](https://backstage.io/docs/auth/okta/provider/): `@backstage/plugin-auth-backend-module-okta-provider`. A core Backstage plugin, not Roadie.
- Built by Red Hat's overlays repo, but **not in any RHDH catalog**, so not supported. Pin `bs_1.54.9__0.2.18`.
- Gains: an "Okta" button and Okta-shaped config. Same login flow as OIDC. **Does not solve catalog sync.**
- The one case where it's needed: Okta **plus** another OIDC IdP on the same sign-in page. `auth.providers.oidc` holds one IdP per environment, so one of them needs a different provider id.
- On RHDH, only the upstream page's app-config section applies. `yarn add` and `backend.add(...)` become a `dynamic-plugins.yaml` entry; the frontend `SignInPage` change becomes `signInPage: okta`.

## Avoid

- **Roadie Okta catalog module** ([backstage.io/docs/integrations/okta/org](https://backstage.io/docs/integrations/okta/org/), `@roadiehq/catalog-backend-module-okta`). No RHDH 2.1 build. You'd have to build, host and support it yourself.
- **`dangerouslyAllowSignInWithoutUserInCatalog`** outside a throwaway PoC. Users have no catalog entity, so group-based RBAC doesn't work.

## If Okta is the only directory

Fallback only; doesn't apply when an LDAP directory feeds Okta. No clean answer. Trade-offs:
- **Okta LDAP Interface** (Okta exposes its directory over LDAP) + RHDH `ldapOrg`. **Untested**; PoC it.
- **Static User/Group YAML in Git.** Fine for small teams; manual.
- **Self-built Roadie Okta catalog module.** Unsupported, custom packaging.

## Setup gotchas (RHDH 2.1)

- Auth providers are dynamic plugins: enable the OIDC module with `enabled: true` (`disabled:` is deprecated, removal planned for 2.3). Without it, `auth.providers.oidc` silently does nothing.
- Okta redirect URI: `https://<rhdh>/api/auth/oidc/handler/frame` (Option B: `/api/auth/okta/handler/frame`).
- Use an Okta **authorization server** metadata URL (`.../oauth2/default/.well-known/openid-configuration`), not the org-level one.
- `auth.session.secret` is required.
- 2.1 ignores unverified emails at sign-in.
- LDAP users without the mapped `uid` attribute fail the sync ("Malformed entity envelope"); filter with `(uid=*)`.
- Email resolvers match on a mutable identifier. Red Hat recommends immutable-ID resolvers for production, but none exist on this path. Call this out as a known trade-off.

## Config (Operator install)

Keys checked against both plugins' `config.d.ts` at Backstage v1.54.9 (RHDH 2.1). **Not run end to end** against a real LDAP directory. `<angle brackets>` are placeholders.

### 0. Okta app (admin console)

- Applications > Create App Integration > **OIDC – Web Application**, grant type **Authorization Code**
- Sign-in redirect URI: `https://<rhdh-host>/api/auth/oidc/handler/frame`
- Sign-out redirect URI: `https://<rhdh-host>`
- Assign the users/groups who should get into RHDH; note client ID, secret and authorization server (usually `default`)

### 1. Secret

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: rhdh-okta-ldap
  namespace: rhdh
type: Opaque
stringData:
  OKTA_METADATA_URL: https://<org>.okta.com/oauth2/default/.well-known/openid-configuration
  OKTA_CLIENT_ID: <okta-client-id>
  OKTA_CLIENT_SECRET: <okta-client-secret>
  SESSION_SECRET: <random string, e.g. openssl rand -base64 32>
  LDAP_URL: ldaps://<ldap-host>:636
  LDAP_BIND_DN: cn=rhdh-reader,ou=service,dc=example,dc=com
  LDAP_BIND_PASSWORD: <bind-password>
```

### 2. Dynamic plugins (`dynamic-plugins.yaml` in the dynamic plugins ConfigMap)

```yaml
includes:
  - dynamic-plugins.default.yaml
plugins:
  # Okta sign-in via generic OIDC (GA)
  - package: ref://backstage-plugin-auth-backend-module-oidc-provider
    enabled: true
  # Users and groups from LDAP (GA)
  - package: ref://backstage-plugin-catalog-backend-module-ldap
    enabled: true
```

`ref://` is the 2.1 docs' form; `oci://registry.access.redhat.com/rhdh/<name>:{{inherit}}` also works. 2.1 also accepts this list inline in the Backstage CR (`spec.application.dynamicPlugins`).

### 3. App config

```yaml
signInPage: oidc

auth:
  environment: production
  session:
    secret: ${SESSION_SECRET}
  providers:
    oidc:
      production:
        metadataUrl: ${OKTA_METADATA_URL}
        clientId: ${OKTA_CLIENT_ID}
        clientSecret: ${OKTA_CLIENT_SECRET}
        prompt: auto
        additionalScopes: [email, profile]
        signIn:
          resolvers:
            # Okta `email` claim must equal the User entity's spec.profile.email (LDAP `mail`)
            - resolver: emailMatchingUserEntityProfileEmail

catalog:
  providers:
    ldapOrg:
      default:
        target: ${LDAP_URL}
        bind:
          dn: ${LDAP_BIND_DN}
          secret: ${LDAP_BIND_PASSWORD}
        users:
          - dn: ou=people,dc=example,dc=com
            options:
              scope: sub
              filter: (&(objectClass=inetOrgPerson)(uid=*)(mail=*))
            # Defaults (OpenLDAP-style): rdn/name=uid, displayName=cn, email=mail, memberOf=memberOf
            # Active Directory instead:
            # map:
            #   rdn: cn
            #   name: sAMAccountName
            #   email: mail
        groups:
          - dn: ou=groups,dc=example,dc=com
            options:
              scope: sub
              filter: (&(objectClass=groupOfNames)(cn=rhdh-*))
            # Defaults: rdn/name=cn, members=member, memberOf=memberOf
        schedule:
          frequency: PT1H
          timeout: PT15M
          initialDelay: PT15S
```

- `(mail=*)` skips users who can never sign in with the email resolver.
- The plugin auto-detects AD and FreeIPA for DN/UUID attributes; only the `map` block above needs changing for AD.
- Internal CA on LDAP: trust it via `NODE_EXTRA_CA_CERTS` (step 4). Don't set `tls.rejectUnauthorized: false`.

### 4. Backstage CR

```yaml
apiVersion: rhdh.redhat.com/v1alpha5
kind: Backstage
metadata:
  name: developer-hub
  namespace: rhdh
spec:
  application:
    appConfig:
      configMaps:
        - name: app-config-rhdh
    dynamicPluginsConfigMapName: rhdh-dynamic-plugins
    extraEnvs:
      secrets:
        - name: rhdh-okta-ldap
      # Only if LDAP uses an internal CA:
      envs:
        - name: NODE_EXTRA_CA_CERTS
          value: /opt/app-root/src/certs/ldap-ca.crt
    extraFiles:
      mountPath: /opt/app-root/src
      configMaps:
        - name: ldap-ca          # ConfigMap holding ldap-ca.crt
          key: ldap-ca.crt
          mountPath: /opt/app-root/src/certs
```

Usually the only required change is adding the secret to `extraEnvs.secrets`. The CA parts are conditional.

### 5. RBAC

Group entities are named from `cn`, so LDAP group `rhdh-developers` becomes `group:default/rhdh-developers`:

```csv
g, group:default/rhdh-developers, role:default/developer
g, group:default/rhdh-platform-team, role:default/platformengineer
```

```yaml
permission:
  enabled: true
  rbac:
    admin:
      users:
        - name: user:default/<admin-uid>   # LDAP uid (sAMAccountName on AD)
```

### 6. Verify

1. Init container `install-dynamic-plugins` exits 0.
2. Backend log shows the LDAP sync, e.g. `Read N LDAP users and M LDAP groups ... Committing`.
3. Users and groups appear in the catalog. Open one user and confirm `spec.profile.email` equals that person's Okta email.
4. `curl -sI https://<rhdh-host>/api/auth/oidc/start?env=production` returns `302` to `<org>.okta.com`.
5. Sign in. "Unable to resolve user identity" means the Okta email and LDAP `mail` don't match for that user.

## Docs

- [RHDH 2.1: Import users and groups (LDAP, Keycloak, GitHub, GitLab, Microsoft)](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/secure-con_import_users_and_groups_to_synchronize_enterprise_directory_data)
- [RHDH 2.1: Troubleshoot authentication issues](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/troubleshoot-con_troubleshoot_authentication_issues)
- [RHDH 2.1: Migrate authentication configuration from 1.10](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/upgrade-migrate_authentication_configuration_when_upgrading_from_1_10_to_2_1)
