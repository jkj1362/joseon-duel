# 예측 턴제 전투 — Design Document

한국어 버전: [DESIGN.ko.md](DESIGN.ko.md) · 열린 질문과 실험 노트: [OPEN_QUESTIONS.ko.md](OPEN_QUESTIONS.ko.md) · 지난 논의 기록: [DESIGN_ARCHIVE.ko.md](DESIGN_ARCHIVE.ko.md) (한국어)

Status: working prototype (single-file browser game, `index.html`). This document records **what is implemented today** and the plan. It holds final content only: design questions, unresolved and resolved, live in [OPEN_QUESTIONS.ko.md](OPEN_QUESTIONS.ko.md), and past discussions, rejected ideas and measurements in [DESIGN_ARCHIVE.ko.md](DESIGN_ARCHIVE.ko.md). Items marked **(planned)** are not in the game yet.

---

## 1. Vision

A small, readable, turn-based tactics duel played on a tiny grid. Each round the enemies **commit and reveal** their plans first, then you plan a reaction with the same action budget, and then everything resolves **simultaneously**. The fun is in reading the enemy plan, predicting how it collides with yours, and winning the exchanges — plus a short hands-on **sword-clash minigame** when two melee strikes meet.

The game is played in **three stages** on 3×3, 4×4 and 5×5 boards. The whole interface is in **Korean**; this document uses English names, with the on-screen Korean label in parentheses where it helps.

### Pillars

1. **Perfect information on the enemy side.** Enemy plans are fully shown, as in *Into the Breach*: enemies commit first, the player reacts. Uncertainty comes from simultaneous resolution and knock-back, not from hidden enemy actions.
2. **Simultaneous, step-based resolution.** Everyone's Nth action happens together on step N. No "my turn / your turn" inside a round.
3. **Position matters at small scale.** Few squares, many interactions: moving, sharing squares, ranged lines, melee clashes, knock-back.
4. **Enemies with distinct tactics.** Each enemy style behaves differently and visibly, not just with different numbers.
5. **Short, tactile moments.** Animations for moves, sword swings, arrows, and a click-based clash minigame.

---

## 2. Core loop

1. **Plan phase.** The enemies' plans are shown on the board (ghost tokens, firing lines, badges; see §5). You spend your action points (AP) on an ordered plan.
2. **Battle phase.** The plans resolve step by step. Each step: guards, then moves, then attacks, then damage, then knock-back.
3. **Next round** until all enemies are defeated (win) or your whole party is down (lose). A simultaneous double knock-out counts as a defeat.

### Game flow

1. **Main menu** (예측 턴제 전투) with a single **게임 시작 (Start game)** button.
2. **Stage 1 (3×3)**, **stage 2 (4×4)**, **stage 3 (5×5, the end).** The header always shows the progress as **`스테이지 N/3`** with no board size (the tutorial counts as stage 1, so it also reads 스테이지 1/3). Each stage opens with a banner (`스테이지 N/3`, `라운드 1`); every later round opens with a `라운드 N` banner with `스테이지 N/3` under it (about 1.3 s, then the AI plans); round 1 of stage 1 has no banner when it follows the tutorial. The end-of-match titles are always the short "승리!" (the enemy team is down) and "패배" (the whole ally team is down).
3. **Result screen** at the end of every match:
   - **Victory** (stages 1–2): **다음 단계 →** (next stage).
   - **Defeat** (or a draw): **다시 도전** (retry the same stage) or **메인 메뉴**.
   - **Stage 3 cleared:** "게임 클리어!" with **처음부터 다시 (1단계)** (restart from 3×3) or **메인 메뉴**.
4. **Tutorial.** The main menu has a **게임 시작** button. The **very first start** in a browser runs the tutorial and then continues straight into the real game (round 1 of stage 1); anyone who has started the game even once (`localStorage` key `tutDone`, set when 게임 시작 is first pressed, even if they leave midway; kept in memory for the page if storage is unavailable) goes directly to the real 3×3 stage. Those returning players also get a **튜토리얼** button on the main menu (hover tip: "튜토리얼만 진행합니다. 끝나면 메인 메뉴로 돌아옵니다."): the tutorial-only path, which ends back in the menu instead of starting stage 1. The tutorial opens with a title-only overlay ("전투가 시작됩니다", no subtitle; it does not stress that this is a tutorial) like the one between rounds. There is no skipping inside the tutorial (`?tut=1` in the address starts it for testing). The **게임 규칙 section is hidden during the tutorial** (the lessons teach the same things); after the tutorial's win the overlay pauses longer (3.6 s) with the title "승리!" and two centred lines ("적이 증원되었습니다." / "진짜 전투가 시작됩니다."), and round 1 follows without a banner of its own so the two read as one round; the rules heading then pulses with a system-style note at the bottom of the screen saying the rules were added. That note appears **after the "새로 등장하는 적" overlay is closed** (when the planning phase starts), not underneath it. The overlays between lessons stay "잘했어요!"; only the tutorial's end reads "승리!". It is **five connected lessons plus a free finishing round** on the 3×3 board, one ally Hybrid against one practice Hybrid with **fixed plans**: **plan & fight → move & melee → ranged → guard → clash → finish**.
   - **One continuous game:** only lesson 1 places the units; each later lesson starts from where the last one ended (positions, HP, the guard-charge bonus) and the enemy's plan is built from the actual squares. The only scripted randomness is the knock-back in lesson 2 (always to the lowest, right-most free neighbour), so the chain is always the same: A2/C2 → B2/C1 → C1/C2 → C1/A2 → C1/B2 → clash in C1.
   - **The enemy acts from lesson 1:** its plan is always revealed (dotted tokens and numbered badges). Early plans are harmless: it moves and guards (1), shoots an empty square (2), retreats (3), steps next to you and shoots your square (4), steps in and strikes (5).
   - **The order of actions is fixed by the lesson:** only the action of the slot being planned can be pressed (the others are locked and dimmed) and its button pulses, so nobody can, for example, press melee first and miss the clash. Squares are restricted too (lesson 1: B2, lesson 2: the enemy's square, lesson 3: the square the enemy is moving to). A **coach panel** above the board shows the title, a progress marker (● ◉ ○) and what to do; it **keeps the same place and height for the whole tutorial** (it only dims during a fight and changes text between lessons) so the screen never jumps.
   - **The goal is checked when 작전 개시! is pressed**; if the plan misses it the panel says what to fix and shakes. Nobody can fall during the tutorial (HP never drops below 1), but the clash in lesson 5 counts like any other (a loss hurts and pushes back).
   - **Lesson 6 is free and ends with the enemy's fall:** every action is open, the practice enemy plans for itself (the real AI), and its HP is capped at 4 so a couple of hits finish it. The lesson repeats as new rounds until the enemy falls. It can also be **lost**: if the ally falls (a tie counts as lost) the normal defeat screen appears with 다시 도전 (the free lesson again from its start) and 메인 메뉴. Only after a win do the "승리!" overlay and the real game follow.
   - Lesson 3 teaches distance cost (2 squares = AP 3) and reading the revealed plan (the shot must aim at the square the enemy is *going to*). Lesson 4 earns the guard-charge bonus that lesson 5 starts with.
   - **"새로 등장하는 적" tips:** when round 1 of a stage starts (before planning), if the stage has an **enemy type** the player has not met yet, an overlay titled "새로 등장하는 적" shows that type's class card (the head shows the enemy's name, then the class name; the Hybrid includes its command text) and a **확인** button leads on to planning. Shown types are stored in `localStorage` key `seenTips` and never shown again (kept in memory for the page if storage is unavailable); the tutorial's practice enemy is not recorded. Stage 1: Melee and Ranged, stage 2: Hybrid, stage 3: none. A footer line says "아군·적 아이콘과 카드에 마우스를 올리면 같은 안내를 볼 수 있습니다."
5. For testing, opening the page with `?n=3|4|5` skips the menu and starts that stage directly.

---

## 3. Rules (as implemented)

### 3.1 Board and units

| Item | Value |
|---|---|
| Stages | Three stages: 1 = 3×3 (after the tutorial), 2 = 4×4, 3 = 5×5 (the end). Main menu → stages; victory offers the next stage, defeat offers retry / main menu; clearing stage 3 offers restart or main menu. All text is Korean. |
| HP | **By class**, shared by allies and enemies: Melee 10, Ranged 6, Hybrid 8 (see Classes below) |
| AP per round | **Per character**, and set by map size: 3×3 → 3, 4×4 → 3, 5×5 → 4 (tunable). Nothing is shared across a team. |
| Damage per hit | **By class** (melee / ranged): Melee 3 / none, Ranged 1 / 3, Hybrid 2 / 2 (a guard blocks the heaviest hit). The Melee class has no ranged attack, so its Ranged button is hidden. Party: 3×3 Hybrid; 4×4 Hybrid + Ranged; 5×5 Hybrid + Ranged + Melee. Tune with `?melee_hp=&melee_d=&melee_r=` (same for `ranged_`, `hybrid_`) or the Tuning menu. |

**Who fights on each map**

| Map | Your party | Enemies |
|---|---|---|
| 3×3 | 1 character (shown as "당신") | 2 — Melee Chaser + Ranged Sniper |
| 4×4 | 2 characters | 3 — Melee Chaser + Hybrid Fighter + Ranged Sniper |
| 5×5 | 3 characters | 4 or 5 — one Ranged Sniper plus 3–4 Melee Chasers / Hybrid Fighters (random mix, never all the same type) |

The line-up is drawn each game by `enemyStyles(N)`. Hybrid Fighters first appear on 4×4.

**Classes.** Allies and enemies share one stat table (`CLASS_DEF`); each AI style maps one-to-one onto a class. Class data is kept apart from the character (name, colour, token) so the table can be split later for unique protagonists.

| Class | Ally role | Enemy type | HP | Melee dmg | Ranged dmg | Ranged rule |
|---|---|---|---|---|---|---|
| Melee | 3rd character | Melee Chaser | 10 | 3 | **none** | Cannot shoot |
| Ranged | 2nd character | Ranged Sniper | 6 | **1** | **3** | Normal rule: `1 + distance` (min 2), reach `AP − 1` |
| Hybrid | 1st character | Hybrid Fighter | 8 | **2** | **2** | Normal rule |

- **Melee class cannot shoot.** Its job is to **cause clashes**: several of them piling onto one player character make a longer, harder clash (§3.5). Its weaknesses are on purpose: it must reach the same square, diagonal targets cost 3 AP to reach, and a Ranged unit that keeps its distance is hard to catch.
- **Ranged class** trades melee for ranged. Per AP its shot is worth 1.5 at distance 1 and 1.0 at distance 2, against the Melee class's melee at 3.0. Its safety is distance, not damage.
- **Hybrid 2 / 2:** the all-rounder leads in neither; its reward is flexibility (on the enemy side, the Finisher and Joint Command, §4.3).
- **Party by map:** 3×3 Hybrid only (shown as "당신"); 4×4 Hybrid + Ranged; 5×5 Hybrid + Ranged + Melee. A full 5×5 party has 10 + 6 + 8 = 24 HP.

**Start positions.** Your party starts spread out along the **left edge**. The enemies start on **different random squares of the right side** (the right edge on 3×3, the two right-most columns on larger maps).

Units may share a square, but **at most 4 units (any mix of sides) fit in one square** (`CAP` in the script). There is no friendly fire.

**The cap of 4 is final.** It keeps squares readable, limits a lone character to at most 3 enemies in one clash, and makes occupying a square a way to block movement. The accepted costs are blocked moves, random tie-breaks when units race for the last spot, and that it only matters at larger scales (on 3×3 with 3 units it never triggers).

- **Blocked moves.** Moves resolve together. If more units try to enter a square than it has room for, the ones already there stay, and the arrivals get in in a random order; the late ones are blocked and stay in the square they came from (log: "진입 실패 (가득 참)"). While planning, squares that are expected to be full at that step show **가득 (full)**.
- **Knock-back** also avoids full squares; if no neighbouring square has room, the unit isn't pushed.
- Icons are a fixed, small size, placed on fixed positions that depend only on how many allies and enemies are on the square (allies left, enemies right); badges are an overlay and never move them (§5).

### 3.2 Actions

| Action | AP | Effect |
|---|---|---|
| **Move** | 1 per orthogonal square (a diagonal step = 2) | Any square within your remaining AP **in movement distance** (|Δx| + |Δy|), in one go, so the reachable area is a **diamond**. Hover shows the path (longer axis first) and each square shows its cost. |
| **Melee** | 1 | Hits an opponent in **your own square**. |
| **Ranged** | 1 + distance (min 2) | Aimed at a **square**; hits whoever stands there when it fires. Can never target your own square. |
| **Guard** | 1 | Blocks **one** hit landing on the same step it is played. Lasts only that step. A guard that really blocks a hit also earns the **guard charge** (below). |

**Guard charge.** A successful guard (it actually blocked a hit) gives that character **+1 AP in the next round only**. It is per character, applies to enemies too, never exceeds +1 and is **repeatable**: use the bonus, guard successfully again, and you have the extra AP again. Unused bonus AP is lost at the end of that round. The UI shows the bonus as a **gold dot** after the normal AP dots: a `+●` pops in on the card the moment the guard blocks, and the dot **blinks** during the next planning phase as a reminder to use it. A bonus round has one extra step. A clash cancels the strikes inside it, so a guard doesn't earn anything there. Buttons whose action the remaining AP can't pay for (Ranged under 2 AP, anything at 0 AP) are disabled.

**Long moves.** A move costs its movement distance in AP and covers up to the remaining AP in one action (resolved in a single step, like a ranged attack). Every reachable square shows its cost while you plan. If a knock-back moves a unit before its planned move, it covers as many squares as the move's cost allows (one orthogonal step at a time, longer axis first) and stops short. Enemies plan long moves too.

Ranged distance and knock-back adjacency are Chebyshev (diagonals count as 1); movement distance is Manhattan (diagonal = 2). Ranged reach is therefore `AP − 1` squares. Ranged cost is measured from where you will be at that point of your plan. Hovering a ranged target highlights the track with a yellow border (no distance text; the AP cost label of the square says what it costs). **Actions are identical on every map**: nothing about move, melee, ranged or guard changes with board size.

Details that were decided deliberately:

- **A shot is locked in at planning.** If someone steps onto the shooter's square afterwards, the shot still goes to its target square.
- **You can't shoot the unit sharing your square**, but you can always shoot a *different* square, even while sharing. To hit a unit in your square, melee it or step away and shoot.
- **One attack hits one unit.** If several enemies share the target square, you choose which one when planning (a small popup floats above the Melee / Ranged button you pressed, centred on it, with the choices side by side; hovering a choice highlights that enemy's card and token) — except when a melee clash applies (see below).
- **Guard blocks only one hit per step**, and it blocks the **heaviest** one (by damage, e.g. a melee 3 before a ranged 2). Two simultaneous hits: the other still lands. Whether guard should do more is undecided (OPEN_QUESTIONS).

### 3.3 Step resolution

Each unit's Nth planned action resolves on step N, all together. Within a step:

1. Guards go up.
2. Moves happen. (A planned move is aimed at a square. If a knock-back has left the unit farther from it than the move's cost, it covers as many squares as the cost allows toward it instead of teleporting. Moving also cools the character's **heat**, §4.5.)
3. Melee clash check (§3.5).
4. Attacks resolve (each ranged shot adds 1 **heat** to its shooter, §4.5); damage is applied after all attacks, with guard blocking the heaviest hit per unit.
5. Knock-back (§3.4).
6. All guards drop (guard only covers the step it was played in).

AP is **not** time.

### 3.4 Knock-back

After a **clash**, only the **losing side** is thrown clear to adjacent squares (allies and enemies that both lost land on different squares; each side lands together 60% of the time per unit, `CLASH_SHARE_PCT`); the winners keep the square. Outside clashes, a unit that takes **melee damage** is pushed to an adjacent square. The landing square is **random** for everyone. A melee hit fully absorbed by a guard does not push. Ranged hits do not push.

The landing choice lives in one function (`pushDest`) so smarter AI logic can replace the randomness later. **(planned)**

### 3.5 Melee clash

On a square where player melees and enemy melees fire on the same step, the strikes **clash** instead of dealing damage. A clash takes priority over target choice. Ranged attacks never clash.

**The bigger side is split evenly over the smaller side, and each share is its own clash.**

| Melee on the square | Clashes |
|---|---|
| 1 vs 1 | one 1-vs-1 |
| 2 vs 2 | two 1-vs-1 |
| 1 vs 3 | one 1-vs-3 (the lone character is outnumbered — hard) |
| 2 vs 3 | a 1-vs-1 and a 1-vs-2 |
| 2 vs 1, 3 vs 1 | **one** clash: the allies attack the enemy together |
| 3 vs 2 | a 2-vs-1 and a 1-vs-1 |

The extra unit when it doesn't divide evenly goes to a random share. Every melee on the square belongs to some clash, so none are left to strike on their own. This rewards standing together and helping allies, and punishes a lone character who gets surrounded.

During a clash the battle pauses and a **click minigame** runs:

- Two crossed swords shake on the clash square, like a power struggle.
- A row of prompts appears. Each prompt is a ⚔️ (**left click**) or a 🛡️ (**right click**), with a mouse icon showing which button.
- You click the matching button for each prompt in order.
- **Two wrong clicks total = you lose the clash** (`CLASH_MAX_FAILS = 2`). Finishing the row with fewer than two misses = you win.
- **One time limit for the whole clash** (`CLASH_TIME` = 2 s, `CLASH_TIME_MULTI` = 2.5 s when the clash is against 2 or more enemies (more allies add no time); a bar under the row shrinks and turns red in the last 30%; the bar is as long as the row of prompts, so more prompts means a longer bar and the same time looks faster). The clock starts at the player's **first click**, not when the prompts appear (the bar stays full until then). If it runs out, the clash is lost. Tune the times in play. The screen and the rules do not state the number of seconds; they only say "시간 내에 공격을 완료하세요!".
- **Every click is a sword-fight beat:** both blades swing back to their own side, slam together in the middle with a spark (💥 for a right answer, 💨 for a wrong one, which also flashes the square red), and the fighters lunge a little before the struggle goes on.
- **Tutorial clash:** a short 4-prompt row and 4 s (instead of 2 s), still counted from the first click; the result counts like any clash (a loss hurts and pushes back).
- **Opening animation:** before the minigame, every sword in the clash swings at once (each aimed at an opponent), the blades meet in the middle of the square with a spark, then the square zooms in. Every melee swing faces the unit it is aimed at; with no one to face (a miss) it falls back to the other camp's side (allies swing right, enemies left, since allies stand on the left of a square and enemies on the right).
- **Win:** every ally's strike lands, so each enemy in that clash takes **one hit per ally** (each hit deals that ally's melee damage) and is knocked back.
- **Lose:** each enemy in that clash hits one of the clashing player characters (chosen at random). The other allies are not hurt.
- **After a clash, only the losing side is thrown clear** to adjacent squares (all of them, hit or not); the winners keep the square. Allies and enemies that both lost (separate clashes on one square) land on **different** squares; each side tends to land together (`CLASH_SHARE_PCT`, 60% per unit) but not always. If no clean square has room, any adjacent square with room is used.
- Clashes in the same step play one after the other (the panel names who is clashing with whom). The human always does the clicking.

**Row length.** Every enemy has a clash range `{min, max}` (default 3–6) in the `UNITS` table. The row is the **sum** of the rolls of the enemies in that clash. The miss limit stays at two. Bosses or special enemies can use bigger ranges (e.g. 6–10).

Allies do not shorten the row; their advantage is the payoff (more hits on a win, only one ally hurt on a loss).

Input is ignored for the first half second so the player can get ready; the clock starts after it.

### 3.6 Win / lose

Defeat **every** enemy to win. You lose when your **whole party** is at 0 HP. If both happen on the same step it counts as a defeat ("무승부 — 실패"). Each match ends on a result screen (see Game flow).

---

## 4. Enemy AI

The AI never sees your plan. Enemies plan **in order (A, B, C…)** and each one sees the plans already committed by the enemies before it (`chosen`), then everything is revealed on the board. The AI works by **generating many candidate plans, scoring each one by simulating it with the real rules against guessed player plans, and picking one of the best**. The pipeline is the same for every type; the types differ in what they are allowed to do, how they generate candidates, how they pick a target and which score terms they weigh.

### 4.1 Decision pipeline (common to all types)

1. **Context.** Live player characters, the **nearest** player (`np`), whether one is **up in the unit's face** (`near` = within 1 square, diagonals included), the unit's AP this round (base AP + guard-charge bonus) and whether it may shoot (not for Melee Chasers).
2. **Target choice (per candidate).** Each candidate plan is aimed at one square. Default: the nearest player 70% of the time, a random live player 30%. Shooter-minded units override this with heat (§4.5).
3. **Candidates.** About `350·3/units` plans (at least 110; bigger fights get fewer samples so planning stays fast) from the type's generators (§4.3), plus:
   - **Coverage plans:** one for every square on the board that shoots it or walks there and melees (spots a chance to finish someone off).
   - **Gang-up plans** (melee types only): join a melee another enemy has already committed to, same square and same step, so the player is outnumbered in the clash.
   - **Guard variants:** 60 copies of random candidates with one melee swapped for a guard, so guards are tried on purpose.
4. **Guessed player plans.** Each candidate is tested against every live player character. *Static* guesses (shared across candidates): 32% random plan, 42% charge at an enemy, 26% hold position and shoot/melee/guard. *Reactive* guesses (made per candidate, see its path): 33% a player who reads the plan and goes where the enemy will be, 67% a player who steps away from it every step.
5. **Simulation.** The candidate and the guessed plans (plus the plans of enemies that already committed) are resolved with the real step rules (`simulate`); a clash is a coin flip.
6. **Score** (averaged over all simulated runs, then extra terms added):

| Term | Effect |
|---|---|
| Own HP left | `+w·HP`, with `w` by type (Chaser 0.4, Hybrid 0.65, Sniper 0.9: how much it protects itself) |
| Player HP | `−1.5 ×` the (weighted) average HP of the players; hot players count more (§4.5) |
| Distance to the nearest player at the end | by type (§4.3) |
| Guard charge | `+earn` per run where its guard really blocks (Chaser 0.5, Hybrid 0.6, Sniper 0.9) |
| **Lethal priority** | `+3` per player character downed, `+8` for wiping the party. Beats any style preference, so cornering an enemy doesn't win the game |
| Repeated melee | `−0.9` for each melee beyond the first at the same square (it only pays if the target stands still) |
| Extra guards | `−0.15` per guard beyond the first (the charge caps at +1 AP) |
| **Strikes that don't connect** | `−0.3` (`WHIFF`) for each melee or shot that reaches nobody in a sampled outcome; the flat taste bonuses (melee, shots, gang-up) only count strikes that connect (§4.4 rule 5) |
| Gang-up (melee types) | `+0.4 ×` extra enemies striking the same square on the same step (max 2), `×` how often that melee connects; never a must |
| Style taste | per type (§4.3) |

7. **Choice.** Take every plan within 0.35 of the best score and pick one **at random**, so the enemies don't always do the same thing.

### 4.2 Shared movement and shooting rules

- **Long moves:** plan generators pick any square within the unit's remaining AP in **movement distance** (cost = |Δx| + |Δy|); half the time the best-scoring one (usually the closest to the target), otherwise a random one. Enemies close in with one action like a player can.
- **Shooting:** cost is `1 + distance`; a plan only shoots when the target is within `AP − 1` squares, and never at the unit's own square.
- **Knock-back and clashes** are not planned around beyond the coin flip; push squares are random.

### 4.3 Per-type behaviour

| | **Melee Chaser** 🐗 | **Ranged Sniper** 🐲 | **Hybrid Fighter** 👹 |
|---|---|---|---|
| HP | 10 | 6 | 8 |
| Allowed actions | move, melee, guard (**no ranged**) | all four | all four |
| Role | Chases and fights in your square | Keeps its distance and shoots | Enemy leader: picks one player and brings the others down on it; prefers melee but shoots when it makes sense |
| Candidate mix | 3 of 4: **chase plan** (walk toward the target, then melee 70% / guard 30% once on its square); 1 of 4: random | 1 of 4 each: random, **snipe** (shoot from here 80%, else guard, or melee if on the target), **kite** (if within 1 square, back away 70% of the time leaving AP to shoot, then shoot), **approach** (step in until the target is within reach `AP−1`, then shoot) | cycle of 6: random, chase (shooting allowed), chase without shooting ×2, kite, approach |
| Target | nearest 70% / random 30% — **ignores heat** | **always shooter-minded**: heat-aware (§4.5) | **Finisher:** a weighted-random **weak target** (wounded, hot, isolated, reachable; see below). The **mode coin** (shooter-minded with probability **10%** if a player is on its own square, **40%** if one is adjacent, **70%** if farther) only sets how strongly it aims at it |
| Distance at the end | `−0.5 × d`, `+0.6` on a player's square (wants your square) | `+0.6 × min(d, 2)`, `−0.8` on a player's square (can't shoot you there), `−1.5` if it ends **out of its own shooting reach** | `−0.2 × d`, `+0.3` on a player's square (likes it close, doesn't insist) |
| Action taste | melee `+0.35` for the first, `+0.08` each extra; ranged plans that cost 3+ `−0.25` | ranged `+0.35` each; melee `−0.3` each (`−0.2` when a player is adjacent); with a player adjacent guard `+0.2` each | melee `+0.35` first, `+0.08` extra; ranged `+0.12` (up to 2) |
| Special | **Closes in first:** if no player is on its square and the plan's first action isn't a move, `−0.8` (a sure kill still outweighs it). Gang-up plans | **Retreats first:** with a player adjacent, a plan that ends farther from it gets `+1.1`, then it chooses guard or melee. No gang-up plans | **Joint Command:** from round 2, 1 AP, up to 2 followers, 2 rounds (details below). No retreat rule. Gang-up plans |

**Hybrid Fighter: Finisher and Joint Command (implemented).** (`pickTarget`, `targetScore`, `prepareCommand`, `CMD`)

*Finisher (every round)*

- The Hybrid draws one **weak target** with a weighted random pick (softmax over the target score below), once per round.
- Candidate plans aim at it with probability **65%** when shooter-minded and **40%** when melee-minded; hurting it counts **×2** / **×1.5** in the score. The mode coin (10% / 40% / 70% by distance) only sets that strength now.
- Heat is one term of the target score, so the Hybrid still reacts to campers, in both modes.

*Target score* (used for the Finisher and for choosing the command's target)

| Term | Value |
|---|---|
| Wounded | `3 × (1 − HP / max HP)` |
| Heat | `0.7 × min(heat, 3)` |
| Isolation | `1 ×` distance to the nearest ally, capped at 3 and divided by 3 |
| Reachability | `1.5 ×` the share of the followers (for the Finisher: itself) that can reach it this round (melee: move cost ≤ AP−1; ranged: distance ≤ AP−1) |
| Rotation (commands only) | `−1` if it was the previous command's target |

The pick is random with weight `exp(score / 0.8)`, so the best target is likely but not certain.

*Joint Command*

- **When:** round 2 or later, no command active, not the cooldown round, a Hybrid alive, and at least one other enemy to follow. Exactly one Hybrid is asked per round: random among the living Hybrids, excluding the previous commander when another one is alive.
- **Setup:** up to 2 followers are drawn first (random), then the target is chosen with the target score computed for those followers.
- **Decision:** the commander plans twice: normally, and with the command (1 AP less, the plan starts with the `🚩` action). The command is issued when its best plan score plus `0.35 × followers + 0.5 × target quality` (`score / 3`, capped at 1) beats the normal plan's best score (`CMD_BASE`, `CMD_Q`). So it can decline.
- **Order:** the commander plans first; the other enemies plan after it.
- **Followers (and the commander itself):** the target counts as a hot player: aim 90%, hurting it weighs `×3.5` (`CMD_W`), the Sniper's heat target is replaced by the command's target, and a Chaser's distance term and closing-in rule are measured to the target, with its pull `×1.8` (`CMD_PULL`).
- **Duration:** the round it is issued and the next one (`CMD_ROUNDS`), 1 AP only at issue. It ends at the start of a round when two rounds have passed or when the commander or the target is dead; that round is the shared **cooldown** (`cmdCool`). A dead follower is not replaced. Nothing is stored in the battle itself, so a command never changes the board.
- **Shown as:** `🚩` badge on the commander's first step, `🚩` on the commander, `➡️` on the followers and a large `🎯` with a pulsing red ring on the target (on the board; the target's card gets a red border and the cards carry 🚩지휘 중(n/2) / ➡️지휘 받음(n/2) / 🎯표적 tags, n being the command's round), a banner `🚩 협공 지휘 중 (n/2)` with the target. **When it ends** (the round after 2/2, or early when the commander or target falls) the marks, tags and the target ring fade out and a `🚩 지휘 종료` banner appears.
- **Counter-play:** the plan is visible; moving or guarding the target, or killing the commander, ends the second round.
- **Details:** the command costs 1 AP and has no range limit; the followers are random among the other enemies (other Hybrids may follow); if the commander dies or is pushed away mid-round, that round's plans stay valid. Round pattern: issued in round N, active in N and N+1, cooldown in N+2, a new command possible from N+3; never in round 1 of a stage.
- **Several Hybrids:** only one command at a time and one **shared cooldown**; a Hybrid that is not the commander acts as a normal enemy and may be picked as a follower; "already commanded" means the most recent commander only.

### 4.4 Rules shared by all types

Short version: every enemy, whatever its type, scores plans with the same set of rules below. The type only changes weights and which plans exist (§4.3).

**1. Lethal priority**

- **Score:** `+3` per player character at 0 HP at the end of a run, `+8` if no player is left alive. Averaged over all runs.
- **Effect:** a plan that kills in half of the guessed futures gets half the bonus.
- **Why:** it is larger than every style preference (distance terms < ~1.5, action taste < 0.5), so any type takes a real chance to finish someone. It also stops the exploit "corner the enemy and it plays safe" and gives the Sniper a reason to risk itself.

**2. Repeated melee penalty**

- **Score:** `−0.9` for each melee after the first aimed at the same square (the square the unit stands on at that step). The first melee is free.
- **Why:** a melee only hits what is in the square when it fires, so repeating it only works against a target that stands still. Without it, higher AP made enemies swing 3–4 times at a square the player had already left.

**3. Extra guard penalty**

- **Score:** `−0.15` for each guard beyond the first in one plan.
- **Why:** guard charge never exceeds +1 AP, so a second guard mostly adds nothing. It is only a small push, since a guard can still block a real hit.
- **Exception:** the Sniper gets `+0.2` per guard when a player is adjacent (§4.3).

**4. Guard charge value and guard variants**

- **Score:** in each run where the unit's guard really blocks a hit and the unit survives, `+earn`: Chaser 0.5, Hybrid 0.6, Sniper 0.9. The block gives +1 AP next round.
- **Variants:** 60 extra candidates are made by copying random candidates and swapping one melee for a guard.
- **Judged by simulation:** whether the guard sits where a hit lands. A guard that blocks nothing earns nothing and only costs its AP.

**5. Strikes must connect (no attacks at empty squares)**

- **Idea:** a melee or a shot only has value if it reaches someone. In every sampled outcome the AI checks whether each of its strikes actually reached a player (or clashed with one).
- **Taste bonuses count only connecting strikes:** melee `+0.35`, Hybrid shot `+0.12`, Sniper shot `+0.35`, and the gang-up bonus (rule 6) are multiplied by how often the strike connects across the samples (for melee, the share of samples with at least one connecting melee).
- **Whiff penalty:** `−0.3` (`WHIFF`) for each strike that does not connect in a sample, averaged over the samples. Guarding or moving costs no such penalty.
- **Why:** a melee or a shot at an empty square wastes AP, so the flat bonuses must not reward a strike that reaches nobody.
- **Limits:** it is a score, not a ban. A near-equal plan with a rare whiff can still be picked (§4.4 rule 8), and strikes aimed at where a dodging or guarding player is expected to be still score if they connect in a fair share of samples.

**6. Gang-up (outnumbering), not a must**

- **Who:** melee types only. The Sniper never gangs up.
- **Candidates:** look at melee strikes earlier enemies already committed to, as (step, square) pairs. Build plans that walk to that square (if within the unit's AP), guard until that step, melee there, then fill the rest of the AP (60% melee, 40% guard).
- **Score:** `+0.4` (`GANG_BONUS`) for each of the unit's melees on the same square and step as a committed melee, at most 2 partners, **times how often that melee connects** (rule 5): a gang-up on an empty square earns nothing.
- **Order:** enemies plan in order, so **later** enemies join **earlier** ones. Enemy A has nobody to join.

**7. Self-protection weight**

- **Score:** `w × (own HP at the end)`: Chaser 0.4, Hybrid 0.65, Sniper 0.9.
- **Effect:** the Sniper avoids ending where it can be hit; the Chaser accepts trades.

**8. Random pick among near-best plans**

- **Rule:** every plan within `0.35` of the best score is "good"; one is chosen **uniformly at random**, not by score.
- **Effect:** the same position gives different plans in different rounds, so enemies are not predictable. Clearly worse plans are never picked.

**9. Fewer samples in bigger fights**

- **Rule:** candidate plans and guessed player plans shrink with the unit count: `350·3/units` candidates, at least 110.
- **Why:** planning stays fast on 5×5 (about 0.3 s in total).
- **Cost:** more enemies means a slightly noisier AI.

### 4.5 Heat (anti-camping)

**How heat changes**

- Each ranged shot a character fires: **+1 heat** (in `simulateStep`).
- Each successful move: **−heat equal to the AP spent** on the move (`mdist`). There is no instant reset, so shuffling one square at a time barely helps.
- Heat persists across rounds.
- Heat is **not shown to the player**; it only appears in the development debug panel.

**What enemies do with it** (`heatTarget`, `heatWeight`)

| Heat | Chance a shooter-minded enemy aims at the hottest character | Weight on hurting that character |
|---|---|---|
| 0–1 | no effect (normal targeting) | ×1 |
| 2 | about 60% | ×1.8 |
| 3+ | about 90% | ×3.5 |

**Who reacts**

- **Reacts:** Ranged Sniper (always); the Hybrid Fighter through its Finisher target score (heat is one of its terms).
- **Ignores heat:** Chaser (distance decides for it, except that under a command the commanded target counts).

**Notes**

- Standing still and shooting is allowed. Repeating it is what gets the enemies to react.
- The effect always lands from the **next round**, because enemy plans are made before yours.

Known weaknesses: enemies never plan around clash outcomes beyond a coin flip, and push destinations are random, not tactical.

---

## 5. Interface

The game is **visual first**: there are no plan-list text panels and no per-step action text. Everything you need is on the board.

- **Layout:** on the first screen the game block (header, board, action bar) is centred vertically with clear space between the board and the buttons, and the open **게임 규칙** heading peeks out below it. Three columns: **Your party on the left**, the **board in the middle** (the biggest square that fits; animation and text sizes scale with it) and the **enemies on the right**. The **action buttons sit in a bar at the bottom** (이동 Move, 근접 Melee, 원거리 Ranged, 방어 Guard, 되돌리기, 초기화, **작전 개시!**; buttons the remaining AP can't pay for are disabled).
- **Fight button:** the button that starts the resolution reads **작전 개시!**.
- **Rules show the round as three scenes:** ① the enemy's revealed plan (dotted token, numbered badges), ② my own plan (AP icons, action chips, badges), ③ everything resolving at once (animated: both units move, then their strikes meet in a clash). Tutorial lesson 1 gives the same three steps as three short lines.
- **AP icon:** wherever AP is written it is followed by the **blue circle** icon, and costs are shown as that many circles (Move `AP ● or more` per square, Melee `●`, Ranged `●● or more`, Guard `●`), on the action buttons, in the rules, the tooltips, the squares' cost labels and the messages. The bonus AP from a guard charge uses a **gold** circle ("AP ● +●(gold)"). The same applies to the rules.
- **Action buttons** sit on a 4-column grid with equal-sized buttons: the four actions (이동 / 근접 / 원거리 / 방어) fill the first row, and the second row has 되돌리기 and 초기화 in single cells with 작전 개시! as one button spanning two cells.
- **Unit cards** group each unit's **HP and AP together**: name, HP bar, HP number and AP dots. Filled dots are AP still unplanned; an enemy's dots show what its revealed plan spends. (Heat, §4.5, is not shown on the cards). **Hovering a unit** (card, token or ghost) opens its **class info card** (token, name, HP, melee / ranged damage, which actions it can use, what it is for; for an enemy Hybrid also the command) in the empty space beside the board, vertically centred on the hovered unit: allies on the left, enemies on the right (over the board's corner when the window leaves no room). Hovering an **action button** opens a short card right below it, centred on the button. The same cards are used in the rules, which also show the clash minigame as three cards like the round; each card shows the **same whole minigame screen** and brightens only its numbered part while the rest is dimmed (① the cards to press, ② the clock, ③ the sword fight and the result). Every card row in the rules (round, actions, classes, clash) spans the full width, so all rows share the same left and right edges. Click any card (or the character on the map) to pick it; the picked card is highlighted. **Whose turn it is:** the ordered ally's card always wears a `▶ 차례` tab. When the turn **passes on by itself** (or a round starts) the card also glows in its colour and flashes, with a label on the board when there are several allies; a plain click only gets the simple highlight, no flash. Allies that are out of AP are dimmed. On narrow screens the columns move above and below the board.
- **Board:** icons (real tokens first, then ghosts) sit on **fixed positions that depend only on how many allies and enemies are on the square**, never on badges: allies left of the centre, enemies right, in the layouts described under *Square layouts* below. At most 4 + 4 = 8 icons, because the cap of 4 holds both now and at the end of the round. Badges are **overlays** around the icons and are allowed to overflow the square; they never move an icon. The square's name label (A1, B2…) is an overlay too. Plans are drawn like this:
  - **Move → ghost token** where the unit will end up, a faded copy of its icon with a dashed ring, plus a **`n👣` badge = the step it arrives**. No path is drawn. Only the **final destination** is shown all the time; **earlier stops** (fainter, numbered) appear for focused units.
  - **Ranged → a thin, dashed, translucent arc bending upward like a parabola** (a symbol for "shot through the air", not always an arrow; it also keeps the line from covering the character at the landing square; never heavy, even when brightened) from the **centre of the shooter's icon** (its real token, or the ghost for the stop it fires from; it starts just outside the icon) to the **centre of the icon of the opponent expected on the target square at that step** (or the square centre if nobody is expected). It ends in an arrowhead and a **crosshair ring centred on that icon**; landing squares get a faint red tint. The shot's step badge (`n🏹`) also sits in the shooter's own **badge column** like every other action, and a **numbered pill on the middle of the arc** shows which step the shot is. Several shots by one unit at the same square **fan out**: each later step bends higher, so every shot stays a separate arc with its own number and you can tell which step goes where. A line **brightens** when its shooter, the line itself or its landing square is focused or hovered. Lines never block clicks. A stop that fires a shot always shows its ghost, so every line starts at a visible icon.
  - **Badge columns (move arrival `n👣`, melee `n⚔️`, guard `n🛡️`, ranged `n🏹`):** one badge style for everything (coloured pill, step number, then icon), attached **beside the unit's icon**: a column on the **left of allies** and on the **right of enemies**, stacked **top to bottom in turn order**. They sit by its ghost token, or by its real token when it acts before moving. A stop that carries an action always shows its ghost, even an earlier one. **Cap warning:** if more units are planned to arrive at a square on one step than it has room for (cap 4), those arriving ghosts get a **red dashed outline** with a glow (the arrivals compete for the free places in a random order, so any of them may be the one that is blocked).
  - **Focus and selection:** hovering a character (token, ghost or card) shows its full route while hovered. **Clicking** any character (yours or an enemy's, on its card, token or ghost) **picks** it: its route and highlight stay until you click it again or pick someone else, and only one character is picked at a time. Picking one of your characters also makes it the one you are ordering; picking an enemy leaves your ordering character as it was (it keeps a faint border), so you can inspect an enemy and still give orders. Nothing is picked automatically except your ordering character at the start of a round.
  - Hover a ranged target while planning to see the yellow track.
- **Below the board:** the **Rules** section (open by default). There is no on-screen battle log; the development debug panel shows what happened.
- **Tuning** (⚙ 조정, collapsed at the top): stage links 3×3 / 4×4 / 5×5, AP and, for each class, HP / melee damage / ranged damage, with 적용/초기화. Settings travel in the page address (e.g. `?n=4&ap=3&melee_hp=10`). Permanent defaults live in the script: `VERSIONS` (AP per board size) and `CLASS_DEF` (the class table).
- **Back to the menu:** the header has a **☰ 메인 메뉴** button, usable only while planning (disabled during a fight); it asks twice: the second state reads "정말 나갈까요?" and its hover tooltip says "이후 게임 시작은 1라운드부터입니다. / 튜토리얼은 메뉴에서 별도 경로로 제공됩니다." (a new start begins at round 1; the tutorial stays available from the menu). Leaving in the middle of the tutorial drops it.
- **Screens:** main menu, stage/round banners and result screens (see Game flow in §2) are full-screen overlays above the board. The right-click context menu is blocked during the whole battle, so the last right-click of a clash can't open the browser menu.

### Square layouts (icons and badges)

Where icons and badge columns go depends only on how many allies and enemies share the square (at most 4 units in total; real tokens and ghosts are counted alike). Figures for all 13 combinations: [4 badges](docs/square-layouts-4.svg), [5 badges](docs/square-layouts-5.svg).

![Square layouts with 4 badges per unit](docs/square-layouts-4.svg)

| Square | Icons | Badges |
|---|---|---|
| 1 unit alone | centred | beside the icon: allies' on the left, enemies' on the right |
| 2 of one camp, no opponent | a vertical pair, centred | same sides; the upper column is nudged up and the lower down so the two don't touch |
| 3 of one camp, no opponent | a bracket arc, "(" for allies and ")" for enemies, middle unit outermost | the top and bottom units' columns nudged outward |
| 4 enemies, no allies | a 2×2 grid | the left column's badges on the **left**, the right column's on the right (the one exception to "enemies on the right") |
| 1 vs 1 | one on each side | allies left, enemies right |
| 2 vs 1, 1 vs 2, 2 vs 2 | each camp a vertical pair on its own side | outward, columns nudged apart as above |
| 3 vs 1, 1 vs 3 | the trio as a bracket arc around the lone unit, middle one outermost, so it reads as surrounded | top and bottom columns nudged outward |

- **Nudging:** always a little (8% of the square for a trio's top and bottom), and as much as it takes for neighbouring badge columns not to overlap, at most half a square. Icon positions never depend on badges.
- **Badge count:** at most the unit's AP for the round: up to 4 (3 + guard charge) on 3×3 and 4×4 and **5 (4 + guard charge) on 5×5**. With **5 badges a column folds into two** (3 + 2), the first column next to the icon.
- **Gap:** badges keep a small gap (about 6 px at the normal size) from the icon.
- **Rare case:** 5 or more icons of one camp in a square (real tokens plus ghosts) fall back to a plain column.
- **Checked in the game** (5×5, all 13 combinations, 4 and 5 badges): no overlaps; badge columns stick out of the square at most about 32 px vertically with 4 badges and about 10 px with 5, and up to about 55 px sideways.

![Square layouts with 5 badges per unit](docs/square-layouts-5.svg)

### Animations

- Tokens **slide** between squares on moves and knock-back.
- Tokens **slide** between squares on moves and knock-back.
- **Sword swing:** an SVG sword held out from the attacker, blade outward, sweeping across the unit it is aimed at. With no one to face (a miss) it swings to the other camp's side (allies right, enemies left).
- **Ranged:** a bow turned toward the target and a real arrow (wooden shaft, steel head, fletching in the shooter's colour) flying along the line at a steady speed.
- **Hit feedback:** a square blinks red **only** when the unit on it actually takes damage. Misses, clashes and blocked hits do not blink.
- **Guard success:** the guard state badge **🛡️** on the token swells and shakes at the moment the blocked hit lands (the sword mid-sweep, or the arrow arriving). It is the same icon, performed; no separate overlay.
- **Clash:** first every sword in the clash swings at its opponent and the blades meet with a spark; then the board dims and the clashing square **zooms in** to the middle of the map, showing the clashing units and shaking crossed swords. The **click prompts float above the magnified square**, with the clash clock as a bar under them. The square then shrinks back and the clash ends in 💥.

---

## 6. Balance notes

- HP and damage come from the class table (§3.1). You are usually outnumbered (1 vs 2, 2 vs 3, 3 vs 4–5); enemy count and HP are the main knobs.
- **AP follows the stage:** 3×3 → 3 AP, 4×4 → 3 AP, 5×5 → 4 AP.
- Ranged reach is `AP − 1` squares (cost is 1 + distance).
- A lost clash costs the clashing characters one hit per enemy in it (that enemy's melee damage); a won one costs each enemy one hit per ally. A double clash is a big gamble for the player. Tune with HP, damage, prompt ranges and the clash time.
- Higher AP lengthens plans; the repeated-melee penalty and the connect rule (§4.4) keep enemies from swinging at squares the player has left or never will reach.

---

## 7. Roadmap

### Near term
- **Plan readability:** ghost tokens for moves, thin lines for ranged shots and hover/click focus are built (§5). A step scrubber and a plan strip on each card stay on the shelf (see OPEN_QUESTIONS).
- **Smarter push destinations** (and AI that plans around knock-back and clash outcomes).
- **"새로 등장하는 적" tips (planned):** when a stage starts and an enemy type is seen for the first time, a card is shown once (details in OPEN_QUESTIONS, Q21).
- **Guard with more action:** undecided, see OPEN_QUESTIONS.
- **Optional melee range (planned):** currently melee hits only your own square. Making melee reach adjacent squares would change clash, target choice and the AI, so it needs its own design pass.

### Scaling the battle
The game currently has **three fixed stages** (3×3 with 1 vs 2, 4×4 with 2 vs 3, 5×5 with 3 vs 4–5). A longer-term idea is up to **9 characters** on one map, with the board size chosen **per encounter by total unit count** (aiming for about 2.3–3.6 squares per unit). This is not built; the table is only the sizing guideline:

| Total units | Board |
|---|---|
| 3–4 | 3×3 |
| 5–6 | 4×4 |
| 7–9 | **5×5 (maximum)** |

Party size (1, 2, or 3 player characters) follows the stage, e.g. 1 vs 2 on 3×3, 2 vs 3 on 4×4, 3 vs 4–5 on 5×5.

Things that will need work for larger scale:
- Spawn layouts for each side (multiple columns).
- Enemy AI cost grows with units and squares; planning needs a lighter version.
- Readability of many tokens and badges per square.
- Ranged reach versus board size: actions must stay identical on every map, so reach can only be tuned through AP, the distance cost or the heat system, never with a per-map cap.
- Board sizes above 5 are not supported (square labels run A–E).

### Multiple player characters
Implemented: click a unit card (or a character on the map) to select who you are ordering; the plan moves on to the next character when one runs out of AP; each character has its own colour and class. Enemies pick targets among the whole party.

### Special enemies
- **Bosses** with bigger clash ranges (6–10).
- **Hidden-information enemies:** a boss may hide part or all of its plan while normal enemies stay fully revealed. This is the intended home for the hidden-information idea.

---

## 8. Technical notes

- Single file `index.html`, vanilla HTML/CSS/JS, no build step. `snake.html` is the earlier prototype.
- `simulateStep(state, plans, i, clashFn)` resolves one step and is shared by the AI look-ahead and the real battle. `simulate` loops it. The battle plays steps one at a time so a clash can be decided by the player's clicks: it first runs a preview of the step (moves, clash detection), plays the move animation, runs the clash minigame if needed, then runs the real step with the outcome.
- Constants and defaults: `VERSIONS` table (AP per board size), `CLASS_DEF` / `CLASSES` (HP and damage per class) with `maxHpOf(k)`, `dmgOf(k, t)`, `canShoot(k)`, `ENCOUNTERS` / `enemyStyles(N)` (who fights on each map), `UNITS[k].clash` (prompt range), `CLASH_MAX_FAILS`, `CLASH_TIME`, `CAP` (units per square), `CLASH_SHARE_PCT` (losers landing together), and for the AI `STYLE_AI` (self-HP weight and guard-charge value per style), `GUARD_VARIANTS`, `GANG_BONUS`, `heatTarget` / `heatWeight`, and for the Hybrid's command `CMD_*` / `FIN_*` with the state `CMD`, `cmdCool`, `lastCmdr`, `lastTarget` (`prepareCommand`, `pickTarget`, `targetScore`).
- Distances: `dist` (Chebyshev: ranged, adjacency, knock-back), `mdist` (Manhattan: movement cost and range), `track` / `mtrack` (the squares passed through by a shot / a move).
- Flow: `N` and `AP` are set per stage by `setStage(n)` (class stats come from `CLASSES`, with address overrides) (stage n uses an (n+2)×(n+2) board); `startStage(n)` builds the board and starts a match; `banner()` shows the stage/round banners; `showResult(won)` shows the end-of-match screen; `showMenu()` returns to the main menu.
- Plan display: `drawPlans()` redraws the ghosts, badge columns, icon positions, cap warnings and the SVG firing arcs from the current plans; `render()` rebuilds the squares and calls it. Focus state is `hoverU`, `picked`, `hoverCell` and `hoverLine`. `S[k]` carries `hp`, `pos`, `g` (guard up), `bonus` (guard-charge AP this round), `earn` (charge earned this round) and `heat` (§4.5).
- **Debug panel (development only, remove before release):** the floating `🐞 AI 로그` button opens a collapsible overlay with one entry per round: the command decision (who may command, followers, target score table with its parts and pick probabilities, plan scores with and without the command), every enemy's attitude, focus target, plan score and plan, and after the battle the HP changes. Buttons move it to another corner (↔ ↕), copy it as text, or clear it. It lives in one block marked `DEBUG` plus the calls `window.dbgRound?.` and `window.dbgResult?.`; AI code only exports `AI_DBG` and `cmdWhy` for it.
- Hosting: GitHub Pages from `main`, root. Repository: `jkj1362/joseon-duel`.

---

## 9. Open questions

All design questions, marked unresolved or resolved, live in [OPEN_QUESTIONS.ko.md](OPEN_QUESTIONS.ko.md) with candidate options and tuning knobs. When one is resolved, the rule goes into this document and the question stays there marked resolved. Past discussions are in [DESIGN_ARCHIVE.ko.md](DESIGN_ARCHIVE.ko.md).

