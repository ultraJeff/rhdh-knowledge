# SonataFlow Workflow Development

## Profiles

- **dev** — Uses `logic-swf-devmode-rhel9` image, bundles embedded data-index and jobs-service inside the workflow pod. Workflows are NOT visible to the RHDH orchestrator plugin because the embedded data-index is isolated. Good for development only.
- **gitops** — Requires a pre-built container image (`spec.podTemplate.container.image`). Publishes events to the shared platform data-index. The RHDH orchestrator plugin discovers workflows through this shared data-index.

## Building Gitops Images

Use `logic-swf-builder-rhel9:<version>` (match operator version, e.g. 1.37.0 — no `latest` tag). Multi-stage build: builder compiles Quarkus app, runtime uses `ubi9/openjdk-17-runtime`.

## Build-time vs Runtime Properties (CRITICAL)

Many properties that look like they should be runtime-configurable are actually **build-time only**. The operator creates a managed-props ConfigMap (`<name>-managed-props`) but its overrides don't take effect for properties compiled into the Quarkus app. These MUST be baked into `application.properties` at build time:

- `kogito.service.url` — the workflow's own callback URL
- `mp.messaging.outgoing.*.connector` — messaging channel connector type
- `mp.messaging.outgoing.*.url` — messaging channel URLs (jobs-service, data-index)
- `kogito.sw.functions.<name>.host/port` — custom REST function hosts (but DON'T use custom REST)

## Use OpenAPI Functions, Not Custom REST

Custom REST functions (`type: custom, operation: "rest:..."`) use the Vert.x WebClient via `RestWorkItemHandler`. This client has incompatibilities with nginx reverse proxies (400 errors) and doesn't properly handle TLS trust for self-signed certs.

**Use OpenAPI functions instead.** Write a minimal OpenAPI spec, reference it via `workflow-uri-definitions`, and configure with `quarkus.rest-client.<alias>.url`.

```yaml
extensions:
  - extensionid: workflow-uri-definitions
    definitions:
      aap: "specs/aap-controller-openapi.yaml"
functions:
  - name: launchAAPJobTemplate
    operation: aap#launchJobTemplate
```

```properties
quarkus.rest-client.aap.url=https://aap.example.com
quarkus.openapi-generator.aap.auth.BearerToken.bearer-token=${aap_token}
```

## Data-Index Race Condition

After restarts, workflow pods must start AFTER the shared data-index is ready. If they start first, the workflow definition event fails to publish and the workflow won't appear in the orchestrator UI. Fix: restart workflow pods again once data-index is healthy.

## Multi-Key Argument Maps Cause an Operator Hot Loop (OSL 1.39.x)

The logic-operator writes `status.flowCRC` on every reconcile using `utils.Crc32Checksum(workflow.Spec.Flow)`, which gob-encodes the flow. Go's gob encodes maps in random order. So any workflow with a free-form map that has **2+ keys** (typically `functionRef.arguments`, or nested `payload` / `extra_vars` objects) gets a different CRC almost every time. The status update re-triggers reconcile, and the loop never settles.

- Symptom: the workflow's `resourceVersion` climbs constantly while `generation` stays put, and only `status.flowCRC` flips between values. The audit log shows the `logic-operator-controller-manager` SA doing `update sonataflows` + `patch deployments` + `delete poddisruptionbudgets` (404) about 6x/s per workflow.
- Impact: we saw about 35 writes/s from two workflows. That starved the `service-accounts` APF priority level, so other operators' leader-election lease renewals passed 5s and they restarted cluster-wide.
- Workflows without multi-key maps (e.g. the `greeting` sample) are stable.
- Possible workaround (**untested**): give each `arguments` map a single key whose value is a jq expression that builds the object, e.g. `arguments: { body: "${ {name: .name, team: .team} }" }`. Check how your function type maps arguments to request params before relying on it.
- Not reported upstream as of Nov 2026 (operator source: `apache/incubator-kie-tools` `packages/sonataflow-operator`, `utils/crc.go`).

## Docs

- Always verify orchestrator config against official RHDH docs, not community sites or older examples
- Official: 2.1 docs are topic pages (search for them); 1.10 and earlier: `https://docs.redhat.com/en/documentation/red_hat_developer_hub/<version>/html-single/orchestrator_in_red_hat_developer_hub/index`. See [docs-and-research.md](../operations/docs-and-research.md).
- Community workflows: `https://rhdhorchestrator.io/serverless-workflows` (may lag behind official plugin)
