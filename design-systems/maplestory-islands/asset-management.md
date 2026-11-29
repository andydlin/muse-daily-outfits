# Asset Management V0.1

**Status:** Approved storage and catalog architecture (2026-11-27). This is not a new artistic standard.

## Responsibilities

- GitHub: canonical specifications, stable asset registry, provenance, validation and version history.
- Cloudflare R2: permanent original binary asset storage, in the dedicated private Standard bucket `maplestory-islands-assets`.
- ChatGPT Project Sources: active production library for frequently used masters, selected references and working packages.
- Codex: authenticated transfers, checksum verification and technical automation.
- ChatGPT: reference selection, artistic development and review.
- Figma and the private visual portal are deferred. Curated static reference sheets remain the human-facing overview.

## Storage and retrieval

Keep the bucket separate from other MapleStory projects. Use least-privilege bucket-scoped credentials, read-only for retrieval and separately authorized write access for uploads. Keep credentials out of chat, GitHub and manifests. Do not make the bucket public. Temporary signed GET URLs are bearer access links; do not persist them in the registry.

Use stable object keys and SHA-256 hashes as durable references. Preserve original filenames and bytes. Use versioned keys and atomic create-only uploads; never overwrite approved originals. Verify size and SHA-256 after download. Maintain independent backups of important archives.

Read GitHub specifications and select relevant assets. Prefer active Project Sources for available references; for specialized assets, use Codex to download and verify, then attach the individual files to the production chat. For registered images, authenticated MCP retrieval is available for visual inspection; see the versioned snapshot procedure below. Direct signed-URL retrieval and automatic ImageGen reference handoff remain unvalidated. Do not expose secrets or unrelated buckets.

## MCP V0.3 — pinned registry and refresh procedure

The ongoing authenticated reference endpoint is `https://msi-reference-mcp-pilot.andydlin92.workers.dev/mcp/v0.3`. Preserve V0.1 and V0.2 as legacy fallbacks. V0.3 uses a validated build-time registry snapshot, shared retrieval logic, owner-only OAuth and an exact image allowlist; archives, pending assets and arbitrary keys are excluded. The application enforces allowlisted reads; the native R2 binding itself is not an object-level read-only IAM boundary.

R2-05E deployment was reported successful, including authenticated integrity and legacy regression checks. R2-06 ChatGPT validation on 2026-11-28 retrieved and visually inspected all ten images (five masters, four heroes, one hair reference), with connector-reported original-byte integrity verification. Snapshot registry blob SHA: `f1a46aa414ade0a59f73528b7c6ba29ceffc4286`. Larger batch calls failed; smaller batches and individual retrievals succeeded. Independent checksum recomputation in ChatGPT was not performed. No artistic authority changes follow from retrieval.

Prefer MCP V0.3 for on-demand visual inspection. For direct ImageGen conditioning, prefer verified original-file downloads (via Codex when necessary), supplied to the user for manual reupload alongside the approved prompt. Direct downloadable delivery from MCP and automatic MCP-to-ImageGen pixel handoff remain unverified. During a suitable future approved artistic experiment, compare manual attachments with direct MCP handoff using the same references and authored prompt; assess fidelity and record limitations. Do not run a standalone generation now or promote either method to a validated universal standard without evidence and approval.

Whenever new assets or metadata are registered:

1. Preserve original bytes, upload approved assets to R2 using create-only keys, verify size and SHA-256, and commit the approved registry changes to GitHub.
2. Have Codex fetch the exact current registry and compare its Git blob SHA to the connector's deployed snapshot. A mismatch means refresh is needed; do not assume newly registered assets are already exposed.
3. Build a validated V0.3 snapshot from the approved image allowlist using the existing endpoint and retrieval code; compare previously registered asset identities against the preceding approved snapshot; exclude archives, pending/unverified assets and arbitrary keys. Preserve existing authentication and source/deployment versions. Obtain approval before deployment changes.
4. Refresh and redeploy the connector deliberately. Test discovery, category filtering, original-byte integrity, rejected unknown IDs and unauthorized access; regression-test the prior endpoint. Record snapshot SHA, deployment version and validation results.
5. Confirm the ChatGPT connection exposes the expected tools and inventory. Retrieve new images individually and verify actual vision access separately from transport. Reconnect or refresh tools if necessary; a change in endpoint requires the appropriate connection. Keep the previous working version available for rollback.

Until refresh is complete, use the prior validated snapshot only for assets whose metadata remains applicable, or retrieve verified originals through Codex/Project Sources. Do not automatically synchronize or redeploy on every GitHub change; batch updates when useful. No secrets or signed URLs belong in the registry.

## Catalog conventions

The [registry](asset-registry.json) is deliberately small. Stable IDs use MSI-<CATEGORY>-<NUMBER>; never recycle IDs. Record version, original filename, source/checkpoint, storage location, bytes, hash, intended use, and provenance. Unknown fields remain null or explicitly pending. Track artistic acceptance, technical validation and production authority separately. A verified transfer does not validate anatomy or artistic quality.

Store selected original images, useful individual crops, donors and masks where needed, and curated reference sheets independently. Reference sheets serve human review; focused individual files are preferred for targeted generation where appropriate. Record source IDs and exact crop coordinates for derivatives. Archive intermediate and failed experiments together rather than cataloging every file as active. Preserve original archives. Do not duplicate bytes without a production reason.

## Pilot evidence and limitations

Original Codex roundtrip-report.json (completed 2026-11-27T09:40:30.491136+00:00), inspected in ChatGPT: four originals uploaded and downloaded with matching SHA-256 and sizes, total 160,597,663 bytes; private Standard bucket, create-only uploads, no other buckets touched. According to the separate user-relayed read-only retrieval summary, two assets (F05 and F02-E4) subsequently retrieved using temporary bucket-only read-only access; signed GET requests returned HTTP 200 and matching hashes in Codex. Temporary local credentials removed. ChatGPT web retrieval using signed URLs failed. The later authenticated MCP connector provides a separate visual retrieval path, as documented above.

The original upload/round-trip JSON report has now been attached and inspected: all four objects report matching local and downloaded hashes and sizes, conditional creation, Standard storage and denied unsigned GETs. Inventory totals match the manifest. All four stable keys, sizes and hashes are registered from that report. This verifies the report's contents, not independent remote operations. The separate read-only S3 retrieval report has not been inspected. Reference sheets and other individual crops have not been confirmed uploaded. No new remote transfers are authorized by this documentation update.

## Preservation and next steps

Existing island artistic masters, checkpoints, provisional numerical rules and Hybrid Assembly V3 remain unchanged. Preserve V3.0/V3.1. F05 is artistically accepted, not a canonical master; exact anatomy, background-edge and island placement checks remain pending. F02-E4 is retained experimental hair refinement, not a universal material standard.

Next: register additional assets as verified metadata becomes available, develop Hero Style Guide V0.1 and coverage matrix, then continue diverse hero experiments. Revisit the private visual portal only when categorized content, registry and retrieval maturity justify it. No Figma dependency.

## Permanent Library V1 — verified registration (2026-11-28)

Seven approved original assets were registered under `library/v1/` using conditional create-only uploads. The inspected R2-03B report confirms matching SHA-256, byte counts and content types for all seven originals (6,085,636 bytes), with all four pilot objects preserved. Combined verified inventory: 11 objects, 166,683,299 bytes. Project Sources remain the active production library. Registration does not change artistic or structural authority.
