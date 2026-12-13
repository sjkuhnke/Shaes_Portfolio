# Comprehensive Trainer AI Guide

This guide explains the Trainer AI in Pokemon Xhenos: what it does on every turn, how it works internally, and how to read its debug output to find out why it made a particular decision. It describes the current engine (`AIV2` and the classes around it). The older heuristic AI (`scorePokemon` / `scoreMove`) is gone; if you remember that system, section 1.4 maps its ideas to the new one.

**How to read this guide**

- **Just want to fight better?** Read the TL;DR, then sections 1, 3 (difficulty), 10 (how the AI learns your habits), 12 (sacking) and 22 (practical advice). Skip the formulas.
- **Want to know why the AI did something?** Read section 16 first (reading the debug log). It sends you to the sections that explain each number.
- **Want the algorithms?** Read in order. Every chapter starts with a plain-language summary and then goes under the hood, with the class names to look in.

**Conventions used throughout**

- **Eval points**: the AI's one currency. 100 points is roughly one healthy Pokemon (weighted by how much that Pokemon matters to its team). Positive is good for the AI.
- **Rows and columns**: the AI's options are the *rows* of a table, yours are the *columns*. Each cell says how good the position is for the AI if both sides do those two things.
- **Slots** are 0-based team positions in logs: `Switch->3` means the Pokemon in slot 3 of the AI's team array.
- **Probabilities** shown in logs and in the betting UI are the AI's final sampling chances for the turn.

---

## TL;DR

1. Each turn the AI treats the battle as a **simultaneous-move game**. It lists its options (moves, switches, pivot-and-switch plays) and yours, **simulates every pair** with the game's real battle code, scores the resulting positions, and solves the table for a **mixed strategy**: a set of probabilities that is hard to exploit.
2. It then **rolls dice** over those probabilities. A 5% option really is played about 5% of the time. That is deliberate: a trainer that always did the "best" thing would be trivially predictable.
3. It **never reads your chosen action**. It does know your full sets (moves, items, abilities, stats), because team sheets are open.
4. It learns **your habits** across battles and blends a counter-strategy into its equilibrium, up to about 30% of the mix once it is confident. Players with strong habits get punished; players who play the AI's own idea of good play are not.
5. **Difficulty only changes two things**: NORMAL cannot switch out voluntarily, and EXTREME picks its lead pokemon from your team. Everything else is identical.
6. It **values Pokemon individually**. A low-value bench mon can be thrown in front of a hit to spare a valuable one (a **sack**), and the AI plans the replacement that comes out afterwards.
7. It thinks **one turn ahead**, plus a set of evaluation terms that stand in for what happens after (sleep, charging moves, pending recovery, hazards). It does not plan multi-turn lines. Most "weird" AI plays trace back to that horizon or to how a position is scored. Section 20 lists the known weak spots honestly.
8. Everything it did is printable. With debug on, each decision dumps the payoff table, the evaluation breakdown, what it expects you to do, and the final probabilities (section 16).

---

## 1. Core AI Philosophy & Architecture

### 1.1 A game, not a scoreboard

In Pokemon both players pick an action at the same time and then the turn resolves. Whether "Earthquake" is a good move depends on whether you also click Earthquake, switch, or set up. There is no best move independent of what you do; there is only a best *mix* of moves given what you might do.

This is the structure of rock-paper-scissors, and the standard solution is the same: play each option with a probability chosen so that no opposing strategy can profit from knowing it. That is an **equilibrium** of a zero-sum matrix game.

```
                      YOU: Flamethrower   YOU: Switch->2   YOU: Swords Dance
AI: Earthquake              +40               -10               +55
AI: Switch->3               -5                 +20              -30
AI: Protect                 0                  0                -15
```

Each cell is a number the AI computed by actually simulating that pair of actions and scoring the resulting position. The solver finds the AI's row probabilities that maximise its guaranteed payoff against the *worst* column you could choose. In real positions many rows turn out clearly bad, one or two are good, and the equilibrium is often close to "play the best row", with some mixing when your best reply depends on what the AI does.

### 1.2 What the AI knows and does not know

| Known to the AI | Not known to the AI |
|---|---|
| Your whole team: species, HP, status, stat stages, moves, PP, items, abilities | The action you chose this turn |
| Field state: weather, terrain, hazards, screens, turn counters | Your future plans |
| What you did in earlier turns (through the habit model, section 10) | Hidden counters such as exactly how long a sleep will last (it uses the average) |

Two engineering rules enforce the "no peeking" promise. The snapshot the AI plans on strips statuses that record a decision already made this turn (`SWAP`, `TEMP_SWITCHING`) from your side, so your pending switch cannot leak. And lead selection takes your *team*, never your selected lead.

### 1.3 Design principles

1. **One source of truth for mechanics.** The AI does not have its own copy of the damage formula or the rules for Intimidate. It runs the real `move()`, `swapIn()` and `endOfTurn()` code on cloned Pokemon inside a sandbox (`SimContext`). Mechanics added to the game are understood by the AI automatically, and a bug fixed in the game is fixed for the AI.
2. **Expected values, not cliffs.** Chance events become weighted branches (an 85%-accurate move is an 85% branch and a 15% branch; a roll that may or may not KO splits into a lethal and a survivable branch). Positions are scored as probability-weighted averages.
3. **One currency.** Material, matchup, hazards, status, sleep, tempo are all eval points, so any two options can be compared directly. Tunable weights multiply the terms but, in self-play, the engine proved insensitive to them (section 18).
4. **Purity and determinism.** Planning draws **no** random numbers from the real game stream. The only draw in a decision is the final sampling step. Planning also leaves every real object untouched; a test fingerprints the real battle before and after a decision, 10,000 times, to prove it.
5. **No special cases by move name where a simulation can do it.** A move like Counter or Destiny Bond is handled by the simulation that already runs it, not by a bonus.

### 1.4 If you remember the old AI

| Old system | What replaced it |
|---|---|
| `scorePokemon` (matchup buckets, switch decisions) | The payoff matrix: switches are rows, scored by simulation |
| `scoreMove` (damage, utility, +/- bonuses per move type) | Simulation of the move + the evaluator. Setup, hazards, screens, status moves are just rows whose resulting position scores higher or lower |
| Aggression scaling above Normal | Gone. Difficulty is two gates (section 3). "How hard it punishes habits" is one knob, `alpha` |
| Weighted randomisation for unpredictability | The mixed strategy itself, then a sampling step. Randomness is now a result of the math, not an add-on |
| "Switch if the matchup score is below X" | The AI only switches when the matrix says it beats staying in, plus a small switch tax (section 6.5) |
| Sacrificing mons: not possible (a switch-in that faints was forbidden by a sentinel score) | First-class: sack candidates, guard rules, planned replacement (section 12) |

---

## 2. Anatomy of One Decision

The whole pipeline runs inside `AIV2.decide`, which calls `AIV2.plan` for the heavy part. On a 6v6 position it took 4 to 10 ms per decision when measured at the end of Phase 8.

```
 real battle state
        |
        v
 [1] Snapshot            SimState.snapshot    clone both sides, strip "already decided" statuses
        |
        v
 [2] Mon weights         MonWeights.compute   how much is each Pokemon worth to its team?
        |
        v
 [3] Action lists        ActionGen            AI rows (moves, switches, pivots, sacks)
        |                                     player columns (moves, a few switches, pivots)
        v
 [4] Payoff matrix       MatrixBuilder        simulate every (row, column); score with Evaluator
        |
        v
 [5] Sack guard          SackAnalysis         drop sack rows that do not clearly beat staying in
        |
        v
 [6] Prune + solve       dominatedRows, Solver   remove strictly worse rows; regret matching
        |
        v
 [7] Habit model         PlayerReader/PlayerModel   predict your mix, blend a counter-strategy
        |
        v
 [8] Shape + sample      Shaper               cut tiny probabilities, roll once
        |
        v
 chosen action  ->  MoveDecision (move, or switch, or pivot-and-switch)
```

**Before the matrix** `decide` handles a few situations that have exactly one answer:

- A scripted encounter's opening turn (fixed move).
- A trapped mon with nothing but Struggle (the only possible action).

Everything else goes through the matrix, including turns where the AI is locked into a move: the valid move list is already narrowed to the forced move and switching can still compete if it is legal.

**What is pure and what is random.** `plan` is a pure function of the position and of the habit model's counts. `decide` additionally (a) records what you did last turn into the model, (b) samples, and (c) writes debug output and betting-UI text. The single random draw happens in step 8.

**Thread safety.** Decisions are serialized behind one lock, because the AI shares static tuning constants and caches.

---

## 3. Difficulty Modes

One engine runs at every difficulty. Difficulty is decided in exactly one place (`AIConfig.forDifficulty`) and only flips two switches.

| | NORMAL | HARD | EXTREME |
|---|---|---|---|
| Voluntary switching (`allowVoluntarySwitch`) | **Off** | On | On |
| Picks its own lead (`selectLead`) | No | No | **Yes** |
| Everything else (simulation, matrix, solver, habit model, sacking, tuning) | same | same | same |

In battle, EXTREME plays exactly like HARD. Its edge is the lead.

### 3.1 What "no voluntary switching" means in NORMAL

NORMAL does not generate plain switch rows, with these exceptions that are always allowed:

- **Pivot moves** (U-turn, Volt Switch, Baton Pass and similar) keep their switch.
- **Perish Song at 1**: the active mon is lost at end of turn anyway, so switching is legal at every difficulty and the matrix decides.
- **Struggle-only**: switch rows are generated next to the Struggle row, and the matrix decides.
- **Dead turn**: when none of the AI's moves improves the position against the current foe (checked by simulating each move against a foe that passes, with an improvement threshold of 1 eval point), the switch rows are unlocked for that turn. This stops NORMAL from clicking a pointless move forever.

Because sacking needs switching, plain sacks are a HARD and EXTREME behavior. NORMAL can sack only through a pivot move, a dead turn, Struggle-only, or Perish at 1.

### 3.2 EXTREME's lead selection

At battle start EXTREME examines your team and plays a one-shot version of the same game to choose its lead (section 14). It cannot see which lead you chose.

### 3.3 What difficulty does not change

If a particular trainer should feel stronger or weaker, the intended levers are a per-trainer evaluation **style** (the `EvalWeights` profile) or an override, not a difficulty tier. A regression test asserts that NORMAL and HARD configs differ only in `allowVoluntarySwitch`.

---

## 4. Simulating a Turn

*Summary: for each pair (AI action, player action) the AI plays one full turn on cloned Pokemon using the game's real rules, and keeps the few distinct outcomes with their probabilities.*

Code: `SimState`, `BattleSimulator`, `SimPolicy`, `SimContext`, `Branch`.

### 4.1 The snapshot and copy-on-write forks

`SimState.snapshot(self, foe)` clones the field and gives each side a **trainer shell**: a copy of the trainer whose active Pokemon (and any slot an action names) are real clones, while untouched bench Pokemon are shared with the original. A **fork** per matrix cell clones only what that cell will touch (the actives, plus a switch target). Rules enforced by design and by test:

- A Pokemon object is never mutated while it is shared with another branch, cell or the real battle.
- The real battle's teams, field and `trainer.current` are bit-for-bit unchanged after a decision.

### 4.2 The order of a turn

`BattleSimulator.simulateTurn(root, aiAction, playerAction, cfg)` runs four steps, in the same order as the real game:

1. **Pre-move switches.** Plain switches happen first. If both sides switch, the faster side's switch happens first (real `getFaster`, including Trick Room and speed ties resolved deterministically).
2. **Moves**, in priority order, then speed. A move that is blocked, immune or unusable simply does nothing. A pivot move that moves first lets its user's replacement come in before the foe moves; a pivot that moves second hands out a free switch (section 13).
3. **End of turn**: weather, poison, burns, Leech Seed, Wish, Future Sight landing, Perish counters, Yawn becoming sleep, and so on, using the real `endOfTurn()`.
4. **Forced replacements** for fainted actives, chosen by the same function the real battle uses (section 13).

### 4.3 Turning randomness into branches

The sandbox never rolls dice. Every chance event is either **played as its likely outcome** or **split into branches**. The rules (`SimPolicy`, `BattleSimulator`):

| Event | Rule |
|---|---|
| Accuracy | Split into hit and miss when the chance is between **5% and 95%**. Outside that range the likely outcome is played (95% or more always hits, 5% or less always misses). |
| Damage roll | Unsplit hits use the **mean roll, 0.925** (the average of the 16 rolls, 0.85 to 1.00). |
| Knockout chance | If a damaging hit has a KO probability between 5% and 95%, the hit splits into a **lethal branch (maximum roll)** and a **survivable branch (minimum roll)** weighted by the real KO probability. This is why you see things like `p=0.24 ... fainted=true` and `p=0.76 ... hp=22/185` in logs. |
| Secondary effects that cause status or flinch | Split when the chance is between **10% and 90%**. Other secondary effects (stat drops, for example) use the majority outcome, which means **they proc only at 50% or more**. |
| Crits | Folded into the damage distribution (`DamageRange`), so a crit that matters shows up as part of the KO probability, not as its own branch. |
| Multi-hit moves | The expected hit count, with the hits treated as correlated (slightly overstates variance). |
| Forced random switches (Whirlwind, Roar, Dragon Tail, Circle Throw, Red Card) | One branch per possible switch-in. Dragon Tail commonly produces 3 to 5 branches. |
| Metronome | Averaged over a small fixed sample of moves (4), the same sample in every cell so rows stay comparable. |

The number of branches per cell is capped (`branchBudget`, default 4). When more outcomes exist, the least likely branches are merged into one so probabilities still sum to 1.

### 4.4 Determinism

Entering a simulation scope pushes an isolated random stream seeded from the policy, and leaving it pops it. A speed tie inside the simulator resolves by a deterministic tiebreak rather than a real coin flip. Consequence: running the same decision twice on the same position gives the same payoff matrix.

### 4.5 Speed: caches

`SimCache` stores two content-keyed tables:

- **Edge cache**: the full-HP 1v1 duel value for an ordered pair of mons (used for Pokemon weights). HP, status and stages are not part of the key, so one entry serves the whole battle.
- **Range cache**: `DamageRange` for a (attacker, defender, move, field) combination, with HP, status and stages in the key.

Both are bounded (32,768 entries each) and cleared at the start of each self-play battle. A **VERIFY** mode recomputes every hit and compares it (the Phase 8 run re-checked 83,096 hits with no mismatches). At Phase 8 the edge cache hit rate was about 98% and the range cache about 80%.

### 4.6 What the simulator does not model (deliberately)

- **Anything past the end of the turn**, apart from the effects the evaluator prices (section 7).
- **"Switch again" requests triggered on entry** (Eject Pack and similar) in lead and replacement entry simulation. They are dropped there.
- **Stat-drop style secondary effects below 50%**: they are not simulated at all (see section 20).
- **Your foe-switch options beyond the top few columns** (section 6.4).

---

## 5. The Damage Primitive: `DamageRange`

*Summary: before anything is simulated, the game's damage code answers "what does this move do to that target" as a small probability distribution, not a single number.*

`Pokemon.calcRange` returns a `DamageRange` describing one move against one target:

- **Per-hit outcomes**: the 16 damage rolls, mixed with the crit outcomes (and Chromo Beam style bonus outcomes), each with a probability.
- **Accuracy** as its own field. It is deliberately *not* folded into the KO probability, so branching can split on it separately.
- **Flags**: usable, immune, reflected (Magic Reflect style), never-kills (False Swipe), endures-at-full (Sturdy, Focus Sash).
- **Hit count** distribution for multi-hit moves.

Three questions the AI asks of it:

| Method | Meaning |
|---|---|
| `expectedCapped(hp)` | Expected damage actually dealt to a target with `hp` HP, accuracy included, capped at the HP (or `hp - 1` through an endure effect) |
| `koProb(hp)` | Chance that one successful use deals at least `hp`, over rolls and crits (0 through Sturdy / Focus Sash at full HP) |
| `dealsDamage()` | Whether any outcome is above zero |

The **chance a move knocks out a target in one use** is `accuracy x koProb(hp)` (`Evaluator.koChance`). The AI's threat check, the matchup score, the last-ditch bonus and the sack logic all use that same quantity.

Known simplification: for a multi-hit move, `koProb` treats the hits of one use as perfectly correlated, which overstates variance a little.

---

## 6. The Action Lists: Rows and Columns

*Summary: the AI cannot simulate every possible thing, so it builds a short list of sensible actions for each side. Short lists keep the table small enough to solve quickly and keep probability from being split among silly options.*

Code: `ActionGen`, `Action`, `ActionKind`.

### 6.1 Action kinds

| Kind | Meaning | Label in logs |
|---|---|---|
| `MOVE` | Use a move | `Flamethrower` |
| `SWITCH` | Switch to a bench slot | `Switch->2` |
| `MOVE_THEN_SWITCH` | A pivot move followed by a switch to a named slot | `U-Turn->Switch->1` |
| `PASS` (a MOVE with no move) | "Do nothing". Used only as a probe in dead-turn checks and as the player's column when the player has no actions | `Pass` |

Slots are always 0-based team indices.

### 6.2 The AI's rows

1. **Useful moves.** Every valid move, minus rows that provably do nothing this turn (`usefulRows`):
   - Sleep Talk and Snore while awake.
   - Hazard moves that the game's own `isHazardUseful` check rejects.
   - Damaging moves that `calcRange` reports unusable right now (Fake Out and First Impression after the first turn, Dream Eater on an awake foe).
   - If *everything* would be dropped, the unfiltered list is kept (the simulation plays out a failed move).
2. **Struggle.** A mon with no valid move gets a single **Struggle** row (`effectiveMoves`). Struggle is a real row with real recoil, and the switch rows compete with it. A Struggle-only AI is therefore not forced to swap: staying in and dying can be better than giving up the turn.
3. **Pivot rows.** For every pivot move that is useful against the foe, the AI gets one `MOVE_THEN_SWITCH` row per switch target, *instead of* a plain pivot row. That is how the AI chooses its pivot target.
4. **Switch rows** (HARD and EXTREME, or NORMAL under the exceptions in section 3.1). The targets come from the **bench plan**:
   - The top **answers**: bench mons ranked by a cheap type-matchup against your active (resistances and immunities rank high). With the default cap of 5 switch rows, 3 answers are kept.
   - Up to 2 **sack candidates**: the lowest-valued bench mons that are worth less than 0.8 times the active mon's value (section 12). Sack candidates are never pruned away by the answer cap.
5. If the AI **cannot switch** (trapped), there are no switch or pivot-switch rows.

### 6.3 Choice items

A Choice-item holder that is not yet locked does not count a status move as an "action" when deciding whether a turn is dead, because clicking it would lock the mon into the status move.

### 6.4 The player's columns

- Your useful moves (the same filter), or Struggle if you have none.
- **A few switches**: your top bench mons by the same cheap type matchup (cap 4).
- **A sack column**: your lowest-valued bench mon, added only while the AI actually threatens your active, and only if it is worth less than 0.8 times your active's value. A good human sacks too, and predicting it lets the AI punish it.
- **Pivot columns** for your pivot moves paired with your switch targets.
- A special case: a mon with Magic Reflect up (the volatile) rarely throws it away for nothing, so with no real threat on it the AI includes no switch columns unless it has a status move that could burn the Reflect, and then only your single best answer.

This is a model of your options, not a guarantee that your actual choice is in it. If you switch to a mon that had no column, the AI still gets the observation (the log says "had NO column this turn") and the next turn is a fresh matrix.

### 6.5 Adjustments applied at matrix level

Two small corrections are added to specific cells after simulation (`MatrixBuilder.CellAdjustments`). They are the only hand-tuned pushes in the table.

**Switch tax (default 25).** Every plain `SWITCH` row pays a flat 25 points. Without it the AI switched on about 15% of its turns with no measurable gain, because a one-turn evaluation undervalues giving up a free attack. The tax is **waived while your active threatens a likely KO on the AI's active** (`SackAnalysis.threatens`: a move with at least a 30% KO chance). When the AI is about to be KO'd, leaving is not a "voluntary tempo loss". Pivot rows (`MOVE_THEN_SWITCH`) are not charged: only plain switches are.

**Last-ditch priority bonus (default 20).** If a column is one where you have a fast likely KO (a move with at least 50% KO chance that outspeeds the AI's active), a **non-lethal priority move** that really acts first gets a bonus of `20 x P(KO) x (fraction of your HP it removes)`. It gets its hit in before the AI's active goes down. A lethal priority move is already rewarded by the simulation, so it gets nothing extra. Because it scales with damage dealt, it is a nudge inside the mixed strategy, not a forced pick.

---

## 7. Scoring a Position: the Evaluator

*Summary: after a simulated turn, the AI turns the resulting position into one number. The number is mostly "how much HP-weighted team value does each side have left", plus smaller terms for who is winning the active duel, hazards, status, sleep and so on.*

Code: `Evaluator`, `MonWeights`, `EvalWeights`, `Pokemon.matchupScore`.

### 7.1 The shape of the score

```
eval = material(AI) - material(player)                       # team value left
     + matchup                                               # who is winning the active duel
     + hazards (player's pain - AI's pain)
     + bench status (player's - AI's)
     + field (weather, screens)
     + tempo
     + forced-turn penalty                                   # recharging, charging, locked in
     + charge credit                                         # a telegraphed attack about to land
     + pending value                                         # Wish, Healing Wish, restrictions, Future Sight
     + sleep cost (player's - AI's)
     (- HP-buffer discount: present in the code, off by default)
```

A position where the player has no Pokemon left is +1000, and the AI having none left is -1000. Each term is multiplied by a style weight (`EvalWeights`); material is fixed at 1.0 and anchors the scale, and every other weight defaults to 1.0.

To see exactly which terms contributed to a position, use the breakdown printed in the debug log (section 16). The terms always sum to the eval.

### 7.2 Pokemon are not equal: `MonWeights`

If every Pokemon counted the same, the AI could never decide that one mon is worth protecting more than another, so it could not sack, could not decide which replacement to spend, and would trade its best answer for a throwaway. `MonWeights.compute` gives every alive Pokemon on both teams a weight, once per decision, from the root snapshot. A weight of 1.0 is average, and the weights always average to 1.0 over a side's alive mons.

**Step 1: the edge table.** For every (AI mon, player mon) pair, a full-HP, no-stages, no-status duel is scored with the matchup score (section 7.4), divided by 90, so each entry is about -1 to +1. Positive means the AI mon beats the player mon.

**Step 2: how dangerous each opposing mon is.** `threat[q] = 1 + average over my mons of max(0, -edge[m][q])`. A foe that most of your team loses to has a high threat.

**Step 3: contribution.** `contribution[m] = sum over foes of threat[q] x tanh(edge[m][q])`. A mon that beats the dangerous foes contributes a lot.

**Step 4: uniqueness.** A bonus of `0.75 x threat[q]` for each foe where the mon is the best answer, beats it (edge above 0), and is more than 0.3 ahead of the second-best answer. Being the *only* good answer is valuable.

**Step 5: utility.** Small capped additions (total at most 0.6) for jobs beyond trading hits: a hazard setter when hazards are useful (+0.2), a hazard remover when its own side has hazards (+0.2), screens (+0.1), Trick Room or Tailwind (+0.1), Heal Bell / Aromatherapy when a teammate is statused (+0.15), Healing Wish / Lunar Dance when a teammate is hurt or statused (+0.1).

**Step 6: normalise.**
`raw = 1 + contribution + 0.75 x unique + utility`, then a z-score through an exponential, `w ~ exp(0.5 x (raw - mean) / max(sd, 1))`, rescaled to mean 1.0 and clamped to **0.25 to 3.0**. A fainted mon has weight 0. With a single mon left the weight is 1.0.

The weights are **HP-independent** (everything is evaluated as if at full HP), because HP enters the evaluation separately. They are computed once per decision and are **never recomputed inside matrix cells**, so a mon's importance is fixed for the whole decision.

In logs you see them as `weights ai=[0.00, 1.38, 1.18, 0.44] player=[...]`. The position in the list is the team slot. Slot 0 with weight 0.00 is a fainted mon.

**Reading weights:** a weight of 2.0 means "the AI considers this mon twice as valuable as the average mon on its team": usually because it beats the foe's most dangerous mons. Low weights (below 0.5) are the sack candidates.

### 7.3 The terms in detail

**Material.** `sum over alive mons of 100 x hpFrac x weight`, plus 20 per alive mon. This is the main term. Damage dealt and taken, KOs and heals all show up here. Losing a full-HP mon of weight 1.5 costs 150 + 20.

**Matchup** (section 7.4 and 7.5): who is winning the active duel, scored from both mons' best damaging moves, speed order and knockout chances, capped by the foe's best escape.

**Hazards.** For each hazard on a side, the game's own team-value calculation for one layer, scaled by layers. Spikes are 1, 1.33, 2 for 1, 2, 3 layers; Toxic Spikes are 1 then 1.67.

**Bench status.** Flat points per statused *bench* mon, times its HP fraction: burn, frostbite and paralysis 25, poison 15, toxic 25, sleep 40. The active mon's status is covered by the matchup and the sleep term. A Natural Cure mon is skipped, because the status vanishes when it comes in.

**Field.** Weather value (from the game's weather scoring) plus screens for each side, each weighted by how long it lasts: a field effect with 1 turn left is worth a quarter of one with 4 or more.

**Tempo.** +5 if the AI moves first, -5 if not, +5 if the foe is recharging or trapped, -5 if the AI is recharging. A small tiebreaker.

**Forced turns.** An active mon that is recharging, charging, or locked into a move costs 15 points (or gains 15 if it is the foe).

**Charge credit.** A mon that is charging (or in a semi-invulnerable turn) is about to release an attack. The AI books that attack's expected damage, as material, times a 0.75 hold factor. If the foe moves first and has a KO on the charger, the credit shrinks by that KO chance, because the beam never leaves.

**Pending.** Recovery that is already set up: Healing Wish and Lunar Dance (the best bench beneficiary's missing HP, plus status), Wish (the heal the active will receive); a restriction cost (up to 12 points) for a Taunt, Disable, Encore or Torment that has taken away some of the active mon's moves (Choice locks are excluded on purpose); and Future Sight damage queued on a side, at 0.75 of the expected hit (the target may switch to a resistor).

**Sleep.** See 7.6.

**HP buffer (off).** There is an optional term (`W_BUFFER`) that discounts the AI's HP above what the foe could take in the next 1.5 hits. It was tried to damp pointless healing, taxed progress too much in tests, and is left at zero. It exists so it can be A/B tested.

### 7.4 The matchup score

The matchup is the one place where the evaluator estimates what happens *after* the simulated turn, because a one-turn simulation cannot see it. It asks: if these two active mons now stay in and trade moves from here, who wins? The formula is `Pokemon.matchupScore` and returns roughly -90 to +90.

Inputs for the AI mon (and the same from the foe's view):

- `atkFrac`: the AI's best move's **expected damage** as a fraction of the foe's current HP (chip and threat).
- `atkKo`: the **chance that move knocks the foe out** in one use (accuracy x KO probability).
- `defFrac`, `defKo`: the same for the foe's best move against the AI.
- Who moves first.

Constants: kill +90, death -90, chip credit 15, exposure 45, delay 20, tempo 10.

```
If the AI is faster:
  after_foe_turn = atkFrac*15  -  defKo*90  -  (1-defKo)*defFrac*45
  value = atkKo*90  +  (1-atkKo) * after_foe_turn

If the AI is slower:
  after_I_act = atkKo*(90 - defFrac*20)  +  (1-atkKo)*(atkFrac*15 - defFrac*45)
  value = defKo*(-90)  +  (1-defKo) * after_I_act

then add (+10 if faster, -10 if slower) * (1-atkKo) * (1-defKo)      # "nothing dies" tempo
```

Why the split between *fractions* and *KO chances*: a hit that takes 91% of your HP is almost never a KO, and one that takes 69% never is. Earlier versions of this formula used the damage fraction as the chance of dying, so losing a quarter of your HP looked like a 22% chance to die even when no knockout was possible. Fractions now price chip and exposure; KO chances price kills and deaths, the same split the simulation's branches use.

All three places that score a 1v1 (this term, the weights' duel table, and the static replacement scorer) call one function, `Evaluator.matchupOf`.

### 7.5 The escape cap

When the AI is winning the active duel it would be double-counting to book the whole +90: no real opponent leaves a kill standing; they switch to their best answer. So the live matchup is capped:

```
matchup_term = min( live matchup,
                    min over the foe's alive bench of (edge[AI active][that mon] x 90 + 60 x missing HP fraction)
                    + 30 )
```

The foe's best escape is the bench mon that is worst for the AI; a wounded mon is a worse answer (60 points per missing fraction); switching costs 30 points. The cap applies at every sign, so a slightly winning duel is never scored below a losing one. The AI's *own* escape from a bad matchup is deliberately *not* credited, which keeps the AI under pressure to switch out of one.

### 7.6 Sleep (and drowsiness)

A sleeping active mon cannot act, and the damage code ignores sleep when it computes a mon's offense, so without a dedicated term an asleep mon looks like a full threat. `Evaluator.sleepCost` prices it from the position:

- **Turns lost**: on average 2.0 for a mon that is asleep (the real counter is hidden; the AI uses the mean), `x 0.8` for a mon that is Drowsy or about to fall asleep from Yawn and could actually fall asleep, halved for a Sleep Talk user.
- **Per lost turn**: the foe's free hit (its best expected hit on the sleeper, as a fraction of max HP, at the sleeper's weight, capped at the HP it has left) **plus** the sleeper's forgone hit (its best expected hit on the foe at the foe's weight, scaled by the sleeper's HP).
- **Total** = `0.7 x (sum over the lost turns)`. The 0.7 reflects that the sleeper can switch out.

So sleep is cheap against a weak foe and expensive against a strong one. The cost is symmetric: your sleeping mon is value for the AI. Resting is priced by this same term: Rest at full HP leaves the AI asleep at full HP, and the term charges the foe's free hits and the AI's lost offense.

A flat fallback of 25 points per lost turn exists for the case where there is no foe to exchange with (and as an A/B switch).

### 7.7 A worked reading of an eval line

From a debug log:

```
eval(root)=-156.5  material=-120.0 matchup=-31.5 (live -31.5) hazard=0.0 status=0.0 field=0.0 tempo=-5.0 forced=0.0 in(my 51% ko 0%, foe 51% ko 3%, slower)
```

- `material=-120.0`: the AI's team is worth 120 points less than yours (your team has more total weighted HP, or the AI's mons are weaker).
- `matchup=-31.5 (live -31.5)`: the capped matchup equals the live matchup because the escape cap did not bind.
- `tempo=-5.0`: the AI is slower.
- `in(...)`: the matchup was computed from "the AI's best hit takes 51% of the foe's HP with a 0% chance to KO; the foe's best hit takes 51% of the AI's HP with a 3% KO chance; the AI is slower".
- The terms sum to the eval: -120 - 31.5 - 5 = -156.5. Terms that are zero are not printed, other than the fixed list. Extra terms (`forced`, `charge`, `pending`, `sleep`, `buffer`) appear when they are not zero.

---

## 8. The Payoff Matrix

*Summary: the table the solver works on. Cell (i, j) is "how good is the position, on average, if the AI does row i and the player does column j".*

Code: `MatrixBuilder`.

```
cell(i, j) = ( sum over branches b of simulateTurn(root, A[i], P[j]):  prob(b) x eval(b.state) )
             - switch tax (if row i is a plain SWITCH and the foe has no likely KO)
             + last-ditch bonus (if row i is a priority move and column j is a fast-KO column)
```

The matrix is typically 4 to 8 rows by 6 to 11 columns: a row for each AI move, a row per pivot-target pair and a row per switch target; columns for each of your moves, up to 4 switches, and your pivot-switches.

While a matrix is being built, the builder installs the decision's `MonWeights` into the simulator context. Code that runs inside a cell, such as the replacement chooser, reads the same weights the cell's evaluation uses, rather than recomputing them.

### 8.1 How to read a matrix in the log

```
                               Dragon Claw      U-Turn Spectral T…   Switch->1   Switch->2
Magic Missiles                         1.4       -72.3      -158.6      -107.8       -88.0
Alchemy                             -156.1      -164.8      -164.8      -147.8      -149.9
```

- **Rows** are the AI's actions. **Columns** are yours.
- A cell is **from the AI's point of view**: higher is better for the AI.
- Reading across a row tells you how that action fares against each thing you might do. The **minimum across the row** is its worst case. A row with a high floor is a "safe" action; a row with a very high number in one column and low numbers elsewhere is a gamble that pays off if you pick that column.
- Reading down a column tells you what the AI's best reply to that player action would be.
- Identical rows mean the actions are indistinguishable in the model (for example two pivot targets when the AI moves second and the replacement is chosen by the chooser).
- Column names are shortened with an ellipsis; `Switch->N` is a slot number.

---

## 9. Solving the Game

*Summary: once the table exists, the AI finds the mix of rows that does best against the worst column. That mix is the equilibrium strategy.*

Code: `Solver`, `AIV2.dominatedRows`, `AIV2.equalizeDuplicates`.

### 9.1 Regret matching

The game is **zero-sum**: the player's payoff in every cell is the negative of the AI's. The solver is **regret matching**, a self-play algorithm:

1. Both sides start playing uniformly.
2. Each iteration, for every row the solver computes "how much better would I have done by always playing this row against the opponent's current mix", and likewise for columns. These are *regrets*.
3. The next mix puts probability on rows in proportion to their *positive* regret.
4. After 500 iterations the **average** of the mixes is the answer; it converges to an equilibrium.

No linear-programming library is needed, and 500 iterations is cheap for matrices up to about 12 x 9. The result is approximate: it can leave small probabilities on rows that are never better.

### 9.2 Clean-up before and after solving

- **Dominated rows** (weakly worse than another row in every column, strictly worse in at least one) are **removed before** solving, so noise in the solver cannot give them probability. (The solver is approximate, and a row that is never better could otherwise keep a few percent of the mix.)
- **Exact duplicates** are never removed, but they **share their probability equally** afterwards, so the order of the move list cannot matter.

### 9.3 What the solution tells you

The solver returns two vectors:

- `x`: the AI's row probabilities, the equilibrium strategy.
- `y`: the column probabilities, the player's equilibrium mix, i.e. what you would do if you were also playing perfectly. The debug log's "expected N% by the equilibrium" refers to `y` entries.

Common shapes:

- **One row at 100%**: that action is best against whatever you could do (a saddle point). Common when you have no good counter.
- **Two or three rows mixed**: your best reply depends on what the AI does, so the AI mixes. Often a switch and an attack.
- **A "robust" row gets high weight even when it is not the best against your likeliest play**: it is the row with the best worst case. This is the main reason the AI sometimes picks a modest action that looks passive: it is guarding against your strongest column.

---

## 10. Learning Your Habits: the Player Model

*Summary: the equilibrium assumes you play perfectly. Real players have habits. The AI keeps a small saved record of how you tend to react, predicts your mix from it, and shifts part of its strategy to exploit it. With no data, it plays pure equilibrium. As the run goes on, trainers get sharper against you specifically.*

Code: `PlayerModel`, `PlayerReader`. The record belongs to the player (`Trainer.playerModel()`), is saved with the save file, and survives across battles. Trainers fighting in self-play and the betting simulator use a temporary, non-saved model.

### 10.1 What the AI watches

At the start of each of its decisions, `PlayerReader.observe` works out what you did last turn **from the state alone**: it compares your active mon and its PP between two of the AI's own decisions. It records an observation only when the action can be told unambiguously:

| Situation | Recorded as |
|---|---|
| A move's PP dropped | A **stay** by that move (even if the mon then pivoted or fainted) |
| A different mon is out, no PP spent, previous mon alive | A **switch** |
| A different mon is out, the previous one fainted without moving | Nothing (a KO is not a decision) |
| Same mon, no PP spent (flinch, sleep, a second decision in one turn) | Nothing |
| A new battle (a different trainer, or the turn counter went backwards) | The old pending observation is discarded |

### 10.2 Action classes: what it learns

Each of your actions is classified into one of five classes:

| Class | Meaning |
|---|---|
| `STAY_BEST` | You stayed in and used a move in the "best band" |
| `STAY_OTHER` | You stayed in and used a different move |
| `SWITCH_BEST` | You switched to a mon in the best switch band |
| `SWITCH_OTHER` | You switched somewhere else |
| `STAY_PROTECT` | You used a Protect-family move (Protect, Detect, Lava Lair, Obstruct, Spiky Shield, Aqua Veil) |

**"Best" comes from the matrix, not from a type chart.** For each of your columns, the model computes the AI's payoff against its own equilibrium mix, `v[j]`; you want that low. Your best stays are the non-Protect stay columns within **5 eval points** of the lowest value, and your best switches are the switch columns within 5 points of the lowest switch value. A band, not a single winner, because two columns 0.2 points apart are the same decision. The raw equilibrium (not the blended strategy) defines "best", so what the AI has learned about you can never change what counts as best.

So "playing around what the AI thinks is good" means staying in the *_BEST classes. Someone who always picks the AI's top reply is playing the AI's own idea of correct play; there is not much to exploit there.

### 10.3 The situation: what the AI conditions on

The AI does not track your habits as one number. It tracks them **per situation**, because "you switch when threatened" and "you attack when safe" are different habits. A situation is five facts:

| Fact | Values |
|---|---|
| Is the AI's active threatening you? (it has a move with at least a 30% KO chance on your active) | yes / no |
| Does the simulation say switching is your better reply? (best switch beats best stay by more than 5% of the matrix's payoff range) | yes / no |
| Your active's HP band | under 1/3, under 2/3, higher |
| Does the AI outspeed your active? | yes / no |
| Do you have a Protect-family move available? | yes / no |

That is 2 x 2 x 3 x 2 x 2 = **48 fine situations**; (threatened, switching-is-better) alone gives **4 coarse** ones, plus **1 global** record. Your Protect rate is measured over turns where you *could* have protected, and "threatened" tells a scouting Protect from a defensive one without guessing your intent.

### 10.4 Learning and trust

- **Recording** an observation decays the old counts of the fine, coarse and global slots by **0.97** and adds the new class. A slot therefore holds about 33 observations at most; old habits fade if you change style, and the save stays small (about 1.1 KB).
- **Estimating** a situation: start from the global habit; shrink the coarse situation toward it (4 pseudo-observations); shrink the fine situation toward the coarse one. A situation you rarely reach still leans on what you do in general, at low confidence.
- **Trust** `w = eff / (eff + 6)`, where `eff` is the effective sample size behind the estimate. One observation gives about 0.27; 40 in a situation gives about 0.82.

### 10.5 Prediction and blend

1. **Predicted mix** `y_hat = w x history + (1 - w) x equilibrium`, spread over each class's columns in proportion to the equilibrium (uniformly if the equilibrium gives that class no mass, so a habit the equilibrium never plays can still be predicted). Classes with no column in this matrix are dropped.
2. **Exploit strategy** `x_exploit`: a softmax over each row's payoff against `y_hat`, with payoffs scaled by their range (`temperatureExploit` 6, unit-free).
3. **Blend**: `alphaEff = 1 - (1 - alpha) x w` with `alpha = 0.7`, and

```
x = alphaEff x x_equilibrium + (1 - alphaEff) x x_exploit
```

At full trust that is 70% equilibrium and 30% exploit; at the typical w of about 0.82 it is about 25% exploit. Two properties follow:

- **A wrong read is bounded.** Against *any* player strategy the blend is worth at least `v_eq - (1 - alphaEff) x range(M)`. The AI can be fooled, but only by about a quarter of the matrix's payoff range at worst.
- **The ramp is automatic.** Confidence rises with observations, so the exploit share grows from 0 toward 30% over a run. The model starts empty, so early fights are pure equilibrium.

### 10.6 Reading it in the log

```
Flamebless: read fine=10 n=0.7 w=0.10 alphaEff=0.97 | STAY_BEST hist 0% eq 100% -> 90%; STAY_OTHER hist 0% eq 0% -> 0%; SWITCH_BEST hist 0% eq 0% -> 0%; SWITCH_OTHER hist 100% eq 0% -> 10%; STAY_PROTECT hist 0% eq 0% -> 0%;
```

- `fine=10`: the situation's bucket index.
- `n=0.7`: effective observations for this situation. `w=0.10`: trust. `alphaEff=0.97`: 97% equilibrium.
- For each class: `hist` is what the record says you do, `eq` is what the equilibrium says you would do, and `-> N%` is the predicted mix after blending.
- The line above says: in this situation the record has one observation of a "switch to somewhere else", so the AI nudges 10% of its prediction toward `SWITCH_OTHER`, but only has 10% trust, so its strategy barely moves.

Observation lines appear at the start of the next decision: `observed the player: STAY_BEST (used Aeroblast, in the best band [Earth Power, Energy Ball, Focus Blast]) -> model n=33.3 STAY_BEST=56% ...`. "Used X outside the best band [...]" means you picked a stay that was not within 5 points of the best reply.

### 10.7 Limits

- In a mirror self-play match the model has nothing to exploit, so `alpha` and `temperatureExploit` cannot show a benefit there. They matter only against players with habits.
- "Playing around a crit" and similar conditional habits are not tracked separately.
- A switch to a mon that had **no column** that turn is recorded as `SWITCH_OTHER`.

---

## 11. Shaping and Sampling

*Summary: the last step cleans up the mix and rolls the dice.*

Code: `Shaper`.

1. **Normalise** the strategy.
2. **Cut tiny probabilities**: entries below `minProb = 2%` become 0 and the rest is renormalised. If *everything* is below the cut, all the mass goes to the largest entry.
3. **Epsilon** (a deliberate chance of a random pick) is available but 0 everywhere.
4. **Sample** one action with a single random draw. This is the only randomness in a whole decision.

The percentages you see in the debug log and in the betting UI are the probabilities after this step. If something shows 2.6%, it can happen, and it will, now and then.

---

## 12. Sacking

*Summary: when the AI's active mon is about to be lost, it can send in a less valuable mon to take the hit instead. The sacked mon often faints (and the AI gets a free replacement afterwards), but the valuable mon is saved for a better moment. A sack is not a special move. It is an ordinary switch row that the matrix scores.*

Code: `ActionGen.sackCandidates`, `SackAnalysis`.

### 12.1 Why the matrix values a sack naturally

When you attack:

| AI row | Result |
|---|---|
| Stay | The active faints; free replacement |
| Switch to an answer | The answer takes the hit |
| **Switch to a low-value mon (sack)** | The sack faints, the active survives, free replacement |

The difference in payoff is about `value(active) - value(target)` plus whatever the free replacement gains. When you switch or set up instead, the sack row loses a little tempo and little else. So the sack's probability rises with how likely the model thinks you are to attack. There is no separate prediction logic: the equilibrium and the habit model already encode it.

### 12.2 Candidates

A bench mon is a **sack candidate** if its value is below `0.8 x value(active)`, where value is `weight x hpFrac`. The lowest two are kept and are **never pruned** by the cap on answers. A candidate that is also a top answer is called an answer, and the guard below does not judge it.

### 12.3 The guard (rules that stop pointless sacks)

Sack-only rows (candidates that are not also answers) go through two filters before the table is solved:

1. **Min-gain.** The row's average payoff advantage over the best plain stay row, taken over your *threat columns* (moves with at least a 30% KO chance on the AI's active; all columns if nothing threatens), must be **at least 10 points**, or the row is dropped. This stops a throwaway from collecting a few percent of the mix for no reason.
2. **Same-mon-return.** A sack whose target faints and whose replacement is the mon that was already out puts that mon back where it started, one Pokemon poorer. Such a row is dropped unless resetting the active helps (it clears negative stages or bad volatiles by more than it costs in boosts), or the sack spared a real KO *and* that threat does not come back after the turn. If the same foe still threatens the same mon, the KO is merely postponed at the price of a mon.

### 12.4 Labels

After sampling, a chosen switch or pivot-switch into any sack candidate is labelled for reporting:

```
[Sack: Grunswine for Osceloma | replacement plan: X | P(target faints) = 0%]
```

The "replacement plan" is printed only when the target usually faints (probability of at least 50%). The label is about the *kind of row*, not about whether the mon happens to die: a sack that survives, chips the threat, or uses a support move on the way out is still a sack.

### 12.5 Other cases

- **Perish Song at 1**: the active faints at end of turn regardless; the matrix chooses between saving it on the bench and getting one last attack.
- **Trapped**: no switch rows, no sack.
- **Two mons left**: the same math applies; no special rule.

---

## 13. Replacements and Free Switches

*Summary: after a Pokemon faints, or after a pivot move that moved second, the trainer gets a free choice of the next mon. The AI chooses it by playing a one-turn mini-game for each candidate, using the same simulation and scoring as the main matrix.*

Code: `ReplacementChooser`, `SwitchInScorer`, `Trainer.getNext2`.

### 13.1 Why this matters

A sack only works if the replacement that comes out is the one the AI planned, so the real battle and the simulator must use the **same** function. `ReplacementChooser.pickSlot` is called by `Trainer.getNext2` in the real game and by `BattleSimulator` in the matrix.

### 13.2 How a candidate is scored

For each alive bench mon `r`:

1. Enter `r` on a private fork through the simulator's own switch code (hazards and entry abilities apply). If it faints on entry it gets a very low finite value.
2. Take `r`'s useful moves as rows and the foe's useful moves as columns.
3. Simulate each pair for one turn with `simulateTurn`, and average `Evaluator.eval` over the branches by probability. A mon that can be KO'd with a 24% chance is a 24% branch, not a flat penalty.
4. The candidate's value is the **game value** of that small matrix (just the one cell when it is 1 x 1).
5. The best value wins.

Because the currency is the matrix's own, there is no separate "future value" term. A mon that dies for nothing costs its material; a mon that survives and chips the foe is credited.

### 13.3 Budgets

| Where | Rows x columns | Candidates |
|---|---|---|
| Real battle | every useful move (up to 4 x 4) | all |
| Inside the simulator (a KO branch of a matrix cell) | best-damage move vs best-damage move (1 x 1) | the top 2 by the static entry score |

**Exact pruning** speeds up the real-battle path. The value of a block can never exceed the best row's payoff against any single column. The foe's moves are played best-damage first, candidates are visited by their first-column bound, and a candidate whose bound cannot beat the best value found so far stops there. The result is identical to evaluating every cell (up to the solver's own approximation).

Inside the simulator the decision's own mon weights are reused instead of recomputed (the player's replacement uses the same computation with roles swapped, computed once per decision).

### 13.4 The static fallback

The older scorer, `SwitchInScorer.scoreOn` minus a small future-value term, is used only when the cell path cannot run: a call made *inside* a candidate's own cells (a pivot's switch, a faint during the cell, which keeps the evaluation from recursing), a wild battle (no foe trainer), a fainted foe, or if the cell path throws. It scores a candidate by the matchup score after entry, from the same `Evaluator.matchupOf` the main matrix uses.

### 13.5 Pivot moves: planned slot or free switch?

| Who moves first | What happens |
|---|---|
| The AI pivots **first** | The **planned slot** from the matrix is used. The replacement then takes the foe's move this turn. |
| The AI pivots **second** | A **free switch**: the replacement is chosen *after* the foe has moved, by `ReplacementChooser`, for the new board. The planned slot is ignored. |

The matrix models both. When the foe outspeeds, the AI's `Move->Switch->k` rows are identical (the target does not matter), which is why you may see several pivot rows with the same numbers. The planned target only matters in columns where the AI moves first, such as columns where you switch.

In the betting UI, if the mon that came in was not the one the AI had planned, the text under "withdrew" says so: `[Planned Osceloma, but Prismodon came in: it moved after the foe, so the replacement was chosen for the new board]`.

---

## 14. Lead Selection (EXTREME)

*Summary: before turn 1, EXTREME plays a one-shot simultaneous game to choose its lead from your team, without knowing your lead.*

Code: `LeadSelection`.

1. **Start state**: the real HP and status of both teams on a clean field with no hazards. Mon weights are computed on it.
2. **Static pass**: for every (AI mon, player mon) pair, simulate both leads entering (speed order, entry abilities, hazards-free field, no end of turn, as in the real start) and evaluate. At 6 v 6 that is 36 pairs. The evaluation here deliberately skips the escape cap, which at lead time flattened every row to one number per AI mon and hid effects such as Intimidate.
3. **Refinement**: the top 2 AI rows by static equilibrium mass crossed with the top 2 of your columns are replaced by the **game value of a one-turn matrix** built from that entry state (a "lite" config: branch budget 2, no habit model, no sacking, at most 3 switch rows and 1 player switch). This captures "my lead gets countered, so I pivot", Fake Out, Sash and hazards. Unrefined cells are shifted by the average (refined - static) gap so both scales agree.
4. **Solve** the lead matrix, then apply a **logit response** with temperature 10 to the column equilibrium (rather than sampling the raw equilibrium row). Raw lead matrices are noisy and often have a pure saddle that would be played 100% of the time on a six-point margin; the logit keeps the ordering (a clearly dominant lead still gets about 99%) but lets near-ties share the mass in proportion to how much they give up.
5. **Shape and sample** as in section 11.

Your lead choice is never an input; only your team. The whole plan is pure and uses only the isolated random stream; the final sample is the one real draw. Phase 8 timing at 6v6 was about 135 ms (static pass 16 ms, refinement 86 ms).

---

## 15. How Special Mechanics are Handled

*Summary: most of these are not special cases at all. They are what the simulation already does. This table says where each one shows up.*

| Mechanic | How the AI deals with it |
|---|---|
| Counter, Mirror Coat, Metal Burst | The real `move()` uses the damage taken earlier in the same simulated turn. |
| Destiny Bond, Endure | The simulation applies them. KO branches already respect Endure. |
| Taunt, Disable, Torment, Encore | The simulation applies the status; `getValidMoveset` shrinks, the foe's offense changes, and the evaluator charges a restriction cost (up to 12 points, scaled by how many moves were taken away). |
| Trick, Switcheroo | The item swap happens in the simulation; the damage code sees the new item (Choice lock and so on). |
| Whirlwind, Roar, Dragon Tail, Circle Throw, Red Card | One branch per possible forced switch-in; boosts are stripped by the simulation. |
| Rapid Spin, Defog | The simulation removes the hazards and the hazard term drops. |
| Healing Wish, Lunar Dance | A sacrifice shows up as a row that faints the user; the pending-recovery term pays for it. |
| Heal Bell, Aromatherapy | Cure the team in the simulation (fixed; they were once silent no-ops because every simulated mon is a clone), so the bench-status term drops. |
| Protect family | The simulation: a free turn for the AI against your predicted attack, with contact punishments handled by the real code. |
| Pivot moves | `MOVE_THEN_SWITCH` rows; order rules in section 13.5. |
| Charge moves and Hyper Beam style recharge | The simulation leaves a `CHARGING` or `RECHARGE` state; the forced-turn and charge-credit terms price it. |
| Fake Out, First Impression | `calcRange` reports unusable, so the row is not generated. |
| Sleep Talk, Snore | Useful rows only while asleep. |
| Yawn | Leaves `DROWSY` after the turn; the sleep term prices it by the chance the mon really falls asleep. |
| Future Sight | Queued damage on your side is value; queued on the AI's side is a cost (at 0.75 of the expected hit). |
| Wish | The active mon's pending heal, capped at its missing HP. |
| Metronome and random-move users | A fixed sample of 4 moves, identical in every cell. |
| Hazards, screens, weather, terrain, Trick Room | Hazard, field and matchup terms; `calcRange` sees weather and screens in damage. |
| Recoil and self-KO moves | The user faints in the simulation; the evaluator sees the lost material. |
| Setup moves and stat drops | The matchup after the turn (damage fractions, KO chances) reflects the new stages; the payoff is largest in columns where you switch or cannot punish. |
| Choice items | A Choice-holder's valid moves narrow after a move; a status move click is not counted as an "action" for the dead-turn check if it would lock the mon in. |
| Struggle | A real row; see section 6.2. |
| Perish Song | Switching is always allowed at 1 turn left. |
| Trapping | `canSwitch` is false, so no switch rows. |

---

## 16. Reading the Debug Log: "Why did the AI do that?"

*Summary: with AI debug output on, every decision prints the table it solved, how it scored positions, what it expects you to do, and its final probabilities. This chapter shows how to read each block, then works through real examples.*

Debug output goes through `Print.debug` when `AIV2.AI_DEBUG` is on. It is a development tool; none of it is needed to play.

### 16.1 Anatomy of one decision

Blocks appear in this order for each AI decision:

| # | Line | What it tells you |
|---|---|---|
| 1 | `observed the player: STAY_BEST (used X, in the best band [...])` | What the habit model concluded about **your previous turn** and how it updated (section 10) |
| 2 | `payoff matrix for <mon>:` | The solved table. Rows are AI actions, columns are yours. Higher is better for the AI. Rows marked `[sack]` are sack rows |
| 3 | `weights ai=[...] player=[...]` | Each Pokemon's value weight by team slot (section 7.2). 0.00 is a fainted mon |
| 4 | `eval(root)=...` | The starting position's score, term by term, plus `in(...)`, the matchup's inputs |
| 5 | `<mon>: read fine=... n=... w=... alphaEff=...` | The habit model's read of this situation (section 10.6) |
| 6 | `branch detail for <mon>:` | For the columns that matter, each row's simulated outcomes |
| 7 | `sack candidates for <mon>` | Which bench mons are sack candidates, their value, and whether the guard judges them |
| 8 | `<mon> (turn N)` and a list of percentages, then `-> Action (p%)` | The final strategy after blending and shaping, and the action that was drawn |
| 9 | `SACK CHOSEN ...` | Printed only when the drawn switch is a sack |
| 10 | `REPLACEMENT (one-turn cells)` and the counters line | A forced replacement and how each candidate scored (section 13) |

**Reading the branch detail.** It starts with a `START` line (both actives' HP, status and stages) and then a block per column:

```
-- vs player action 'Spectral Thief' (expected 19% by the equilibrium); shown because an AI row takes the foe's life here --
  Magic Missiles           -> 2 branch(es)
      p=0.10  self hp=121/238 ...  |  foe hp=200/200 ...
          eval=-308.8  [material=-217.8 matchup=-86.0 (live -86.0) ... in(my 51% ko 0%, foe 96% ko 4%, slower)]
      p=0.90  self hp=121/238 ...  |  foe hp=226/226 ...
          eval=-143.9  [...]
```

- The block is shown for the columns where you have the most probability in the equilibrium, plus columns where an AI row would knock your active out ("shown because...").
- Each row lists its **branches**. `p=` is the branch probability. The `self` and `foe` HP are the values at the end of the simulated turn, after replacements. In the example, Magic Missiles misses 10% of the time (the foe is still at 200/200) and in the other 90% it knocks the foe out (the new foe mon at 226/226 is the replacement coming in).
- The cell in the payoff matrix for that row and column is the **probability-weighted average of the branch evals** (then the switch tax and last-ditch bonus, if they apply).
- A `fainted=true` branch means that outcome is a KO.

### 16.2 How to answer "why did it pick this?"

Work down this checklist; most questions are settled by step 3 or 4.

1. **Was the choice forced?** Struggle with no switch, a scripted turn, a locked move (the matrix then has one move row). No matrix appears for a trapped Struggle.
2. **Was it a low-probability draw?** Look at the percentage list. A pick at 6% is a legitimate roll, not a mistake. Look at whether several rows share the mass.
3. **Which column dominated?** Find the player's column with the highest equilibrium probability ("expected N% by the equilibrium"). The AI's best reply to that column is usually what it picked. Compare the rows' numbers in that column.
4. **Was it a near-tie?** If the top two rows are within a few points, the AI is nearly indifferent, and small effects decide. Look at the breakdown to see which terms differ.
5. **What terms differ?** Compare the eval breakdown of the branches that matter: material, matchup (and its `in(...)` inputs), sleep, tempo.
6. **Did the habit model move it?** In the `read` line, check `alphaEff`. Near 1.0, the strategy is pure equilibrium. Lower, and the mass has been pulled toward a counter to your predicted habit.
7. **Was a sack involved?** Check the sack lines and whether the guard dropped rows (the log lists dropped rows with their gain).
8. **Was it a replacement or a pivot?** Look for `REPLACEMENT` lines and read section 13.5.

### 16.3 Example A: "Why did it Rest at full HP?"

Draga (the AI's active) at 202/202 against a foe whose best moves threaten it. The matrix:

```
                               Focus Blast   Aeroblast Earth Power Energy Ball   Switch->1 ...
Dragon Tail                         -406.9      -400.1      -388.5      -388.5
Chromo Beam                         -401.8      -393.6      -380.0      -380.0
Toxic                               -422.7      -415.0      -401.9      -401.9
Rest                                -400.1      -400.1      -400.1      -400.1
```

Result: Rest 90.2%, Chromo Beam 9.8%.

How to read it:

- The `read` line predicted the foe to play its "best" stay (Focus Blast) about 97% of the time. In the Focus Blast column, Rest (-400.1) beats Chromo Beam (-401.8) by 1.7 points, so the AI plays Rest almost always.
- Why does Rest equal -400.1 in every foe-attack column? The AI is slower, so it takes the hit and then Rests back to full HP: the damage is undone and the end state matches the start state (full HP, foe untouched), scored with the same number whatever the foe attacked with.
- The branch detail splits the values: Rest was `material=-360.0 matchup=-0.1 tempo=-5.0`, plus a **sleep** cost of -35 that older logs did not print (they listed only the first six terms), for a total of -400.1. Chromo Beam: `material=-362.8 matchup=-34.0 tempo=-5.0`, total -401.8.
- The 34-point matchup gap is the deciding term: at full HP the foe's hit reads as small against the AI, and one hit later it reads as large.
- Lesson: the AI was choosing between "undo the foe's turn, then sleep" and "trade hits", and the model said they were nearly equal. A pure-equilibrium AI facing a predicted single column picks the best row in that column, even if it wins by 1.7.

*This log predates the changes in section 21 (sleep priced from the exchange, and a matchup score that uses real knockout chances). Re-run the position on the current build: the `sleep=` and `in(...)` pieces now print, and the numbers differ.*

### 16.4 Example B: "Why did it heal when it was about to get hit?"

Poshorump (238/238) expecting a U-Turn (72%) or Spectral Thief (19 to 21%). Chosen: Alchemy (a heal) 94%.

| Column | Alchemy | Ice Beam | Draco Meteor | Magic Missiles |
|---|---|---|---|---|
| Foe U-Turns out to slot 4 | -177.8 | -182.9 | -188.7 | -196.7 |
| Spectral Thief | -165.6 | -288.5 | -291.1 | -156.0 |

What the numbers show:

- Against the predicted U-Turn column the best attack (Ice Beam) trails Alchemy by about 5 points.
- Against Spectral Thief, Alchemy is very robust: Ice Beam and Draco Meteor lose around 120 points relative to it (a 48% hit taken and not restored), and Alchemy restores it. Magic Missiles is the exception there because it knocks the foe out. The equilibrium puts the most weight on the row with the best worst case.
- The `in(...)` output in the debug lines shows why matchups differed between rows: `Alchemy ... in(my 57% foe 69% slower)` against `Ice Beam ... in(my 100% foe 91% slower)`. The foe's hit is about the same number of HP in both rows; it reads as 69% against 238 HP and 91% against 177 HP.
- **What this exposed:** the matchup formula used to treat those percentages as chances to be knocked out. That is why section 7.4 now uses real knockout chances. Whether this removes the heal-at-full-HP tendency is being measured (section 20.2).

### 16.5 Example C: "Why did Baton Pass bring out a different Pokemon?"

```
                       Mystical Fire    Overheat  Morning Sun  Spotlight Ray  Switch->1  Switch->2
Baton Pass->Switch->2       -79.6          -83.2      -104.6        -110.6     (differs)  (differs)
Baton Pass->Switch->0       -79.6          -83.2      -104.6        -110.6     (differs)  (differs)
```

- The two pivot rows are **identical in every column where the foe attacks**. The AI is slower there, so the pivot is a free switch and the replacement is chosen by `ReplacementChooser` *after* the foe's move. The planned slot in the row's name is not used.
- They differ only in your switch columns, where the AI moves first and the planned target takes your move.
- The replacement log then shows how the choice was made:

```
REPLACEMENT (one-turn cells)
[Prismodon: value=-71.6], [Osceloma: <= -248.5 (pruned after 1 of 4 foe moves)],
```

  Prismodon scored -71.6. Osceloma's upper bound after playing one of the foe's four moves was already -248.5, below the best value, so the rest of its cells were never played. The plain `Switch->0` row for Osceloma in the main matrix was also very bad (-255 and similar), which agrees.
- In the betting UI the line under "withdrew" says `[Planned Osceloma, but Prismodon came in: it moved after the foe, ...]`.

### 16.6 Example D: "Why is it 25% / 25% / 25% / 25%?"

When the AI's active is **asleep and cannot act**, every move row produces the same outcome in every column (the AI does nothing). The rows are identical, so the equilibrium splits the mass equally among them. Which one is drawn does not matter: a sleeping mon will not use any of them unless it wakes up that turn, in which case the log shows branches where the status has become `Healthy`. This is the "equal rows share probability" rule of section 9.2.

### 16.7 Example E: "Why did a sack get 97%?"

```
Osceloma (turn 0)
    Switch->1 [sack]                    97.4%
    Leaf Storm                           2.6%
-> Switch->1 [sack] (97.4%)
SACK CHOSEN (Switch->1, 97.4%): [Sack: Grunswine for Osceloma | P(target faints) = 0%]
```

- The matrix row `Switch->1 [sack]` is a switch into Grunswine, a low-value bench mon (weight 0.59 against the active's 1.29: below the 0.8 ratio).
- `P(target faints) = 0%` says Grunswine did not actually tend to faint in the threat columns. It was still a **sack-labelled row** because it is a switch into a sack candidate. The label describes the row, not whether it ended up a sacrifice.
- Note that the sack candidate list in this decision said `slot 1 Grunswine value 0.59 (also a top-N answer: guard does not judge it)`: it was both a type-matchup answer and a low-value mon, so the min-gain guard did not drop it.

---

## 17. The Battle Betting UI

In the battle-betting mode, two AI trainers battle while the player spectates and bets. The simulator UI (`SimBattleUI`) prints decision information next to each action. Everything shown is generated from the same decision data that the debug log uses.

**Move chances.** After "X used Move!" a line shows `[N.N% chance]`: the AI's final probability for **that move**, taken from the shaped strategy after blending. For a pivot move (U-Turn, Baton Pass) the AI has several rows (one per switch target), so the chance shown is the **move's total** over those rows. The percentage is among the AI's *move* rows only (switches are excluded and the rest renormalised). The odds are recorded when the AI decides, so they are consumed by the **first** move that Pokemon announces that turn.

**Forced moves.** If a different move comes out than the one the AI chose (for example, Encore forced a repeat), the line reads `[forced move: N.N% chance]` using the used move's share of the AI's mix, or `[forced move]` if the AI had not considered it a row.

**Switch reasons.** Under "X withdrew Y!" the AI prints why:

- `[Matrix: switch to Z N%]`: an ordinary switch chosen from the equilibrium, with its probability.
- `[Sack: Z for Y | replacement plan: W | P(target faints) = N%]`: a switch into a sack candidate. The replacement plan appears only when the target usually faints.
- `[Planned Z, but W came in: ...]`: the mon that actually came in differs from the planned one. This happens when a pivot move moved second and the free-switch rule applied (section 13.5).

Each recorded reason is consumed by the first swap-out of that Pokemon; a later swap-out of the same Pokemon in the same turn (Roar, a faint replacement) does not reuse it.

**Pivot behaviour in this mode.** A side that pivots first goes to its **planned slot**; a side that pivots second gets a free switch chosen by the replacement chooser. This matches the real battle, so what the matrix assumed is what is played.

---

## 18. Tuning Reference

Almost every number the AI uses is a named constant, and the main ones are registered with `Tunables` so the self-play runner can install a whole parameter vector. In self-play the engine turned out to be **insensitive to most of them**: one-step changes up and down were inconclusive, and the defaults shipped. The few that mattered are explained where they appear (the switch tax in 6.5, the dominance pruning in 9.2).

### 18.1 Decision settings (`AIConfig`)

| Setting | Default | Meaning |
|---|---|---|
| `branchBudget` | 4 | Branches kept per matrix cell; extra least-likely ones are merged (lead refinement uses 2) |
| `maxAISwitchRows` | 5 | AI switch targets: top 3 answers plus up to 2 sack candidates |
| `maxPlayerSwitchCols` | 4 | Your switch columns (plus the sack column when the AI threatens you) |
| `alpha` | 0.7 | Equilibrium share at full trust in the habit model; `1 - alpha` is the most the AI will chase a read |
| `temperatureExploit` | 6.0 | Sharpness of the exploit softmax (payoffs are range-scaled, so unit-free) |
| `useHistoryModel` | true | false = pure equilibrium (for A/B tests) |
| `sackRatio` | 0.8 | A sack candidate must be worth less than this fraction of the active's value |
| `sackMinGain` | 10 | Minimum average payoff advantage of a sack-only row over the best plain stay, in the threat columns |
| `enableSacking` | true | false removes sack candidates, the guard and the labels (for A/B tests) |
| `switchTax` | 25 | Flat cost of a plain switch row (waived while the foe threatens a likely KO) |
| `lastDitchBonus` | 20 | Priority-move credit in fast-KO columns, per full foe HP removed |
| `minProb` | 0.02 | Strategy entries below this are zeroed and the rest renormalised |
| `epsilon` | 0 | Chance of a deliberately random pick |
| `allowVoluntarySwitch` | true (false in NORMAL) | Difficulty gate 1 |
| `selectLead` | false (true in EXTREME) | Difficulty gate 2 |
| `deadTurnForcesSwitch` | false | NORMAL on a dead turn: force a swap instead of letting the matrix decide |
| `leadRefineKAi`, `leadRefineKPlayer` | 2, 2 | Lead selection: rows and columns refined by a one-turn game |
| `leadTemperature` | 10 | Lead selection: sharpness of the logit response |
| `style` | all 1.0 | `EvalWeights`: per-term multipliers (material fixed at 1.0) |

### 18.2 Evaluation constants (`Evaluator`, `Pokemon.matchupScore`, `MonWeights`)

| Constant | Value | Meaning |
|---|---|---|
| `WIN` | 1000 | Score for an eliminated side |
| `ALIVE_BONUS` | 20 | Added to material for each alive Pokemon |
| `ESCAPE_COST`, `HURT_ANSWER_PENALTY` | 30, 60 | Escape cap: the cost of the foe switching, and the penalty per missing HP fraction of the answering mon |
| `ENDURE_FRAC` | 0.5 | How much of a Sturdy / Sash holder's HP a lethal hit is credited as taking |
| Matchup: kill / death | +90 / -90 | Value of knocking out / being knocked out |
| Matchup: chip / exposure / delay / tempo | 15 / 45 / 20 / 10 | See the formula in 7.4 |
| `CHARGE_HOLD` | 0.75 | Weight on a charging mon's expected release damage |
| `SLEEP_MEAN_TURNS`, `SLEEP_HOLD`, `DROWSY_LAND`, `SLEEP_TALK_FACTOR` | 2.0, 0.7, 0.8, 0.5 | Sleep pricing (7.6) |
| `SLEEP_TURN_VALUE` | 25 | Flat fallback per lost turn |
| `FUTURE_SIGHT_HOLD` | 0.75 | Weight on queued Future Sight damage |
| `W_BUFFER` | 0 | HP-buffer discount (off) |
| Tempo / forced turn | 5 / 15 | See 7.3 |
| `MonWeights`: base / clamp | 1.0 / 0.25 to 3.0 | Weight scale |
| `MonWeights`: `UNIQUE_W`, `GAP`, `UTILITY_MAX`, `NORM_K`, `NORM_SD_FLOOR` | 0.75, 0.3, 0.6, 0.5, 1.0 | See 7.2 |
| `Evaluator.KO_AWARE_MATCHUP`, `EXCHANGE_SLEEP` | true, true | Switches for A/B tests of the two newest changes (21) |

### 18.3 Simulation and replacement constants

| Constant | Value | Meaning |
|---|---|---|
| Accuracy split range | 5% to 95% | Outside it the likely outcome is played |
| Secondary split range | 10% to 90% | Status and flinch secondaries only |
| KO split range | 5% to 95% | Lethal / survivable branches |
| Default damage roll | 0.925 | Mean of the 16 rolls |
| Metronome samples | 4 | |
| Solver iterations | 500 | Regret matching |
| `ReplacementChooser` rows x cols | 4 x 4 real, 1 x 1 in the simulator | |
| `ReplacementChooser` candidates | all in real, top 2 in the simulator | |
| `ReplacementChooser.USE_CELLS`, `PRUNE` | true, true | Kill switches / A/B |

---

## 19. How the AI is Verified

The AI has to satisfy hard requirements (it must never corrupt a real battle, it must be repeatable, and no cache may give a wrong answer), and many soft ones (does it play well). They are checked separately.

**Hard checks**

- **Invariance**: a fingerprint (HP, status, stages, Perish counters, hazards, field, current mon) of the real battle is taken before and after a decision. 20 matchups x 500 trials pass with no change.
- **Determinism**: replaying the same decision gives the same matrix. Cold-cache and warm-cache runs are identical.
- **Cache VERIFY mode**: every cache hit is recomputed and compared. 83,096 hits were re-checked with no mismatch at the Phase 8 pass.
- **Robustness**: a 2000-battle batch of real story trainers ran with 0 crashes.

**Spec tests** (`T1` to `T34`) check one behavior each. A few worth knowing:

| Test | What it proves |
|---|---|
| T1 | `calcRange` agrees with the mean of the real `move()` over random mons and moves |
| T3 | A decision leaves the real battle untouched (teams, field, current mon) |
| T4 | Same seed and same state give the same matrix and the same sampled action |
| T7 | The solver handles matching pennies, rock-paper-scissors, a dominated row and a dominant row |
| T8 | A kill from a priority move and a slower kill: the AI prefers the one that works, and the priority move only gets weight when it matters |
| T16 | Difficulty gate: NORMAL never selects a plain switch except at Perish 1 |
| T18 to T21 | Sacking: a sack row is used with a value gap and a threat, not without either, and less when a switch is predicted |
| T22 | The replacement the AI plans is the replacement the game plays |
| T23 | Lead selection takes no player-lead input |
| T26 | Mon weights: the only good answer to the biggest threat outweighs a mon that answers nothing; weights average 1.0 per side |
| T27 | NORMAL and HARD configs differ only in `allowVoluntarySwitch`; EXTREME differs only in `selectLead` |
| T29 | A Struggle-only mon gets a Struggle row and its switch rows |
| T34 | Replacement uses real knockout probability |

**Self-play** (`SelfPlay`, with the tuning harness) plays the AI against itself, or one configuration against another, on the same seeds and teams, and reports win rate with a 95% confidence interval. Features were kept or dropped by it: the switch tax exists because self-play showed unprofitable switching on about 15% of turns, the HP-buffer was dropped because it did not help, and sleep/Future Sight pricing was kept because it was not harmful and fixed the AI never clicking Yawn or Future Sight.

**Performance** (Phase 8, 6v6): a typical decision takes 4 to 10 ms; EXTREME lead selection about 135 ms. `Perf` (a zero-dependency profiler, off by default) reports sections and cache hit rates, and `ReplacementChooser.stats()` reports where replacement work goes.

---

## 20. Known Limitations and Open Problems

These are the places where the AI's behavior can look wrong for reasons that are understood. Knowing them saves a lot of head-scratching.

### 20.1 The one-turn horizon

The AI simulates **one turn** and then scores the result. It never plans "set up, then sweep" or "heal now, attack next turn". Several evaluation terms exist precisely to stand in for what the horizon cannot see: matchup (what happens if the active duel continues), sleep, drowsiness, charge moves, pending recovery, Future Sight, hazards. Anything with a **payoff more than one turn away and no matching term** is undervalued. Yawn followed by Protect, or stalling out a Future Sight, are examples that the evaluator prices as single states, not as plans.

### 20.2 Healing at (or back to) the same HP

The most visible symptom. A heal used while slower returns the position to where it started, and the one-turn table scores it as "nothing bad happened", while an attacking row pays for the hit it takes. In near-ties the heal's flat, robust payoff wins the equilibrium. What is understood:

- A heal row looks like insurance: it is the row whose value hardly depends on what you do.
- The matchup term used to turn a quarter of lost HP into a fake knockout chance, which made attack rows look worse (fixed by section 7.4's knockout-aware formula; validation pending).
- A heal that puts the mon to sleep (Rest) used to be priced with a flat constant (now priced from the actual exchange, 7.6).
- The one-turn horizon only ever scores a heal right after the heal (high HP) and an attack right after the hit (low HP). The heal turn an attacking row would still have to spend later is not charged to it, and the hit is charged as if permanent.
- An experimental HP-buffer term that discounts HP the mon does not need was tried and not adopted: it did not help and cost progress in other situations.

If you see a trainer healing back to the same HP, the debug log will usually show a near-tie in the column you were predicted to play.

### 20.3 Chance events that are not simulated

- **Secondary effects below 50%** other than status and flinch (for example a 10% stat drop) are not simulated, so a plan that takes many hits looks safer than it is.
- **Crits** are part of the damage distribution, not separate branches.
- **Multi-hit moves** treat the hits of one use as correlated.
- **Random-move moves** (Metronome and similar) use a fixed small sample.

### 20.4 Information assumptions

- Team sheets are open, so the AI sees your sets. If you want it to be uncertain about your items, it will not be.
- Hidden counters (sleep length) are averaged, not guessed.
- It does not play around your *bluffs*; it only reacts to your recorded habits.

### 20.5 The model of your options is truncated

The columns include your moves, your top 4 switches, a sack column and your pivot plays. If you do something that had no column, the AI still plays the turn correctly (the real game is the real game); it just did not weigh that option.

### 20.6 Scoring approximations

- The matchup term uses each side's **single best expected-damage move**. A weaker move with a higher knockout chance is not scanned for.
- Mon weights are fixed for a decision and based on full-HP duels. They do not change when a mon is hurt.
- The equilibrium treats the game as **zero-sum**: your payoff is the negative of the AI's. Real goals (winning the battle) are not exactly that, but it is a reasonable shape.
- The solver is approximate (regret matching, 500 iterations), so tiny probabilities can appear on rows that are never better.

### 20.7 What is intentionally not done

- Multi-turn search. The cost grows fast (every extra turn multiplies the matrix), and the horizon is covered by terms instead.
- Reading your selection or cheating on RNG. Not a goal.

---

## 21. Recent Changes and What Is Still Being Validated

The engine was built in phases and measured at the end of Phase 8. Since then a number of improvements were made. They are implemented and documented, and the changelog marks each as awaiting tests and self-play comparison. The behaviors in this guide describe them as designed; treat the details as the most likely to shift.

| Change | What it does | Why |
|---|---|---|
| Struggle is a row | A mon with only Struggle gets a Struggle row beside its switch rows, instead of a forced swap | Staying in and dying can beat giving up momentum |
| Replacement chooser uses one-turn cells | Candidates are scored by the same simulation and evaluation as the matrix, with real knockout probability | The old static scorer disagreed with the matrix and picked mons that would be outsped and OHKO'd over ones with a chance |
| Exact pruning and shared decision weights in the chooser | Fewer cells simulated, no recomputation inside a decision | Speed without changing picks |
| Pivot slot honored when the AI pivots first (betting mode) | The betting simulation now matches the real battle and the matrix | The planned target used to be ignored there |
| Move chance and switch reason follow what actually happened | `[forced move: ...]`, `[Planned X, but Y came in: ...]`, each reason consumed once | Betting-UI text could name the wrong mon or the wrong chance |
| Sleep priced from the exchange | Cost of lost turns scales with the foe's hit and the sleeper's forgone offense | A flat 35 was too cheap against strong foes (Rest looked fine) |
| Knockout-aware matchup, one shared function | The matchup, the replacement scorer and the weights' duel table all score a 1v1 with real knockout chances | The old formula read damage fractions as knockout chances |
| More debug terms | `forced`, `charge`, `pending`, `sleep`, `buffer` and `in(...)` appear in the eval lines | Terms used to be missing from the printed breakdown |

Two switches exist so any of the last two can be A/B tested: `Evaluator.EXCHANGE_SLEEP` and `Evaluator.KO_AWARE_MATCHUP`.

---

## 22. Playing Against the AI

Practical advice, grounded in how the engine works.

1. **It cannot see what you click.** It plays a mixed strategy over what you *might* do. In the same position it may do different things on different tries; that is deliberate. Do not read a single odd choice as a bug until the log shows a low-probability draw or a near-tie.
2. **It knows your sets.** Items, abilities, moves and stats are all visible to it. Surprise comes from timing, not from hidden information.
3. **Threatening a KO changes its behavior.** While you threaten a likely KO, the switch tax is waived and the AI is likelier to leave, either to a good answer or to a **sack**. Expect a low-value mon in front of a hit you were going to land. The AI also models you sacking when it threatens you.
4. **Habits are punished, slowly.** The AI tracks what you do in situations like "threatened and switching is better" and shifts up to about 30% of its strategy against a consistent pattern. If you always switch when threatened, always Protect on turn 1, or always click the same attack when safe, expect a counter to appear more often as the run goes on. Varying your play in situations where you have a strong habit is the way out. Habits fade with a 0.97 decay per observation.
5. **It plans one turn at a time.** Long setups, stall plans and ideas that only pay off several turns later can work well against it. It prices some delayed effects (sleep, Yawn, Future Sight, charge moves, Wish) but does not plan sequences.
6. **NORMAL does not switch on its own.** You can set up in front of a NORMAL trainer more safely, and trapping is less relevant. It still uses pivot moves, can switch on a dead turn, at Perish 1, and when it only has Struggle.
7. **EXTREME chooses its lead from your team** (not from your lead choice). Teams with an obvious lead counter will see it. Battle play is the same as HARD.
8. **Healing moves in near-ties.** If a trainer heals back to full HP while you chip it, that usually means the table saw an almost-equal trade. Pressure that the model rates as clearly better than healing will make it attack. See 20.2 for the known caveat.

---

## 23. Glossary

| Term | Meaning |
|---|---|
| **Action** | One option for one side on one turn: a move, a switch, or a pivot move followed by a switch |
| **Alpha / alphaEff** | The share of the AI's strategy that stays pure equilibrium. `alphaEff` rises toward 1 when the habit model has little data |
| **Answer** | A bench Pokemon chosen as a switch target because of its type matchup against the foe |
| **Branch** | One possible outcome of a simulated cell, with a probability |
| **Cell** | The expected score of one (AI action, player action) pair |
| **Column** | One of the player's actions in the matrix |
| **Dead turn** | A turn where none of the AI's moves improves the position |
| **Dominated row** | A row at least as bad as another in every column |
| **Eval point** | The AI's unit of value; 100 is about one healthy Pokemon |
| **Equilibrium** | A mix of actions no opponent strategy can exploit; the zero-sum matrix game's solution |
| **Escape cap** | The limit on how good a winning matchup can score, set by the foe's best bench answer |
| **Exploit** | The part of the strategy aimed at your predicted habits |
| **Free switch** | A replacement chosen after the foe's move because the pivot moved second, or after a faint |
| **Habit model** | The saved record of how you react in each situation |
| **Matchup** | Who wins the active 1v1 if both stay in, scored from -90 to +90 |
| **Mixed strategy** | A set of probabilities over actions |
| **Pivot** | A move that switches its user out after hitting (U-Turn, Volt Switch, Baton Pass, ...) |
| **Regret matching** | The self-play algorithm used to solve the matrix |
| **Row** | One of the AI's actions in the matrix |
| **Sack** | Switching a low-value Pokemon into a hit to spare a valuable one |
| **Saddle point** | A row/column pair where neither side gains by changing; the AI then plays that row 100% |
| **Shaping** | The final cleanup of probabilities before sampling |
| **Slot** | A 0-based team position |
| **Switch tax** | A flat cost on plain switch rows |
| **Weight** | A Pokemon's value to its team (average 1.0, range 0.25 to 3.0) |

---

## Appendix A. Source Map

| Class | Role |
|---|---|
| `AIV2` | Orchestrates one decision (`decide`, `plan`), reporting and debug output |
| `AIConfig` | All per-decision settings and difficulty gates |
| `ActionGen`, `Action`, `ActionKind` | Builds rows and columns; Struggle, pivots, sack candidates, NORMAL gate, dead turn |
| `MatrixBuilder` | Fills the table; switch tax and last-ditch bonus |
| `BattleSimulator`, `SimPolicy`, `SimContext`, `Branch` | The one-turn simulation, branching rules, sandbox scopes |
| `SimState`, `SideState` | Copy-on-write battle snapshot |
| `SimCache` | Edge and range caches |
| `Evaluator`, `EvalWeights` | Position scoring and its weights |
| `MonWeights` | Per-Pokemon value weights, edge table |
| `Pokemon.matchupScore`, `DamageRange` | The 1v1 formula; the damage distribution |
| `Solver`, `Shaper` | Regret matching; probability cleanup and sampling |
| `SackAnalysis` | Threat checks, the sack guard, labels |
| `PlayerModel`, `PlayerReader` | The habit record; observing, classifying and predicting |
| `ReplacementChooser`, `SwitchInScorer` | Replacement choice; the static fallback scorer |
| `LeadSelection` | EXTREME lead choice |
| `Tunables`, `SelfPlay`, `Perf` | Parameter vectors, self-play harness, profiler |
| `SimBattleUI`, `Task` | Betting-mode UI text (move chance, switch reasons) |

## Appendix B. Formula Quick Reference

```
cell(i,j)    = sum_b p_b * eval(state_b)  - switchTax[i is plain switch & no foe KO]  + lastDitch(i,j)
eval         = material(AI) - material(Pl) + matchup + hazards + benchStatus + field + tempo
               + forcedTurn + chargeCredit + pending + sleepCost(Pl) - sleepCost(AI)
material     = sum_alive 100 * hpFrac * weight + 20 * alive
koChance     = accuracy * koProb(hp)
matchup      = min(live, foe's best escape + 30)      [escape = min over foe bench of edge*90 + 60*missingFrac]
live (faster)= atkKo*90 + (1-atkKo)*(atkFrac*15 - defKo*90 - (1-defKo)*defFrac*45)
live (slower)= defKo*(-90) + (1-defKo)*(atkKo*(90 - defFrac*20) + (1-atkKo)*(atkFrac*15 - defFrac*45))
               +/- 10*(1-atkKo)*(1-defKo)             [+ faster, - slower]
sleepCost    = 0.7 * turns * [ 100*w*foeHit/maxHP + 100*foeW*myHit/foeMaxHP * hpFrac ]
weight       = clamp( exp(0.5*(raw-mean)/max(sd,1)) / mean(exp), 0.25, 3.0 ),  raw = 1 + contribution + 0.75*unique + utility
x            = alphaEff*x_eq + (1-alphaEff)*x_exploit ,  alphaEff = 1 - (1-0.7)*w ,  w = n_eff/(n_eff+6)
shape        = zero entries < 2%, renormalise, one random draw
sack         = candidate if value < 0.8*value(active); kept if mean gain over threat columns >= 10
```

## Appendix C. Frequently Asked Questions

**Does the AI cheat?** No. It never sees your selected action. It sees your sets (open team sheets) and your past behavior. It uses the real battle code to simulate, and the real RNG is drawn from exactly once per decision.

**Why does it sometimes make an obviously worse move?** Because it plays a mix. Rows with a few percent of probability do get played. If a move seems truly bad rather than unlikely, check the near-tie and the term breakdown (section 16.2).

**Why does it switch so rarely on NORMAL?** NORMAL's switch rows are removed except for pivot moves, a dead turn, Perish Song at 1, and Struggle-only.

**Does it learn from battle to battle?** Yes, per player. The habit record is saved with your save file, shrinks old data with a 0.97 decay, and only moves the AI's strategy by a bounded amount (at most 30%).

**Why did it pick the same row 100% of the time?** That row is best against everything you could do (a saddle point), or every alternative is dominated.

**Why is its percentage in the betting UI different from the debug log?** The UI shows the share of a *move* among the AI's *move* rows (pivots summed over targets, switches excluded). The log prints the full strategy including switches.

**Can I tell what it expects me to do?** Yes. In the log, "expected N% by the equilibrium" is the equilibrium's guess at your play. The `read` line's `-> N%` figures are the habit-adjusted prediction.

**What if I find a decision that makes no sense?** Capture the `payoff matrix`, `weights`, `eval(root)` and `branch detail` blocks for that decision. They contain everything the AI knew. The checklist in section 16.2 finds most causes.