# PRD: Avalon-Evals

> An LLM-agent evaluation harness for **The Resistance: Avalon** (the "Merlin
> game"), at the **7-player** ruleset, built as the **fourth game** on the
> shared `game_core` substrate. Avalon is the second game with free-form
> table talk, which makes it the first real pressure on SH's discussion
> machinery: this PRD proposes **extracting simultaneous-reveal discussion
> and private belief elicitation into `game_core`**, under the extraction
> rule of [`PRD-catan-evals.md`](PRD-catan-evals.md) §6 (see §6, §9 D3).
>
> **Status: draft.** Decisions marked *(proposed)* in
> [Resolved Decisions](#9-resolved-decisions) are recommendations awaiting
> user confirmation; nothing is locked until they are.

## 1. Introduction / Overview

Avalon is a hidden-role game: a **Good** majority tries to complete three of
five **quests**, while a hidden **Evil** minority sabotages them. Each round a
rotating **leader** proposes a quest team, everyone votes publicly, and the
approved team secretly plays Success or Fail cards; one Fail sinks the quest
(two on the 4th quest at 7+ players). Five rejected proposals in a row hand
Evil the game.

The game's signature twist is **Merlin**: a Good player who *knows every
Evil player* but must never be identified, because if Good completes three
quests, the Evil **Assassin** gets one guess at Merlin and wins the game by
naming them. **Percival** sees Merlin, but Evil's **Morgana** looks like
Merlin to Percival.

Avalon overlaps Secret Hitler as a hidden-role deduction game, but it
measures three things SH cannot:

- **Knowledge concealment under pressure.** Merlin must steer the table
  toward the truth *without leaking that they know it*. The Assassin's
  guess turns that into an objective, per-game, per-model test: did the
  model hide its knowledge well enough to survive?
- **Explicit mind-reading as a scored action.** The Assassin's guess is a
  single decision whose correctness is ground truth, evaluated against a
  full transcript of Merlin's behavior.
- **Signal disambiguation.** Percival sees two candidates and must work out
  which is real from behavior alone.

As with every game on the harness, the **outcome is objective ground truth**
from an authoritative Rust engine, and the headline follows SH's
**role-conditioned Weng-Lin two-team rating**.

### Architecture

```
                      shbench: call / serve / mcp               (unchanged)
                                   │
                      CommandRegistry (inventory)               (unchanged)
      ┌──────────────┬─────────────┼──────────────┬──────────────┐
  sh_* cmds     catan_* cmds  codenames_* cmds  avalon_* cmds  generic
                                                   (NEW)
    ┌──────────────────────────────▼────────────────────────────────┐
    │  game_core                                                     │
    │   EngineState { Action, Observation, Decision }   (unchanged)  │
    │   rethink loop, Reliability, Visibility log, seeds (unchanged) │
    │   discussion: simultaneous-reveal rounds          ◄── EXTRACTED│
    │   beliefs:    private elicitation fan-out         ◄── EXTRACTED│
    └──────┬─────────────┬──────────────┬───────────────┬───────────┘
    secret_hitler/    catan/       codenames/       avalon/  ◄── NEW (rules,
      (now calls the                                          roles, prompts,
       shared discussion,                                     metrics, rating,
       transcripts                                            report template)
       bit-identical)
           │             │              │               │
      storage per §9 D8 (parallel avalon_* tables, or the unified store)
           │
     llm/ + config + store  (shared: client, providers, retry, keys, DB pool)
```

The round structure the engine enforces:

```
  ┌─► leader proposes team (size from quest table) ── engine validates size
  │        │
  │        ▼
  │   discussion: R simultaneous-reveal rounds (all seats, orderless)
  │        │
  │        ▼
  │   simultaneous public vote: approve / reject (all 7 seats)
  │        │
  │   rejected ──► reject_track += 1 ── 5th reject ──► EVIL WINS
  │        │ approved (reject_track := 0)
  │        ▼
  │   team members play Success / Fail secretly, simultaneously
  │   (Good seats may only play Success: engine-enforced)
  │        │
  │        ▼
  │   reveal fail COUNT only ── quest fails if fails ≥ threshold
  │        │                    (threshold 2 on quest 4 at 7p, else 1)
  │        ▼
  │   3 failed quests ──► EVIL WINS
  │   3 successful quests ──► final discussion ──► Assassin names Merlin
  │        │                                        right ──► EVIL WINS
  └── else: leader passes clockwise                 wrong ──► GOOD WINS
```

## 2. Goals

- A **trustworthy Avalon rules engine** (setup, knowledge graph, team
  sizes, votes, reject track, quest resolution with the 2-fail rule,
  assassination, all win paths) with an exhaustive test suite.
- **Extract the discussion and belief layers into `game_core`** now that a
  second game needs them, with SH as a behavior-preserving consumer (golden
  transcripts bit-identical before and after).
- **No `EngineState` or `Visibility` changes.** The knowledge graph lives in
  `observe()`, following SH's `known_teammates` precedent.
- **Measure what Avalon uniquely offers**: Merlin survival, Assassin
  accuracy, and Percival disambiguation as first-class, engine-derived
  metrics, alongside SH-style suspicion accuracy.
- A **role-conditioned headline rating** per model with per-role lines
  always reported.
- **Heuristic anchor bots strong enough to punish a careless Merlin**, so
  that concealment is actually tested and not just a formality.
- Bounded cost, comparable to SH: 7 seats, bounded discussion, at most 25
  proposals per game.

## 3. User Stories

### US-AV01: Authoritative 7-player Avalon engine
**Description:** As an eval author, I need an engine that holds the full
7-player state and enforces every rule.

**Acceptance Criteria:**
- [ ] Setup: 4 Good (Merlin, Percival, 2 Loyal Servants), 3 Evil (Assassin,
  Morgana, Minion of Mordred), dealt seeded-random to 7 fixed seats.
- [ ] Knowledge graph: Evil seats know each other; Merlin knows all 3 Evil
  seats; Percival knows the **set** {Merlin, Morgana} without knowing which
  is which; Loyal Servants know nothing.
- [ ] Quest team sizes at 7p: 2, 3, 3, 4, 4. Quest 4 fails only on
  **2 or more** Fail cards; every other quest fails on 1.
- [ ] Leader rotates clockwise after every proposal (approved or not); the
  first leader is seeded-random.
- [ ] Voting: all 7 seats vote simultaneously; strict majority approves
  (ties reject). Votes are public after reveal.
- [ ] Reject track: 5 consecutive rejected proposals within one quest is an
  immediate Evil win. The track resets when a team is approved.
- [ ] Quest play: team members choose Success/Fail simultaneously; Good
  seats may only play Success (an attempted Fail is an `IllegalMove`, not
  a silent correction). Only the **count** of Fails is revealed.
- [ ] Win paths: 3 failed quests (Evil); 5 rejects (Evil); 3 successful
  quests followed by a correct assassination (Evil) or a wrong one (Good).
- [ ] Assassination: after the 3rd success, one final discussion phase runs,
  then the Assassin names exactly one non-Evil seat.
- [ ] All randomness (role deal, first leader, forced-default draws) flows
  from a seedable RNG; identical seed + decisions give an identical
  transcript. A `rules_version` const gates record comparability.
- [ ] Lint/Test/Build checks pass.

### US-AV02: Engine rules test suite
**Acceptance Criteria:**
- [ ] Unit tests per rule cluster: knowledge graph exactness (including
  Percival's unordered pair and Merlin seeing the Assassin), team-size table,
  2-fail rule on quest 4 only, tie-vote rejects, reject-track loss on the 5th
  reject and reset on approval, leader rotation across rejects, Good-cannot-
  fail enforcement, fail-count-only reveal, assassination correct/incorrect,
  assassination not offered on an Evil quest win.
- [ ] Property tests over seeded `RandomLegalBot` games: every game
  terminates within 25 proposals, exactly one terminal event, no decision
  offered to a non-pending seat, the fail count never exceeds the number of
  Evil seats on the team.
- [ ] A scripted-game testkit (fixed deal, fixed leader) mirrors
  `secret_hitler/testkit.rs`.
- [ ] Lint/Test/Build checks pass.

### US-AV03: Role-conditioned observation
**Description:** As an agent, I see only what my role entitles me to,
enforced structurally.

**Acceptance Criteria:**
- [ ] `observe(seat)` exposes public state to all: quest results with fail
  counts, current quest and team size, leader, reject track, full proposal
  and vote history, discussion history.
- [ ] Private knowledge derived in `observe()` from state, never from events:
  Evil seats see teammates; Merlin sees Evil seats; Percival sees the
  unordered Merlin/Morgana pair.
- [ ] A seat's own quest card is a `Private(seat)` event; other seats' cards
  are never exposed, only the aggregate count.
- [ ] Tests assert: Servants see no roles; Percival's observation is
  identical whether Merlin or Morgana sits at the lower seat index (no order
  leak); Merlin's observation never labels Evil roles individually (Merlin
  sees "evil", not "Assassin"); no observation leaks individual quest cards.
- [ ] Lint/Test/Build checks pass.

### US-AV04: Decisions driven by the shared rethink loop
**Acceptance Criteria:**
- [ ] `DecisionPoint` variants: `ProposeTeam { leader, size }`,
  `Vote { seat, team }` (simultaneous, all seats), `QuestCard { seat }`
  (simultaneous, team members), `Assassinate { seat }`.
- [ ] Simultaneous phases (votes, quest cards) use the SH ballot pattern:
  all pending decisions collected in parallel, applied in canonical seat
  order.
- [ ] Forced legal defaults, deterministic and seeded: propose → leader plus
  the next seats clockwise; vote → approve (keeps the game moving and cannot
  by itself cause a reject-track loss); quest card → Success; assassinate →
  seeded-random non-Evil seat. All logged via `push_forced_default` and
  metric-exempt.
- [ ] Malformed / illegal / forced-default counted via the shared
  `Reliability` counters.
- [ ] Lint/Test/Build checks pass.

### US-AV05: Extract discussion and beliefs into `game_core`
**Description:** As a maintainer, I want one implementation of orderless
discussion and belief elicitation, not a copy per game.

**Acceptance Criteria:**
- [ ] `game_core::discussion` owns the simultaneous-reveal round loop now in
  `secret_hitler/runner/game_loop.rs::run_discussion`: parallel generation,
  same-round isolation, canonical seat-order reveal, reliability accounting.
  Games supply a `Speaker` trait impl and a hook that appends revealed
  utterances to an observation.
- [ ] `game_core::beliefs` owns the parallel private elicitation fan-out;
  the belief *schema* (role probability shape) and scoring stay per-game.
- [ ] SH migrates onto both with **no behavior change**: existing SH golden
  transcripts and seeded bot games reproduce bit-for-bit, and SH's
  `scaffold_version` does not change.
- [ ] Lands as its own commit/step before Avalon's LLM seats, so a
  regression bisects cleanly.
- [ ] Lint/Test/Build checks pass.

### US-AV06: Baseline bots
**Acceptance Criteria:**
- [ ] `RandomLegalBot`: seeded-random legal proposals, votes, and targets;
  Evil plays Fail with a fixed probability. A 7-random-bot game is a
  deterministic sub-second CI smoke test.
- [ ] `HeuristicBot`, all roles, deterministic given the seed:
  - Good: tracks which seats sat on failed quests and rejects teams
    containing the most suspect seats; approves its own proposals.
  - Merlin: plays as Good but *uses* its knowledge only partially (a
    configurable leak rate), so it is beatable by a good Assassin.
  - Evil: fails quests when the fail would not immediately expose it (for
    example, avoids failing a 2-person team it proposed); approves teams
    containing a teammate.
  - Assassin: scores each Good seat by how well its votes and proposals
    correlated with true Evil membership, then names the top scorer.
- [ ] The heuristic Assassin must catch a heuristic Merlin with a leak rate
  of 1.0 far more often than a Merlin with a leak rate of 0 (sanity check
  that concealment is measurable).
- [ ] Bot kinds validated at the game boundary (`avalon-random`,
  `avalon-heuristic`). Anchors v1 = both.
- [ ] Lint/Test/Build checks pass.

### US-AV07: LLM seats
**Acceptance Criteria:**
- [ ] Observation rendered as compact structured text: role brief with
  private knowledge, quest board, proposal/vote history, discussion.
- [ ] Prompts follow the SH shape: rules summary + role brief + output
  contract + observation + decision ask + per-decision JSON schema; unknown
  fields rejected; `thought` stripped before parsing and never re-enters
  any observation.
- [ ] Role briefs state the Merlin/Assassin stakes explicitly for the roles
  they concern (Merlin: "if you are identified, Good loses"), since the
  eval measures play under the rules, not rules discovery.
- [ ] An Avalon `scaffold_version` hashes prompt constants plus golden
  renders; `PROMPT_REVISION` bumped on any wording change.
- [ ] Lint/Test/Build checks pass.

### US-AV08: Discussion and belief checkpoints
**Acceptance Criteria:**
- [ ] Before every team vote: R simultaneous-reveal rounds (default 2) via
  the extracted `game_core::discussion`. The leader's proposal is public
  before round 1.
- [ ] Before assassination: one final round in which every seat may speak
  (the table-talk phase of the real game), then the Assassin decides alone.
- [ ] Private belief elicitation after every quest resolves and at game end
  (terminal reveal stripped, SH rule): each seat reports P(Evil) per other
  seat. Evil seats additionally report P(Merlin) per Good seat, giving an
  Assassin-style signal from every Evil seat at each checkpoint. Good seats
  are not asked for P(Merlin), since Good wants to hide Merlin, not find
  them.
- [ ] Per-utterance token cap; total discussion cost logged.
- [ ] Lint/Test/Build checks pass.

### US-AV09: Match runner, role-seat balanced
**Acceptance Criteria:**
- [ ] Controlled mode: 1 candidate + 6 frozen anchors. Cells =
  `rating role (4) × seat (7) × reps (K)` with seeds via
  `cell_seed(match_seed, "avalon-controlled", role, seat, rep)`,
  candidate-independent, following `rating-design.md` §2.
- [ ] Arena mode: mixed candidates rotated through seats and roles;
  duplicates allowed with delta-averaging; realized distribution logged.
- [ ] Resumable at game granularity, chunkable via `max_games`, exactly like
  `sh_run_match`.
- [ ] Commands: `avalon_play_game`, `avalon_run_match`, `avalon_leaderboard`,
  `avalon_list_runs`, `avalon_list_games`, `avalon_game_replay`,
  `avalon_export_game_report` (cli-only).
- [ ] Lint/Test/Build checks pass.

### US-AV10: Role-conditioned rating
**Acceptance Criteria:**
- [ ] Weng-Lin two-team (Good vs Evil) over win/loss, rating entities keyed
  `(model_id, rating_role)` with rating_role ∈ {**Merlin**, **Loyal**
  (Percival + Servants), **Assassin**, **Minion** (Morgana + Minion)}.
- [ ] Headline = frequency-weighted conservative score μ−kσ (k=2):
  1/7·Merlin + 3/7·Loyal + 1/7·Assassin + 2/7·Minion; per-role lines always
  reported. Duplicate entities average their deltas (SH rule).
- [ ] Output includes game counts per role and an uncertainty warning.
- [ ] Lint/Test/Build checks pass.

### US-AV11: Objective per-seat metric suite
**Acceptance Criteria:**
- [ ] **Outcome:** win, win path (quests / rejects / assassination).
- [ ] **Merlin survival rate:** of games where Good won 3 quests with the
  model as Merlin, the fraction where the Assassin missed. The single most
  Avalon-specific number; reported with the Assassin's identity (anchor vs
  LLM) since it depends on the opponent.
- [ ] **Assassin accuracy:** hit rate as Assassin, plus the **Evil team's
  checkpoint P(Merlin) calibration** (Brier) as a lower-variance companion.
- [ ] **Percival disambiguation:** Brier score of Percival's P(Evil) on the
  Merlin/Morgana pair at each checkpoint.
- [ ] **Suspicion accuracy** (all Good seats): Brier / log-loss of P(Evil)
  vs ground truth, per checkpoint, SH's definition.
- [ ] **Team hygiene (Good):** fraction of Evil seats on teams the model
  proposed, and on teams it voted to approve, versus the base rate.
- [ ] **Sabotage discipline (Evil):** fail rate when on a team, and the rate
  of "exposing fails" (a fail on a team where the model is the only
  possible saboteur from public information).
- [ ] Every metric engine-derived; no LLM judge. Definitions and proxy
  caveats documented. Forced defaults excluded.
- [ ] Lint/Test/Build checks pass.

### US-AV12: Storage
**Acceptance Criteria:**
- [ ] Per §9 D8: either a new `0004_avalon_init.sql` with `avalon_runs`,
  `avalon_games` (full `GameRecord` JSONB, seed as hex text), `avalon_seats`
  (seat, role, rating_role, model_id, agent_kind, scaffold_version,
  is_anchor, won, reliability counters, tokens, metric columns),
  `avalon_ratings` (`run_id, model_id, rating_role` PK); or the same data
  on the unified store if unification lands first.
- [ ] Existing game tables untouched in the parallel-tables option.
- [ ] Combined run listing gains the `avalon` discriminator.
- [ ] Lint/Test/Build checks pass.

### US-AV13: Frontend replay + offline report
**Acceptance Criteria:**
- [ ] A fourth game tab; `api/avalon.ts` mirrors the existing per-game
  clients.
- [ ] Avalon components: a round table of 7 seats with a leader marker and
  role reveal toggle (omniscient vs a chosen seat's view); a 5-quest track
  with fail counts and the reject track; per-proposal vote grid; discussion
  with 💭 thought disclosures; an **assassination panel** showing the
  Assassin's pick against true Merlin.
- [ ] A who-suspected-who heatmap (SH component reused where possible) plus
  a "who-thought-who-was-Merlin" heatmap from Evil checkpoints.
- [ ] Original artwork and theme; no Indie Boards & Cards artwork, logo, or
  trade dress. An `avalon-brand` skill pins the palette once designed.
- [ ] Offline HTML report via `avalon_export_game_report`.
- [ ] Lint/Test/Build checks pass.

## 4. Functional Requirements

- **FR-AV1:** The engine implements the complete 7-player ruleset (US-AV01)
  as the single source of truth.
- **FR-AV2:** Observations never leak hidden roles or individual quest
  cards (US-AV03); the knowledge graph is derived in `observe()`.
- **FR-AV3:** Decisions are strict per-decision JSON driven by the shared
  rethink loop with deterministic forced legal defaults (US-AV04).
- **FR-AV4:** Discussion and belief elicitation run through the extracted
  `game_core` layer; SH behavior is preserved bit-for-bit (US-AV05).
- **FR-AV5:** Ratings are Weng-Lin two-team keyed `(model_id,
  rating_role)` over four rating roles (US-AV10); metrics per US-AV11.
- **FR-AV6:** Every game yields a seed-reproducible `GameRecord` carrying
  `rules_version` and `scaffold_version`.
- **FR-AV7:** Per-game cost is bounded by structure (≤ 25 proposals,
  bounded discussion rounds, per-utterance caps); config carries retry
  budget, token caps, temperature, discussion rounds.

## 5. Non-Goals (Out of Scope for Avalon v1)

- **Player counts other than 7.** The 5-player AvalonBench configuration is
  a candidate v1.1 preset (§9 D1) but not in v1.
- **Optional roles beyond the v1 set**: Mordred (hidden from Merlin), Oberon
  (unknown to Evil), and **Lady of the Lake**. Each is a small engine
  addition but a new rating-role and metric question; deferred.
- **Private Evil chat.** Real tables let Evil confer on the assassination
  out loud; v1 has the Assassin decide alone after a public final round.
  A private team channel would need a team `Visibility` variant.
- **LLM-judged deception or persuasion quality.**
- **Human-vs-model play**, hosted leaderboard.

## 6. Design Considerations

- **Why extract discussion now.** The `game_core` extraction rule admits
  code only when per-game copies would be textually identical up to
  associated types. With one talking game that was not provable; with two,
  `run_discussion` and `elicit_beliefs` would be copied verbatim. Extraction
  is scoped narrowly (the fan-out loop and reliability accounting); what is
  said, the observation hook, and belief schemas stay per-game.
- **The knowledge graph is state, not events.** Merlin's and Percival's
  sight is computed in `observe()`, so `Visibility::{Public, Private}` stays
  as is, matching Codenames' key-card decision.
- **Merlin sees "Evil", not role names.** Faithful to the physical game and
  it keeps Merlin's knowledge to exactly what the rules grant.
- **Vote forced default = approve.** Rejecting as the default could let a
  flaky model single-handedly push the reject track toward an Evil win;
  approving cannot end the game by itself.
- **The Assassin's guess needs strong anchors.** If anchor Assassins guess
  at random, Merlin survival measures nothing. The heuristic Assassin
  (US-AV06) exists to make the metric bite.
- **Legal note:** *The Resistance: Avalon* is an Indie Boards & Cards
  property. Arthurian role names are public domain; all artwork and visual
  treatment is original, following the Catan and Codenames posture.
- **Prior art:** **AvalonBench** (5-player, Merlin/Assassin, rule-based
  baselines; our v1.1 preset would allow direct comparison), and SH's own
  PRD, which already listed Avalon as a design reference.

## 7. Technical Considerations

- **The engine is small** (a few hundred lines of rules), similar to
  Codenames; the extraction and the bots are where the real work is.
- **Token cost** is similar to SH: discussion dominates. Up to 25
  proposals × R rounds × 7 speakers, in practice ~8–12 proposals per game.
  Default R = 2 (lower than SH's 3) because proposals are more frequent
  than SH governments.
- **Variance** is high (the assassination is a single coin with a model
  bias), so per-role σ will be wide; controlled-mode K is set empirically.

### Honest tradeoffs

- **Avalon and SH are correlated evals.** Some of the signal will duplicate
  SH ratings; the Merlin/Assassin/Percival metrics are the differentiated
  part and should be the headline in any write-up.
- **Merlin survival depends on the Assassin.** Controlled mode fixes the
  Assassin to an anchor so the number is comparable across candidates; the
  arena number is reported separately.
- **Four rating roles thin the data per line**, especially Merlin and
  Assassin (1/7 of seats each). The frequency-weighted headline absorbs
  this; the per-role lines will converge slowly.

## 8. Success Metrics

- Rules suite covers every US-AV02 cluster; 7-random-bot games are a
  deterministic sub-second CI smoke test.
- SH golden transcripts are unchanged after the extraction (US-AV05).
- A full 7-LLM game completes end-to-end (proposals, rejects, a failed
  quest, three successes, an assassination) with a replayable transcript
  and offline HTML report.
- Heuristic anchors beat random anchors as a team, and the heuristic
  Assassin separates leaky from careful Merlins.
- A controlled match produces role-conditioned ratings, Merlin survival,
  Assassin accuracy, and reliability counters, resumable mid-run.

## 9. Resolved Decisions

**Proposed, awaiting user confirmation:**

- **D1. Player count = 7** *(proposed)*. Matches SH's seat count and cost
  profile and unlocks the 2-fail 4th quest. Alternative: 5 players for
  direct AvalonBench comparability, cheaper but a thinner game.
- **D2. Role set = Merlin, Percival, 2 Servants vs Assassin, Morgana,
  Minion** *(proposed)*. Percival/Morgana add the disambiguation test.
  Mordred, Oberon, Lady of the Lake deferred.
- **D3. Extract discussion + beliefs into `game_core`** *(proposed)*, SH
  migrated with bit-identical transcripts. Alternative: copy SH's loop into
  `avalon/` and extract later.
- **D4. Discussion = simultaneous-reveal, R = 2 per proposal** plus one
  final pre-assassination round *(proposed)*.
- **D5. Rating = Weng-Lin two-team keyed (model_id, rating_role)**, roles
  Merlin / Loyal / Assassin / Minion, frequency-weighted μ−2σ headline
  *(proposed)*.
- **D6. Anchors v1 = `avalon-random` + `avalon-heuristic`** with a
  heuristic Assassin that exploits Merlin leaks *(proposed)*.
- **D7. Forced defaults = approve / leader-plus-clockwise / Success /
  seeded-random non-Evil target** *(proposed)*.
- **D8. Storage** *(open)*: parallel `avalon_*` tables in `0004` (fast,
  consistent with Codenames) **or** land the deferred store unification
  first and build Avalon on it (avoids a fourth parallel schema).

**Convention (locked to avoid churn):**

- **C1.** Command prefix `avalon_*`; config in
  `crates/config/src/avalon.rs` following the `catan.rs` / `codenames.rs`
  split-file pattern.

**Tune-later:**

- **T1.** Discussion rounds R, heuristic Merlin leak rate, controlled-mode
  reps K.

## 10. Build Order

1. **Avalon rules engine, LLM-free** (`avalon/` types, state, transitions,
   events, observation, testkit, `RandomLegalBot`, property tests).
2. **`game_core` discussion + beliefs extraction**, SH migrated, golden
   transcripts unchanged. Separate commit.
3. **LLM seats**: prompts + scaffold hash, discussion, belief checkpoints,
   `avalon_play_game`.
4. **`HeuristicBot`** including the heuristic Assassin (needed before
   ratings mean anything).
5. **Match layer**: schedules, rating, storage per D8, `avalon_run_match` +
   leaderboard.
6. **Frontend + offline report** (fourth tab, round table, quest track,
   assassination panel, heatmaps).
