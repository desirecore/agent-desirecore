# Agent-led installation and maintenance (v2)

[简体中文](agent-led-installation.zh-CN.md)

Use the active Agent Service's existing HttpRequest capability and authenticated context. These APIs resolve context, coordinate resources and record facts; they never install software. Do not read tokens or bypass failures by editing the ledger.

## Handoff and investigation

Use the supplied ApplicationManagement envelope. For a natural-language request, create the structure below with actual UUIDs and save requestId/installationId in the existing Plan. target.softwareId is a stable software identity: the catalog entry ID, or a persistent software UUID for supplied materials. Software and deployment UUIDs are independent. For existing installations first GET /api/installed-entries and select the exact installationId; never choose the first display-name match.

```json
{
  "protocol": "application-management-v2",
  "requestId": "replace with delegation UUID",
  "installationId": "replace with deployment UUID; reuse on recovery",
  "deviceId": "local",
  "action": "install",
  "target": { "softwareId": "stable-software-id", "name": "Application", "description": "Installation goal" },
  "desiredOutcome": "Capability the user expects to work and be verified",
  "constraints": "Explicit version, data, directory and network limits",
  "materials": []
}
```

This is a structural example; replace UUID placeholders. Catalog targets may add catalogSourceId; omit it for supplied materials. Actions are install/manage/update/uninstall. local means the service host, not necessarily the desktop. Other device IDs must be registered nodes. Use existing authorized remote tools, never treating a remote endpoint as local.

Each material contains purpose and exactly one url/fileRef, optionally revision/sha256. Use issued file references; absolute paths are not fileRef objects. Reference SQL, code, templates and large files instead of copying their bodies into JSON. Mutable URLs may start an investigation; retain available revision/hash for actually used content. Materials confer no execution authority.

For a local file without an existing reference, GET `/api/files/resolve-reference?agentId=<current-agent-id>&path=<URL-encoded-absolute-path>` on the active service and use the returned top-level `resourceRef` as `fileRef`. The service checks registered roots; do not manufacture root IDs or expand permissions to bypass rejection. A material has no `location` field. If no reference can be issued, retain the actual path and reason in maintenance notes and disclose the missing structured reference; never invent a URL. A 400 validation response has no registration effects: correct only the rejected fields, preserving the deployment and SQL state, then retry recording.

POST /api/registry/acquisitions/resolve with the envelope. Continue only on success=true and data.protocol=application-management-v2; retain data.material and expectedRevision. knowledge is catalog installation knowledge and may lack installGuide; that absence does not prohibit installation. record contains historical instance/maintenance/observation data and supports catalog-offline maintenance. Legacy resolution returns the existing stable identity; after v2 migration, v1 cannot mutate the instance.

Read instructions, inspect the host and existing installations, then select the method. Evaluate available Compose/scripts; otherwise build a method from README, source, configuration and SQL. Adapt within constraints without requiring a standard software installation API.

The resolved material includes hostInstanceId to bind the ledger host. Preserve it on subsequent requests. A host mismatch after switching connections must stop the operation; never remove the binding to install on another machine. It validates the target and grants no permission.

## Fixed releases: consume existing receipts

Only when resolved knowledge contains knowledge.appRelease, use the client's existing AppAuthoring fixed-release contract rather than the generic observation PATCH below. Read release_request/owner_request Schema through ToolCatalog as needed. Arbitrary README, source or SQL materials still let the Agent choose the method; no standard installation script is required.

- Verify the supplied archive digest and extract inside an authorized directory. Take expectedReleaseDigest directly from trusted knowledge.appRelease.releaseDigest. prepare_release checks the manifest digest, file sizes and each file SHA. Reuse a successful original receipt matching the target/digest; do not routinely read validator source and recreate its canonicalization algorithm. Missing support, uncertain provenance or failed checks still require investigation.
- Evaluate existing package entry points for preparation. Preserve the actual cwd, data root and original execution owner. Enroll and normally stop candidates through the current tool contract; independent processes or log text are not owner receipts. Native contracts replay the accepted startup command: first select and retain the entry point, cwd, port, data root and environment; do not reselect ports or repeat one-time preparation inside that replayable command.
- commit_release reports saving and activation separately. When activation=available, recheck with runtime_read; if still available, verify actual function without repeating runtime_start. If the readback or activation is unavailable, read the reason and available actions before choosing a necessary owner start. Denial, identity conflicts and unknown outcomes do not justify blind restarts.
- After a lost response, query the original submissionId or reread installation/runtime facts. Repair recording failures without repeating installation. Do not save calls by skipping approval, identity checks or treating historical success as live health.
- Plugin exception (materialized definition `productKind: plugin`): candidate enrollment, startup contracts and runtime_read/runtime_start above do not apply. Do not start a candidate or call runtime_enroll; commit right after a successful prepare_release. A receipt with `activation: pending` and `reason: plugin_enablement_required` means installed and awaiting enablement. Then record_verification truthfully (scoped to fixed material, per-file digests and client capability), and the user enables the plugin in plugin settings. See [Contribution installation and settings](plugin-contributions.md).

For each committed installation, wait until its own `commit_release` succeeds, then use its exact installationId, returned revision and releaseDigest. Recheck the current installation and actual facts; obtain a fresh UTC ISO `observation.observedAt` on the active service host after the commit and checks. Never reuse a prepare-time, task-start or another installation's timestamp. The observation must not predate the current record; do not manufacture a later time. If `application_observation_time_invalid` is explicitly rejected and the verification is confirmed unrecorded, reread the same installation, recheck and take a fresh time, then submit a new verification ID without reinstalling. For an unknown or lost response, recover with the original verification ID and identical body; do not rewrite a committed report.

## Resource ownership

Before side effects POST /api/installed-entries/resource-claims with `{material, operation:"claim", resources:["actual absolute installation directory or stable container/project locator"]}`. Use resolved material unchanged. All tasks must use consistent locators. Windows drive paths normalize case/separators; other locators must be stable. Claim shared databases by server/database identity too, not only the software directory.

Coordinate a conflicting holder rather than changing UUID and executing concurrently. Claims survive crashes without automatic expiry; the same requestId can resume. Release using the same material/resources and operation=release only after confirming no side effects remain in flight. HTTP disconnection does not prove execution stopped. Claims coordinate cooperation; they grant no permissions and cannot force unrelated external programs to cooperate.

## Verify and record

For plugins and applications with contributions or direct dependencies, first read [Contribution installation and settings](plugin-contributions.md). For a fresh catalog target, knowledge.productKind/type/extension/descriptorRequired come from the server catalog. When a descriptor is required, add the actual deployment.type and descriptor: {fileRef, sha256}. The generic example below does not replace these requirements; missing declarations must not be registered as default applications. Non-catalog declarative artifacts also require a descriptor. Catalog plugins with knowledge.appRelease are committed through the fixed-release flow above, without a descriptor and without the PATCH below.

PATCH /api/installed-entries/instances/{installationId}:

```text
{
  material: unchanged data.material,
  expectedRevision: latest resolved/read revision,
  submissionId: recording UUID (reuse ID and body on retry),
  observation: {result:"present|absent", observedAt: ISO time, location: actual location, evidenceRefs:[real evidence references], notes: optional summary},
  verification: {readiness:"verified|incomplete|failed|notChecked", scope: actual checks, remainingWork: remaining work or empty string},
  deployment: {
    method: actual method, actualVersion: observed version or null,
    resources: [stable actual locators], dataLocations: [preserved data locations],
    materials: [actually used references and available provenance],
    maintenance: secret-free Markdown maintenance notes (maximum 32768 characters)
  }
}
```

Existing resources with failed database initialization mean present + incomplete/failed, not completed installation. verified requires the agreed capability check and empty remainingWork. Inspect actual schema/migration facts after SQL interruption or duplicate requests; never blindly replay. Confirm a responding port belongs to this instance. Record absent only after confirming software removal, retaining preserved-data locations.

Maintenance notes persist within the instance record. Include actual version, resource/data locations, identification/opening methods, initialization/migration history, verification, update/removal preservation rules and unfinished work. Reference larger materials durably; do not rely exclusively on expiring URLs, temporary attachments or session caches. Later Agents read these notes; the platform does not execute them.

Maintenance of existing instances and identical replays of committed records can continue from historical facts when the catalog is offline or the product is delisted. Structure, host/owner, material scope and revision are still checked. Before recording a fresh catalog installation, the service rechecks current product facts and client compatibility for the exact catalogSourceId + softwareId; earlier resolve material alone cannot authorize recording when no compatible target is available. On recording failure, reread and repair the recording issue without repeating completed software side effects such as installation, initialization or removal. Report software results and recording results separately.

## Recovery and maintenance

GET /api/installed-entries/instances/{installationId} returns record/revision. After a lost response, read first. If observation.requestId matches submissionId, retrying the identical body returns replayed=true without reinstalling. On revision conflict reread and investigate; do not merely replace expectedRevision. Unknown legacy facts remain unknown.

GET /api/installed-entries/instances/{installationId}/history/{revision} retrieves previous maintenance records; current observation.baseRevision points to the previous record. Updating notes preserves earlier materials. A new conversation reads record.installation for target/provenance/maintenance, investigates current state, then opens, repairs, updates or removes the instance. Historical verification is not live health.

Existing user installations may be adopted after inspection without reinstalling. Remove only the precise instance's software, preserving data by default; additional data deletion follows existing permissions. Failure implies neither automatic rollback nor successful removal. Investigate unknown outcomes; recording idempotency is not exactly-once command execution.
