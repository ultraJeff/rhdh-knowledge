# GitHub Catalog Provider

RHDH 2.1: every plugin below is a dynamic plugin you enable explicitly. None are preinstalled. All are `generally-available` in the 2.1 catalog.

## Integration Config

```yaml
integrations:
  github:
    - host: ${GITHUB_INTEGRATION_HOST_DOMAIN}
      token: ${GITHUB_PAT}
      apps:
        - appId: ${GITHUB_INTEGRATION_APP_ID}
          clientId: ${GITHUB_INTEGRATION_CLIENT_ID}
          clientSecret: ${GITHUB_INTEGRATION_CLIENT_SECRET}
          privateKey: |
            ${GITHUB_INTEGRATION_PRIVATE_KEY_FILE}
```

Use GitHub App credentials. Unauthenticated calls are limited to 60 requests/hour and show up as `GithubMultiOrgEntityProvider:default refresh failed, HttpError: API rate limit exceeded`.

## Discovery Plugin

```yaml
plugins:
  - package: oci://registry.access.redhat.com/rhdh/backstage-plugin-catalog-backend-module-github:{{inherit}}
    enabled: true
```

```yaml
catalog:
  providers:
    github:
      providerId:
        organization: "${GITHUB_INTEGRATION_ORGANIZATION}"
        schedule:
          frequency:
            minutes: 30
          initialDelay:
            seconds: 15
          timeout:
            minutes: 15
```

## GitHub Org Provider (User/Group Sync)

```yaml
plugins:
  - package: oci://registry.access.redhat.com/rhdh/backstage-plugin-catalog-backend-module-github-org:{{inherit}}
    enabled: true
```

```yaml
catalog:
  providers:
    githubOrg:
      id: githubOrg
      githubUrl: "https://github.com"
      orgs:
        - ${GITHUB_INTEGRATION_ORGANIZATION}
      schedule:
        frequency:
          minutes: 30
        initialDelay:
          seconds: 15
        timeout:
          minutes: 15
```

## GitHub Auth Provider

Needed for GitHub sign-in **and** for SCM access by plugins (GitHub Issues/PRs) even when another provider handles sign-in.

```yaml
plugins:
  - package: oci://registry.access.redhat.com/rhdh/backstage-plugin-auth-backend-module-github-provider:{{inherit}}
    enabled: true
```

- **2.1 default sign-in resolver is `userIdMatchingUserEntityAnnotation`.** It needs the `github.com/user-id` annotation on User entities, which only the 2.1 org provider writes. After upgrading from 1.10, do a **full re-sync** (clear and re-ingest users and groups) or GitHub sign-in fails to resolve users.
- Auxiliary use only (another provider signs users in): set `signIn: { resolvers: [] }` on the GitHub provider and set `signInPage` to the primary provider. `disableIdentityResolution` was removed in 2.1.

## Scaffolder Actions

```yaml
plugins:
  - package: oci://registry.access.redhat.com/rhdh/backstage-plugin-scaffolder-backend-module-github:{{inherit}}
    enabled: true
```

## Backend Reading Allow List

```yaml
backend:
  reading:
    allow:
      - host: raw.githubusercontent.com
      - host: github.com
```

## Docs

- [RHDH 2.1: Import users and groups](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/secure-con_import_users_and_groups_to_synchronize_enterprise_directory_data)
- [RHDH 2.1: Migrate authentication configuration from 1.10](https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/upgrade-migrate_authentication_configuration_when_upgrading_from_1_10_to_2_1)
