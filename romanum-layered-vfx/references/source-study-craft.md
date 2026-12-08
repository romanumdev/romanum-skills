# Source-study craft and Roblox playback findings

Portable lessons distilled from frame-by-frame studies across 22 open-source Roblox and Blender VFX/motion packages (91,681 captured frames and 848 indexed atlas cells) covering fire spells, blade slashes, water surges, explosions, lightning, mesh flipbooks, painted atlases, reactive debris, and actor-coupled hits.

Use this guide whenever adapting an open-source reference, authoring a new ability effect from scratch, or diagnosing why an effect reads well in an editor preview yet fails in live gameplay.

## 1. Study the source on real frames before touching parameters

1. **Confirm provenance and runtime first.** Record the source archive, licence, and any bundled renderer or plugin dependencies. Model files often store dormant templates (`Rate = 0`, attribute-driven `EmitCount` or tags); inspect tags, attributes, and scripts before attributing motion to a Roblox class.
2. **Capture normal speed from two cameras.** Record from the real gameplay follow camera and an oblique/side angle at fixed lighting, world scale, and playback rate. Export frames with original timestamps rather than relying on low-fps contact sheets—brief 50 ms accent flashes drop completely out of 4 fps grids.
3. **Compare against both light and dark backgrounds.** Bright additive flares that read vividly in a dark preview room often vanish over pale stone or sunlit terrain, while dark smoke silhouettes disappear against a night sky. Test every palette on both light and dark surfaces and verify portrait/narrow viewports if the game supports them.
4. **Run ablation takes.** When several layers seem to draw the same shape, disable one group at a time at matching beats. Run a paired take without screen colour-grading or heavy Bloom so you can prove the world-space silhouette carries contact on its own.

## 2. Core visual craft principles verified across studies

- **Separate what travels with the core from what stays behind.** Lock the tightest, brightest focal core onto the moving carrier, and let softer wakes, curls, and chipped fragments remain in world space where emitted. On impact, keep the centre crisp and use the expanding rim, falling shards, or ground mark to show where energy dissipated.
- **Give layers genuinely staggered lifetimes.** An entire burst can fire on frame 0 and still read as a multi-beat sequence when layers use distinct lifetime, size, and `ZOffset` budgets. As a measured starting point for a sharp contact burst:
  - Contact focal spark: `~0.05–0.10 s`, high camera `ZOffset`, tight silhouette.
  - Secondary rear flare / ring: `~0.40–0.55 s`, negative or neutral `ZOffset`, softer falloff.
  - Tumbling fragments / flecks: `~0.60–1.00 s`, shrinking size curves and varied spin speeds.
- **Never ship programmer-art geometry stand-ins as final VFX.** Flat rings assembled from Neon blocks, bare floating spheres, or a default `Highlight` outline slapped on a character read as unfinished debug shapes. Use authored alpha-masked particle textures, shaped Blender meshes, or textured `Beam`/`Trail` ribbons with designed negative space.
- **Guard brightness and glare.** Isolate the longest-lived glow, lens flare, or `PointLight` whenever an effect blows out to white. Scale light range and intensity separately from particle scale, and keep surface marks grounded with real alpha coverage instead of relying on pure additive glow over pale floors.

## 3. Flipbook, atlas, and mesh-sequence craft

- **Hold the opening beat, then break the silhouette.** Effective hand-drawn 4×4 and 8×8 atlases often repeat cells 1–2 so the eye locks onto the focal point, expand the silhouette while thinning opacity across mid-cells, and break the outer rim into irregular low-alpha flecks at the tail. Do not add a second bright flash while the paint is dissolving—it hides the progression.
- **Preserve cell centres and blank pauses.** Inspect individual frames of every flipbook before scaling or fading. Keep authored tile centres (even when a stroke shifts off-centre within its cell) and preserve intentional transparent pause cells and loop wrap seams.
- **Verify flipbook mode in a live render.** A studio compatibility note does not prove a grid is animating. Test one stationary emitted particle side-by-side in `GridNxN` vs `None` to confirm single-cell animation and check for edge-on cells (such as tumbling shards that nearly vanish mid-cycle).
- **Paint a steady leading edge on travelling loops.** For mesh flipbooks and travelling crescents, keep the front silhouette crisp and consistent while interior filaments churn, tapering the wake into broken irregular strokes. Vary mesh cross-section and check with Bloom both on and off.
- **Local `EditableImage` buffers on particles.** In Studio probes, `ParticleEmitter.TextureContent` accepted editable content handles without drawing visible pixels, whereas converting the buffer to local opaque content via `AssetService:CreateDataModelContentAsync` rendered every frame cleanly. Always verify an actual emitted frame before treating an API assignment as working.

## 4. Verified Roblox engine & runtime pitfalls

| Pitfall observed in live captures | Practical fix |
| --- | --- |
| **Cold first-cast miss:** Even after `ContentProvider:PreloadAsync` reports `Success`, a fresh client can skip a 50 ms opening flash or delay emission by ~0.24 s. | Initialise the renderer and stage/mount the actual carrier (hidden/dormant) during scene setup for time-critical opening cues, then trigger single-use release on the exact beat. |
| **Shared-scene cancellation leaks:** Third-party renderers or shared effect folders cause cancelling cast A to destroy concurrent cast B. | Give every cast its own isolated render folder and cast token; verify concurrent overlap by cancelling one of two live casts mid-flight. |
| **`Beam` texture orientation:** Roblox lays texture width *across* the beam and texture height *along* `TextureLength`. | Test any new beam texture on a simple `12 × 20` stud fixture before wiring it into an ability; rotate 90° if bands run sideways. |
| **`SurfaceGui` distance cutoff:** World-space `SurfaceGui` cards stop rendering past roughly 800 studs regardless of `MaxDistance`. | For distant sky/portal vistas, either use `BillboardGui`/meshes or place a scaled proxy nearer along the view ray and sweep the full camera rail. |
| **Legacy/community runtime quirks:** Community modules can require numeric `EmitCount = 0` for duration-only emitters, overwrite scale during spin loops, read legacy `Main.Size`/`Main.Squash` values, or treat `Beam` widths as absolute studs. | Measure live emitted sizes and travel distances in a running client after scaling—never assume scaling a parent model scales every child attribute. |
| **Ground decal clipping & `Highlight` occlusion:** Flat ground decals clip on slopes or flatten into white horizon lines at grazing camera angles; `Highlight` layers interact unpredictably with nearby scenery. | Lift floor cards with measured terrain clearance, test from the lowest gameplay camera, and isolate any `Highlight` pass against cluttered walls before shipping. |
| **Client join bloat from dormant study libraries:** Keeping large collections of unused VFX study templates in `ReplicatedStorage` downloads megabytes to every joining player. | Keep unpicked study prefabs in `ServerStorage` and move only active game effects into `ReplicatedStorage`. |
