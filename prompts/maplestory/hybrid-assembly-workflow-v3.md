# MapleStory Islands — Hybrid Assembly V3: Localized Crop Assembly

**Approved 2026-11-27 — Character Texture Master V3:** `MASTER_Island_Character_Texture_V3.jpeg` is the primary island character material authority only. Preserve V2 unchanged as a historical material reference. V3 demonstrates refined plush-like sculpted hair across Warrior, Ice/Lightning Mage and Mechanic, plus material construction details. It does not establish anatomy, pose, scale, composition or boss standards. Original JPEG SHA-256: `f7316b5711daa242da69ac29a6a6352762d64397f75cae820986eae51472bc46`. Project Sources available; permanent R2 registration verified as MSI-MASTER-002 on 2026-11-28 through the inspected Codex roundtrip report.
Approved 2026-11-25 as preferred workflow, with ongoing validation. Supersedes V2 as default, not its safeguards or historical findings. [V2 archive and alternative methods](hybrid-assembly-workflow-v2.md).

## Authority and unchanged standards
Read floating-islands.md, this file, hero-boss-island-master-v1.md, hero-pairing.md and ../shared/plush-materials.md before work. Inspect all three approved masters and relevant extracted V2B guides. Island standards override cubby rules. Preserve masters and all five artistic checkpoints: Mechanic × Pianus, Paladin × Zakum Integrated V5, Wild Hunter × Horntail D-N, Hero × Black Mage F-N, Fighter × Jr. Balrog D10. No regeneration of approved assets without separate approval.
Fixed 1254 × 1254 canvas and final #F3E6DD background; no exterior shadow, ground plane, reflection, text or UI. Internal contact/hover shadows permitted. V2B geometry and scale remain provisional: width 1074, margins 90, Blender elevation 7°, projected floor depth 127, rim y846, bottom y1079, underside 233, standing hero 225 px. No universal boss ratios or B85 legacy geometry. Maintain approved V3 character material standards, native staging and explicit approval before each generation/edit and permanent change.

## Two-step generation execution (approved 2026-11-27)

Every generation preparation review must show the user the actual active visual reference sheet, with each image or crop labeled by its authority. Keep internal master audits separate; exclude unrelated references from the active set. Any change to active references requires a revised sheet and explicit approval before execution. The sheet records intended inputs, not verified backend delivery.

1. Preparation and approval turn: refresh canonical GitHub specifications, inspect actual references, define scope and protected assets, resolve and record the authored prompt and reference roles in GitHub, and present the plan for explicit approval. Do not generate in this turn.
2. Execution turn: after approval, initiate exactly one approved image generation directly, without additional GitHub retrieval or unrelated tool calls before generation. If preparation is stale, incomplete or changed, return to preparation and obtain approval before executing in a subsequent turn. Preserve all previous checkpoints.

Evaluate artistic quality and technical fidelity in a separate subsequent turn and append results to the generation record. If initiation fails, disclose the observed failure and seek an explicit retry without silently changing the prompt. Do not claim backend causation or verified reference handoff. For reference-sensitive generation, prefer the experimental same-chat manual attachment method: after reviewing and approving the active reference sheet and resolved prompt, the user attaches the approved images and submits the prompt in the execution turn. Fresh external chats remain optional. H06-A1/A2 yielded 0/2 favorable fidelity results with assistant-managed references, A3/A4 2/2 with fresh-chat manual attachment, and A5 1/1 with same-chat manual attachment. Small, non-controlled sample; causation and backend delivery remain unverified. Other generation methods remain available. Separate turns within the same chat are sufficient; separate chats are not required.

This is the operational default, not a proven reliability fix. H05-C/T01 succeeded on its first execution turn after preparation was separated; H05-A and H05-B required repeated requests. The cause remains unverified. All artistic, structural, approval and preservation safeguards remain unchanged.

## Action-first development and default staging (approved 2026-11-28)

Develop heroes and bosses directly in class-specific or encounter-specific action poses.

Neutral poses, turnaround sheets and comprehensive multi-angle libraries are not required production deliverables. Create additional poses or orientations only when they address a demonstrated artistic, anatomical or production need.

Develop character identity, anatomy, materials, orientation and posing within the same character development cycle.

Place the hero on the viewer's left, generally facing right toward the opponent. Place the boss on the viewer's right, generally facing left toward the hero.

Maintain variation through class-specific actions, body and head orientation, gaze, vertical positioning, environmental design and boss silhouettes.

**Directional stance validation (approved 2026-11-29):** For right-facing grounded humanoid heroes, the screen-left rear foot should generally appear closer to the viewer than the screen-right leading foot. Maintain coherent rightward combat orientation across pelvis, knees, feet, torso and gaze, natural weight distribution, compact anatomy and class-specific action. Avoid poses that read as directed toward the viewer rather than the opponent. Mirror the relationship for left-facing characters when appropriate. This is a default production requirement with character-specific exceptions, not a universal anatomical rule. Mounted, hovering, aerial and unconventional characters retain native staging. Fighter V1 is the primary directional stance example; Character Texture V3 supplies supporting visual evidence only and remains a material authority only. The corrected Hero is now Hero Artistic Master V2, the preferred active Hero-specific artistic reference; preserve original V1 unchanged. See [Hero Artistic Reference Collection](hero-artistic-reference-collection-v1.md). No fixed angles, foot offsets or scale ratios are established. Preserve existing approved artwork. Validate apparent foot depth and directional consistency at foundation and assembly review; document exceptions and distinguish visual depth cues from measured 3D geometry. Artistic approval remains independent of structural validation.

Exceptions require encounter-specific justification and approval. Preserve native staging for integrated, mounted, mechanical and aerial characters.

Do not regenerate existing approved artwork to enforce the new composition.

Maintain independent artistic and structural validation, character-specific anatomy targets, measured placement, approved reference authority and explicit approval checkpoints.

Standing anatomy calibration remains available for measurement without requiring a neutral character render.

The production efficiency of consistent staging remains a hypothesis to be validated through use.

## Preferred workflow
For new hero generation, follow the [Hero Generation Prompt](hero-generation-prompt.md) and [Hero Style Guide](hero-style-guide-v0-1.md). Original character artwork controls identity only, not anatomy or pose by default. Approve independent miniature anatomy references and character-specific proportion targets before generation; validate anatomy before foundation approval or component refinement. Preserve already approved character anatomy during insertion. Record prompt revision and resolved inputs; disclose reusable prompt changes and obtain approval, commit and verify before adoption. No universal ratio is introduced.

1. Gather encounter references, propose composition and obtain approval. Approve composition-aware blueprint before foundation generation: posed silhouettes, bounding boxes, footing/hover anchors, equipment/wing/tail clearance, combat lane and visible scenery. Classify integrated, mounted, mechanical and independent assets; environment-only scenes need no placeholders.
2. Generate cohesive foundation with connected terrain and integrated bosses where appropriate; no planning placeholders. Proportionally normalize and approve foundation before independent insertion.
3. Refine measured placement blueprint on approved foundation. Extract clean padded crops and matching silhouette guides programmatically. Record exact source dimensions, origin, padding, anchors and intended scale. Choose context and padding per encounter; avoid clipping equipment or shadows. Plan overlapping crops explicitly.
4. Generate one localized edit per approved step. Clean crop is sole editing target; sprite controls identity; silhouette controls placement; material references control materials only; separately approved anatomy references control anatomy. Use concise prompts, preserve framing, scenery, perspective and lighting; no annotations or effects during validation. Introduce references incrementally when troubleshooting. Fresh external chat and iOS Photos upload are optional workarounds, not requirements; file-access error was observed but causation unconfirmed.
5. Approve each character independently, comparing Fighter head/body proportions, identity, anatomy, equipment/grip, materials, pose, footing/hover and lighting. Preserve every approved source. Do not regenerate other characters to refine one.
6. Normalize generated crops to recorded dimensions without distortion; check landmark registration, silhouette bounds, anchors and relative scale. Create and approve measured structural composite as authority for final arrangement; generated crops do not override it. Reject unacceptable drift or return to approved assets.
7. Reinsert crop interiors programmatically, preserving naturally integrated character, contact shadows and immediate surroundings. Prefer perimeter feathering over character-edge masking when appropriate. Compare direct insertion and adjustable feather widths; 40 original-canvas px is a starting point only. Protect character and shadow regions; inspect overlap, seams, ghosting and landmark mismatch. Preserve pixels outside affected regions where feasible and verify before claiming identity. Never claim regenerated scenery is pixel-identical. Retain direct, blended and source versions.
8. Check full scene against measured composite and masters: framing, rim, underside, apparent camera, identity, anatomy, equipment, scale, grounding/hover, clearance, materials, lighting and depth. Separate estimates from measurements; no exact camera inference from raster. Uniform normalization cannot fix relative scale. Artistic approval is separate from structural approval.
9. Add approved effects for production, omit during validation unless needed; apply final background and review full size and actual uncropped 256 × 256 preview. Mobile reviews concise, one main image and separate links.

## Alternatives
Use V2 controlled compositing (experimental), integrated foundation generation, or optional full-scene photographic generation when crop assembly is unsuitable. Mounted, mechanical, integrated and aerial assets require native staging, not forced ground contact. Full-scene generation uses measured composite for arrangement, approved assets for identity and Fighter for photographic quality. Stop after two unsuccessful full-scene attempts and review; further attempts require explicit approval.

## D01–D10 experimental record
Fighter × Jr. Balrog: D01 red sphere and D02 generic monster visually preserved scenery; D03 sprite identity; D04 silhouette placement; D05 Black Mage reference improved materials with minor scenery drift; D06 Pink Bean improved charm; D07 texture master improved material separation, with remaining carved fur/rounded wing tips. D08 direct crop reinsertion preferred artistically over approximate character mask; D09 tested 20/40/60 px perimeter feathering, preferred 40 px; D10 assembled recovered hero and D07 boss without full-scene regeneration. Boss crop 618 × 619 at (550,309), hero crop 448 × 430 at (125,490), reported 40 px feathering. Hero registration estimated. D10 approved as fifth artistic checkpoint, not structural master. Preserve D10 and prior assets without regeneration. Visible height ratio estimated near 1.74× including wings versus posed hero; intended 1.75× encounter ratio not verified anatomically. Exact blueprint alignment, internal scenery fidelity, final background and cross-encounter repeatability pending. Upload method, simpler prompts and fresh chat were confounded. Original full render had cleaner environmental continuity but weaker character identity. No universal padding, feathering, geometry, scale, chat or reference-count lock.

## Supporting production toolkit

The approved [Original Island V3.1 toolkit](original-island-production-blueprint-v3.md) provides calibrated structural exports, placement guides, masks, coordinate metadata, photographic crop extraction, measured composite preparation, deterministic reinsertion and pixel-preservation verification.

Use it for the original-island configuration and adapt it cautiously for future encounters. Encounter portability and real edited-crop artistic integration remain under validation. The toolkit supports, but does not replace, Hybrid Assembly V3 approval gates or measured structural composite authority.
