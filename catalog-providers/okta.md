# Syncing Okta Users and Groups into RHDH

For RBAC to work in RHDH, users and groups must exist in the RHDH catalog as Backstage entities. RHDH does not automatically inherit OpenShift groups — it integrates with the same identity providers, so unified RBAC comes from syncing a shared source of truth.

## Option A: Keycloak Federation (Recommended)

Federate Okta through Red Hat Build of Keycloak (RHBK), then use the supported `keycloakOrg` catalog provider (`backstage-community-plugin-catalog-backend-module-keycloak:{{inherit}}` on 2.1). Keycloak acts as an identity broker: Okta remains the source of truth and Keycloak federates.

**Catch:** brokered users are created in Keycloak on first login, so `keycloakOrg` only syncs users who have already signed in once. Group membership also doesn't come across unless you add IdP mappers. To have everyone in the catalog up front, pre-provision Keycloak. Options are SCIM from Okta (needs a Keycloak SCIM extension) or LDAP federation if Okta fronts a directory.

See [keycloak-oidc.md](../authentication/keycloak-oidc.md) for the `keycloakOrg` provider config. On RHBK 26.6+, the RHDH client needs the `kc-admin-api` default client scope or `keycloakOrg` sync fails with 401.

Reference: [redhat-na-ssa/rhdh-okta-auth](https://github.com/redhat-na-ssa/rhdh-okta-auth)

## Option D: Sync the Directory Behind Okta (LDAP / Entra), No Keycloak

If Okta is fed from AD/LDAP (Okta AD agent) or Entra ID, skip Okta for sync entirely. Sign in with Okta (generic `oidc`), and populate the catalog from the underlying directory with a GA provider. The `emailMatchingUserEntityProfileEmail` resolver links them, so Okta email must equal the directory's `mail`. The 2.1 docs confirm LDAP provisioning works with any auth provider.

```yaml
# dynamic-plugins.yaml
plugins:
  - package: ref://backstage-plugin-catalog-backend-module-ldap
    enabled: true
```

```yaml
catalog:
  providers:
    ldapOrg:
      default:
        target: ldaps://ds.example.net
        bind:
          dn: cn=rhdh-svc,ou=Users,dc=example,dc=com
          secret: ${LDAP_SECRET}
        users:
          - dn: ou=Users,dc=example,dc=com
            options:
              filter: (uid=*)   # users without the mapped uid break the sync ("Malformed entity envelope")
        groups:
          - dn: ou=Groups,dc=example,dc=com
        schedule:
          frequency: PT1H
          timeout: PT15M
```

- **OpenShift LDAP group sync:** RHDH cannot read the `Group` objects (`user.openshift.io/v1`) that `oc adm groups sync` creates. To match OpenShift groups, copy the cluster's `LDAPSyncConfig` (URL, bind DN, base DNs, filters, `uid`/`member` attributes) into `ldapOrg`. The two sync on separate schedules.
- **Okta-only directory:** Okta's LDAP Interface exposes the Okta directory over LDAP, so `ldapOrg` could in principle point at it. **Untested**; PoC first.
- Email resolvers match on a mutable identifier. Red Hat recommends immutable-ID resolvers for production, but none exist on this path.

## Option B: Okta Catalog Provider Plugin (Direct)

The `@roadiehq/catalog-backend-module-okta` plugin connects directly to the Okta API.

**RHDH 2.1 status (Dec 2026): no build exists.** It is commented out in `rhdh-plugin-export-overlays` (`workspaces/roadie-backstage-plugins/plugins-list.yaml`), and it isn't in the 2.1 catalog or the Optional Extras index. Using it means exporting it yourself with `@red-hat-developer-hub/cli` and pushing it to your own registry. That is unsupported. It pairs with the native Okta auth provider's `emailMatchingUserEntityAnnotation` resolver, which matches the `okta.com/email` annotation this module sets.

```yaml
catalog:
  providers:
    okta:
      default:
        orgUrl: https://<your-okta-domain>.okta.com
        token: ${OKTA_API_TOKEN}
        schedule:
          frequency:
            minutes: 30
          timeout:
            minutes: 10
          initialDelay:
            seconds: 15
        # groupFilter: profile.name sw "rhdh-"
```

Token needs `okta.groups.read` and `okta.users.read` scopes.

## Option C: Static Org Data in Git

Define User and Group entities in YAML and register as a catalog Location.

```yaml
apiVersion: backstage.io/v1alpha1
kind: Group
metadata:
  name: platform-team
spec:
  type: team
  children: []
---
apiVersion: backstage.io/v1alpha1
kind: User
metadata:
  name: jane.doe
spec:
  memberOf:
    - platform-team
```

## Comparison

| | Keycloak (A) | Okta Plugin (B) | Static (C) | Underlying directory (D) |
|---|---|---|---|---|
| Auto-syncs | Yes, after first login (via federation) | Yes (Okta API) | No | Yes (LDAP / Entra) |
| Available on RHDH 2.1 | Yes (in catalog) | No, self-build only | Yes (just YAML) | Yes (in catalog) |
| Red Hat supported | Yes | No | Yes | Yes |
| Extra infrastructure | Keycloak instance | None | None | None |
| Requires | Keycloak | Custom plugin build | Manual upkeep | Okta backed by AD/LDAP/Entra, matching emails |
| Best for | Production, unified identity | Teams willing to own a custom plugin | Small teams, PoC | Production without Keycloak |

Keycloak off the table: **D** if Okta has a directory behind it, otherwise C or B. See [guides/okta-without-keycloak.md](../guides/okta-without-keycloak.md).

## RHDH Supported Catalog Providers for Users/Groups

Five officially supported providers. On 2.1 each one is a dynamic plugin you enable with `{{inherit}}`. None are preinstalled.

1. **Red Hat Build of Keycloak**: `keycloakOrg`
2. **LDAP**: direct LDAP provisioning
3. **GitHub**: `githubOrg`
4. **Microsoft Azure / Entra ID**: `microsoftGraphOrg`
5. **GitLab**: `gitlab` org provider with `orgEnabled: true`

There is no Okta provider on this list, and no OpenShift one either: RHDH can't auto-discover groups from the OpenShift cluster.
