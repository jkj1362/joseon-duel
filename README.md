# 예측 턴제 전투

A small turn-based tactics game for the browser. Open `index.html` — no build step.

The interface is in Korean. A main menu leads into three stages (3×3, 4×4, 5×5); a victory unlocks the next stage, a defeat offers retry or the menu, and clearing the 5×5 stage ends the game. Your characters have 8 HP; enemies have 10 (Melee Chaser), 8 (Hybrid) or 6 (Sniper). Melee hits for 3, ranged for 2. Each character has its own AP budget (3×3 → 3 AP, 4×4 → 3, 5×5 → 4). Each round the enemies plan first and **show their whole plan**, then you plan, then all actions resolve step by step, simultaneously.

| Map | You | Enemies |
|---|---|---|
| 3×3 | 1 character | Melee Chaser + Ranged Sniper |
| 4×4 | 2 characters | Melee Chaser + Hybrid Fighter + Ranged Sniper |
| 5×5 | 3 characters | 1 Sniper + 3–4 Chasers / Hybrids |

| Action | Cost | Effect |
|---|---|---|
| Move | 1 per orthogonal square (diagonal step = 2) | Anywhere within your AP in one go; the reachable area is a diamond |
| Melee | 1 | Hits an opponent in your own square |
| Ranged | 1 + distance (min 2) | Hits whoever is in a *different* square when it fires; shown as an arc |
| Guard | 1 | Blocks one hit on the step it is played; a block gives +1 AP next round |

- At most 4 units fit in one square.
- **Heat:** every ranged shot adds 1 heat to the shooter and moving removes heat equal to the AP spent; at 2+ heat shooter-minded enemies (Sniper, sometimes the Hybrid) focus that character, at 3+ strongly. Melee enemies go for whoever is closest.
- When melee strikes meet on a square they **clash**: a click minigame (left click ⚔️, right click 🛡️) decides who wins; the losing side is thrown clear.
- On the board, moves show as numbered ghost tokens, melee / guard / ranged as numbered badges beside the unit, and shots as thin arcs. Several shots at the same square fan out into separate arcs, each with its step number. Hover or click a character to see its full route; Shift toggles "all steps".

Design documents: [DESIGN.md](DESIGN.md) (English), [DESIGN.ko.md](DESIGN.ko.md) (한국어).

`snake.html` is an early throwaway prototype.
