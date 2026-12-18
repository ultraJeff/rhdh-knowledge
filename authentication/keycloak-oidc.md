# Keycloak OIDC Authentication in RHDH

## Approach

**RHDH 2.1:** use the dedicated Keycloak auth provider (`auth.providers.keycloak`), which is GA. The 2.1 migration docs say to move Keycloak off `auth.providers.oidc`. The `keycloakOrg` catalog provider then syncs users and groups into the catalog. Both are dynamic plugins you enable explicitly; neither is preinstalled.

```yaml
# dynamic-plugins.yaml
plugins:
  - package: oci://registry.access.redhat.com/rhdh/backstage-community-plugin-auth-backend-module-keycloak-provider:{{inherit}}
    enabled: true
  - package: oci://registry.access.redhat.com/rhdh/backstage-community-plugin-catalog-backend-module-keycloak:{{inherit}}
    enabled: true
```

```yaml
# app-config
signInPage: keycloak

auth:
  session:
    secret: ${BACKEND_SECRET}
  environment: production
  providers:
    keycloak:
      production:
        baseUrl: ${KEYCLOAK_BASE_URL}
        realm: ${KEYCLOAK_REALM}
        clientId: ${KEYCLOAK_CLIENT_ID}
        clientSecret: ${KEYCLOAK_CLIENT_SECRET}
        prompt: auto
        signIn:
          resolvers:
            - resolver: oidcSubClaimMatchingKeycloakUserId
```

- Keycloak client redirect URI: `https://<rhdh-url>/api/auth/keycloak/handler/frame`. It was `/api/auth/oidc/...` in 1.10.
- The default resolver is `oidcSubClaimMatchingKeycloakUserId`. Red Hat recommends it, or `oidcLdapUuidMatchingAnnotation`, for production because both match on an immutable ID. `preferredUsernameMatchingUserEntityName` also lives in this module.
- 2.1 ignores unverified emails, so Keycloak users need `emailVerified=true` if you use email resolvers.

**Still works (verified on a running 2.1.0 instance, Dec 2026):** the generic `oidc` provider pointed at Keycloak, configured as below with `emailMatchingUserEntityProfileEmail`. You lose the Keycloak-specific resolvers. Plan to migrate.

## RHDH 1.10 App-Config (generic OIDC)

```yaml
signInPage: oidc

auth:
  session:
    secret: ${BACKEND_SECRET}
  environment: production
  providers:
    oidc:
      production:
        metadataUrl: ${KEYCLOAK_BASE_URL}/realms/${KEYCLOAK_REALM}/.well-known/openid-configuration
        clientId: ${KEYCLOAK_CLIENT_ID}
        clientSecret: ${KEYCLOAK_CLIENT_SECRET}
        prompt: auto
```

## User/Group Sync via keycloakOrg Provider

```yaml
catalog:
  providers:
    keycloakOrg:
      default:
        baseUrl: ${KEYCLOAK_BASE_URL}
        loginRealm: ${KEYCLOAK_REALM}
        realm: ${KEYCLOAK_REALM}
        clientId: ${KEYCLOAK_CLIENT_ID}
        clientSecret: ${KEYCLOAK_CLIENT_SECRET}
        schedule:
          frequency:
            minutes: 5
          timeout:
            minutes: 3
          initialDelay:
            seconds: 15
```

Dynamic plugin: on 2.1 use `oci://registry.access.redhat.com/rhdh/backstage-community-plugin-catalog-backend-module-keycloak:{{inherit}}` (shown above). On 1.10 it was a preinstalled wrapper, disabled by default:

```yaml
plugins:
  - package: ./dynamic-plugins/dist/backstage-community-plugin-catalog-backend-module-keycloak-dynamic
    disabled: false
```

## Keycloak Realm Import Gotcha

When importing a realm via `--import-realm`, if the realm JSON includes a `clientScopes` array, Keycloak treats it as the complete list and does NOT auto-create built-in scopes (profile, email, etc.). If `clientScopes` is omitted, Keycloak auto-creates all built-ins.

This caused issues where `preferred_username` was missing from tokens because the `profile` scope didn't exist, making OpenShift fall back to the Keycloak `sub` UUID as the username.

**Fix:** Always include built-in scope definitions (`profile`, `email`) explicitly in the `clientScopes` array alongside custom ones.

## Keycloak as Okta Broker

Keycloak can federate Okta via identity brokering. This lets RHDH and OpenShift both authenticate through Keycloak while Okta remains the source of truth. The `keycloakOrg` provider then syncs the federated users/groups into the RHDH catalog.

Reference: [redhat-na-ssa/rhdh-okta-auth](https://github.com/redhat-na-ssa/rhdh-okta-auth)

## RHDH Environment Secrets

RHDH uses `${{ environment.secrets.* }}` — NOT upstream Backstage's `${{ secrets.* }}`.

## Docs

- [RHDH 2.1 — Enable authentication with RHBK](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/get_started-proc_enable_authentication_with_rhbk)
- [RHDH 2.1 — Migrate authentication configuration from 1.10](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/upgrade-migrate_authentication_configuration_when_upgrading_from_1_10_to_2_1)
- [RHDH 1.10 — Configuring authentication](https://docs.redhat.com/en/documentation/red_hat_developer_hub/1.10/html-single/authentication_in_red_hat_developer_hub/index)
