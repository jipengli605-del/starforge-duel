# Starforge Duel

[![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
![rank](https://make.fun/badge/best-card-game-20261218-0000/jipengli605-del/starforge-duel/rank.svg)
![reward](https://make.fun/badge/best-card-game-20261218-0000/jipengli605-del/starforge-duel/reward.svg)

Entry for [Make the best card game](https://make.fun/bounty/best-card-game-20261218-0000) on make.fun.

An original, complete card game that plays offline in a desktop browser from static files.
No network requests, no dependencies, no build step.

## Play

Open `game/index.html` in Chrome (or any modern desktop browser). That's it.

## How to play

- You and the Moon Witch start at **30 life**. Reduce hers to 0 first.
- Each turn you gain **+1 max energy** (up to 10) and refill it. The gold orb on a card is its **cost**;
  orange orb = **attack**, red orb = **health**. The corner gem shows rarity
  (grey common, blue rare, purple epic, gold legendary).
- Click a glowing card in your hand (or press **1–7**) to summon it to your side of the table.
- **Resonance:** if an ally of the same suit is already on your table when you summon,
  the new spirit gains **+1/+1** permanently. Building around one suit pays off.
- Creatures attack from the **next turn**, unless they have **Rush**. Click your golden ready
  creature, then click an enemy creature or the Witch herself.
- **Guard** creatures must be attacked first. **Ward** negates the first damage a spirit takes.
  **Drain** heals its hero when it strikes. **Spark** zaps the enemy hero when summoned.
- **⚒ Forge Bolt** hero power (button or key **H**): once per turn, pay 2 energy to deal
  1 damage to the enemy hero. The Moon Witch has one too.
- Four suits: ★ Star, ☾ Moon, ♨ Flame, ≈ Tide. 16 original spirits, 32-card decks.
- **Space** or the green button ends your turn. Empty deck means escalating fatigue damage.
- **Action chains:** scoring actions in one turn build a chain — 3+ actions flash a combo
  banner (Double Spark → Starstorm) and add bonus score. Chains reset each turn.
- **Duel Chronicle:** a live battle log under the table records summons, clashes and badges;
  eight badges (First Blood, Resonator, Ward Breaker, Triple Chain, Full Table, Comeback,
  Flawless, Swift Forge) track feats across the duel, and your best score is kept locally.
- **Full keyboard play:** 1–7 summon, **Tab** cycles ready attackers, **Enter** attacks the
  first legal target (Guard first), H = Forge Bolt, Space = end turn, Esc deselects.
- Title screen (with showcase cards), help screen, victory screen (star confetti + score /
  turns / life stats) and defeat screen included. Sound effects are generated in-browser
  (WebAudio) and can be muted.

## The Moon Witch

Scoring-based AI: resonance-aware summons, lethal detection (including Spark + Forge Bolt),
favorable trades, cheap Ward-pops, holding attacks rather than suiciding into Guards,
Drain creatures going face when she is hurt, and Forge Bolt with leftover energy.

## Layout

- `game/index.html` — the whole game (HTML + CSS + JS in one file, works from `file://`)
- `main.ts` — make.fun entry program (Node 22): copies `game/` + `screenshots/` to the
  output dir and writes `dossier.json`. Local check:
  `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
- `vendor/makefun-game.ts` — make.fun kit library, copied unchanged
- `serve.ts` — optional local server: `node serve.ts`, then http://localhost:8080
- `screenshots/` — 4 real renders (title, mid-game table, victory, defeat), 1280×1180 JPEG;
  scenes are staged by `?shot=play|win|loss` (see `shots.json`)
- `LICENSE` — MIT

## Notes

All names, art (CSS/unicode), sounds and rules are original to this entry.
