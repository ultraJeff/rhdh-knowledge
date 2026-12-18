# Okta Authentication in RHDH

Three ways to sign users in with Okta. Pick based on whether Red Hat support is required and where users/groups come from (see [catalog-providers/okta.md](../catalog-providers/okta.md) — sign-in is the easy half).

| | A. Generic `oidc` → Okta | B. Native `okta` provider | C. Okta brokered through Keycloak |
|---|---|---|---|
| RHDH 2.1 support | GA (`oidc-provider` module) | **Not in any catalog** (image exists, unsupported) | GA (`keycloak-provider` module) |
| Sign-in button | "OIDC" | "Okta" | "Keycloak" (or auto-redirect to Okta) |
| Catalog user sync | Bring your own | Bring your own | `keycloakOrg` (after users exist in Keycloak) |
| Extra infra | None | None | Keycloak |

Default recommendation: **A** if users already sync from another source with matching emails (Entra, LDAP); **C** if Okta is the only directory. **B** only for demos or when community support is acceptable. Without Keycloak, see [guides/okta-without-keycloak.md](../guides/okta-without-keycloak.md).

Two upstream pages people confuse:
- [backstage.io/docs/auth/okta/provider](https://backstage.io/docs/auth/okta/provider/): **sign-in** (`@backstage/plugin-auth-backend-module-okta-provider`, core Backstage). This is Option B.
- [backstage.io/docs/integrations/okta/org](https://backstage.io/docs/integrations/okta/org/): **catalog sync** (`@roadiehq/catalog-backend-module-okta`, Roadie). Not auth. No 2.1 build; see [catalog-providers/okta.md](../catalog-providers/okta.md).

## RHDH 2.1: auth providers are dynamic plugins

In 2.1 no auth provider ships in the image. Configuring `auth.providers.<id>` without enabling the matching plugin silently registers nothing. Every option below starts with a `dynamic-plugins.yaml` entry.

## Okta App Setup (all options)

1. Okta admin console: Applications > Create App Integration > OIDC > **Web**
2. Grant type: **Authorization Code**
3. Sign-in redirect URI — depends on the provider id:
   - A: `https://<rhdh-url>/api/auth/oidc/handler/frame`
   - B: `https://<rhdh-url>/api/auth/okta/handler/frame`
   - C: `https://<keycloak-url>/realms/<realm>/broker/<alias>/endpoint` (Okta talks to Keycloak, not RHDH)
4. Sign-out redirect URI: `https://<rhdh-url>`
5. Assign the app to the users/groups who should access RHDH

### Metadata URL variants

- Default authorization server: `https://<domain>.okta.com/oauth2/default/.well-known/openid-configuration`
- Custom authorization server: `https://<domain>.okta.com/oauth2/<authServerId>/.well-known/openid-configuration`
- Org-level (no authz server): `https://<domain>.okta.com/.well-known/openid-configuration`

Prefer an authorization server URL; org-level tokens may lack custom claims like `groups`.

## Option A: Generic OIDC provider (supported)

```yaml
# dynamic-plugins.yaml
plugins:
  - package: oci://registry.access.redhat.com/rhdh/backstage-plugin-auth-backend-module-oidc-provider:{{inherit}}
    enabled: true
```

```yaml
# app-config
signInPage: oidc

auth:
  session:
    secret: ${SESSION_SECRET}
  environment: production
  providers:
    oidc:
      production:
        metadataUrl: https://<your-okta-domain>.okta.com/oauth2/default/.well-known/openid-configuration
        clientId: ${OKTA_CLIENT_ID}
        clientSecret: ${OKTA_CLIENT_SECRET}
        prompt: auto
        additionalScopes: [email, profile]
        signIn:
          resolvers:
            - resolver: emailMatchingUserEntityProfileEmail
```

- The stock OIDC module only provides `emailMatchingUserEntityProfileEmail` and `emailLocalPartMatchingUserEntityName`. `oidcSubClaimMatchingKeycloakUserId` and `preferredUsernameMatchingUserEntityName` belong to the Keycloak module and fail on `oidc`.
- 1.10 used `scope:`; 2.1 docs use `additionalScopes:`.

## Option B: Native Okta provider (community, unsupported)

The upstream [`@backstage/plugin-auth-backend-module-okta-provider`](https://backstage.io/docs/auth/okta/provider/). Status as of Dec 2026:

- Built by `rhdh-plugin-export-overlays` (`workspaces/backstage/plugins-list.yaml`) but has **no metadata file**, so it is not in the RHDH catalog index or the 2.1 Optional Extras index (`ghcr.io/.../plugin-catalog-index:2.1`, checked build 2026-12-15). `{{inherit}}` and `ref://` won't resolve — pin the tag.
- Image: `oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/backstage-plugin-auth-backend-module-okta-provider:bs_1.54.9__0.2.18` (matches RHDH 2.1's Backstage 1.54.9).
- Frontend: RHDH's NFS sign-in page (`app-auth` plugin, `SignInPage.tsx`) has a built-in `okta` entry wired to `oktaAuthApiRef`, and the 2.1 translations include "Sign in using Okta". So `signInPage: okta` *should* render the button with no extra frontend plugin. **Untested:** checked `rhdh-plugins` main, not the exact 2.1 `app-auth` version, and didn't confirm that the 2.1 app registers the Okta API (it comes from Backstage core). Verify on a cluster before relying on it.

Mapping the upstream install steps to RHDH (only the app-config section carries over):

| Upstream step | RHDH 2.1 |
|---|---|
| `yarn --cwd packages/backend add @backstage/plugin-auth-backend-module-okta-provider` | Not needed; the overlays repo publishes the prebuilt dynamic plugin |
| `backend.add(import('@backstage/plugin-auth-backend-module-okta-provider'))` | `dynamic-plugins.yaml` entry with `enabled: true` |
| Add `oktaAuthApiRef` to `SignInPage` in app code | `signInPage: okta` in app-config |
| `auth.providers.okta` in `app-config.yaml` | Same keys, as-is |

```yaml
# dynamic-plugins.yaml
plugins:
  - package: oci://ghcr.io/redhat-developer/rhdh-plugin-export-overlays/backstage-plugin-auth-backend-module-okta-provider:bs_1.54.9__0.2.18
    enabled: true
```

```yaml
# app-config
signInPage: okta

auth:
  session:
    secret: ${SESSION_SECRET}
  environment: production
  providers:
    okta:
      production:
        clientId: ${OKTA_CLIENT_ID}
        clientSecret: ${OKTA_CLIENT_SECRET}
        audience: https://<your-okta-domain>.okta.com
        authServerId: ${OKTA_AUTH_SERVER_ID}  # e.g. default; omit for the org server
        # idp: ${OKTA_IDP}                    # optional, route to a specific Okta IdP
        # additionalScopes: [groups]
        signIn:
          resolvers:
            - resolver: emailMatchingUserEntityProfileEmail
```

Resolvers, and the config keys above, come from the module's own `config.d.ts` at Backstage tag `v1.54.9`, the version RHDH 2.1 runs. backstage.io shows latest, which can differ:
- `emailMatchingUserEntityProfileEmail`
- `emailLocalPartMatchingUserEntityName` (supports `allowedDomains`)
- `emailMatchingUserEntityAnnotation`: matches the `okta.com/email` annotation, which the Roadie Okta catalog module sets

**When B is actually needed.** For Okta alone, B is mostly convenience over A: an Okta button, Okta-shaped config (`audience`/`authServerId` instead of a metadata URL), `idp` routing, and the `okta.com/email` resolver. It uses its own Passport strategy (`@davidzemon/passport-okta-oauth`) rather than the OIDC module's code, but the login flow is the same.

The real reason to use B: **each provider id holds one IdP per environment.** `auth.providers.oidc.production` can point at only one issuer. If you need Okta *and* another OIDC IdP on the same sign-in page, one of them has to use a different provider id: the `okta` module for Okta, or a dedicated module (`keycloak`, `pingfederate`, `microsoft`) for the other. Both entries appear on the sign-in page, or `signInPage` can list them.

Re-check the tag when RHDH moves Backstage versions.

## Option C: Okta behind Keycloak (supported)

RHDH talks only to Keycloak; Okta is an identity provider inside the Keycloak realm.

1. Keycloak realm > Identity Providers > **OpenID Connect v1.0**, alias e.g. `okta`. Discovery URL = Okta metadata URL; paste the Okta client ID/secret; scopes `openid profile email`.
2. Optional: set the realm browser flow to auto-redirect to `okta` (skips the Keycloak login page).
3. RHDH uses the 2.1 Keycloak provider (see [keycloak-oidc.md](keycloak-oidc.md)), redirect URI `/api/auth/keycloak/handler/frame`.

Users only appear in Keycloak (and therefore in `keycloakOrg` sync) after their first login unless pre-provisioned. See [catalog-providers/okta.md](../catalog-providers/okta.md).

## Gotchas

- `session.secret` is **required** for OIDC-based providers. Without it you get a cryptic "session not found" error.
- `signInPage: <id>` sends users straight to that provider instead of a login picker.
- **"User not found"**: the user must exist in the catalog. `dangerouslyAllowSignInWithoutUserInCatalog: true` is dev-only and breaks group-based RBAC.
- 2.1 **ignores unverified emails** at sign-in. Okta normally asserts `email_verified`, but check this if email resolvers fail.
- Email resolvers are mutable identifiers. Red Hat recommends immutable-ID resolvers in production, but none exist for Okta without a matching catalog annotation.

## Docs

- [RHDH 2.1 — Migrate authentication configuration from 1.10](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/upgrade-migrate_authentication_configuration_when_upgrading_from_1_10_to_2_1)
- [RHDH 2.1 — Enable authentication with RHBK](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/get_started-proc_enable_authentication_with_rhbk)
- [Backstage — Okta provider](https://backstage.io/docs/auth/okta/provider/)
- [RHDH `docs/auth.md` (release-2.1)](https://github.com/redhat-developer/rhdh/blob/release-2.1/docs/auth.md)
- [RHDH Okta Auth Reference Architecture](https://github.com/redhat-na-ssa/rhdh-okta-auth) (Keycloak federation; predates 2.1)
