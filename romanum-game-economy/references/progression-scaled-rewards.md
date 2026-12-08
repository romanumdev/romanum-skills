# Progression-scaled rewards

Use this when adding or changing recurring rewards, boosts or progression formulas. A fixed cash amount that becomes negligible is a delivery failure even when the claim button works.

## Define useful value

- Inventory the affected sources: daily, playtime, wheel, event, offline/return, exit or quest rewards as applicable. Recurring currency rewards always scale with the approved progression or earning basis; do not leave one source at a trivial fixed amount. For personal cash rewards, use the recipient's progression or earning power; shared terms use their explicitly declared scope below.
- State the scaling input, bounds and when eligibility/value is evaluated. Distinguish current balance, actual earning power and progression milestones; they are not interchangeable. Use observed rates and next meaningful purchases when available. Mark proposed formulas as proposals.
- Keep non-currency rewards useful for their intended role. Do not silently change item identity, rarity, odds, boost duration or cosmetic behavior to imitate cash scaling. A fixed introductory grant needs an explicit teaching/balance purpose rather than becoming the default for later rewards.
- Write how permanent, temporary, event and paid factors compose, including what adds and what multiplies. Check that a promised boost has the intended effect without skipping the next meaningful decision or exhausting content unexpectedly.

## Reconcile the offer and the grant

For representative early, middle and late progression states, compare earning rate, time/cost to the next useful goal, reward value and resulting progress. Include relevant free/paid and temporary-boost paths. Use a small table of inputs and expected outputs; do not invent measured rates.

Show the amount the player is eligible to receive. The preview and authoritative grant must use the same approved scaling/eligibility basis, or clearly distinguish a base value from the final value. Record when a preview can change before claim and how it refreshes. Test successful, ineligible and repeated-claim paths only where affected; an animation or prompt closing is not evidence of a successful grant.

For implementation acceptance, use the relevant scenarios in [runtime verification](../../romanum-roblox-production/references/verification.md). Reward motion belongs in the UI workflow; visual feedback must follow the real state change.

## Shared calculations, versions and scaling scope

Use one reviewed calculation contract for preview, charge and settlement; test their equality across representative progression states, modifiers and boundaries. Do not keep separately maintained copies merely because today's ordinary values match.

For an accepted promise that must survive retuning, capture the economic version and source facts needed to honor it. Distinguish a frozen accepted quote from a current display projection, and choose migration/repricing deliberately rather than trusting an arbitrary stored amount.

Name the recipient, eligibility and scaling scope of every reward term: personal progression, shared run/target difficulty and another participant's progress are different inputs. Include mixed-progress recipients, failure, ties, departure and compounded modifiers in the relevant payout fixtures. Do not silently convert a shared difficulty decision into a personal-reward policy.

Declare live-ops account/run/day/week/visit scope and persist its period/session marker with the grant. For durable claims, historical receipts and buffered earned time use [production progression](../../romanum-roblox-production/references/cross-place-and-active-progress.md). For inventory/odds and shared-resource conservation read [acquisition and shared rewards](acquisition-and-shared-rewards.md).

Treat arithmetic pacing models as estimates with equipment, travel, availability and other exclusions stated. Compare milestone earn-time ratios with authorized observations before claiming a whole-loop pace or copying a percentage cap from another game.
