# Original Island photographic development — optical research closeout

## Status and authority

The optical research is artistically closed with F0 at 0.613958 m. The approved review order for subsequent experimental studies is full-frame 1254 × 1254, matched native-resolution close-ups, and optional uncropped 256 px gallery compatibility. Gallery readability cannot override the full-resolution artistic decision. V3.1 remains the structural authority and Hybrid Assembly V3 remains the established workflow. The photographic choices below apply to this encounter.

## Verified technical findings

- Cycles' 42 mm perspective camera responded to aperture and focal-plane changes as predicted. At f/0.1, Hero focus retained about 99% of the DOF-off sampled face detail and reduced rear-left detail by 75%. Reverse focus restored the rear-left patch to 99% of DOF-off detail and reduced the face patch by 96%. In the disposable 1:40 target setup, f/0.7 near/far blur measured 42.12/75.68 px versus 0.97/1.81 px at full scale. All seven resolved calibration edges met the declared tolerance. These are observations of real ray-sampled defocus in Cycles, not simulated blur.
- Transform-only uniform scaling was verified in independent scenes, with fixed focal length, camera orientation, and projected framing. Mesh roots, camera, focus and clips, emitter positions and dimensions scaled about the world origin. Normalized area-light power scaled by the square of the scale multiplier; scene units stayed at a display scale of 1.0. At every S0–S4 scale the pinhole half-alpha masks matched, projected drift stayed under 0.001 px, tested shadow edges did not shift, and scene-linear beauty and Diffuse Direct passed the declared gates. No material distance adjustment was needed.
- Matched-framing focal-length tests held width at 1074 px, front-rim registration, and 2° elevation. At 42–135 mm, the projected deck narrowed from 94 to 43 px and the underside grew from 225 to 280 px. Rear arches became larger. At the same 100 mm camera and focus, f/4.5 gave roughly 50% higher rear fine-detail contrast than f/0.7 in the matched patches. Focal-length perspective compression and aperture blur were distinguishable.
- The HDR pipeline uses lossless full-float Linear Rec.709 OpenEXR with premultiplied RGBA and a separate registered axial-depth/world-Y array. The EXR reproduced the direct 0 EV result exactly, and differed from the earlier C3 by at most one 8-bit RGB code. Later locked-control comparisons reproduced pixel-for-pixel. Apply exposure and AgX before the saved depth treatment, retain shot alpha through the atmosphere stage, then composite on exact #F3E6DD. Optical changes can alter alpha physically. The atmosphere does not change alpha.
- Shared lighting tests separated key height, emitter size, bounce, and side reflection. The raised broad key shortened the shadow; C3 bounce recovered face and underside response. R2 improved the underside and face while retaining stronger contact than R3. Atmosphere and optical focus were tested independently; the D3 combination increased foreground clarity and reduced rear detail without changing architecture.

## Approved encounter-specific photography

| Control | Preserved choice |
|---|---|
| Geometry and staging | Textured Original Island, Hero B with Soft Textile V1, Placement C, 25° yaw, 163 px silhouette, empty boss reservation |
| Physical scale | S2, 0.50 m width, uniform transform multiplier about 0.04655494 |
| Camera | E2 perspective, 2° elevation, 42 mm, 36 × 24 mm sensor with horizontal fit, 1074 px registered island width |
| Aperture and focus | A5 f/5.6, F0 Hero facial plane at 0.613957524 m, circular aperture, no focus object |
| Lighting | Scale-compensated R2, shared key, low fill, bounce, and side reflection, world strength 0.30 |
| Color and capture | +1 EV, AgX Medium High Contrast, sRGB display, gamma 1, RTX 5080 OptiX, 48 samples, seed 31, fixed denoising |
| Atmosphere | D3 scale-normalized axial depth and world Y; cubic gates 17.55–20 and 4.15–5.65 in original scene units; up to 38% #CABBAE |
| Output | 1254 × 1254 exact #F3E6DD exterior; native crops for analysis; optional uncropped 256 px gallery checks |

S2 was selected for usable aperture range and foreground definition. A5 recovered main-arch and underside detail relative to A4 while preserving rear softness. F0 was retained after reassessing the full-resolution images: F1's modest main-arch gain did not outweigh its softer eye, rim, and paving detail. The empty boss envelope has predicted maximum blur about 0.86 px at 1254; boss readability remains untested.

## Reproduction and preservation

Open the preserved A5/F0 Blender file and verify it, its EXR, and the S2 depth companion against the saved manifests. Reproduce the archived subject plus pre-atmosphere and artistic composites before experimenting. Preserve source images, avoid display-PNG exposure adjustments, and save each changed scene or master to separate scratch storage. For a scaled derivative, normalize camera-axis depth and world Y back to the original units before applying the existing atmosphere recipe. Keep the saved exact alpha and exterior tests. Scripts and settings are preserved in the phase review directories.

Preserve Phase 6A/B source and registration, Phase 6C cameras, the textured 6D source, E2 and alternate lower cameras, Hero placement/rotation/scale, lighting and shadow variants, the C3 linear master and exposure/AgX brackets, R1–R3, D1–D3, focal-length and stress tests, S0–S4, A1–A7 and F0–F4. The preservation record and phase review manifests enumerate exact source hashes, scenes, HDR masters, depth companions, and scripts.

## Remaining limitations and next work

The exact Fighter island combines more luminous, tactile foreground masonry, a crisp main arch, and more distant ruins. The current fused geometry places rear crowns only about 1.3–2.0 camera-axis units behind the main crown at the original scale. Focus and atmosphere improve appearance but leave that spacing intact. Crevice and moss-edge shading persists in the base-color atlas. Stone and terrain relief, vegetation differentiation, and the Hero sword's material and illumination response remain distinct questions. Hero Artistic Master V2 and Character Texture Master V3 exact images remain inaccessible; use the exact Fighter island and AR1 C for their approved roles and document the limitation.

Next: 6G environment materials, 6H preservation-first architectural separation research using Blender, Meshy Auto Split, and hybrid methods, then 6I final shared lighting. These remain experimental tracks.
