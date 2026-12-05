# Bloomguard 🌱💎

![Built with AI](https://img.shields.io/badge/built%20with-AI%20(vibe%20coding)-8a2be2) ![Engine](https://img.shields.io/badge/engine-Godot%204.7-478cbf) ![Tests](https://img.shields.io/badge/tests-367%20passing-brightgreen) ![License](https://img.shields.io/badge/license-all%20rights%20reserved-red)

> 🤖 **This game was built with AI through "vibe coding".** I directed the work in plain language: idea, design, decisions, testing and feedback. The code, tests and tools were written by an AI coding assistant (Claude Code). Details in [How it was built](#how-it-was-built).

**A mobile tower-defense game where plants defend a magic crystal from garden pests.**
Summon plants onto garden beds, merge identical plants to make them bloom stronger, and upgrade them along two branches while waves of bugs march down the path.

<p align="center">
  <img src="images/gameplay.gif" width="300" alt="Gameplay">
</p>

> ▶️ **[Play in your browser](https://c4glars.github.io/bloomguard/)** (phone or desktop, no install; first load ~40 MB)
> **Platforms:** Android (closed testing), Web · iOS planned
> **Studio:** Arslan Labs · Source code is private (commercial project); this repository is a showcase.

---

## Screenshots

| Main menu | Battle | Deck |
|---|---|---|
| <img src="images/01-main-menu.png" width="240"> | <img src="images/02-battle.png" width="240"> | <img src="images/03-deck.png" width="240"> |

| Level map | Events | Spells & drops |
|---|---|---|
| <img src="images/04-level-map.png" width="240"> | <img src="images/05-events.png" width="240"> | <img src="images/06-spells.png" width="240"> |

| Victory & level-up | Late game: Mushroom Cavern | Final garden: Crystal Heart |
|---|---|---|
| <img src="images/07-victory.png" width="240"> | <img src="images/10-mushroom-cavern.png" width="240"> | <img src="images/11-crystal-heart.png" width="240"> |

---

## Features

**Core gameplay**
- Place, swap and merge plants on 15 garden beds. Merging two identical plants makes one stronger plant (up to level 7).
- 12 plants with distinct roles: rapid fire, area damage, slow, poison, knockback, anti-air, aura buff, and more.
- Two-branch in-match upgrades for each plant type.
- 3 gardener spells (Rain / Frost / Bloom), tap-to-squash enemies, collectible drops, and a choice of buffs between waves.

**Content**
- 60 hand-tuned levels across 12 themed gardens, each with a unique path layout.
- 21 enemy types: flyers, armored, splitting, healing, plus mini-bosses and bosses.
- 4 game modes besides the campaign:
  - **Chaos Deck** (daily random deck)
  - **Queen Bee Raid** (weekly score attack)
  - **Root Maze** (roguelike run with relics)
  - **Endless Waves**

**Meta progression**
- Card levels and chests, garden upgrades, and player level (1-60).
- Achievements, daily login and daily quests.
- Fortune wheel (tickets are only earned in-game, never sold).
- Shop with cosmetic themes. No energy or wait timers.

**Polish**
- Guided tutorial and settings, English and Turkish localization.
- Android back-button support and a layout that adapts to any phone aspect ratio.
- All plants, enemies and backgrounds are drawn in code. Music and sound effects are generated in code too.

---

## Technical highlights

| | |
|---|---|
| **Engine / language** | Godot 4.7, statically typed GDScript |
| **Architecture** | Rules separated from views: pure `RefCounted` rule classes (economy, combat, board, rewards) are unit-tested without the scene tree. Levels, plants and enemies are data (`Resource` files). |
| **Testing** | **367 automated tests** run headless with a custom test runner. Separate tools open every screen and game mode as a smoke test and fuzz the save file with 300 rounds of corrupted data. |
| **Balancing with simulations** | Bot players run the real game logic at high speed. A campaign simulator starts from an empty save and plays with the real reward economy (chests, quests, events, wheel), then reports how many days and attempts each level takes for different player types. Difficulty is tuned per level from these numbers instead of guesswork. |
| **Level generation** | Path shapes are defined as data. Garden beds are placed automatically to maximize path coverage, and enemy health per level comes from a tuned table. |
| **Procedural art & audio** | Vector drawing for every plant and bug, plus synthesized SFX and looping music, which keeps the build small and avoids licensing issues. |
| **Fonts** | Patched the Fredoka font (OFL) with Python to add the missing Turkish glyphs (ş, ğ, İ) and UI symbols. |
| **Builds** | Android AAB through Gradle export, and a web export for mobile Safari. |

**Size:** ~12,600 lines of game code, ~4,700 lines of tests, ~1,500 lines of tooling.

---

## How it was built

**Bloomguard is a vibe-coded game.** I am a second-year software engineering student. I made it by working with an AI coding assistant (**Claude Code**), mostly in plain-language conversation, in about 4 days.

**What I did:**
- the idea, theme and game design decisions (mechanics, progression, monetization rules)
- playtesting and feedback: what felt wrong, what to change next
- reviewing results and deciding what ships

**What the AI did:**
- wrote almost all of the code, the 367 tests and the tooling
- ran the bot simulations used for balancing
- drew the art and generated the audio in code
- drafted the documents and reports

**How the work was organized:** design spec → implementation plan → feature branch with tests → review (107 commits, 19 feature branches).

I'm sharing it as a showcase of what AI-assisted development can produce and how I steer it, not as hand-written code.

Some decisions I am happy to talk about:
- Why difficulty is measured as **"the enemy-health multiplier where a bot wins 50% of the time"** instead of win rate.
- How an early "unbeatable boss" turned out to be a **measurement bug** (a time limit in the bot), not a design problem.
- Why late levels are tuned against the **power a real player has when they arrive**, not a fixed profile.

---

## Credits & licenses

- Engine: [Godot Engine](https://godotengine.org) (MIT)
- Font: Fredoka (SIL Open Font License 1.1), modified to add Turkish glyphs
- Particle textures and UI sounds: [Kenney](https://kenney.nl) (CC0)
- Everything else (art, music, SFX, code): original

**Contact:** Arslan Labs · arslanlabs.dev@gmail.com

---

## License / no copying

© 2026 Arslan Labs. **All rights reserved.** This is not an open-source project.

- **Source code:** not published.
- **Builds:** scripts ship as compiled binary tokens, not readable source.
- **This repository:** the name "Bloomguard", screenshots, GIF, art, characters and text may not be copied, redistributed, or used to train, fine-tune or prompt AI models, or to generate look-alike games. See [LICENSE](LICENSE).
