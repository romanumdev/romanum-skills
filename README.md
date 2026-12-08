# Romanum skills

Portable Roblox research, design and production guides. Romanum's assistant and MCP read these same files.

| Area | Skill | Use it for |
| --- | --- | --- |
| Engineering | [Roblox runtime checks](romanum-roblox-runtime-checks/SKILL.md) | Evidence-based Studio checks for multiplayer, persistence, purchases and performance |
| Research | [Genre analysis](romanum-genre-analysis/SKILL.md) | Public evidence, patterns and competition |
| Research | [Game teardown](romanum-game-teardown/SKILL.md) | Observed gameplay, design hypotheses and follow-up checks |
| Design | [Game design](romanum-game-design/SKILL.md) | Audience briefs, existing-game research, core loops and prototypes |
| Design | [Game economy](romanum-game-economy/SKILL.md) | Progression balance, optional purchases and measured experiments |
| Design | [Player onboarding](romanum-player-onboarding/SKILL.md) | First-session learning and measured iteration |
| Implementation | [Roblox production](romanum-roblox-production/SKILL.md) | Profile ownership, earned transactions, source parity and acceptance evidence |
| Creative | [Thumbnail design](romanum-thumbnail-design/SKILL.md) | Thumbnails, icons, brainrot audience guide and character references |
| Creative | [UI workflow](romanum-ui-workflow/SKILL.md) | Library reuse, visual review, separate assets and native Roblox UI |
| Creative | [Animated event shop](romanum-animated-event-shop/SKILL.md) | Decorated shop windows whose props pop in one by one and keep moving |
| Creative | [Icon motion](romanum-icon-motion/SKILL.md) | Calm icon sets where one icon at a time performs a move that suits its material |
| Creative | [3D and Blender workflow](romanum-3d-workflow/SKILL.md) | Coherent object views, Blender modelling, materials and actual render comparisons |
| Creative | [Character animation](romanum-character-animation/SKILL.md) | Reference-first biomechanics, locomotion, joint ownership and owner/observer playback |
| Creative | [Expressive dialogue](expressive-dialogue/SKILL.md) | Content-fit dialogue, expressive text and coordinated reactions |
| Environment | [Luminous water](roblox-luminous-water/SKILL.md) | Rolling blue-cyan water, surface detail, glints and selective foam |
| Creative | [Layered VFX](romanum-layered-vfx/SKILL.md) | Timed ability effects, source-study craft, non-identifiable reusable VFX packs, Blender mesh/texture layers and ultimates |
| Environment | [Stylized clouds](romanum-stylized-clouds/SKILL.md) | Curled cloud silhouettes, soft volume and day/night palettes |

## Use in an agent

Choose individual skills with the [Skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add romanumdev/romanum-skills
```

Review the selected guides and licence before installing. The CLI is a separate third-party tool; see its documentation for agent support and telemetry options.

For manual installation, copy a complete skill folder, including its `LICENSE`, into your agent's skill directory and preserve the `SKILL.md` filename. Each folder includes a display name and example prompt for compatible agents. These instructions do not install tools, provide data or grant permission to spend credits.

For live public data, connect the agent to [Romanum MCP](https://github.com/romanumdev/Romanum/blob/main/docs/mcp.md). In Romanum, `load_skill` accepts the folder name; registered skills also have a `romanum://skills/<folder-name>` resource.

## Licence

You can apply these skills to commercial games and client work. Selling the guides, paid skill packs, or commercial services built from the skills requires separate permission. Each folder carries the [Romanum licence](LICENSE); generated project outputs have a commercial-use exception.

## Contribute

Keep one focused capability per folder, concise YAML `name`/`description`, a `license` notice and a copy of the root `LICENSE`. Distinguish observations, creator interpretations and design hypotheses. Cite sources honestly, paraphrase rather than redistribute transcripts, and keep personal project notes out. [Romanum](https://github.com/romanumdev/Romanum) links this repository at `skills/`; new in-platform guides also need an entry in its `src/lib/skill-catalog.ts` and skill/resource tests.
