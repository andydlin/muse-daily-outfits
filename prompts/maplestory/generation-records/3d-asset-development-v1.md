# 3D Asset Development V1

**Research closeout · December 3, 2026**

Hero B is the first approved experimental 3D Hero artistic checkpoint. Phase 5A is closed. **Variant B — Soft Textile V1** is the preferred experimental Blender hair material. Hybrid Assembly V3 remains the established production workflow. Character Texture Master V3 (MSI-MASTER-002) governs materials. This research grants no production adoption or execution approval. [Hybrid Assembly V3](../hybrid-assembly-workflow-v3.md) · [Hero style guide](../hero-style-guide-v0-1.md)

## Workstation and V3.1 validation

Windows Blender 5.3.0 (02f0899d78e3), RTX 5080 driver 610.88, Node 24.15.0 and npm 11.12.1 were verified. CPython 3.12.10 is isolated with Pillow 13.0.0 and NumPy 2.5.5. Independent GPU-only 64 × 64, four-sample cube renders passed under CUDA (0.253 s initialization, 0.240 s render) and OptiX (0.257 s, 1.091 s).

V3.1 ran in 53.47 s with Cycles CPU and four threads. All 156 structural checks, 54 pixel and mask comparisons, nine preset checks, 20 image-toolkit tests, and both dry runs passed. Of 190 directly compared PNGs, 185 matched. The five annotated differences were consistent with font fallback. Two reported camera angles differed by 5.96 × 10⁻⁸ radians, and Blender logged 54 enum warnings. The Windows archive holds 334 hash-matched run files plus its summary. [V3.1 blueprint](../original-island-production-blueprint-v3.md)

## Meshy intake and reconstruction

The hosted OAuth pilot verified balance, task metadata and GLB retrieval. Interactive approval resolved the noninteractive approval blocker. The pilot exposed metadata and download tools. Asset generation and paid processing were outside its tool allowlist. Save the original GLB byte-for-byte in local intake with task ID, settings, byte count and SHA-256. Preserve signed links and credentials outside documentation.

The single-image baseline (03c69a39-6d8b-456e-a923-ab7f4d9b4829) and multi-view Hero B (94bc9ef6-f969-4382-bf04-3a0a38519b7e) both report Meshy 7.1 geometry at 4K. Their recorded texture models differ (Meshy 7 versus Meshy 6). Meshy's workspace comparison favored the single-image result for face likeness and pose, and the multi-view result for rear hair and cape coverage. The differences in texture backend and inputs limit causal interpretation. Only Hero B was downloaded and validated locally. Hero B has 2,080,505 vertices, 3,848,828 triangles, 4K base color and normal maps, and a 2K metallic/roughness map.

## Blender technical and lighting validation

Phase 3A preserved full-resolution geometry and packed textures. Import took 5.13 s. The scratch scene reopened successfully. Cycles GPU test renders finished in 2.30 s (OptiX) and 1.62 s (CUDA), in the same process with OptiX first. Interactive viewport responsiveness remains unmeasured.

Phase 3B used a locked three-quarter camera and 128-sample Cycles OptiX. Neutral, Miniature and Raking took 2.27, 2.17 and 2.20 s at 1254 × 1254. Device-wide peak VRAM was 4,153–4,161 MiB. Miniature is the matched hair-material lighting baseline. Preserve the exact #F3E6DD exterior and compare uncropped 256 previews. The 225 px silhouette diagnostic is an isolated scale test. The original R02 comparison attachment was unavailable for the Phase 3B sheet.

## Hair separation research

- **4A** established an editable Boolean face mask and overlay. Spatial bounds plus UV color sampling missed lower fringe and rear locks. With the overlay disabled, nine of 1,572,516 rendered pixels differed by one channel level from direct original assignment.
- **4B** used isolated CPython, SAM 2.1 Hiera Tiny, PyTorch 2.8.0+cu128 and Blender BVH projection. RTX 5080 smoke-test IoU was 0.988. Inference took 46–50 ms per view, with 498 MiB peak PyTorch allocation. Rear-tuft coverage improved but held-out coverage and hairline exclusion did not pass. Preserve frozen logits, calibrated cameras, sparse UV evidence, uncertainty and independent review regions. Checkpoint revision de431c4043854a71d8101e17995dfe596bf101a5 and file hashes are in Checkpoint.json.
- **4C** verified the CPU depth-tested triangle-ID raster against saved 896 px rays at 99.993% interior agreement. Weighted 1792 px fusion moved confirmed coverage within SAM-positive held-out hair from 33.40% to 38.11%, short of the 20-point target. Whole traced hair coverage reached 34.83%. Protected interior contours had zero confirmed spill, with six confirmed contact-band pixels requiring review. The lower-lock SAM miss could not be resolved by denser projection. Retain the rasterizer and fusion modules for reuse.
- **4D** used one Custom By Parts Meshy web submission, costing 10 credits (1,380 to 1,370). Connectors were off. Texture retention followed documented behavior. Thin-wall controls were unavailable and default behavior was accepted. Assembled GLB export yielded separate hair and body meshes, 3,858,324 triangles and retained PBR channels and resolutions. Encoded texture hashes changed and exact UV equivalence was unverified. The raw export was 0.12 units tall despite Resize off. Scratch alignment restored the original bounds scale and achieved 99.987% studio silhouette overlap. Later rear and nape checks found 45,733/45,733 selected nape pixels and zero assigned hair in 6,921 protected ear/brow interior pixels. The mixed contact band still needs artistic review, and hidden cut caps and UV seams remain unverified.

## Phase 5A material decision

A preserves the imported split shader. B adds 0.05 mapped roughness, 0.10 sheen weight and 0.65 sheen roughness. C adds small source-guided directional bump. D was an exploratory stronger brushed-fiber shader comparison. Its difference remained subtle at full-character scale and nearly disappeared at uncropped 256 px. Keep A/C/D as research evidence. B is approved as **Soft Textile V1**, an experimental material checkpoint. Only the isolated hair material was edited. Source textures, geometry, UVs, normals, and the non-hair material assignment were preserved. Baseline nape and ear contact irregularities predated the shader changes. No physical fibers or displacement were introduced.

## Experimental workflow and reproduction

Retrieve and hash an existing asset after approval. Save an immutable original, then import a scratch derivative. Check topology, UVs and PBR maps. Render matched 1254 studio views and actual uncropped 256 views. Separate components only for a measured need. Isolate the material assignment, compare against the matching derivative baseline, and record approval before promotion. Keep this track separate from the current Hybrid Assembly V3 crop, registration and reinsertion workflow.

### Approval within experimental 3D research

Once the user explicitly approves the objective, methods, preservation requirements, and any credit budget, proceed with routine technical diagnostics, reversible scratch material transfers, controlled Blender comparisons and renders, validation, and review packaging within that scope. Record settings, findings, deviations, source integrity, and spending. Group related work for review at meaningful milestones.

Pause for significant artistic decisions, unexpected geometry or UV discrepancies outside authorized tolerances, destructive or permanent asset changes, spending outside the approved budget, major research-direction changes, permanent adoption of materials or production standards, and canonical GitHub changes. A scratch exception applies only to the explicitly authorized candidate and extent.

This approval model applies only to experimental 3D research. Existing Hybrid Assembly V3 image-generation and artistic approval safeguards continue to apply as written.

Local production archive is under MapleStory-Production. In Blender/Hero_B_Studio_Experiment_01, studio.py and prepare_previews.py reproduce the locked studio comparisons. In Blender/Hero_B_Hair_Mask_02, start with Reproduction.txt and Run_Experiment.ps1. The isolated environment, dependencies.txt and Checkpoint.json belong with capture.py, segment.py, projection.py, fusion.py, uv_refinement.py, and review.py. To reproduce Phase 4C without inference, use export_mesh.py, raster.py, fusion.py and run.py with the saved Phase 4B cameras and logits. In Meshy/Hero_B_Phase_4D_Auto_Split_01, validate.py and compare_aligned.py inspect the preserved split GLB. In Blender/Hero_B_Phase_5A_Materials_01, use the locked B scene, material_experiment.py and prepare_review.py. Append the Handcrafted Hair | Textile Controls node group from B_Hair_Material.blend for experiments. Controls include mapped roughness, roughness lift, sheen, mapped normal, fiber height, strength, distance and taper. Use a new scratch output directory for reproductions.

## Future research and next gate

Investigate a reusable Blender material library, semantic component separation, hair and cape animation, procedural wind and secondary motion, and animated miniature floating islands. These directions are exploratory. Phase 6A proposes read-only identity confirmation and separately approved retrieval and validation of the existing Original Island candidate. Phase 6A starts with source identity verification. Retrieval awaits separate approval.


## Original Island photographic research closeout

Phase 6F-8D2 is artistically approved. F0 is the preferred encounter-specific focus at 0.613958 m. The 50 cm S2 miniature uses the 42 mm E2 camera at 2°, f/5.6, scale-compensated R2 lighting, +1 EV with AgX Medium High Contrast, and scale-normalized D3 atmosphere. Experimental review prioritizes the complete 1254 × 1254 image and native matched crops, with optional 256 px gallery checks. See the [optical research closeout](original-island-optical-research-closeout.md) for verified findings, reproducibility, preserved checkpoints, and remaining limitations.
