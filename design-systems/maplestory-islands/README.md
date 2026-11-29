# MapleStory Islands Design System

**Status:** V0.1 — development workspace; not a release of new canonical artistic standards.

## Purpose

Build a comprehensive, reusable visual and production system for premium handcrafted MapleStory floating-island miniatures, beginning with heroes across the intended class roster. Individual character candidates are reference implementations, not the entire design system. Islands and Cubbies remain independent artistic systems; do not import cubby mascot anatomy or styling.

## Existing authority (unchanged)

The following current specifications govern production. This directory does not supersede them:

- [Floating Islands](../../prompts/maplestory/floating-islands.md)
- [Hybrid Assembly V3](../../prompts/maplestory/hybrid-assembly-workflow-v3.md)
- [Hero × Boss Scale & Camera](../../prompts/maplestory/hero-boss-island-master-v1.md)
- [Hero Pairing](../../prompts/maplestory/hero-pairing.md) — island-applicable rules only.
- [Shared Materials](../../prompts/shared/plush-materials.md) — island-specific rules take precedence.
- [Original Island Production Blueprint V3.1](../../prompts/maplestory/original-island-production-blueprint-v3.md)

Preserve existing masters, artistic checkpoints, source assets, V3.0 and V3.1. Numerical standards remain provisional within their existing scopes. Artistic approval is distinct from structural validation. Explicit approval is required before generation, editing or permanent specification changes.

## Proposed organization

Create sections as actual content is inventoried and approved, rather than populating empty placeholders.

| Path | Intended content |
| --- | --- |
| foundations/ | Shared principles and scoped design tokens |
| hero/ | Anatomy, faces, hair, costumes, equipment, poses and variants |
| boss/ | Independent boss anatomy, silhouettes and variants |
| materials/ | Material references, donors and application techniques |
| environment/ | Scenery and geological craftsmanship |
| photography/ | Lighting, framing and miniature readability |
| composition/ | Spatial organization and integration |
| validation/ | Coverage matrices, experiments and QA |
| [asset-management.md](asset-management.md) | Approved storage, retrieval and preservation conventions |
| [asset-registry.json](asset-registry.json) | Stable asset identifiers, versions, provenance, locations and approval scope |
| CHANGELOG.md | Development and release history |

The existing prompts remain in their current locations. A future Cubbies design system may have a separate sibling directory; it is outside this initiative.

## Documentation and assets

- GitHub: versioned specifications, registry and validation records.
- Cloudflare R2: approved permanent binary storage in the private `maplestory-islands-assets` bucket; see [asset management](asset-management.md).
- Project Sources: active production library for frequently used references and working packages.
- Codex: secure asset retrieval, upload and checksum verification. MCP V0.3 is operational for on-demand visual retrieval (10/10 images inspected in ChatGPT). Prefer verified original downloads and manual attachments for direct ImageGen conditioning; automatic handoff remains unverified. See [asset management](asset-management.md).
- Curated reference sheets: human-facing visual overview; individual targeted images: production references.
- Figma and the private visual portal are deferred; the portal can be revisited when the asset library and metadata are sufficiently mature.

Use stable asset IDs and explicit version, status and scope. Distinguish exploratory results, candidates, scoped approvals, validated findings and canonical standards. Record provenance and unresolved validation rather than inferring approval.

## Production roadmap (approved 2026-11-28)

1. Island artistic direction — established.
2. Structural production system — established, with existing provisional limits.
3. Asset management infrastructure — established.
4. Hero Design & Development — action-first identity, anatomy, materials, orientation and posing together.
5. Boss Design & Development — encounter-specific action and native staging.
6. Character integration — measured placement, lighting and localized assembly.
7. Pilot island production — validate the combined workflow.
8. Repeatable island production — validate across encounters.

Develop heroes and bosses directly in class-specific or encounter-specific action poses.

Neutral poses, turnaround sheets and comprehensive multi-angle libraries are not required production deliverables. Create additional poses or orientations only when they address a demonstrated artistic, anatomical or production need.

Develop character identity, anatomy, materials, orientation and posing within the same character development cycle.

Place the hero on the viewer's left, generally facing right toward the opponent. Place the boss on the viewer's right, generally facing left toward the hero.

Maintain variation through class-specific actions, body and head orientation, gaze, vertical positioning, environmental design and boss silhouettes.

Exceptions require encounter-specific justification and approval. Preserve native staging for integrated, mounted, mechanical and aerial characters.

Do not regenerate existing approved artwork to enforce the new composition.

Maintain independent artistic and structural validation, character-specific anatomy targets, measured placement, approved reference authority and explicit approval checkpoints.

Standing anatomy calibration remains available for measurement without requiring a neutral character render.

The production efficiency of consistent staging remains a hypothesis to be validated through use.

The development sequence below remains supporting design-system work, not a mandatory gate before pilot islands.

## Development sequence

1. Establish this independent documentation workspace.
2. Inventory existing assets and verify availability, provenance and approval status.
3. Establish storage and catalog conventions (approved; initial registry created).
4. Build curated visual reference sheets from preserved assets and register individual production references.
5. Draft a provisional Hero Style Guide from verified evidence.
6. Map intended hero roster coverage and choose representative edge cases.
7. Expand and validate reusable hero components across classes and poses.
8. Review a proposed Hero Design System V1.0 release for explicit approval.

Current handoff: The original R2 pilot and Permanent Library V1 registration are verified through inspected Codex roundtrip reports. The registry contains 11 objects totaling 166,683,299 bytes. Seven permanent-library originals and four preserved pilot objects are recorded. Project Sources remain active. MCP V0.3 exposes ten registered images; all ten passed ChatGPT visual retrieval. Future additions use approved registry updates and validated snapshot refreshes on the same endpoint. F05 structural checks, island placement and the initial hair and face sheet uploads remain pending. These records do not establish new universal rules.

Boss, environment and photographic system development can follow independently. No new Blender development is proposed without a demonstrated production deficiency.
