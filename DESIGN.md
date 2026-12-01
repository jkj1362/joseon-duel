# 예측 턴제 전투 — Design Document

한국어 버전: [DESIGN.ko.md](DESIGN.ko.md)

Status: working prototype (single-file browser game, `index.html`). This document records what is implemented today, why the rules are the way they are, and what is planned. Items marked **(planned)** or **(open)** are not in the game yet.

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
2. **Stage 1 (3×3)**, **stage 2 (4×4)**, **stage 3 (5×5, the end).** Each stage opens with a banner (`N단계`, board size, round 1); every later round opens with a `라운드 N` banner (about 1.3 s, then the AI plans).
3. **Result screen** at the end of every match:
   - **Victory** (stages 1–2): **다음 단계 →** (next stage).
   - **Defeat** (or a draw): **다시 도전** (retry the same stage) or **메인 메뉴**.
   - **Stage 3 cleared:** "게임 클리어!" with **처음부터 다시 (1단계)** (restart from 3×3) or **메인 메뉴**.
4. A tutorial at the start of stage 1 is **planned**, not built (§7).
5. For testing, opening the page with `?n=3|4|5` skips the menu and starts that stage directly.

---

## 3. Rules (as implemented)

### 3.1 Board and units

| Item | Value |
|---|---|
| Stages | Three stages: 1 = 3×3 (with a tutorial planned), 2 = 4×4, 3 = 5×5 (the end). Main menu → stages; victory offers the next stage, defeat offers retry / main menu; clearing stage 3 offers restart or main menu. All text is Korean. |
| HP | **By class**, shared by allies and enemies: Melee 10, Ranged 6, Hybrid 8 (§7) |
| AP per round | **Per character**, and set by map size: 3×3 → 3, 4×4 → 3, 5×5 → 4 (tunable). Nothing is shared across a team. |
| Damage per hit | **By class** (melee / ranged): Melee 3 / none, Ranged 1 / 3, Hybrid 2 / 2 (a guard blocks the heaviest hit). The Melee class has no ranged attack, so its Ranged button is hidden. Party: 3×3 Hybrid; 4×4 Hybrid + Ranged; 5×5 Hybrid + Ranged + Melee. Tune with `?melee_hp=&melee_d=&melee_r=` (same for `ranged_`, `hybrid_`) or the Tuning menu. |

**Who fights on each map**

| Map | Your party | Enemies |
|---|---|---|
| 3×3 | 1 character (shown as "당신") | 2 — Melee Chaser + Ranged Sniper |
| 4×4 | 2 characters | 3 — Melee Chaser + Hybrid Fighter + Ranged Sniper |
| 5×5 | 3 characters | 4 or 5 — one Ranged Sniper plus 3–4 Melee Chasers / Hybrid Fighters (random mix, never all the same type) |

The line-up is drawn each game by `enemyStyles(N)`. Hybrid Fighters first appear on 4×4.

**Start positions.** Your party starts spread out along the **left edge**. The enemies start on **different random squares of the right side** (the right edge on 3×3, the two right-most columns on larger maps).

Units may share a square, but **at most 4 units (any mix of sides) fit in one square** (`CAP` in the script). There is no friendly fire.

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

Ranged distance and knock-back adjacency are Chebyshev (diagonals count as 1); movement distance is Manhattan (diagonal = 2). Ranged reach is therefore `AP − 1` squares. Ranged cost is measured from where you will be at that point of your plan. Hovering a ranged target highlights the track and shows `dist n`. **Actions are identical on every map**: nothing about move, melee, ranged or guard changes with board size (a per-map ranged cap and a per-round limit on how often an action may be used were both considered and rejected).

Details that were decided deliberately:

- **A shot is locked in at planning.** If someone steps onto the shooter's square afterwards, the shot still goes to its target square.
- **You can't shoot the unit sharing your square**, but you can always shoot a *different* square, even while sharing. To hit a unit in your square, melee it or step away and shoot.
- **One attack hits one unit.** If several enemies share the target square, you choose which one when planning (a small popup floats above the Melee / Ranged button you pressed, centred on it, with the choices side by side; hovering a choice highlights that enemy's card and token) — except when a melee clash applies (see below).
- **Guard blocks only one hit per step**, and it blocks the **heaviest** one (melee 3 beats ranged 2). Two simultaneous hits: the other still lands. **(open — see §9)**

### 3.3 Step resolution

Each unit's Nth planned action resolves on step N, all together. Within a step:

1. Guards go up.
2. Moves happen. (A planned move is aimed at a square. If a knock-back has left the unit farther from it than the move's cost, it covers as many squares as the cost allows toward it instead of teleporting. Moving also cools the character's **heat**, §4.5.)
3. Melee clash check (§3.5).
4. Attacks resolve (each ranged shot adds 1 **heat** to its shooter, §4.5); damage is applied after all attacks, with guard blocking the heaviest hit per unit.
5. Knock-back (§3.4).
6. All guards drop (guard only covers the step it was played in).

AP is **not** time. An earlier experiment that treated AP as time was reverted because it was unintuitive.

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
- **One time limit for the whole clash** (`CLASH_TIME` = 2 s, `CLASH_TIME_MULTI` = 2.5 s when the clash is against 2 or more enemies (more allies add no time); a bar under the row shrinks and turns red in the last 30%). The clock starts when the prompts become clickable. If it runs out, the clash is lost. Tune the times in play.
- **Opening animation:** before the minigame, every sword in the clash swings at once (each aimed at an opponent), the blades meet in the middle of the square with a spark, then the square zooms in. Every melee swing faces the unit it is aimed at; with no one to face (a miss) it falls back to the other camp's side (allies swing right, enemies left, since allies stand on the left of a square and enemies on the right).
- **Win:** every ally's strike lands, so each enemy in that clash takes **one hit per ally** (3 allies = 3 hits = 9 damage) and is knocked back.
- **Lose:** each enemy in that clash hits one of the clashing player characters (chosen at random). The other allies are not hurt.
- **After a clash, only the losing side is thrown clear** to adjacent squares (all of them, hit or not); the winners keep the square. Allies and enemies that both lost (separate clashes on one square) land on **different** squares; each side tends to land together (`CLASH_SHARE_PCT`, 60% per unit) but not always. If no clean square has room, any adjacent square with room is used.
- Clashes in the same step play one after the other (the panel names who is clashing with whom). The human always does the clicking.

**Row length.** Every enemy has a clash range `{min, max}` (default 3–6) in the `UNITS` table. The row is the **sum** of the rolls of the enemies in that clash. The miss limit stays at two. Bosses or special enemies can use bigger ranges (e.g. 6–10).

Allies do not shorten the row; their advantage is the payoff (more hits on a win, only one ally hurt on a loss). Tune with the miss limit; a future timer will add pressure on top.

Input is ignored for the first half second so the player can get ready. There is currently **no timer**. **(planned — see §7)**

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
| Gang-up (melee types) | `+0.4 ×` extra enemies striking the same square on the same step (max 2); never a must |
| Style taste | per type (§4.3) |

7. **Choice.** Take every plan within 0.35 of the best score and pick one **at random**, so the enemies don't always do the same thing.

### 4.2 Shared movement and shooting rules

- **Long moves:** plan generators pick any square within the unit's remaining AP in **movement distance** (cost = |Δx| + |Δy|); half the time the best-scoring one (usually the closest to the target), otherwise a random one. Enemies close in with one action like a player can.
- **Shooting:** cost is `1 + distance`; a plan only shoots when the target is within `AP − 1` squares, and never at the unit's own square.
- **Knock-back and clashes** are not planned around beyond the coin flip; push squares are random.

### 4.3 Per-type behaviour

| | **Melee Chaser** 👾 | **Ranged Sniper** 👹 | **Hybrid Fighter** 🧟 |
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
- **Decision:** the commander plans twice: normally, and with the command (1 AP less, the plan starts with the `📢` action). The command is issued when its best plan score plus `0.35 × followers + 0.5 × target quality` (`score / 3`, capped at 1) beats the normal plan's best score (`CMD_BASE`, `CMD_Q`). So it can decline.
- **Order:** the commander plans first; the other enemies plan after it.
- **Followers (and the commander itself):** the target counts as a hot player: aim 90%, hurting it weighs `×3.5` (`CMD_W`), the Sniper's heat target is replaced by the command's target, and a Chaser's distance term and closing-in rule are measured to the target, with its pull `×1.8` (`CMD_PULL`).
- **Duration:** the round it is issued and the next one (`CMD_ROUNDS`), 1 AP only at issue. It ends at the start of a round when two rounds have passed or when the commander or the target is dead; that round is the shared **cooldown** (`cmdCool`). A dead follower is not replaced. Nothing is stored in the battle itself, so a command never changes the board.
- **Shown as:** `📢` badge on the commander's first step, `📢` on the commander and followers and `🎯` on the target (on the board and in the cards), a banner `📢 협공 지휘 n/2` with the target, and a battle-log line.
- **Counter-play:** the plan is visible; moving or guarding the target, or killing the commander, ends the second round.

*Measured so far (first small tests, to be tuned in play)*

- The commander issues the command in about 77–83% of the rounds where it may (25 of 30, 23 of 30).
- Sniper followers engage the target (end within 1 square or shoot it) far more often: about 4 → 20 of 40 on 4×4.
- Chaser followers close in only slightly (average end distance to the target 2.00 → 1.85 on 4×4, 1.68 → 1.55 on 5×5): many cannot reach it within one round's AP anyway. `CMD_PULL` and `CMD_W` are the knobs.
- A robustness fix came with it: when a plan generator finds no legal move it now falls back to a guard instead of failing.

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

**5. Gang-up (outnumbering), not a must**

- **Who:** melee types only. The Sniper never gangs up.
- **Candidates:** look at melee strikes earlier enemies already committed to, as (step, square) pairs. Build plans that walk to that square (if within the unit's AP), guard until that step, melee there, then fill the rest of the AP (60% melee, 40% guard).
- **Score:** `+0.4` (`GANG_BONUS`) for each of the unit's melees on the same square and step as a committed melee, at most 2 partners, **scaled by how often that melee actually connects** in the sampled outcomes (a gang-up on an empty square earns nothing).
- **Empty-square attacks:** every melee and shot is also scored by how often it connects. The flat taste bonuses (melee `+0.35`, Hybrid shot `+0.12`, Sniper shot `+0.35`) only count connecting strikes, and each strike that does not connect costs `WHIFF = 0.3`. Measured on a far-apart 4×4 position: plans striking an empty square fell from 20% to 0% (Chaser) and from 72% to 4% (Sniper).
- **Order:** enemies plan in order, so **later** enemies join **earlier** ones. Enemy A has nobody to join.
- **Measured:** over 40 rounds, rounds with a 2-vs-1 or 3-vs-1 gang-up rose from about 50% to about 78%.

**6. Self-protection weight**

- **Score:** `w × (own HP at the end)`: Chaser 0.4, Hybrid 0.65, Sniper 0.9.
- **Effect:** the Sniper avoids ending where it can be hit; the Chaser accepts trades.

**7. Random pick among near-best plans**

- **Rule:** every plan within `0.35` of the best score is "good"; one is chosen **uniformly at random**, not by score.
- **Effect:** the same position gives different plans in different rounds, so enemies are not predictable. Clearly worse plans are never picked.

**8. Fewer samples in bigger fights**

- **Rule:** candidate plans and guessed player plans shrink with the unit count: `350·3/units` candidates, at least 110.
- **Why:** planning stays fast on 5×5 (about 0.3 s in total).
- **Cost:** more enemies means a slightly noisier AI.

### 4.5 Heat (anti-camping)

**How heat changes**

- Each ranged shot a character fires: **+1 heat** (in `simulateStep`).
- Each successful move: **−heat equal to the AP spent** on the move (`mdist`). There is no instant reset, so shuffling one square at a time barely helps.
- Heat persists across rounds.
- The character card shows `🎯견제 n`.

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

- **Layout:** three columns. **Your party on the left**, the **board in the middle** (the biggest square that fits; animation and text sizes scale with it) and the **enemies on the right**. The **action buttons sit in a bar at the bottom** (이동 Move, 근접 Melee, 원거리 Ranged, 방어 Guard, 되돌리기, 초기화, **전투!**; buttons the remaining AP can't pay for are disabled).
- **Unit cards** group each unit's **HP and AP together**: name, HP bar, HP number and AP dots. Filled dots are AP still unplanned; an enemy's dots show what its revealed plan spends. A player card also shows `🎯견제 n` when that character has heat (§4.5). Click any card (or the character on the map) to pick it; the picked card is highlighted. On narrow screens the columns move above and below the board.
- **Board:** icons (real tokens first, then ghosts) sit on **fixed positions that depend only on how many allies and enemies are on the square**, never on badges: allies left of the centre, enemies right, each team a column whose spacing grows with the tallest badge column (so badges don't pile onto each other) but never beyond keeping the icons inside the square, centred on the square's true centre (a lone side is centred; 1 vs 1 is a pair; **2 vs 2 is an exact 2×2 grid**; 1 vs 3 and 3 vs 1 are a single icon facing a column of three). At most 4 + 4 = 8 icons, because the cap of 4 holds both now and at the end of the round. Badges are **overlays** around the icons and are allowed to overflow the square; they never move an icon. The square's name label (A1, B2…) is an overlay too. Plans are drawn like this:
  - **Move → ghost token** where the unit will end up, a faded copy of its icon with a dashed ring, plus a **`n👣` badge = the step it arrives**. No path is drawn. Only the **final destination** is shown all the time; **earlier stops** (fainter, numbered) appear for focused units.
  - **Ranged → a thin, dashed, translucent arc bending upward like a parabola** (a symbol for "shot through the air", not always an arrow; it also keeps the line from covering the character at the landing square; never heavy, even when brightened) from the **centre of the shooter's icon** (its real token, or the ghost for the stop it fires from; it starts just outside the icon) to the **centre of the icon of the opponent expected on the target square at that step** (or the square centre if nobody is expected). It ends in an arrowhead and a **crosshair ring centred on that icon**; landing squares get a faint red tint. The shot's step badge (`n🏹`) also sits in the shooter's own **badge column** like every other action, and a **numbered pill on the middle of the arc** shows which step the shot is. Several shots by one unit at the same square **fan out**: each later step bends higher, so every shot stays a separate arc with its own number and you can tell which step goes where. A line **brightens** when its shooter, the line itself or its landing square is focused or hovered. Lines never block clicks. A stop that fires a shot always shows its ghost, so every line starts at a visible icon.
  - **Badge columns (move arrival `n👣`, melee `n⚔️`, guard `n🛡️`, ranged `n🏹`):** one badge style for everything (coloured pill, step number, then icon), attached **beside the unit's icon**: a column on the **left of allies** and on the **right of enemies**, stacked **top to bottom in turn order**. They sit by its ghost token, or by its real token when it acts before moving. A stop that carries an action always shows its ghost, even an earlier one. **Cap warning:** if more units are planned to arrive at a square on one step than it has room for (cap 4), those arriving ghosts get a **red dashed outline** with a glow (the arrivals compete for the free places in a random order, so any of them may be the one that is blocked).
  - **Focus and selection:** hovering a character (token, ghost or card) shows its full route while hovered. **Clicking** any character (yours or an enemy's, on its card, token or ghost) **picks** it: its route and highlight stay until you click it again or pick someone else, and only one character is picked at a time. Picking one of your characters also makes it the one you are ordering; picking an enemy leaves your ordering character as it was (it keeps a faint border), so you can inspect an enemy and still give orders. Nothing is picked automatically except your ordering character at the start of a round.
  - Hover a ranged target while planning to see the yellow track.
- **Below the first screen:** a collapsible **Battle log** and the **Rules** section.
- **Tuning** (⚙ 조정, collapsed at the top): stage links 3×3 / 4×4 / 5×5, AP, 아군 HP, 근접 피해, 원거리 피해, with 적용/초기화. Settings travel in the page address (e.g. `?n=4&ap=3&hp=8`). Permanent defaults live in the `VERSIONS` table (AP, player HP, melee and ranged damage per board size) and `ENEMY_HP` (per enemy type) in the script.
- **Screens:** main menu, stage/round banners and result screens (see Game flow in §2) are full-screen overlays above the board. The right-click context menu is blocked during the whole battle, so the last right-click of a clash can't open the browser menu.

### Animations

- Tokens **slide** between squares on moves and knock-back.
- **Sword swing:** an SVG sword held out from the attacker, blade outward, sweeping across the target.
- **Ranged:** a bow turned toward the target and an arrow flying along the line.
- **Hit feedback:** a square blinks red **only** when the unit on it actually takes damage. Misses, clashes and blocked hits do not blink.
- **Guard success:** when a guard really blocks a hit, a **blue clash burst** pops partly over the unit's **🛡️, which shakes** (the red 💥 is for clashes).
- **Clash:** the board dims and the clashing square **zooms in** to the middle of the map, showing the clashing units and shaking crossed swords. The **click prompts float above the magnified square**, inside the battle map. The square then shrinks back and the clash ends in 💥.

> The UI has been spot-checked in the preview browser (layout, a double clash with 11–14 prompts). It has not had a full visual review, so expect rough edges.

---

## 6. Balance notes

- Players have **8 HP**; enemies 10 / 8 / 6 (Chaser / Hybrid / Sniper). Melee hits for 3, ranged for 2. You are usually outnumbered (1 vs 2, 2 vs 3, 3 vs 4–5); enemy count and HP are the main knobs.
- **AP follows the stage:** 3×3 → 3 AP, 4×4 → 3 AP, 5×5 → 4 AP.
- Ranged reach is `AP − 1` squares (cost is 1 + distance).
- Losing a **double clash** costs 6 HP in total (two hits, taken by whichever of your clashing characters the enemies pick); winning it costs each enemy 3 of their HP. It is a big gamble for the player. Tune with HP, damage and prompt ranges.
- Higher AP lengthens plans and made repeated enemy melee more common until the repeat penalty was added.

---

## 7. Roadmap

### Near term
- **Plan readability (built; user feedback: better, but needs more improvement).** Ghost tokens for moves, thin lines for ranged shots, focus/pin/toggle for the full route (§5). Still on the shelf: a **step scrubber** (a 1–N control showing where everyone stands after each step) and a **plan strip on each card**. Add them only if this isn't enough on 5×5.
- **Clash pressure (planned):** a timer / click window so that not pressing in time counts as one failure.
- **Smarter push destinations** (and AI that plans around knock-back and clash outcomes).
- **Stage 1 tutorial (planned, not designed yet):** a short guided intro at the start of the 3×3 stage. Content and format are still to be decided.
- **Guard with more action (open):** ideas so far: a chance-based **parry** that returns damage when a guard blocks, or a small input/timing element. Not decided (§9).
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
Implemented first pass: click a unit card (or a character on the map) to select who you are ordering; the plan moves on to the next character when one runs out of AP; each character has its own colour. Enemies pick targets among the whole party.

Open questions:
- How a 9-action plan (3 characters × 3+ AP) stays readable on a crowded board.
- **Crowd cap (currently 4 per square).** It keeps squares readable, limits a lone character to at most 3 enemies in one clash, and makes occupying a square a way to block movement. The costs are blocked moves (a "failed" move can feel unfair), random tie-breaks when units race for the last spot, and it only matters at larger scales (on 3×3 with 3 units it never triggers). Without a cap, up to 8 units could stack on one square and the enemies could dogpile a single character. Open: should the cap scale with the map, or be per side (e.g. max 3 each)?
- Smarter enemy targeting (focus-fire the weakest character, protect their own, split up). The focus-fire part is now the Hybrid's Joint Command (see Special enemies below).

### Classes and player roles (implemented; numbers still to be tuned in play)

*Status: the class table (`CLASSES`), per-unit HP/damage (`maxHpOf`, `dmgOf`, `canShoot`), party by map, class tags on cards and the class tuning menu are implemented. The open-item table below is the checklist of what to watch in play (items 3, 4, 5, 8 are balance questions).*

Today every unit has the same damage (melee 3, ranged 2) and every player has HP 8. The plan is to move these values into a **class table shared by allies and enemies**. A class is a stat block plus a role; the Chaser/Sniper/Hybrid AI styles map one-to-one onto the classes.

| Class | Ally role | Enemy type | HP | Melee dmg | Ranged dmg | Ranged rule |
|---|---|---|---|---|---|---|
| Melee | 3rd character | Melee Chaser | 10 | 3 | **none** | Cannot shoot |
| Ranged | 2nd character | Ranged Sniper | 6 | **1** | **3** | Normal rule: `1 + distance` (min 2), reach `AP − 1` |
| Hybrid | 1st character | Hybrid Fighter | 8 | **2** | **2** | Normal rule |

Decisions:

- **One shared class table** for allies and enemies. It may be split later, because the protagonists are meant to become unique characters; keep the class data separate from the character (name, colour, portrait) so that split is cheap.
- **Ally HP follows the class** (Melee 10, Ranged 6, Hybrid 8). A full 5×5 party has 10 + 6 + 8 = 24 HP, the same total as today (3 × 8).
- **Party by map:** 3×3 = Hybrid only (shown as "당신"); 4×4 = Hybrid + Ranged; 5×5 = Hybrid + Ranged + Melee. This matches the roles the user asked for (1st hybrid, 2nd ranged, 3rd melee).
- **Hybrid 2 / 2** (was 3 / 2): the all-rounder does not lead in either, and its reward is flexibility (and, on the enemy side, Finisher + Joint Command).
- **Ranged class** trades melee for ranged: melee 1, ranged 3. Per AP this lifts its shot from 1.0 to 1.5 at distance 1 and from 0.67 to 1.0 at distance 2, against melee's 3.0 for the Melee class. Its safety is distance, not damage.
- **Melee class cannot shoot** (a 1-square, 2 AP shot was considered and **rejected**). Melee-class units exist to **cause clashes**: several of them piling onto one player character makes a longer, harder clash (§3.5), which is the tension the class is there to create. A shot from an adjacent square would let them hit while avoiding the clash, which cuts against that role. Its weaknesses stay on purpose: it must reach the same square, diagonal targets cost 3 AP to reach, and kiting Ranged units are hard to catch.

Open items and flaw check (resolve before implementing):

| # | Issue | Why it matters / proposal |
|---|---|---|
| 1 | Per-unit damage in code | `DMG` / `RDMG` are global (`CFG`, tuning menu). Used by: damage application, the clash winner's damage, guard "blocks the heaviest hit", AI lethal checks, the Finisher's "weak target" threshold (ranged damage 2), the tuning bar. All must read **per-unit** values (`dmgOf(k, type)`), and the tuning menu becomes a class table. A class with no ranged attack means the Ranged button is simply absent for it. |
| 2 | Per-unit max HP | `HP_P` is global; `maxHpOf` already handles enemies. The AI's target-wound term (`3·(1 − hp/HP_P)`), card HP bars, the debug panel and the result screens use `HP_P`. |
| 3 | Guard tie-break | "Guard blocks the heaviest hit": with Ranged 3 equal to Melee 3 the choice no longer matters for damage, but the Ranged class's melee 1 can now be the *lightest* hit; keep "heaviest" and verify. |
| 4 | **Ranged class's melee 1** in a clash | A clash winner deals melee damage. A Ranged unit that wins a clash deals only 1. Check that this does not make a Ranged unit useless in an unavoidable clash, and that the knock-back still helps it escape. |
| 5 | **Enemy Sniper gets stronger** | Ranged 3 against HP 6 allies (Ranged class): **two shots kill**. Against HP 8 allies a shot removes 3/8. The Sniper itself (HP 6) still dies to two ally ranged-class shots. Expect to retune heat, AP or Sniper HP after the first play. |
| 6 | Joint Command reach and Finisher assumptions | `targetParts` assumes melee reach = `mdist ≤ AP − 1` and ranged reach = `dist ≤ AP − 1`, and the Finisher uses "ranged damage 2". Both must use the class table. |
| 7 | **UI** | Cards show the class name and its melee / ranged damage; a class without ranged hides or disables that button. Rules `<details>` in Korean needs a class table. |
| 8 | **Melee class vs kiting** | With no ranged tool, a Melee unit cannot punish a Ranged unit that keeps its distance; the party's Melee character relies on its allies and on blocking routes. Watch this in play: if it feels useless, the answer should be movement or Ranged-unit pressure (heat, §4.5), not a ranged attack for the Melee class. |

Order of work: (1) agree the open items, (2) update the rules sections (§3.1, §3.2) and the tuning menu, (3) implement per-unit stats, (4) retune enemies.


### Special enemies
- **Bosses** with bigger clash ranges (6–10).
- **Hidden-information enemies:** a boss may hide part or all of its plan while normal enemies stay fully revealed. This is the intended home for the hidden-information idea (see §10).

### Hybrid Fighter redesign: Finisher and Joint Command (implemented; weights still to be tuned)

The Hybrid Fighter's identity is the **enemy leader that picks one player character and brings everyone down on it**. It replaces "hurt, so it backs off" (§4.3). Reasons for the choice: its target rule does not overlap the Chaser's (nearest) or the Sniper's (highest heat); a "retreat when hurt" rule overlapped the Sniper's retreat and dragged fights out; an "angrier when hurt" rule would make it too close to a Chaser; and a guard-counter type would almost never trigger, because the player sees every enemy plan and a blocked enemy only gives bonus AP.

**Two parts**

| Part | What it does |
|---|---|
| **Finisher (its own target rule)** | The Hybrid weighs one player character, the *weak target*, more heavily than the others. In shooter mode it tries to finish it with its own ranged shots (ranged damage 2). Same weighting style as heat: a weight, never a fixed command. |
| **Joint Command (a special action)** | The Hybrid spends AP to *command*. Up to **2 other enemies, chosen at random**, then treat the weak target as their focus target in their own planning. |

**Decided rules**

- **Cost:** **1 AP** (decided). It deals no damage and shows as a `📢` badge.
- **When:** the Hybrid can command from the **second round of a stage** on (decided: never in round 1). It does not need anyone to be hurt.
- **Range:** none. It works on **every map**, and the target does not need to be reachable by movement or ranged shots. Followers that cannot reach the target simply close in on it with their normal chase plans.
- **Followers:** at most **2**, picked at **random** among the other enemies (other Hybrid Fighters may follow too).
- **Order:** the command is decided **first in the round**, before the other enemies plan. Followers then decide their own actions around the focus target. Planning order therefore puts the commanding Hybrid first (this also changes who joins whose gang-up: the others can join the Hybrid's melee).
- **Resolution:** the command only affects planning. If the commander dies or is pushed away during the round, **this round's plans stay valid**.
- **Heat:** the target choice takes heat into account, so it often matches what the Sniper wants. If they differ, **the command wins**. Without a command, enemies act as before (the target choice still considers heat).
- **Obedience:** under a command, every follower treats the target like a hot player (the `hotP`/`hw` weighting the heat system already uses), whatever its type.
- **Showing it:** the target gets a `🎯` mark and the commander a `📢` badge, because enemy plans are revealed first and the player must be able to answer.
- **Only one command is active at a time**, even with several Hybrid Fighters (how the commander is chosen: see the open decisions below).
- **Removed:** "hurt, so it backs off". The Sniper keeps its own retreat rule.

**Target choice (decided direction):** a weighted sum of **HP (wounded), heat, isolation and reachability**, then a **weighted random pick** (not always the top one), a **penalty on the previous command's target** (rotation), and the command is **scored like a normal plan**, so with no good target the Hybrid may simply not command. Details and the rejected options: §9, question 5. The weights are still to be tuned in play.

**Command duration and cooldown (decided)**

- A command lasts **2 rounds**: the round in which it is issued, plus the next round.
- The **1 AP is paid only in the round it is issued**. In the second round the command mode simply continues, with no AP cost.
- The same chosen followers (up to 2) and the same target carry over to the second round.
- When the command ends, there is a **1-round cooldown** in which nobody can command. Round pattern: issued in round N, active in N and N+1, cooldown in N+2, a new command is possible from N+3 (never in round 1 of a stage).
- It **ends early** if the commander or the target dies. If a follower dies, it is **not replaced** (the command simply has fewer followers).

**Several Hybrid Fighters (decided)**

- Only one command is active at a time.
- The commander is chosen **at random with equal chance among the living Hybrids**, but if another Hybrid is alive, a Hybrid that **already commanded before is excluded**.
- The **cooldown is shared** by all Hybrids.
- A Hybrid that is not the commander acts as a normal enemy, and it **may be picked as a follower** (a target of the command's follower selection).
- "Already commanded before" means the **most recent commander only** (with 3 Hybrids it alternates with random mixing). A full cycle where nobody repeats until all have commanded was considered and not chosen.

**Recorded decision element (undecided, to look at later):** a **simulation-based target choice**: for each candidate target (at most 3), estimate the damage the followers would deal to it with the AI's existing look-ahead and pick the best. It is the most accurate way to pick a target, but costs more to build and run. To be judged after seeing the weighted-sum version in play.

---

## 8. Technical notes

- Single file `index.html`, vanilla HTML/CSS/JS, no build step. `snake.html` is the earlier prototype.
- `simulateStep(state, plans, i, clashFn)` resolves one step and is shared by the AI look-ahead and the real battle. `simulate` loops it. The battle plays steps one at a time so a clash can be decided by the player's clicks: it first runs a preview of the step (moves, clash detection), plays the move animation, runs the clash minigame if needed, then runs the real step with the outcome.
- Constants and defaults: `VERSIONS` table (AP per board size), `CLASS_DEF` / `CLASSES` (HP and damage per class) with `maxHpOf(k)`, `dmgOf(k, t)`, `canShoot(k)`, `ENCOUNTERS` / `enemyStyles(N)` (who fights on each map), `UNITS[k].clash` (prompt range), `CLASH_MAX_FAILS`, `CLASH_TIME`, `CAP` (units per square), `CLASH_SHARE_PCT` (losers landing together), and for the AI `STYLE_AI` (self-HP weight and guard-charge value per style), `GUARD_VARIANTS`, `GANG_BONUS`, `heatTarget` / `heatWeight`, and for the Hybrid's command `CMD_*` / `FIN_*` with the state `CMD`, `cmdCool`, `lastCmdr`, `lastTarget` (`prepareCommand`, `pickTarget`, `targetScore`).
- Distances: `dist` (Chebyshev: ranged, adjacency, knock-back), `mdist` (Manhattan: movement cost and range), `track` / `mtrack` (the squares passed through by a shot / a move).
- Flow: `N`, `AP` and the damage values are set per stage by `setStage(n)` (stage n uses an (n+2)×(n+2) board); `startStage(n)` builds the board and starts a match; `banner()` shows the stage/round banners; `showResult(won)` shows the end-of-match screen; `showMenu()` returns to the main menu.
- Plan display: `drawPlans()` redraws the ghosts, badge columns, icon positions, cap warnings and the SVG firing arcs from the current plans; `render()` rebuilds the squares and calls it. Focus state is `hoverU`, `picked`, `hoverCell` and `hoverLine`. `S[k]` carries `hp`, `pos`, `g` (guard up), `bonus` (guard-charge AP this round), `earn` (charge earned this round) and `heat` (§4.5).
- **Debug panel (development only, remove before release):** the floating `🐞 AI 로그` button opens a collapsible overlay with one entry per round: the command decision (who may command, followers, target score table with its parts and pick probabilities, plan scores with and without the command), every enemy's attitude, focus target, plan score and plan, and after the battle the HP changes. Buttons move it to another corner (↔ ↕), copy it as text, or clear it. It lives in one block marked `DEBUG` plus the calls `window.dbgRound?.` and `window.dbgResult?.`; AI code only exports `AI_DBG` and `cmdWhy` for it.
- Hosting: GitHub Pages from `main`, root. Repository: `jkj1362/joseon-duel`.

---

## 9. Open design questions

1. **Guard strength and action.** Should guard block all hits in its step instead of one (it currently blocks the heaviest one)? The guard charge (+1 AP next round) is the current reward for a good read. Wanted: more *action* in guarding, e.g. a **chance-based parry** that sends damage back, or an input element; still undecided. Other ideas (an extra allowed miss in a clash) are parked.
2. **Clash fairness.** Each player character now clashes separately with an equal share of the enemies. Open: should allies standing in the same square give any extra help (fewer prompts, a higher miss limit) beyond splitting the enemies?
3. **Ranged versus melee balance.** Ranged can't hit your own square, which makes melee the counter to a sniper in your face; does that hold at 3–4 AP and on larger boards? Ranged costs `1 + distance`, so a 3-AP unit shoots once per round at range 2 or less; the heat system is the answer to standing still and shooting.
4. **Difficulty curve** across party sizes and board tiers.
5. **Choosing the focus target when nobody is hurt (Hybrid Finisher / Joint Command).** All player characters can be at full HP, so "lowest HP" alone is not enough; the Hybrid should still be able to command from round 1. Ideas so far (none chosen yet):

| Idea | Target rule | Pros | Cons |
|---|---|---|---|
| Wounded | lowest HP | clear, easy to read | useless when all are at full HP |
| Heat | highest heat (§4.5) | consistent with the Sniper, punishes camping | often the same character every round |
| Isolation | farthest from its allies | punishes splitting up | can be unfair when the map is small |
| Few escapes | fewest free squares within its move range (corners, edges, crowded) | a real "cornered" meaning | **Rejected:** blocking squares does not limit movement in this game, so cornering means nothing. May be revisited if enemy positions ever restrict where you can move. |
| Reachability | how many enemies can hit it this round (sum of reach) | makes the command actually pay off | favours the character nearest to the enemies |
| Guard charge | holds pending bonus AP (`bonus`) | denies the reward for a good guard | rarely applies |
| Threat | dealt the most damage last round | feels like revenge | needs bookkeeping; punishes success |
| Rotation | not the target of the last command | avoids a permanent victim | randomises, less "strategic" |

**Decided:** a weighted sum of **wounded (HP) + heat + isolation + reachability** (weights to be tuned), a **weighted random pick** instead of always the top one, a **penalty on the previous command's target** (rotation), and a command scored like a normal plan, so a Hybrid with no good target may simply not command. Not adopted: few escapes (above). Undecided: the simulation-based choice (§7, to be judged later).

6. **Should the Ranged class lose Guard? (thought experiment, not implemented)** Capability split: Melee has no ranged attack, Ranged would have no guard, Hybrid keeps everything. It would apply to **both the ally Ranged class and the enemy Sniper** (shared class table).

| Effect | What changes |
|---|---|
| Defence | Only distance and movement; a Ranged unit that gets caught cannot block (its melee is 1, so it also loses clashes cheaply). Party interdependence grows: the Melee ally has to screen it. |
| AP economy | No guard charge (+1 AP) for Ranged; high efficiency per AP, no sustain. |
| Idle AP | Guard is today's filler action. Decide whether unspent AP may simply be left unused (and lost). |
| Enemy Sniper | HP 6, ranged 3, no guard: dies to two ally Ranged shots. Its AI (guard as filler, guard-charge weight in `STY.guard`) needs rework. |
| Fit | Matches "ranged camping should be costly through enemy reactions": a camping Ranged unit cannot block the Chaser that closes in. |
| Risk | Ally Ranged becomes too fragile (HP 6, melee 1, no block); if so, raise its HP to 7–8 or soften the enemies' preference for it. |

How to try it: a `guard` flag per class in `CLASS_DEF`, hide the Guard button, remove guard from the AI's plan generation for those units.

---

## 10. Decisions and experiments (history)

| Idea | Outcome |
|---|---|
| Treat AP as time (an action of cost 2 takes two ticks) | Tried, **reverted** — unintuitive. |
| Merge melee and ranged into one "attack" | Rejected; kept separate (melee 1 AP own square, ranged 2+ AP). |
| Show enemy **targets only** instead of full plans | Tried, **reverted** — hiding movement turns the game into guessing, and a sniper could run away indefinitely. With full reveal the player can see and cut off its retreat. |
| "Engaged units can't be shot at" | Tried and **removed** — shots are locked at planning; only "can't target your own square" remains. |
| Melee clash depends on chosen target | Tried, **reverted** — clash takes priority over target choice. |
| Allies shorten the clash row (-1 prompt per extra ally) | Tried, **removed** — unintuitive and needs extra explanation. Allies keep the bigger win payoff only. |
| Loss in a 3-vs-1 / 2-vs-1 clash hits every ally | Considered, **not chosen for now** — a lost clash hurts one random ally (rule A); to be re-tested if grouping up proves too strong. |
| Plan overlay with path arrows for every unit, ghost tokens and focus-only highlighting | Tried, **reverted** — far harder to read: all paths at once crossed each other and fading non-focused plans hid information needed for timing. Replaced by ghost tokens for moves, thin lines for ranged shots, numbered melee/guard badges and hover/click focus (§5). |
| Showing an enemy already moved (preview of its end position) instead of ghosts | Discussed, **not chosen** — mid-round positions matter because attacks resolve at their own step. |
| 4×4 board | Built, briefly closed, then **re-opened** with 2 vs 3 (and 5×5 with 3 vs 4–5). |
| Three stages, main menu, result screens, Korean UI | Built. 3×3 → 4×4 → 5×5; the game is named 예측 턴제 전투. |
| Ranged cost `1 + distance` vs `distance` | `distance` (1+) was tried: a shot reached the whole board and could be spammed. **Returned to `1 + distance` (2+).** |
| 5×5 AP 3 vs 4 | 3 was tried (too tight on 5×5), **returned to 4**. AP is 3 / 3 / 4. |
| Move range as a diamond (diagonal step = 2) | **Adopted**: free movement made the game too easy; ranged keeps square (Chebyshev) range, knock-back stays 8-neighbour. |
| Melee buff (damage 3, ranged 2; enemy HP 10 / 8 / 6) | **Adopted** instead of nerfing ranged reach. Players keep 8 HP. |
| Per-round limit on how often one action can be used | **Rejected** — "too strange". |
| Per-map cap on ranged distance | **Rejected** — every action must work identically on every map. |
| Heat (aggro) against standing still and shooting | **Adopted** (§4.5); decays by the AP spent moving instead of resetting, to avoid abuse. |
| Chaser closing-in rule (−0.8 for not moving first) | **Added** after Chasers were seen standing in guard instead of chasing. |
| Hybrid Fighter's "hurt, so it backs off" rule | Found to have been added with the Hybrid itself, never discussed with the user. **Removal decided** and replaced by Finisher + Joint Command (§7). |
| Hybrid identity candidates: Finisher, Joint Command, guard counter, "angrier when hurt" | **Finisher + Joint Command chosen.** Guard counter dropped (enemy guards rarely matter: the player sees every plan and a block gives bonus AP). "Angrier when hurt" dropped (too close to the Chaser, and easy to exploit). |
| Hybrid command: cost, start, target rule | **Decided:** cost 1 AP; never in round 1, from round 2; target by HP + heat + isolation + reachability with weighted random pick, rotation penalty and the freedom not to command. "Few escapes" **rejected** (blocking does not limit movement here). Simulation-based target choice recorded as a later option. |
| Command duration; several Hybrid Fighters | **Decided** (§7): 2 rounds (1 AP paid only when issued) + shared 1-round cooldown; one command at a time; commander chosen at random among living Hybrids, excluding one that already commanded while another is alive. Early end on commander/target death (followers not replaced) and "already commanded" = the most recent commander only are confirmed. |
| Class table: roles and stats for allies and enemies | **Decided** (§7), not implemented. Shared table (may split later for unique protagonists), ally HP by class (10 / 6 / 8), Melee class has no ranged attack (a 1-square 2-AP shot was rejected: melee units exist to cause clashes), Hybrid 2 / 2, Ranged class melee 1 / ranged 3. |
| Hybrid Finisher + Joint Command | **Implemented** (§4.3, §7). First tests: the command is issued in about 80% of the allowed rounds, Sniper followers engage the target much more, Chaser followers only slightly (weights `CMD_PULL`, `CMD_W` to tune in play). "Hurt, so it backs off" removed. |
