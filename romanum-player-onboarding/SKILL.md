---
name: romanum-player-onboarding
license: "Romanum Source-Available License 1.0; see LICENSE or https://github.com/romanumdev/Romanum/blob/main/LICENSE. Commercial project outputs are permitted."
description: Diagnose Roblox first-session friction and plan age-appropriate onboarding experiments from observed behaviour and authorised game analytics. Use for tutorials, early exits, first-success loops and retention hypotheses.
---

# Roblox player onboarding

Begin with the intended audience, device and the first action that demonstrates the game's appeal. Public players/visits cannot reveal tutorial completion, retention or session duration. Use authorised first-party data or explicit playtest observations; otherwise propose instrumentation without inventing a diagnosis.

## Observe before prescribing

Map entry -> control discovery -> first action -> visible reward -> next voluntary goal. Mark each step as observed, measured or assumed. Check loading/performance, navigation, control confusion and progression pacing alongside the core loop; a low average play time does not identify a single cause.

For younger or early-reading audiences, demonstrate one action at a time, use legible symbols and immediate feedback, and let the player act rather than read a wall of instructions. Test touch targets and camera behaviour on the intended device. Support audio/visual alternatives and reduced intense effects. Do not assume that more stimulation improves learning.

Prefer a short highlight, arrow or pointing cue on the actual next control or world object, with only a few words when needed. Advance when the player performs the action, then remove the cue and show its result. Keep the target usable on touch and controller; offer a brief text or audio explanation when a pointer alone would be ambiguous. Avoid several competing arrows or a tutorial that advances while the player is still confused.

Record a funnel with explicit denominators, cohort dates and event definitions. Avoid player identifiers in a design brief. Where private analytics are unavailable, ask a tester to attempt the first loop and explain what they think happens next. Report observations without generalising a handful of testers to all players.

Use the funnel to locate player drop-off. Define an observable event for each step, count each eligible player or session consistently, and state which unit is used. Show step-to-step completion and loss, plus overall completion from entry; repeated events should not inflate progression. Distinguish loading failures from exits during play and compare device and acquisition cohorts when there is enough data. Investigate a large drop through observation before assigning a cause.

## First 90 seconds, progress and next-day return

Use the first 90 seconds as a practical design target for showing the appeal and reaching a meaningful first success, not a universal retention threshold. Teach through the core play: demonstrate one action, let the player perform it, show its useful result and make the next goal understandable. Observe time to first action and first success, loading failures and exits, using the existing explicit event definitions and denominators.

For changed tutorials or early routes, read [first-loop regression checks](references/first-loop-regressions.md): preserve the earned action/reinvestment, reveal secondary systems at relevant prerequisites, inspect the longest starting route and acquired-language copy, and continue into the first independent repeat.

Inspect whether players see meaningful progress or achievement every few minutes. This is a pacing hypothesis, not a promise that a reward timer improves engagement. Test useful unlocks, visible mastery or a new decision rather than repeated empty gratification. Offer an anticipated next-day reason to return, such as expedition or building completion, without punitive streaks or FOMO. Check whether returning players understand and value the follow-up.

For each proposed change, name the funnel/cohort evidence, hypothesis, comparison window and guardrails. Keep paid-ad CTR, Home recommendation conversion and in-game onboarding/retention separate. Preserve the source's event semantics, percentage units and cohort eligibility. D1/D7 retention can be delayed or projected: compare matured, comparable cohorts and label incomplete observations; never promise improvement or assign causation from a correlation.

## Small experiments

Choose one friction point and write: changing X may improve Y because of observed Z. Name the primary metric, baseline, comparison window and a guardrail such as errors, frustration or purchase confusion. Keep simultaneous changes limited enough to interpret; compare similar traffic/device cohorts. Retention is affected by more than onboarding, so distinguish correlation from a causal test.

A successful first session teaches a satisfying action and a meaningful next choice. Voluntary return goals, forgiving recovery and optional social play are preferable to streak punishment, deceptive scarcity or repeated purchase prompts. Do not optimise young players' spending or inability to stop as a success metric.

## Source context

Action/feedback, demonstrating rather than explaining, onboarding funnels and hypothesis-led iteration are original paraphrases of a Tizzy RBLX transcript about improving game statistics. Channel: https://www.youtube.com/@TizzyRBLX12. No timestamps were included; individual video URL and publication date are unverified. Claims about particular games' revenue and universal metric causes are not adopted. Accessibility, attribution limits and fair-design constraints are Romanum guidance. Full transcripts are not distributed.

## Lessons

- A new area players cannot find or leave effectively does not exist for them. In dark interiors or caves, light every entrance and exit so it reads from across the room, and add the area to the map the same day it ships.
- Place wayfinding lights at the opening itself. A lit frame positioned several metres in front of solid rock reads as a decorative wall frame, making players assume there is no passage behind it.
