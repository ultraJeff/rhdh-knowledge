# RHDH Documentation and Research Notes

## Always Use Official Docs

When configuring RHDH, always verify against official Red Hat docs rather than community sites, research agent output, or older example repos.

The orchestrator plugin is actively evolving and permission names, config keys, and plugin package names change between versions.

## Key Doc URLs

**RHDH 2.1 docs are topic pages, not books.** URLs look like `https://docs.redhat.com/en/documentation/red_hat_developer_hub/2.1/<area>-<topic-id>`, e.g.:
- `.../2.1/secure-con_enable_authentication_to_verify_identities_against_enterprise_directories`
- `.../2.1/secure-con_import_users_and_groups_to_synchronize_enterprise_directory_data`
- `.../2.1/upgrade-migrate_authentication_configuration_when_upgrading_from_1_10_to_2_1`
- `.../2.1/whats_new-removed_features` and `.../2.1/whats_new-new_features_and_enhancements`

Find 2.1 pages by searching (the Red Hat docs MCP search works well) rather than guessing slugs.

**1.10 and earlier** use books:
- Authentication: `https://docs.redhat.com/en/documentation/red_hat_developer_hub/<version>/html-single/authentication_in_red_hat_developer_hub/index`
- Authorization/RBAC: `.../<version>/html-single/authorization_in_red_hat_developer_hub/index`
- Plugin configuration: `.../<version>/html-single/configuring_plugins_in_red_hat_developer_hub/index`
- Orchestrator: `.../<version>/html-single/orchestrator_in_red_hat_developer_hub/index`

Use `dev-browser` to fetch Red Hat docs pages that return 403 via WebFetch (JS-rendered).

**Support level of a plugin:** the docs don't list it. Read the shipped catalog: in a running 2.1 pod, `/extensions/catalog-entities/packages/<name>.yaml` → `spec.support` (`generally-available`, `tech-preview`, ...). Community plugins: Optional Extras index or overlays `workspaces/*/metadata/*.yaml`.

## Community Resources

- Orchestrator community: `https://rhdhorchestrator.io` — useful workflow examples but may lag behind official plugin
- Orchestrator Helm repo: `https://rhdhorchestrator.io/serverless-workflows`
- RHDH plugin export overlays: `ghcr.io/redhat-developer/rhdh-plugin-export-overlays/`

## Reference Architectures

- [RHDH Okta Auth](https://github.com/redhat-na-ssa/rhdh-okta-auth) — Keycloak federation with Okta
- [Backstage Auth/Catalog Providers Guide](https://developers.redhat.com/articles/2025/01/07/backstage-authentication-and-catalog-providers-practical-guide)
