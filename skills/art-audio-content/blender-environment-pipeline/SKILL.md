---
name: blender-environment-pipeline
description: Build a level environment procedurally in Blender (live through the BlenderMCP add-on), organised in gameplay layers, optimised and exported for engine assembly.
origin: everything-game-dev-code
category: art-audio-content
---

# Blender Environment Pipeline

## Purpose
Build a level environment procedurally in Blender (live through the BlenderMCP add-on), organised in gameplay layers, optimised, visually verified against its reference, and exported for engine assembly. The result is reproducible from a script, not from a hand-edited `.blend`.

## Use When
- a level or set piece must be built in 3D from 2D art, concept images or owner photos
- an environment needs realistic surfacing (Poly Haven CC0 textures/HDRIs) without a full modelling team
- a previous environment needs a reproducible rebuild after design feedback

## Inputs
- reference images for every visible area (exterior, interiors, signage); ask for any that are missing
- camera and genre (e.g. side-scrolling beat'em up with a fixed side view), walkable area, travel direction
- gameplay contract: breakable props, doors and gates, finish area, decal slots
- polygon/texture budgets per layer (from the TDD or `/perf-budget`)
- the setting's culture, era and materials (what the place is actually built from)

## Process
0. **Read the project's workflow document first** (e.g. `Tools/Blender/README.md`). If the project has none, write it as part of the first level: procedure, script map, collection contract, budgets and learned rules. Add a short pointer in the project `CLAUDE.md` so any new session finds it.
1. **Connect.** Blender with the BlenderMCP add-on server started (N panel → BlenderMCP, Poly Haven enabled, port 9876). If the harness `blender` MCP server cannot be installed (e.g. the network blocks `files.pythonhosted.org`), drive the add-on directly with `scripts/blender-bridge.py` (`info`, `run <script.py>`, `cmd <type> <json>`). It needs only the standard library.
2. **Plan the layers before modelling.**
   - **A, playable:** real 3D with collisions and walkable surfaces.
   - **B, midground:** low-cost meshes or cards at real depth.
   - **C, backdrop:** a rendered matte card for distant content, with alpha so the engine sky shows through.
   Put interiors in their own collection, and the camera-facing wall of any enterable building in a cutaway collection. Make each destructible a separate object.
3. **Lay out for gameplay.** Entrances and stairs face the player's arrival and land on the walkable surface. Pillars and furniture leave the combat space readable. Size everything in real metres.
4. **Write the build script.** One `build_scene.py` (plus focused modules, e.g. `dojo.py`) that clears and rebuilds everything into the level's own scene (helper scripts use temporary scenes and restore it): helpers for boxes, cylinders and foliage; world-space or per-face UVs; collections. Build in final world coordinates: avoid build-then-rotate hacks that hide unbuilt faces. Keep randomness stable: random detail inserted mid-build reshuffles everything after it, so use a local seed (`getstate`/`seed`/`setstate`) or post-process at the end.
5. **Surface it truthfully.** Pick Poly Haven textures for the real materials of the setting (download them in the session first). Save the images into the project and add a loader script that rebuilds the materials from those copies, so a fresh Blender session (or one without the add-on's Poly Haven option) can still rebuild. Generated textures (e.g. shingles) come from their own script and follow the engine's naming convention. For colour variation that must survive export, use 3-step discrete material sets assigned per mesh island, not node graphs. Use per-slope UVs for roofs, per-face triplanar UVs for boards and planks, and real-scale tiling.
6. **Make geometry clean and solid.** Triangle fans instead of large n-gons (solidify turns n-gons into self-intersecting polygons). Give props thickness and closed bases. Every open container (vase, pot, barrel, bowl, cup) gets wall thickness from the first build (`bmesh.ops.solidify`, ~2-3 cm, after recalculating normals): a single-sided shell looks cut in half as soon as the camera rises above the rim. Merge static meshes per material to keep draw calls low.
7. **Optimise while authoring.** Mesh detail only near the camera (e.g. the first rows of a forest); move the rest into the layer C render. Use fewer, larger foliage cards. Report polygon counts per collection after every build and compare them with the budget. Put dense mesh only where it shows (e.g. a fine grid around a burnt hole, coarse elsewhere): a uniform fine grid can triple a roof's cost for no visible gain.
8. **Preview what the engine gets.** Exclude backdrop-only collections from the view layer and show the rendered backdrop on a card at the engine's position and size. The export script re-includes them only while rendering. Mirror engine-side light settings in the scene.
9. **Verify visually after every step.** Render from the gameplay camera, a close-up of each set piece and an interior cutaway, and compare with the reference. Fix before reporting. Render from temporary cameras rather than the viewport (the owner may be navigating it). Place a capsule the size of the player's collider wherever characters walk under something. Known traps: EEVEE world volumes can black out the frame; untextured materials render white.
10. **Approval gate.** Show the renders and get the owner's approval before exporting.
11. **Export.** One FBX per collection (`apply_scale_options=FBX_SCALE_UNITS`, `axis_forward=-Z`, `axis_up=Y`, `bake_space_transform=True`). Recentre destructible pivots to their base before exporting. Save the textures used next to the exports, because add-on images are packed and FBX `path_mode=COPY` does not copy them. Render the backdrop card with `film_transparent`. Use `path_mode=AUTO`: `COPY` writes stray `.fbm` texture folders next to each FBX. After exporting, save a compressed `.blend` snapshot (`save_as_mainfile(copy=True)`); the scripts stay the source of truth.
12. **Decals and signs.** Generate them as textures: derive from the owner's reference photo when given (paint = darker than its local background, keeping stroke texture and drips), and render text with a font that has the required glyphs (e.g. Yu Gothic for kanji).
    - **Language of the setting.** Signs are written as people in that place would write them (出口 in a Kyoto dojo, not "EXIT"). No English unless the setting uses it.
    - **Reading direction.** Map decal UVs from the viewer's side of the panel: a panel on a wall facing -X is seen with +Y running right-to-left, so its U axis runs the other way. Mirrored text often looks right glyph by glyph (出 and 口 are symmetric) and only the order gives it away.
    - **Fix at the UV source, not in the engine.** Do not flip the texture's tiling in the engine. Before exporting, check the sign in a Blender render from the player's position with the real texture applied.
13. **Commit** the scripts, exports (via LFS), reference renders and decals, one step per commit. Record the layer contract for the engine skill.

## Outputs
- `build_scene.py` (+ modules), `export_*.py`, `save_textures.py`, decal scripts
- one FBX per collection, textures, transparent backdrop render, decal textures
- reference renders (gameplay camera, close-ups, interior cutaway)
- layer contract: collection names, destructible objects, walkable meshes, cutaway wall, decal slots, polygon counts

## Quality Bar
- the scene rebuilds from scripts with one command, and exports import with zero per-asset fixes
- materials and construction match the setting (no anachronistic or foreign materials)
- the layout respects the camera and genre: reachable entrances, readable combat space, nothing busy behind fighters
- polygon budgets met per layer; every destructible is a separate object with a base pivot; no n-gons on props
- reviewed against the reference from the gameplay camera before handing over

## Common Failure Modes
- inventing materials or details the reference contradicts (brick or slate in a timber building)
- one texture mapped across a whole multi-plane object (roof tiles running the wrong way on some slopes)
- layout that ignores the camera: entrances facing the camera in a side-scroller, pillars blocking the doorway
- rotating a finished building into place and exposing faces that were never built
- procedural shader variation that disappears on FBX export
- a dense mesh forest everywhere instead of a near band plus a rendered backdrop
- reporting without rendering: issues found by the owner that one review render would have shown
- single-sided open containers (vases, pots, barrels) that look sliced in half from a raised camera
- signs mirrored by their UVs or written in a language foreign to the setting
- fixing a visual problem in the engine instead of the build scripts, so Blender and the engine drift apart
- judging cost from the whole Blender scene: backdrop-only collections never reach the engine, so compare budgets with the exported files
- clearances checked by eye: a porch beam lower than the character's collision capsule
- exporting before the owner has approved the review renders

## Related Agents
- 3d-environment-artist
- technical-artist
- level-designer
- performance-reviewer

## Related Commands
- environment-build
- art-3d-pass
- perf-budget

## Related Skills
- 3d-asset-pipeline
- materials-shading-pipeline
- lighting-lod-pipeline
- generated-raster-asset-pipeline
- unity-environment-assembly

## Notes
- Engine-neutral authoring. Engine import and scene assembly are covered by the engine skill (`unity-environment-assembly` for Unity).
- Keep the build scripts in the game project (e.g. `Tools/Blender/<level>/`) so environments evolve with the code that uses them.
- Poly Haven assets are CC0; record which ones a level uses in the build script docstring.
