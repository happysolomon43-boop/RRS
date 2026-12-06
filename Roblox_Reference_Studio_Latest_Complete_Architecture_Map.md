# Roblox Reference Studio — current architecture and implementation map

This is the current architecture map for both Studio editions. The original [complete archive and code architecture map for Latest Library version 7](archive/Roblox_Reference_Studio_Latest_Complete_Architecture_Map_v7.md) is preserved byte-for-byte as a historical, source-specific inventory. Its counts, hashes, line numbers, and function atlas must not be interpreted as measurements of the current distribution.

## Distribution and source authority

The Studio is distributed in Latest and RRS (redistributable) editions. Both use the same native production architecture. The RRS archive preserves its original redistribution exclusions; inclusion of an external asset in a local production does not grant permission to redistribute it.

The current implementation is represented by the cumulative `Studio_External_Assets.zip` package (SHA-256 `43160b0e6ca6184278e4110ef095c3dda6df765cfaca67994882c99eb38baf8b`) and its content-addressed manifest. Its accepted original bases are Latest Library revision 8 (SHA-256 `2ef5eda8fa87530163c93aef98c5a089d3e33e0823ccd97d0afe41c746a9a1ad`) and RRS revision 7 (SHA-256 `ff09864082d55ae7b2bba20d56f0d58b9fb8defd4f94a393482ac4104af5b2a2`). The manifest declares 93 replacement/addition paths per edition and expected assembled entry counts of 5,702 for Latest and 4,430 for RRS. These are manifest-declared counts, not a regenerated whole-archive atlas.

The cumulative package includes native authoring, production resolution and facial performance, and external asset access. The incremental `Studio_External_Library.zip` (SHA-256 `db2594d320358644957f8a0b3ad0154cb7563939c53eba49498b391a1ea30006`) applies to the exact previously assembled HD/facial-animation editions. The assembly script checks accepted base fingerprints, patch SHA-256 and sizes, archive membership, removals, CRC, and unchanged entries, and refuses to overwrite an existing output. Example from the directory containing the supported archives and script:

```sh
python assemble_studio.py Roblox_Reference_Studio_Latest.zip Studio_External_Assets.zip
python assemble_studio.py Roblox_Reference_Studio_RRS.zip Studio_External_Assets.zip
```

Paths in this document are relative to the assembled `Roblox_Reference_Studio/` root. This GitHub repository contains architecture documentation, not the assembled Studio source or Blender binary. Documentation of a capability does not constitute publication of its implementation to GitHub.

## 1. Unified production architecture

```text
Script / reference video / hybrid input
  -> production_studio.py: project preparation and existing Showrunner Protocol
  -> locked source, clock and creative score
  -> director_engine/creative: typed feature requirements
  -> production_engine: status, tool selection and coordinated preparation
       -> installed asset catalog and native revision descriptors
       -> external asset source catalog (candidates only)
       -> character_engine: identity, HeadFit, wardrobe, facial performance
       -> visual_asset_engine: Forma/Rust, sculpt, native Blender edits, hinged props
       -> rigging_engine: articulated mesh and action authoring
       -> world_engine: native sets and navigable stage geometry
       -> physics_engine: anchored, seeded, timed effects
       -> existing managed registries: validated immutable published revisions
  -> exact revision + scene instance + canonical frame interval binding
  -> reference_engine/runtime or bounce/tools/plan_story
  -> native scene bake, motion, camera, lighting and Blender rendering
  -> 720p production preview / 1080p final render
  -> render consumption, facial texture and camera-observation receipts
  -> review, approval, verification and release
```

There is one production clock and one native picture pipeline. Script/hybrid normally use their narration-derived 24 FPS grid; reference uses the source-bound 30 FPS grid. The existing reference soundtrack protection, decoded audio hash verification, and authorization for changing the visual edit remain required. The reference video is not replaced by a second external production process.

## 2. Runtime and native Blender application

`blender_runtime.py` owns executable compatibility and source/distribution preparation. Its functions include `require_version`, `executable_identity`, `application_candidates`, `source_info`, `extract_source`, `build_plan`, and `install_distribution`. The minimum supported executable is Blender 5.2.0. The pinned application source is `vendor/blender_source/blender-5.2.5.zip`. A source archive is not an executable distribution. Version checking alone does not prove official binary provenance.

Setup, settings, production entry points, worker orchestration and render paths use the centralized baseline and record executable identity for renderer evidence. Relevant owners: `settings.py`, `setup_check.py`, `production_studio.py`, `production_engine/workflow.py`, `production_engine/coordination_worker.py`, `reference_engine/render.py`, `bounce/run.py`, and `bounce/render/blender_render.py`.

```sh
python production_studio.py blender-source
python production_studio.py blender-source --build-plan /path/to/workspace
python production_studio.py blender-source --install-runtime /path/to/unpacked/distribution
python production_studio.py blender-app --blend /path/to/asset.blend
```

The build plan describes upstream preparation/build/install commands; it does not itself establish a successful build. Provision the supported runtime and build dependencies on the production host. Native viewport controls live in `blender/studio_authoring.py`; the native mesh and articulated workers are `blender/studio_native_worker.py` and `blender/studio_rig_worker.py`. Viewport and background operations share the Studio publication/validation functions. Blender was deliberately not installed, built, or executed during the implementation work recorded here; viewport operation, remeshing, interactive sculpting and actual rendering remain runtime acceptance work.

## 3. Requirements, revisions, evidence and coordination

The creative score describes what a shot must show or do before a matching asset exists. A typed requirement binds the intended subject/instance and canonical integer frame span (start inclusive, end exclusive) to an exact managed revision and required evidence. Logical identity, locked source/clock identity, and asset revision identity are distinct. An unrelated installed asset or an agent assertion cannot satisfy an original-geometry requirement.

- `director_engine/creative/requirements.py`: `revision`, `bind`, `verify_bake`, `verify_render` connect catalog/registry evidence, placement and actual render dependencies.
- `director_engine/creative/atelier.py`: source context, creative compilation, native bake, application and verification use the requirement contract.
- `production_engine/inventory.py`: managed revision descriptors and separate external-source records.
- `production_engine/tool_selection.py`: eligible tools and required facts for geometry, native authoring, articulated assets, environments, effects and external candidates; existing preflight/review responsibilities.
- `production_engine/workflow.py`, `coordination.py`, `coordination_worker.py`: direct and coordinated preparation/validation and existing sealed input mechanisms. Coordinated recipes can carry native sculpt, articulated and assembly preparation inputs; revised sealed creative input follows the coordinator's existing revision rules.
- `director_engine/creative/render_evidence.py`: sampled frames, bounded camera observations, receipt verification and manifest digest. Render hooks report consumed managed assets and instances.
- `director_engine/creative/review.py`, `production_engine/audit.py`, `production_engine/still_preflight.py`, `production_engine/cache.py`: review, approval, preflight and dependency signature integration.

Unresolved typed mandatory features block executable production preview. Rough preflight remains available within its existing contract. Publishing a new immutable revision does not silently replace a pinned revision. Explicit adoption via scoped score revision invalidates stale approval/release evidence; actual picture review remains necessary. Legacy untyped requirements remain readable but do not provide the same exact-instance proof. Cache signatures can scope typed managed dependencies; unknown sets and legacy cases remain conservative, not universally shot-local.

## 4. Native asset authoring and managed publication

The existing Forma/Rust procedural worker remains the route for appropriate constructive geometry. The existing character HeadFit path remains the specialized topology-preserving head and attachment workflow. Neither is replaced by an independent external editor.

### Sculpted props and native mesh editing

`visual_asset_engine/modeling/sculpt.py` owns the SculptGL-derived ordinary brush: object-space falloff, masking, signed normal displacement and symmetry. It measures actual vertex changes and ordered topology, and emits editable OBJ, runtime mesh, recipe and geometry evidence. This is a port of a selected algorithm, not the entire SculptGL application. Applicable attribution is retained in `LICENSES/SculptGL-MIT.txt`.

`visual_asset_engine/modeling/native_blender.py` implements mesh snapshot, base capture, shared brush, voxel remesh, interactive Dyntopo controls, editable source reopening and commit. `native_edit.py` validates geometry/UVs and publication, and `native_host.py` dispatches launch and worker commands. `sculpt_blender.py` supports the Blender export adapter. Rigid authoring requires appropriate local geometry, applied transforms and a supported mesh; unsupported rigs, shape keys, modifiers and split UV seams are rejected instead of silently losing data. Arbitrary Blender material graphs are not automatically translated to Studio materials.

```sh
python production_studio.py visual sculpt examples/authoring/sculpt_prop.json
python production_studio.py visual native-sculpt INPUT.blend RECIPE.json
python production_studio.py visual sculpt-assembly examples/authoring/sculpt_hinge.json
```

The existing registry `physics_engine/assets.py` owns publication and immutable records. The bundled examples are already registered; choose a fresh published name and valid revision for another publication. `sculpt_assembly.py` compiles component geometry, pivot/axis/limits and motion tracks, produces editable OBJ and GLB, and publishes through that registry. The offline example `assets/premium_library/core_sculpt_prop_v1/` changed five of nine vertices with maximum displacement approximately 0.16 object units and retained topology. `assets/premium_library/core_sculpt_hinge_v1/` is a published two-component sculpted prop; its measured bounds are 2 × 2 × 0.8825 and its Y-axis hinge pivot is [-1, 0, 0.5] with limits [-100, 0] degrees. Actual hinge motion in camera is not yet verified.

### Articulated characters and creatures

`rigging_engine/sculpt_authoring.py` validates base revisions, ordered topology, normalized weights, UVs, bone hierarchy, corrective shape keys, bone attachments and pose actions. `rigging_engine/sculpt_blender.py` constructs and evaluates the native mesh/rig and `rigging_engine/native_armature.py` integrates the managed articulated registry and renderer consumption. New topology requires explicitly current index-addressed data and applicable validation; automatic weight transfer and arbitrary rig migration are not implemented.

```sh
python production_studio.py visual sculpt-rig examples/authoring/sculpt_creature.json --validate-only
```

Omit the validation flag only with a configured Blender runtime to author and measure actual deformation before publication. The offline recipe validates nine vertices, two bones, five changed vertices, maximum displacement 0.13 and unchanged ordered topology. It is not a published, rendered, or accepted deforming creature. Do not use this fixture as proof of runtime animation.

### Environment and timed effects

`world_engine/generate.py` and the existing set publisher produce a Beta-inspired street through the native world path. Example: `examples/authoring/beta_street.json`; published definitions: `bounce/render/setlib/core_beta_street_v1.json` and `.py`. A numerical route spanning 16 studs was exercised with 0.6 clearance and 0.5 step; actual collision, navigation and camera acceptance remain separate.

`physics_engine/raincloud.py` owns definition, revision, canonical frame compilation, cloud state and deterministic rain samples. `physics_engine/runtime.py`, `physics_engine/blender_backend.py`, `bounce/tools/plan_story.py` and `bounce/render/blender_render.py` integrate a stable anchor, instance identity, seed and phase with the existing bake/frame-handler paths. Tests exercise cross-cut phase and particle continuity and instance isolation. Actual render continuity and appearance remain unverified. The Studio's camera, soundtrack and timing stay authoritative. Selected Beta Version Blox Studio techniques were adapted, not its independent production system; applicable MIT notice is `LICENSES/Beta-Blox-MIT.md`.

## 5. HD picture and facial performance

The supplied Shelter preview was measured at 288 × 512 portrait pixels, 30 FPS. The native production policy now defaults to 720 × 1280 previews, allows 1080 × 1920 previews, and uses 1080 × 1920 final output. Legacy low-resolution production settings are raised to HD and production/release checks enforce the output policy. Diagnostic thumbnails and low-level test renders are not production output. The original Shelter video was neither upscaled nor rerendered.

Resolution owners: `cinematic_engine/config.py`, `make_video.py`, `bounce/run.py`, `bounce/tools/story_render.py`, `reference_engine/render.py`, `production_engine/workflow.py`, `production_engine/audit.py`, and `production_engine/still_preflight.py`.

### Human facial animation

`character_engine/facial_animation.py` owns mouth motion, portrait compatibility, lower-face deformation, layered composition, native timeline preparation, texture validation and renderer receipt verification. `character_engine/atelier.py`, `character_engine/faces.py`, `blender/rbx_import.py`, `bounce/core/anim.py`, `bounce/tools/plan_story.py` and `bounce/render/blender_render.py` connect face authoring, animated upper/lower state and the actual render clock.

- Independent mouth aperture, width/tension and emotional shapes alongside eye gaze, eyelids, blinks and eyebrows. Explicit visemes take precedence; authored talk cues vary mouth states. Silent characters retain silent visemes and subtle non-speech facial motion; narration is not assigned indiscriminately to characters.
- Visible Starter identities require suitable Character Atelier preparation. Whole-face or partially mapped HD portraits cannot silently satisfy a dynamic native production requirement. Compatible legacy native heads use layered native ink; exact appearance can change. Original static artwork remains available for archival inspection. Intentional sleep/blank designs and natural stillness are not defects.
- Host-side validation checks independent layer geometry, pixel variation, frame/state mapping and texture hashes; the renderer must report the complete applied frame sequence and matching PNG hashes.
- Static external facial textures still need a compatible adapted facial system before being used for required dynamic performance. This does not magically animate arbitrary imported faces.

### Animal facial animation

`motion_engine/dog.py::face_pose`, `motion_engine/runtime.py`, `bounce/render/creatures.py` and `bounce/render/sets.py` extend the native dog with jaw, tongue, eyes and blinking/gaze, with deterministic panting and additional aperture on authored bark cues. Arbitrary creatures require compatible, reviewed rigs. Facial appearance, lip-sync quality and HD video acceptance have not been demonstrated through Blender.

## 6. External asset library and selective retrieval

The shared Google Drive collection is a possible external source, not an installed Studio asset library. Its reported size (approximately 100 GB), contents, formats, rights, and live accessibility have not been independently established. Do not download the entire collection or embed it in either distribution.

`visual_asset_engine/external_library.py` implements folder URL parsing, source registration, a bounded recursive metadata index, pagination, local filename/folder search, explicit-byte-budget retrieval, cache revision receipts, and publication of eligible props. `visual_asset_studio.py` owns the CLI. `production_engine/inventory.py` exposes external source records with `production_ready: false`; `production_engine/tool_selection.py` exposes the external search/fetch/publish operations and required facts. The existing Asset Ladder and Showrunner decide whether reuse is appropriate.

```sh
python production_studio.py visual external-register stupi9 "https://drive.google.com/drive/folders/FOLDER_ID"
python production_studio.py visual external-index stupi9 --allow-external
python production_studio.py visual external-search stupi9 chair --kind model
python production_studio.py visual external-fetch stupi9 FILE_ID --max-bytes 50000000 --allow-external
python production_studio.py visual inspect-model PATH
python production_studio.py visual external-publish-prop stupi9 FILE_ID chair_v1 --license "ACTUAL LICENSE TERMS" --author "ACTUAL AUTHOR"
python production_studio.py visual external-sources
```

The metadata index reads names, folder paths, formats, file versions, size, checksums and download capability where available without requesting model bytes. Google-native files and shortcuts are skipped. An incomplete enumeration must not replace the valid index. Downloads require explicit network authorization and a per-file byte budget, correct source membership/version, supported permissions, and integrity checks; failed or tampered downloads cannot be accepted as cached assets. Reuse verified cached copies rather than fetching repeatedly. The default cache is `~/.cache/roblox_reference_studio/external_assets`; override with `STUDIO_EXTERNAL_ASSETS_DIR`. The raw cache is external to project snapshots/releases.

The production process needs `STUDIO_DRIVE_API_KEY` for accessible public folders or an authorized read-only `STUDIO_DRIVE_ACCESS_TOKEN` for restricted resources. The Cloud project's Drive API must be enabled; API enablement is not proof of folder access. Tokens expire and must be renewed by an authorized host process. Credentials must never be committed, included in recipes, or embedded in a distribution. The Google Drive connection in a chat application is distinct from runtime credentials.

The direct publication adapter accepts a reviewed triangulated, single-material OBJ with an optional explicitly cached compatible texture (`--texture-id`); the normal Blender inspection/extraction and conversion routes are required for other formats. Remote sidecar discovery, arbitrary rig import, automatic material translation, thumbnail generation, semantic asset search and partial extraction of large compressed archives are not established by this implementation. A search hit is not evidence of visual quality or redistribution rights. Large selected archive files may require full download. Actual used geometry and texture data are copied into the native managed registry, with file/revision/hash/rights provenance so an accepted production does not rely on an active remote link. No actual collection asset has been downloaded or published in the recorded work.

## 7. Showrunner operating contract

Retain the existing production phases and owners. In Cast Forge, establish character identity and required facial, geometry and rig capabilities. In Stagecraft and the Asset Ladder, search installed and authorized external candidates, create missing geometry only when required, validate and publish through managed registries. Blocking, cinematic direction, light, sound and timed effects use the locked frame clock and the existing scene bake. Compile and validate typed requirements before executable preview. Inspect actual render receipts and pictures, correct defects through the relevant owner, and explicitly adopt revisions before renewed review. Final production and release require the current reviewed preview, dependencies, HD resolution and protected reference audio where applicable.

Production docs use natural capability names, not development milestones. `NATIVE_AUTHORING.md`, `VISUAL_ASSET_README.md`, `PORTRAIT_COMPOSER.md`, `PHYSICS_README.md`, `ARCHITECTURE.md`, `PRODUCTION_README.md`, `REFERENCE_README.md`, `CINEMATIC_README.md`, `TUTORIAL.md`, `AGENTS.md`, `Showrunner_Protocol.md`, `ACCEPTANCE.md` and `director_engine/creative/model_contract.md` describe the integrated behavior. Examples use `examples/authoring/` and regression tests use `tests_authoring/`; historical development evidence is separate from the operational Studio.

The richer modular environments, intelligent set dressing, reusable character/animation/material libraries and visual-quality benchmark discussed for future creative work are not completed implementation claims. No separate general terrain engine was added.

## 8. Changed implementation owners (cumulative manifest)

The manifest includes the following source and documentation paths in both editions (plus the listed native examples, published asset payloads, tests, licenses and pinned source):

- Runtime: `blender_runtime.py`, `settings.py`, `setup_check.py`, `production_studio.py`, `visual_asset_studio.py`, `make_video.py`, `blender/studio_authoring.py`, `blender/studio_native_worker.py`, `blender/studio_rig_worker.py`, `blender/rbx_import.py`.
- Modeling/external intake: `visual_asset_engine/modeling/native_blender.py`, `native_edit.py`, `native_host.py`, `sculpt.py`, `sculpt_assembly.py`, `sculpt_blender.py` (all under modeling), `visual_asset_engine/external_library.py`.
- Character and rig: `character_engine/atelier.py`, `faces.py`, `facial_animation.py` (under character_engine), `rigging_engine/native_armature.py`, `sculpt_authoring.py`, `sculpt_blender.py` (under rigging_engine); `motion_engine/dog.py`, `motion_engine/runtime.py`.
- Creative: `director_engine/creative/atelier.py`, `requirements.py`, `render_evidence.py`, `review.py`, `model_contract.md` (under director_engine/creative).
- Production: `production_engine/audit.py`, `cache.py`, `coordination.py`, `coordination_worker.py`, `inventory.py`, `still_preflight.py`, `tool_selection.py`, `workflow.py` (under production_engine).
- World/physics/render: `world_engine/generate.py`, `physics_engine/assets.py`, `blender_backend.py`, `raincloud.py`, `runtime.py` (under physics_engine); `bounce/core/anim.py`, `bounce/render/blender_render.py`, `creatures.py`, `sets.py` (under bounce/render); `bounce/run.py`, `bounce/tools/plan_story.py`, `bounce/tools/story_render.py`, `cinematic_engine/config.py`, `reference_engine/render.py`.
- Examples: `examples/authoring/beta_street.json`, `sculpt_creature.json`, `sculpt_hinge.json`, `sculpt_prop.json` (under examples/authoring); set definitions under `bounce/render/setlib/`; managed prop payloads under `assets/premium_library/core_sculpt_prop_v1/` and `core_sculpt_hinge_v1/`.
- Tests: `tests_authoring/test_feature_bindings.py`, `tests_authoring/test_native_authoring.py`, `tests_creative/test_creative.py`, `tests_characters/test_facial_animation.py`, `tests_atelier/test_atelier.py`, `tests_portrait/test_portrait_collection.py`, `tests_visual/test_external_library.py`.
- Documentation: files named in section 7 plus `README.md`. Attribution: `LICENSES/Beta-Blox-MIT.md`, `LICENSES/SculptGL-MIT.txt`. Source: `vendor/blender_source/blender-5.2.5.zip`.

## 9. Verification record and remaining acceptance

The following are previously recorded targeted offline test runs on the two editions, not a new full-suite run or cumulative count of unique tests:

- Native authoring and requirement binding: 121/121 per edition (17 authoring, 36 creative contracts, 23 physics, 32 coordination, 13 modeling). The 17 relocated authoring tests cover source baseline, real brush geometry, masking/symmetry, failed and concurrent publication, traversal, cross-cut phase, native source authenticity, UVs, hinge tracks, articulated data, revision adoption, camera sample intervals, host build plan and tool selection.
- HD/facial animation regression: 71/71 per edition; two additional targeted Atelier/portrait tests passed in Latest. The four dedicated facial tests check HD policy, separate silence/speech, actual composed texture changes and receipt integrity, and the dog face clock/bark aperture. Earlier broad creative/portrait runs that were incomplete or had obsolete static-face assertions are not counted as fully passed.
- External library: 28/28 targeted tests reported per edition, including seven dedicated tests of metadata-only search, authorization and budget, cached publication, failure rollback, stale index/tampering, invalid link/index preservation, pagination and incomplete searches. These use a fake Drive client, not live Google access.
- Both editions' prior assembly and archive integrity checks passed. Original Library archives remained unchanged; full distributions were not uploaded to this GitHub repository.

Reproduction of key offline checks (from the assembled Studio root with required Python dependencies):

```sh
python -m unittest discover -s tests_authoring -q
python -m unittest tests_creative.test_creative.ContractTests -q
python -m unittest discover -s tests_physics -q
python -m unittest discover -s tests_coordination -q
python -m unittest discover -s tests_visual -p test_modeling.py -q
python -m unittest tests_characters.test_characters tests_cinematic.test_cinematic tests_motion.test_motion tests_characters.test_facial_animation
python -m unittest tests_atelier.test_atelier.Atelier.test_reference_identity_and_canonical_clock -v
python -m unittest tests_portrait.test_portrait_collection.HDPortrait.test_host_uv_timeline -v
python -m unittest discover -s tests_visual -p test_external_library.py -q
```

Runtime gates are still open: provision and verify Blender 5.2.5, exercise the viewport and background workers, publish and reopen actual editable Blender sources and articulated mesh, observe hinge and rig deformation with the actual camera, verify environment collisions/visibility and independent-shot anchored effects, render HD human and animal facial performances, verify actual render-load and texture receipts, and complete direct/coordinated script, hybrid and reference previews, review, final verification and release including source audio. Live Drive enumeration, asset retrieval, format inspection and license review remain unverified. Synthetic renderer fixtures and offline numerical tests cannot certify the final image, playback, audio, or aesthetic quality.

## 10. Source boundary

This implementation map was checked against the delivered cumulative archive's manifest, the native authoring and external asset source files and documentation, the offline verification reports, and the earlier GitHub architecture snapshot. It supplements the historical atlas; it does not replace every old source listing, reindex every unchanged file, regenerate the full function atlas, or claim a new complete runtime acceptance. Treat the assembled Studio's current source and its native validators as authoritative when exact signatures or behavior differ from old atlas line numbers.
