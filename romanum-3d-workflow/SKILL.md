---
name: romanum-3d-workflow
description: Create or refine Roblox-ready 3D assets in Blender from coherent object references, blockouts and materials, then compare actual model renders with the selected design. Use for props, meshes and reference-based modelling; written briefs remain plans when modelling tools are unavailable.
license: "Romanum Source-Available License 1.0; see LICENSE or https://github.com/romanumdev/Romanum/blob/main/LICENSE. Commercial project outputs are permitted."
---

# Roblox 3D and Blender workflow

Start with the asset's role, approved design, target scale, visible views and project constraints. Inspect supplied references and any existing model before changing it. Preserve the project's art direction and editability; save a separate working version when revising existing work.

## Establish one coherent object

Choose enough views to resolve the shape. Front, back, side and three-quarter views are useful for complex or asymmetric objects; add the opposite side or top when needed. A simple symmetric prop with clear dimensions may need only one or two references. Reuse supplied views first; additional reference generation needs available tools and an authorised budget, not a mandatory four-image purchase.

Record reference paths/version, view labels, proportions, feature positions/counts and materials. Additional views must depict that same object, with only the camera changing. Generated unseen surfaces are proposed design, not evidence of the original. Before detailed geometry, reconcile conflicting proportions, handedness, features or materials against the approved source; correct a drifting view or seek a decision when the disagreement changes the design. Do not average incompatible views into a new object. Read [reference-to-model checks](references/reference-to-model.md) for ambiguous or multi-view work.

Mark unresolved surfaces explicitly. Use symmetry or plain continuation only when supported by the brief/references, and disclose the assumption. Keep disputed features pending with a reversible plain blockout; do not invent unseen vents, ornaments or mechanisms. Unresolved surfaces prevent a claim of complete faithful reproduction; a labelled partial model can still be delivered. When original design is delegated, record the chosen design and keep it consistent across views.

## Build, render and compare

Check a blockout's dimensions, landmarks and silhouette against the set before detail. Then refine geometry and materials while preserving the selected design. Use the project's actual mesh/texture budgets and export requirements rather than invented universal targets. Read [Blender delivery](references/blender-delivery.md) when editing or exporting a model. For the stud style, read [stud style on rounded shapes](references/stud-style.md): keep the model's smooth, rounded shapes and apply studs only as a surface texture, never as blocky or stud-built geometry.

Render from cameras corresponding to the references at comparable scale. Open and inspect the actual render files: compare silhouette, proportions, feature placement/count, handedness, material boundaries and finish across the relevant views. A pleasing three-quarter view alone does not verify the back. Correct mismatches and re-render affected views. A saved .blend, successful script or export does not prove visual fidelity. If rendering or inspection is unavailable, report that check as pending.

## Preserve quality when delegating

Keep any explicitly selected model. For quality-critical reference interpretation, geometry, composition and materials, inherit the parent model by default; do not silently switch these tasks to a cheaper or lower-capability model. Use a stronger model only when available and authorised; otherwise continue with the current model. This is a workflow preference, not a universal benchmark ranking, and model generation numbers alone do not establish task quality.

Mechanical extraction, file conversion or validation can be delegated separately when appropriate. Supply the actual sources and check the returned outputs against them. If conversion can change geometry, normals, UVs or materials, perform the corresponding geometry and render checks; conversion success alone is insufficient. The main agent remains responsible for the assembled model and final visual comparison.

## Tools, permissions and handoff

Inspect the session's actual Blender/modelling/rendering capabilities; this guide does not install or connect them. When tools are unavailable, deliver a precise plan or script and identify unexecuted steps. Paid generation, installations, uploads, live Studio changes and publishing need their applicable authorisation. Do not invent asset IDs or claim a model was applied or tested from a static export.

Deliver the editable source, authorised exports and actual render paths, with scale/orientation, reference version, design decisions, unresolved areas and completed/pending checks. Retain those files and reopen the relevant images after compaction or handoff.

For pets or companions with required motion, held/world presentation or signature effects/audio, read [pet delivery](references/pet-delivery.md). Preserve the approved identity and scale across the required states, and verify actual in-game playback rather than accepting a static model or animation file as a complete delivery.

## Lessons

- A single Blender still render can succeed with EEVEE's default shadow pool while a full animation sequence overflows it (e.g., 2,141 pages requested against 2,048 available) and only logs the error at shutdown. Always read console output all the way through shutdown and size the shadow pool for the full sequence (1,024 MB is a safe working baseline for heavy shots).
- Creatures or hero props assembled from visibly separate primitives (sphere heads, cylinder limbs, cone claws) read as placeholders. Block out with primitives if helpful, then fuse and reshape them into a unified sculpted surface with deliberate silhouettes before review, and confirm concept options first for new designs.
- For cracked stone or lava-plate creatures, chiselling grooves into one continuous surface reads like animal spots rather than stacked stone. Instead, split the shell into Voronoi cells, flatten and inset each cell into an independent block, extrude outward over a dark glowing core, and keep gaps narrow (roughly one-eighth of a block width); give fine parts (claws, jaw, teeth) clean flat facets.
- Placing an unattenuated point light a few metres from a dark sculpted model washes out its dark materials (for example, a bright glow 6 m away can bleach charred stone into pale sandstone). Keep model-facing lights close to look-dev irradiance (`power / (4 * pi * distance^2)`, roughly 2–15 W/m² for dark surfaces), and place accent glow lights on the ground plane in front of the subject instead.
- Check the Roblox Studio triangle budget on the first export rather than the last. A full sculpt can easily exceed 250,000 triangles; using coarser metaball/remesh resolution (2.2x–3.5x), fewer radial rings (e.g., 4 instead of 7), and a ~5° planar dissolve preserves the silhouette within manageable budgets (55k–86k total across parts, largest single piece well under Roblox's per-mesh cap). Always render the actual exported mesh so review stills match what Studio receives.
- Under Blender's Standard view transform, high-intensity emission colours clip per channel—violet energy shifts pink-white once red exceeds 1.0. Keep secondary channels well below the dominant channel (e.g., `#7f5cff` at strength 3 stays violet) and drive the halo via compositor bloom: in Blender 5.1+, attach a `CompositorNodeTree` on `scene.compositing_node_group` with Render Layers -> Glare (`Type = 'Bloom'`, configured via input sockets) -> Group Output, and disable `scene.render.use_compositing` for silhouette passes.
- To match a concept angle that shows a creature's belly while presenting its head in side profile, roll the lower neck a quarter-turn where the chest conceals the twist and pitch the head ~90° off the neck. Yawing the neck alone keeps the head in the picture plane and exposes only its underside.
- Full-figure wide renders hide critical surface faults. Render dedicated close-ups of the head, torso/neck joints, and tail from the concept camera using a longer focal length on every pass to catch lumpy silhouettes, ragged plates, or awkward ventral seams early.
- A creature's head can look clean in rest pose and still disappear inside its shoulders during an action pose (such as a roar tipping the head back 30°–36° over a leaning chest from low cameras). Keep the face clearly proud of the chest volume and render the head from the target camera angles at extreme tilt poses before export.
- Inserting an uploaded FBX via `insert_asset` brings it into Studio as a package carrying a `PackageLink` child, causing Play sessions to reload the published package version and silently discard Edit-side material, transparency, or `DoubleSided` overrides. Delete the `PackageLink` immediately after insertion and enforce essential runtime properties (such as texture IDs) in code as well.
- Limbs that appear detached or read like flat disks are often a camera-alignment issue as much as a modelling issue—forearms pointing straight down the lens show end-on. Measure limb bone angles relative to the camera lens in key shots before remodelling, pose elbows outward from the lens axis, overlap shoulder pauldrons cleanly into the torso shell, and export each limb squared to its own bone axis so Studio bounding boxes hug it tightly.
- Lay modular track or rail segments end-to-end along a smoothed passage centreline, tilting each segment to match the floor slope between joins. Dropping level pieces individually onto curved or sloped ground creates floating ends, sunken tails, and kinked joints; sample floor height across the piece's width too, since tunnel floors often curve upward near walls.
- Cloning a held tool whose sub-parts are held together by `WeldConstraint`s can leave sub-parts stranded at the template's world coordinates when one part is welded to the hand, because each `WeldConstraint` locks whatever offset exists when active. Replace `WeldConstraint`s with explicit `Weld`s storing the template's local offset (`C0 = Part0.CFrame:ToObjectSpace(Part1.CFrame)`), pivot the cloned model into the hand before parenting, and inspect a close-up Play capture of the tool head itself.
