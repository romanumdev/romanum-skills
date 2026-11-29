---
name: romanum-icon-motion
description: "Make a Roblox game's icons feel alive without noise. One icon at a time performs a short move that suits what it's made of (a coin spins edge-on, a gem glints, a charm rolls, a lantern swells), with hover, press and news feedback, reduced motion and the Blender passes the moves need. Use for HUD side buttons (shop, inventory, quests, rewards), menu tiles, badges and reward reveals; pair with romanum-ui-workflow for the icon art."
license: "Romanum Source-Available License 1.0; see LICENSE or https://github.com/romanumdev/Romanum/blob/main/LICENSE. Commercial project outputs are permitted."
---

# Icon motion

**Draft:** written on 29 Nov 2026 from a frame-by-frame study of one reference clip. Nobody has built from it yet; correct it when someone does.

Icons on a screen's edge are seen thousands of times. If they all bob, they become noise; if none ever moves, they read as dead. The answer is a quiet set with one performer: every few seconds a single icon does a short move that suits its material, then settles exactly where it was.

The grammar comes from a slot game's symbol showcase (*Yokai Lantern*, about 26 seconds at 30 fps). [Motion recipes](references/motion-recipes.md) lists what each symbol did, with timings, and a recipe for each kind of material. The numbers here are starting values from that study, not measured curves: tune them at full speed in the game.

## What the reference shows

These are observations from the compressed clip, at 30 fps:
- **The set idles almost still.** Only small details move, such as a blink.
- **One symbol performs at a time,** in reading order. Each beat lasts about half a second, and the next starts as the last settles.
- **Each move suits its object:**
  - The coin spins edge-on and back, so its rim and thickness show.
  - A gem's highlight crosses a few facets.
  - A charm rolls and leaves sparkles.
  - A lantern swells and glows while its tassel lags.
  - A paper charm's glyph fades out and redraws.
- **Character cards** pulse for about a third of a second while the face changes expression. The expression outlasts the pulse.
- **Neighbours never move or resize** while one performs.

## The rules

1. **Calm by default.** Only one icon in a group performs at a time. Nothing loops forever.
2. **One move per material:**
   - Metal tilts or spins, and glints.
   - Gems glint across their facets.
   - Cloth, tassels and ribbons swing late.
   - Lights and flames swell and brighten.
   - Paper redraws its mark.
   - Characters change pose or expression.
3. **Fast in, slow out.** Reach the peak in about 0.12–0.16 s: a scale of 1.06–1.12, or a tilt or yaw of 8–12°. Settle to the exact rest pose by about 0.5 s.
4. **Secondary motion outlives the pulse** by 0.2–0.4 s: the glint, the tassel, the expression. It never moves the slot.
5. **The layout never moves.** Animate an inner visual frame. The button's size, hit area, label and neighbours stay put.
6. **Turns need thickness.** A coin that spins must show its rim, so use frames rendered from a 3D model, or a ViewportFrame for a single hero icon. A flat image squashed sideways reads as paper.
7. **Motion needs a reason:**
   - An idle beat every 5–8 s for the whole group.
   - An icon with news goes first, and more often, with a pip.
   - Hover or gamepad focus lifts it, with a glint. A press gives a quick squash.
   - No idle beats during combat, cutscenes, dialogue or full-screen menus.
8. **Reduced motion.** When `GuiService.ReducedMotionEnabled` is true, swap every move for a short brightness change: no scale, turn or travel.

## Build it in Roblox

[Motion recipes](references/motion-recipes.md#a-sampler-in-luau) has a sampler sketch to start from.

1. **Give each icon this hierarchy:**
   - `Button` (ImageButton or TextButton): fixed size and hit area, never animated.
   - `Visual` (Frame with AnchorPoint 0.5, 0.5, centred, holding a `UIScale`): everything that moves.
   - `Art` (ImageLabel): the icon, or a sprite sheet stepped with `ImageRectOffset` and `ImageRectSize`.
   - `Glint` (ImageLabel): a highlight-only pass of the same icon, with a `UIGradient` whose bright band is swept by its `Offset`. The pass has alpha only where the material shines, so the sweep can't tint the background.
   - `Pip` (optional): the news dot. It sits outside `Visual`, so it doesn't scale with the beat.
2. **Write each move as a pure sampler.** It's a function of elapsed time that returns scale, rotation, frame, glint position and glow. Inject the time, so tests can sample exact moments.
3. **Drive everything from one clock.** A single RenderStepped (or Heartbeat) connection drives every icon. A scheduler picks the next performer and skips icons that are hidden or off screen. Nothing is created per beat.
4. **Pick frames by time, not by count.** Choose the sprite frame from elapsed time, so a low frame rate doesn't slow the move.
5. **Snap to rest.** After the settle, write the exact rest values: scale 1, rotation 0, frame 0, glint hidden.

## Make the art

Icons come from the game's art pipeline: [romanum-ui-workflow](../romanum-ui-workflow/SKILL.md) for 2D pieces and [romanum-3d-workflow](../romanum-3d-workflow/SKILL.md) for modelled ones. A move that turns or glints needs more than one picture, so render it from a 3D model:

- **Rest:** front view, orthographic, on a transparent film.
- **Highlight only:** the same view, frame and scale. Keep only the specular highlights, or a light swept across the model, on transparent.
- **Turn frames** (for spins and yaw tilts): the model rotated about the screen's vertical axis. For example, 16 frames for a full spin or 7 for ±12°, packed into a sheet no bigger than 1024 × 1024.

Render every pass in the same frame, so they line up pixel for pixel. Lessons from top-down orthographic icon renders:
- **Keep raised facets near 35°.** Facets steeper than about 40° mirror whatever lies beside them and go dark seen straight on. Near 35°, they catch the key light and read as a bright and a dark side.
- **Give enamel no base sheen.** A dark glossy field mirrors the sky overhead and turns grey, so use a thin clear coat over a base with no sheen of its own.
- **Inset outlines from their true shape.** Offsetting a dense outline point by point folds it near sharp corners and draws dark wedges.

## Check it

1. Put a static control icon next to the performer.
2. Capture the beat at 0, 0.10, 0.18, 0.32, 0.55 and 0.80 s, by injecting the time or capturing in Play.
3. Check that:
   - the button's bounds never change;
   - only the target moves;
   - everything is back at rest after the settle;
   - the glint stays inside the icon;
   - reduced motion still reads.
4. Test at real speed on desktop, with gamepad focus, and on a phone-sized screen. Studio runs at about 5 FPS when its window isn't focused, so check the frame rate before judging the feel.

## Lessons
