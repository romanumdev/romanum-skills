# Reference research and biomechanics

## 1. Hard gate: never guess motion from scratch

Improvising physical actions from abstract math ("swing arm 90 degrees, bounce legs a bit") reliably produces weightless, anatomically wrong motion—such as turning a two-handed heavy tool swing into a one-handed flail, sliding feet wildly across the ground, or using symmetric sine waves with no sense of impact.

Before keying any action in Luau or Blender, complete these two steps:

1. **Pick a real-world or captured reference.** If the user did not supply a clip or physical description, actively search for real biomechanics first:
   - *Trade & sport slow-motion keywords:* e.g. `"sledgehammer swing biomechanics slow motion"`, `"geologist pickaxe form"`, `"woodchopping kinetic chain"`, `"longsword overhead cut footwork"`, `"bow draw anchor point biomechanics"`.
   - *Open reference & motion-capture sources:* Mixamo previews, CMU Motion Capture Database, Blender Studio open character clips, or verified real-world instructional footage.
2. **Record a short 5-point biomechanical contract before writing code or poses:**
   - **Grip & hand ownership:** One-handed or two-handed? Dominant anchor hand vs guide/choke hand? Where does the tool rest at peak load?
   - **Stance & foot plant (anti-foot-skate rule):** Which foot leads and which braces? Does the action keep feet firmly planted or take a deliberate step? Never invent wild foot choreography when real form keeps the feet planted.
   - **Kinetic chain & arc plane:** Ground force → hip/torso coil → shoulder load → fast accelerating strike arc → follow-through. Real power starts in the hips and torso, not isolated arms.
   - **Timing asymmetry, impact & wear:** Anticipation coils slower than the downward strike; impact has crisp deceleration/recoil; sustained repetition can add believable progressive fatigue.
   - **Interruption & prop exit:** Moving, cancelling, or respawning mid-loop must immediately restore neutral joints and cleanly stow/hide held props—never leave a tool hanging in front of the chest waiting to fade out.

## 2. Case study: grounded two-handed heavy tool swing (pickaxe / axe / sledgehammer)

A common mistake when animating mining or chopping is treating it like a one-handed sword swipe or adding sideways foot steps on every swing. Real two-handed pickaxe/sledgehammer biomechanics work differently:

- **Planted asymmetrical stance:** Feet stay planted slightly wider than shoulder-width—typically one lead foot slightly forward and angled out to brace, and the rear foot anchored back. **Feet barely move between swings**; weight shifts back-to-front through the hips and slight torso dip rather than shuffling the legs.
- **Two-handed over-shoulder load:** Pull the pickaxe back behind the dominant shoulder. On the load, the dominant arm curls tightly (bicep curl behind the shoulder) while the off-hand crosses the upper chest/collar ("choke" grip across the neck/chest line) holding the haft.
- **Full downward arc & side-to-side alternation:** Unwind the torso and drive both arms all the way down through the arc into contact. To alternate sides realistically (right-shoulder heave → left-shoulder heave), shift and rotate the upper torso slightly toward the opposite side and mirror the over-shoulder load **without needing to shuffle or dance the feet**.
- **R6 two-handed prop ownership:** Because an R6 arm is a single rigid part with no elbow joint, welding a two-handed tool only to the right hand causes the off-hand to detach and float off the haft mid-swing. Anchor/weld the tool grip cleanly relative to `Torso` (or an authoritative solved pivot) and pose both shoulders in lockstep against the haft so both hands stay locked on the handle throughout the full arc.
- **Believable progressive fatigue (for long loops):** Over sustained mining (e.g. 12–35+ consecutive swings), gradually slow the swing cadence (`~1.0× → 1.32×`), deepen the torso heave dip slightly, and allow only a **tiny grounded horizontal boot micro-slip and re-brace** (`Y = 0`, ~0.15–0.20 studs max—never lifting or kicking feet wildly), recovering smoothly on rest.
- **Instant clean exit:** Stopping the hold, walking away, or respawning must immediately drop/hide the active tool rig so it never lingers frozen across the chest.

## 3. Synchronous motion-to-VFX and rig fidelity

Lessons distilled from frame-by-frame motion and VFX studies across R6 clips and Blender exports:

- **Judge silhouettes from the real gameplay follow camera:** Compute the camera's actual offset and render review stills from there. A two-handed strike swung dead-square away from an over-the-shoulder camera hides behind the character's torso; angling the chest slightly toward the camera side keeps both weapon and arc readable.
- **Separate actor joint tracks from world floor-travel tracks:** Native clips often drive body articulation around a level root while a separate floor track drives lateral steps and lunges. Review both together before timing an effect, and scale horizontal travel cleanly from a defined release sample when adapting to tighter spaces.
- **Preserve explicit prop datums across mirroring and swapping:** Align blades, handles, and scabbards against explicit grip and tip/mouth datums (checking wrist-to-shaft clearance across the whole clip) and keep the tool's length axis consistent when mirroring left/right handedness.
- **Sample fast sweeps at sub-frame resolution:** Whole-frame bakes can miss fast blade/tool arcs by more than a stud near peak velocity. Sample evaluated poses at quarter-frame intervals when reviewing fast sweeps or placing contact VFX, and check for single-frame limb snaps or solver flips.
- **Match `C1` pose offsets against actual rig rest offsets:** When importing tracks that store replacement `C1` values (such as Moon Animator saves), convert each key via `savedC1:Inverse() * restC1` against the target rig's rest `C1` before applying it as a Roblox `Pose`, and verify floor clearance on contact frames.
- **Keep paired actors on one clock:** When an attacker triggers a receiver's recoil or launch, measure the offset between the lead's peak acceleration and the receiver's first reaction (often ~2 frames at 60 fps) and drive both tracks from the same shared timeline so action and reaction read as one event.
