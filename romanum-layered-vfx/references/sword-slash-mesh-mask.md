# Sword slash: traced arc, mesh and moving mask

Use this lesson to construct a slash from the actual sword swing. Keep the taught construction order and the distinction between the shape, its spatial tail fade and its animated visibility.

## Source and evidence

Source: [vasilev.yegor's Instagram sword-slash construction reel](https://www.instagram.com/reel/DemlZDhNoFi/). Reviewed 19 October 2026 through source playback in the parent task's cloud browser; these notes preserve its verified five-step sequence. This is a conceptual VFX breakdown, not an engine or code tutorial. No source meshes, textures or local video are included here.

The example shows an orange capsule character swinging a white sword toward a purple capsule on a blue grid. The finished effect is a tapered white-blue crescent aligned with that swing. A target hit flash and recoil are also visible in the demonstration; they are not additional numbered construction steps.

## Taught construction order

1. **Trace the tip.** Follow the moving blade tip through its swing to establish the outer path.
2. **Make an arc.** Extend the curved region inward from that tip path, nearly to the hilt. This inward extent is explicitly shown in the lesson.
3. **Make it a mesh.** Fill the curved region with surface geometry that can carry the slash texture.
4. **Fade the tail.** Give the trailing/start portion zero alpha at its beginning and blend it into the visible slash. This is a spatial opacity gradient along the slash; it does not specify a lifetime or a fade duration.
5. **Slash × Mask.** Tile a slash texture and pan a mask along it to animate the visible sweep.

## Reusable technique

The swing establishes the silhouette before texture detail is added. The tip trace supplies the outer boundary; the inward reach toward the hilt supplies the blade's swept area. The mesh carries that shape, the tiled texture supplies its slash pattern, and the moving mask controls which part is visible during the sweep. Preserve the tail gradient as its own spatial feature when animating visibility.

Check the result against the weapon motion: the crescent should follow the observed swing, retain its taper and begin with a transparent trailing end. Use a paused view to check the gradient and a moving view to check the mask's travel. A generic crescent placed beside the sword does not establish that these relationships match.

## Roblox adaptation — separate from the source

For a Roblox version, author the swept arc in Blender from the selected sword animation, retaining the source's tip-to-near-hilt extent. Arrange UVs deliberately along the sweep so the texture and tail gradient follow that direction. This UV layout and tool choice are adaptation decisions; the reel does not supply an unwrap procedure or a Blender command sequence.

Use [the mesh and texture pipeline](mesh-texture-pipeline.md) to select a supported implementation for the moving-mask appearance. If the chosen runtime path cannot pan and combine a separate mask, evaluate prebaking the masked appearances into texture/mesh frames and showing them in sequence as an approximation. Record that substitution; do not describe it as the reel's implementation or assume a shader diagram maps directly to a native Roblox material. Do not silently replace the tip-derived textured mesh and panning mask with a generic Trail. Any such approximation needs an explicit fidelity limitation and an actual rendered comparison.

Synchronise the selected implementation with the existing sword animation and the project's cast lifecycle. Follow the shared [render review](render-review.md) and [Roblox recipes](roblox-recipes.md) for verification and cleanup. The reel teaches appearance and construction; it does not define a damage hitbox or combat timing.

## Details not supplied by the source

The verified sequence supplies no numeric timings, fade duration, UV or mask speed, texture scale, mesh segment count, engine instructions or code. Exact UV layout, easing, topology, asset provenance and audio are unverified here. Keep those fields unresolved or label project-specific choices as proposed tuning. The alpha-zero tail is the explicit source value; do not turn it into an invented lifetime setting. The tutorial's running time is not a gameplay animation preset.
