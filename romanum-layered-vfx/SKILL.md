---
name: romanum-layered-vfx
description: Design, build, or review readable layered Roblox ability VFX and reward reveals from a visual reference, including timed volumetric shapes, Blender mesh-and-texture layers, reusable alpha-texture/card bursts and two-stage charge-and-detonate ultimates. Use for Romanum VFX work and source-fidelity review; excludes general water rendering and unrelated app work.
license: "Romanum Source-Available License 1.0; see LICENSE or https://github.com/romanumdev/Romanum/blob/main/LICENSE. Commercial project outputs are permitted."
---

# Romanum layered VFX

Turn a visual reference into a readable, timed, maintainable Roblox effect. This skill covers doranto's cyan/pink choreography, 85xvii's image-led blackhole burst, a two-stage void singularity ultimate, two supplementary lightning references, and construction lessons for a chest opening and sword slash. The showcase clips establish visible behavior without proving a production method or asset count; the construction lessons separately record the steps they explicitly teach. Preserve the selected reference's sequence and shape hierarchy before adding detail.

## Load the relevant references

- For this source or a similar multi-stage ability, read [source-evidence.md](references/source-evidence.md). It distinguishes observed pixels, creator claims, and interpretation.
- For 85xvii's ring/star/radial burst or a small reusable image vocabulary, read [image-layer-reference.md](references/image-layer-reference.md). It contains observed samples, alpha-card reconstruction options, orientation/masking tradeoffs, and its own render gate. Do not impose doranto's dome/debris sequence on this mode.
- For John's staged electrical AoE or icydxmon's sustained column, read [lightning-references.md](references/lightning-references.md). Keep their distinct sequences; the sustained clip does not show windup or recovery.
- For a signature ultimate that charges on the caster, then forms a held singularity at a target point and detonates across the ground, read [void-singularity-ultimate.md](references/void-singularity-ultimate.md). Keep its two locations, the hold and the whiteout beat.
- For the layered treasure chest lesson, read [layered-chest-opening.md](references/layered-chest-opening.md). It separates the seven-step build order from overlapping playback and preserves the explicitly taught camera shake.
- For constructing a sword slash from the blade swing, read [sword-slash-mesh-mask.md](references/sword-slash-mesh-mask.md). It preserves the taught arc/mesh, spatial tail fade and moving-mask sequence, with Roblox adaptation kept separate.
- For frame-by-frame source-study craft, flipbook/atlas rules, cold-start staging and Roblox engine pitfalls verified across 22 open-source studies, read [source-study-craft.md](references/source-study-craft.md).
- For building a non-identifiable reusable VFX primitive pack (and adapting open-source cross-engine libraries such as CC0 particle/noise packs, Riot shape/value principles and Unity/Godot techniques to Roblox), read [reusable-vfx-libraries.md](references/reusable-vfx-libraries.md).
- When the primary silhouette needs authored geometry (slash arcs, wave rings, vortices, splashes), read [mesh-texture-pipeline.md](references/mesh-texture-pipeline.md) for Blender meshes, UV layout, alpha textures, mesh flipbooks and the supported ways to make a mesh appear to flow.
- For implementation, read [roblox-recipes.md](references/roblox-recipes.md). It contains verified API choices, implementation tradeoffs, and a tunable timeline.
- Before declaring an effect ready, use [render-review.md](references/render-review.md).
- Use [effect-brief.md](references/effect-brief.md) to record a new effect's contract and handoff.

## 1. Establish the effect contract

Inspect the existing VFX architecture, camera, ability animation, gameplay timing, asset permissions, and device target. Reuse the project's lifecycle, quality tiers, pooling, and event interfaces. Do not replace combat logic or camera ownership to make a showcase work.

Decide the intended reading: who initiates, where energy travels, where impact happens, what radius is gameplay-relevant, and when control returns. Keep visual extent and gameplay hitbox distinct and documented. Cosmetic debris does not destroy the map or deal damage.

For a new reference, inspect the actual sequence rather than its caption or thumbnail. Record representative timestamps, visible forms, motion, scale relative to an avatar, and recovery. Mark each claim as Observed, Inferred, or Proposed. A bright glow does not prove BloomEffect; a curved streak does not prove Trail; a video does not reveal the generating model, prompt, mesh source, or plugin. Do not invent audio if it was not heard.

## 2. Lock the reference fingerprint

For the doranto example, the recognisable fingerprint is:

1. A small weapon/arm-led cue grows into several curved cyan/pink forward paths
2. A sudden oversized impact establishes a broad ground-rooted luminous dome
3. Rotating bands retain dark gaps, with long tapered ribbons and dark block debris breaking its edge
4. The dome contracts strongly into a compact core
5. A second, sharper release adds vertical/jagged accents and larger debris, then flattens into low crescents
6. Energy disappears before the last debris settles and clears

The contraction and second release are structural, not optional filler. Do not reduce this reference to an expanding neon sphere or an undifferentiated sparkle cloud. A different requested effect may use a different sequence; do not force every ability into this one.

Create a simple silhouette blockout and a phase chart first. Define what must survive at thumbnail size and with all secondary particles disabled. Set hue, value, scale, and timing after the shape reads. The source's approximate palette is near-white/cyan energy, pink-violet rim and accents, and dark neutral debris. These are roles, not mandatory colors for every Romanum ability.

## 3. Build by visual responsibility

Keep each layer independently toggleable:

- Intent: animation-synchronised weapon cue and directional paths
- Primary mass: broken dome bands or arc meshes with designed negative space
- Ground contact: low rim and expanding/flattening crescents
- Secondary motion: a few tapered flying ribbons and jagged accent paths
- Physical consequence: bounded cosmetic debris with deliberate size and trajectories
- Fine detail: small spark/shard bursts
- Response: controlled local light; optional restrained camera response only when requested or appropriate to the established project

Use a Trail for a history of moving attachments, a Beam for a presently defined curve, a mesh for a designed volumetric silhouette, and particles for fine transient detail. Avoid making every layer a particle emitter, and never ship flat rings made of Neon blocks, bare spheres, or a default `Highlight` outline as final ability VFX. Imported assets need verified ownership/permission; never guess asset IDs or extract and republish the creator's assets. Prefer anonymous, monochrome building-block primitives transformed across at least three visual axes (see [reusable-vfx-libraries.md](references/reusable-vfx-libraries.md)) over copying recognisable signature effects raw.

For an image-led effect, a few authored alpha motifs can carry the primary silhouette through reuse, tint, scale, rotation and staggered lifetimes. Choose camera-facing particles/BillboardGui or world-oriented SurfaceGui cards deliberately; they have different depth and edge-on behavior. Preserve transparent holes and negative space. A small texture count does not guarantee low overdraw. Use the image reference's API mapping and render checks rather than assuming the source used these objects.

Implement one cancellable elapsed-time timeline. Do not let independently delayed coroutines drift apart or create a frame loop per particle. Use deterministic seeds for repeatable reviews. Preserve the authored collapse/release timing at low frame rate; skip expired accents when entering late rather than replaying them all at once.

For reusable character/effect sounds or missing/placeholder cues, read [stable audio cues](references/audio-cues.md). Asset/load identity, actual listening and lifecycle cleanup are separate acceptance checks.

## 4. Match the render, then optimise

Run in a scoped test scene with a reference-size avatar and reproducible camera. Review the actual rendered clip at normal speed and paused at each phase boundary. Compare source and result for shape, value hierarchy, timing, causal direction, avatar scale, and residue. Code completion, object existence, and a static screenshot do not establish visual fidelity.

If rendering is unavailable, deliver the proposed design/code and identify runtime render review as pending. Do not claim visual verification. Obtain authorised environment access through the surrounding workflow; this skill does not grant it.

Then test in representative gameplay lighting, close/oblique cameras, low/high quality, and actual target hardware where available. Mobile fidelity means retaining the main silhouette and phase transitions while dropping small accents, large overlapping transparent coverage, excess debris, and optional post-processing. Profile before increasing counts.

## 5. Complete the lifecycle and handoff

Every cast owns its root, connections, tweens, timed tasks, transient lights, and any camera contribution. Cleanup must be safe on natural finish, cancellation, caster removal, missing assets, and errors. Pooled instances must be reset; Trail:Clear() and ParticleEmitter:Clear() remove old history. Cancel delayed callbacks or guard them with a cast token before reuse. Do not return a pooled object while a live tween/task can still modify it.

Deliver the brief, phase timeline, layer map, asset manifest, scoped code changes when requested, rendered comparison, device/performance measurements, cleanup tests, and known gaps. Distinguish observed source behavior from proposed implementation and actually tested behavior. Apply the user's current permissions before installation, publication, or deployment; a reusable skill is not approval for those actions.

## Lessons

- `ParticleEmitter.Brightness` and `Trail.Brightness` accept values from `0` to `1` and dim particles or trail segments already drawn. Fade a glowing mote by animating its host part's `Transparency` together with `Brightness`, but lower a shedding emitter's `Rate` while holding `Brightness` steady so previously shed specks finish their lifetimes naturally.
- Pure additive (`LightEmission = 1`) bright hues over pale stone or marble wash out into milky glare. Give ground marks and decals settling on bright surfaces explicit alpha surface coverage, and reserve additive blending for airborne glow layers.
- Effects sized in a close showcase capture often shrink to faint specks at gameplay camera distance. Judge every first pass in live Play at the real gameplay camera before tuning scale (for example, ground hits and projectile rings frequently need 1.8x–2x scale-up from showcase sizing to read cleanly).
- In cinematics, keep crowds and small props clear of giant portals or colossal effects, and make whatever emerges clearly huge relative to human figures (such as a hand gripping the portal rim); placing small figures right beside a giant effect makes it read small.
- Stretched static flame meshes read as stiff white candles at combat scale. Use upright camera-facing cards driven by a flame flipbook sheet (with per-card frame offsets so one material serves the whole line) for fire walls, an oriented ember-comet sprite along projectile paths, and separate burst + smoke flipbooks for impacts.
- When porting a specific piece of a reference effect, copy only the layers explicitly selected and check which children are actually `Enabled = true` in Edit view (packs frequently contain disabled beams, trails, or root bursts). Preserve source colours unless a recolour was requested, and trim any lingering layer that outlives the strike.
- A Roblox `Beam` maps texture width across the beam and texture height along its length (`TextureLength` repeats height). Painting longitudinal fibres horizontally causes sideways stripes across the beam; verify every new beam texture on a simple `12 x 20` stud test beam before building with it.
- When a layered kit effect replaces a native fallback, check whether particles actually emitted rather than trusting a returned handle—particle budgets can admit a rig that draws nothing. When fixing duplicate VFX flashes, trace a single confirmed contact through every client and combat listener to eliminate double triggers.
- Avoid drawing spell charge-ups as world-sized opaque `BillboardGui` glow discs with bright `PointLight`s—from behind a casting line they stack into an opaque neon wall. Use thin-line rune/magic-circle alpha textures on clear air, cap screen-space size on close shots, and keep local light restrained.
- Studio Play stops rendering `SurfaceGui` cards past roughly `800` studs from the camera regardless of `MaxDistance` (including `0`), causing distant painted portals or backdrops to vanish mid-shot. Place distant cards closer along the same camera ray scaled proportionally to cover identical pixels, keep foreground elements nearer still, and sweep the entire camera rail to catch cutoff frames.
- When reusing gameplay spell effects inside a wide cinematic, borrow the flight and impact layers but skip gameplay-only launch bursts (muzzle halos, release shock rings, cast flashes) that blow up into oversized rings at battle scale; inspect frames immediately before and after launch.
- Make projectiles readable through pose and trajectory rather than bulky decorative add-ons that distort their silhouette. From a behind-the-shoulder camera, anything thrown straight forward is seen end-on; hold the projectile slightly side-on (yawed across the view and tipped up) and fly it tangent to an arc, comparing a still against the approved base asset before delivery.
- A combo melee swing circles the body, so sampling weapon velocity `0.05 s` before impact can point backward behind the shoulder and spawn a slash reversed behind the character. Fire the swing effect just after hit confirmation, sample tip direction across a window centred on the hit, anchor at the sample nearest contact, and verify by logging the slash chord dot product against the weapon tip path at 40+ fps (target near `+1` on every combo step).
- Three common sources of hard clipping edges in dark scenes: (1) additive-style black-background sprites placed on a `BillboardGui` render as opaque black squares; (2) oversized dust puffs spawned flush on terrain get sliced flat by the ground (use smaller puffs with camera-facing `ZOffset`); (3) bright ground crack decals flatten into harsh white horizon lines at grazing camera angles. Verify real alpha channels before using any texture on a card and inspect ground decals from the lowest gameplay/cutscene camera.
- Avoid building ground cracks or shockwave fronts out of bare Neon `Beam` lines—they read as flat and artificial. Use authored crack decals/textures on the ground paired with evenly distributed dust, debris, and accent spark emitters around the expanding front.
- Never share identical audio packs across basic and upgraded spell tiers. Lighter casts should use lighter impact/whoosh layers, and heavy debris audio (rock thuds, earth cracks) should only play when the visual effect actually throws physical debris.
- Keeping large folders of unpicked study or prototype VFX inside `ReplicatedStorage` forces every joining player to download them even if unused. Store unpicked studies in `ServerStorage` and move only active production assets into `ReplicatedStorage`.
