# Motion recipes

The reference is a slot game's symbol showcase, *Yokai Lantern*, about 26 seconds at 30 fps. These are observations from it, and the recipe each one suggests.

The clip is small and compressed, so its curves can't be recovered exactly: times are approximate. Recipe values are proposals to tune in game.

## What each symbol did

| Symbol | Observed | Recipe |
| --- | --- | --- |
| Gold coin | Swells, then spins about the vertical axis: it narrows to a thick rim, goes edge-on and comes back face-on. Its shading follows the angle. About 0.6 s. | **Metal that turns:** 16 turn frames over 0.5 s, a swell to 1.1, and a glint as it comes face-on. |
| Fox mask | Grows by about 10–15% around its own centre, ears and trim moving with it. | **A face:** a scale pulse, plus a pose or expression swap that lasts 0.3 s longer. |
| Red mask | Lifts and grows. Its trim and tassel swing after. | **Ornament:** a pulse, then a late, damped swing on the hanging part (about ±6°). |
| Blue gem | Grows slightly. A white-cyan highlight travels across a few facets, not the whole gem. | **Jewel:** a small pulse (1.05) and a narrow glint across the highlight-only pass. |
| Green charm | Rolls in the plane through about a quarter turn, trailing tiny sparkles. | **Charm:** rotation 0 → −20° → 0, with a burst of 6–10 small sparkles in a UI layer. |
| Orange lantern | Swells and glows brighter while its tassel lags. | **Light:** a pulse, a glow layer that fades in and out (ImageTransparency 1 → 0.3 → 1), and a lagging tassel. |
| Feather | Lifts and tilts. | **Light object:** rise 4–6 px and tilt 10°, then fall back with a small overshoot. |
| Drum | Its face flashes. | **Struck object:** a quick squash (0.94) and a white flash on the face. |
| Bottle | Rocks from side to side. | **Heavy base:** rotation of ±8°, damped over 0.6 s, about its base rather than its centre. |
| Pouch | Bounces while its flower emblem lights. | **Soft object:** squash and stretch (X 1.08 and Y 0.92, then back) plus an emblem glow. |
| Flame | Swells and brightens. | **Emissive:** a 1.12 pulse, with brightness up through a glow layer. |
| Paper talisman | Its glyph fades out and redraws in pieces while the paper barely moves. | **Paper:** keep the mark as its own layer. Wipe it out and back in with a UIGradient. |
| Character cards | A card pulses for about 0.3 s while the face changes. The face change outlasts the pulse, and the other card never moves. | **Big tiles:** pulse the frame, swap the face, and hold the face 0.4 s longer. |

## Timing

- **Beat:** about 0.5–0.7 s. The next performer starts as the last settles, overlapping by 0.1 s at most.
- **Pulse:** up in 0.12–0.16 s (ease-out cubic), back by 0.5 s (ease-in-out sine). Heavier objects undershoot a little, to about 0.98.
- **Glint:** starts at the pulse's peak and crosses in 0.25–0.35 s.
- **Secondary motion:** ends 0.2–0.4 s after the pulse.
- **Idle cadence in a HUD:** one beat every 5–8 s per group, news first.

## A sampler in Luau

A sketch, not tested code. Each move is a pure function of the time since it began. It returns the icon's state and whether it has finished.

```lua
local function easeOutCubic(x: number): number
	return 1 - (1 - x) ^ 3
end

local function easeInOutSine(x: number): number
	return -(math.cos(math.pi * x) - 1) / 2
end

-- 0 at rest, `amount` at `peak` seconds, back to 0 by `length`.
local function pulse(t: number, peak: number, length: number, amount: number): number
	if t <= 0 or t >= length then
		return 0
	elseif t < peak then
		return amount * easeOutCubic(t / peak)
	end
	return amount * (1 - easeInOutSine((t - peak) / (length - peak)))
end

local Moves = {}

-- A coin: 16 turn frames across 0.5 s, a 10% swell, then a glint as it comes face-on.
function Moves.spin(t: number)
	return {
		scale = 1 + pulse(t, 0.14, 0.6, 0.1),
		frame = if t > 0 and t < 0.5 then math.floor(t / 0.5 * 16) % 16 else 0,
		glint = if t > 0.45 and t < 0.8 then (t - 0.45) / 0.35 else nil,
	}, t >= 0.8
end

-- A medal: a yaw tilt from 7 frames (0 is face-on, 6 is the widest turn), a 7% swell and a glint at the peak.
function Moves.tilt(t: number)
	return {
		scale = 1 + pulse(t, 0.14, 0.5, 0.07),
		frame = math.round(pulse(t, 0.15, 0.55, 6)),
		glint = if t > 0.15 and t < 0.5 then (t - 0.15) / 0.35 else nil,
	}, t >= 0.6
end

-- An ornament: a swell, then a late, damped swing on the hanging part.
function Moves.swing(t: number)
	local late = t - 0.1
	return {
		scale = 1 + pulse(t, 0.14, 0.5, 0.08),
		hanging = if late > 0 then 8 * math.exp(-late * 6) * math.sin(late * 18) else 0,
	}, t >= 0.9
end

return Moves
```

Apply a state to an icon's `Visual` frame and its children: `UIScale.Scale`, `Rotation`, the `ImageRectOffset` for the frame, and the glint gradient's `Offset` (from −1 to 1 as `glint` goes from 0 to 1, hidden when it's nil). One clock runs the current performer. When its move reports that it's finished, write the rest state, wait out the idle gap, and pick the next icon: news first, then round-robin, skipping hidden ones.
