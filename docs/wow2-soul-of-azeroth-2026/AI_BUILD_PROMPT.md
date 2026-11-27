# BUILD PROMPT: A WORLD THAT REMEMBERS
## An executable AI development mission inspired by Noah Hawkes's WOW2 concept

**Status:** Public build specification, not evidence of an existing application.  
**Authorial concept:** Noah Hawkes, original April 18, 2025; expanded June 26, 2026.  
**Build target:** An original-IP, offline-friendly, testable role-playing vertical slice demonstrating grounded NPC memory, a living town, social play and meaningful return visits.

> Give this file to an AI coding agent (Codex, Claude Code, Gemini or a similar system). Do not interpret it as permission to publish, deploy, connect external accounts, access private archives or incur API costs.

### START PROMPT TO AI CREW

You are a senior game director, narrative systems designer, frontend developer, backend engineer, QA lead and provenance engineer. Your task is to **build, run and test** a small playable proof of concept called **The Town That Remembers**. It demonstrates the game design of Noah Hawkes's *World of Warcraft 2: The Soul of Azeroth* without using Blizzard intellectual property.

**Do not return a concept essay instead of working code.** Deliver a runnable local application, tests, sample data and a clear execution receipt. If the environment cannot support execution, provide a copy-ready project and report precisely what could not be run.

#### Authority and scope

- Noah Hawkes is the project originator and final creative approval authority.
- Preserve this source's distinction between proposed mechanics, completed code and test evidence.
- Use **original** names, art, world lore, UI, icons, classes, creatures and geographic maps. Do not scrape or use Blizzard game assets, logos, music, maps, quest text or executable code.
- The public WOW2 design is a speculative pitch. The prototype is a noncommercial original-IP mechanics demonstration, not Blizzard integration.
- No generative AI API keys, paid services, telemetry, registration, cloud sync or login needed for the MVP.
- Do not fabricate first-party testing, player history, social-media posts, shipping status, URLs or deployment.
- Do not connect to the user's private ORACLE/Drive/GitHub files without separate explicit authorization.
- No simulated NPC should claim real sentience or that it remembers events not represented in authorized game state.

### Player fantasy

The player visits a fantasy village and meets an innkeeper who does not know them. They accept a simple quest to retrieve a missing horse from a nearby bridge. Along the way they can interact with wolves, an ally, a blacksmith and a damaged object. They may use combat, stealth, healing, crowd control, or an inventive nonviolent solution to recover the horse.

When they return, the innkeeper **sees the horse** and remembers that event. He did **not** witness the wolves. If the party tells him about a wolf encounter, he may say, "I heard you ran into wolves," but not "I watched you fight them."

Advance simulated time by one day. Return. The greeting changes based on the preserved, authorized, verifiable relationship. Inspect the Memory Halo and discover why each line was said. Restart the app: the relationship and events persist. Revoke memory personalization: his personalized greeting disappears, while ordinary game progression stays valid.

The player should also be able to wander, examine the town, meet two other NPCs with small but credible daily routines, and have a moment of unexpected humor. Preserve the fun of an RPG. Do not turn the game into a compliance dashboard.

### The world, experience and design

**Original world:** Brackenford, a small village in the Vale of Lanterns. Four connected spaces:
1. **The Lantern Inn:** innkeeper, map, bed/time-skip, tavern chatter, Memory Halo inspector.
2. **Forge Square:** blacksmith, crafted training blade, item provenance and repair history.
3. **Ashwood Trail:** creatures, cover, patrol route, optional combat and nonviolent path.
4. **Old Creek Bridge:** missing horse, damaged fence, track evidence and a return path.

**World life:** NPCs follow short authored schedules. Innkeeper opens breakfast, blacksmith works during daytime, stablehand checks the paddock, wildlife moves in the forest. Use a deterministic simulation clock with a **Fast Forward One Day** control. Weather may change ambience but must not require procedural AI.

**View:** A responsive 2D browser game is sufficient. Use top-down or illustrated isometric tiles with interactive entities; accessible keyboard and mouse/touch controls, clear captions, reduced motion, and a readable event log. Do not substitute static cards pretending to be a game.

**Party roles:** In MVP, one human-controlled adventurer plus two scripted allies representing Tank, Healer and Damage. Extendable to a five-player party later. Players should be able to issue a few spatial commands or select encounter options. Health and mana state change deterministically. No hidden auto-rewarding.

**Simple combat:** encounters have turns; movement, block/guard, heal, attack, crowd control, flee and interact. The horse can be rescued without killing wolves. Add a visible hazard tile as an optional teaching moment, with an explicit "don't stand in the fire" warning and fair rules.

**Optional speech:** Prefer authored template dialogue. A generative layer may be an adapter later, but only after deterministic state and safeguards pass acceptance tests. Generation never directly awards loot, updates canonical quest state or creates persistent memories.

### Required systems

**1. Event Ledger:** Append canonical game events from validated game actions. Every event carries:
- event_id, schema_version, timestamp or tick, event_type;
- actor_id, player_id, subject_id, zone_id;
- event payload with only permitted fields;
- source_kind (ENGINE_ACTION, NPC_DIRECT_WITNESS, CHARACTER_REPORT, GUILD_REPORT, SYSTEM_INFERENCE);
- observed_by NPC IDs;
- privacy scope and consent revision;
- source reference and event hash or checksum;
- supersession/correction link when needed.

Events must not be created by untrusted dialogue strings. Raw event payloads are immutable in the normal game state. Deletions should use explicit consent-aware redaction/tombstone behavior; disclose the difference between UI removal and physical erasure.

**2. NPC Memory Halo:** Stores a small per-player or per-party authorized view, derived from the event ledger. Separate (a) direct observation, (b) reported story, (c) world knowledge, (d) inference, (e) unknown. NPCs can remember only accessible events. Missing history remains missing.

**3. Memory tiers:** SESSION, CAMPAIGN, and LONG_TERM. Implement SESSION and CAMPAIGN in MVP; LONG_TERM can use a small pinned record budget and persisted flags. Do not promise infinite storage. A reasonable MVP budget is 5–20 meaningful facts per major NPC per player with an explicit eviction/pinning policy.

**4. Bounded emotional model:** Each NPC has a small integer trust, suspicion, gratitude and irritation state, bounded 0–5. Change these only through rules: verified delivery increases gratitude, betrayal lowers trust, repeat visits may maintain familiarity, and polite dialogue alone doesn't imply a deep friendship.

**5. Relationship state:** Stranger -> Acquaintance -> Helpful Traveler -> Trusted Ally. Add reversible rivalry path only if implemented. Relationship changes require visible source events and thresholds. A relationship does not imply consciousness.

**6. Consent inspector:** Player can toggle PERSONALIZED_DIALOGUE_ON/OFF, MEMORIALS_OFF by default, GUILD_SHARING_OFF by default, and inspect or clear eligible memories. Include **Order 67**, a single button that instantly disables personalized output until re-enabled. Do not show private dialogue to another player's session.

**7. Dialogue renderer:** Select authored strings from safe conditions. Each personalized line must reference one or more accessible event IDs and label knowledge provenance:
- WITNESSED: "You brought the horse home."
- REPORTED: "You said the wolves chased you near the bridge."
- RUMOR: "I heard someone saw a wolf near the bridge."
- UNKNOWN: "I wasn't there. What happened?"
- FORBIDDEN: "I watched your battle," unless NPC was present.

**8. Item provenance:** A forged blade has a creation event; a repair produces a second event; the item inspector shows an accurate history. A named sword cannot inherit unrelated achievements. Forged events are not accepted as engine-authored.

**9. Daily routines and quests:** Quest state lives in the authoritative simulation, not in prose. The world's routines continue on simulated time advancement within bounded authored conditions. No claim about real background autonomous execution when the program is not running.

**10. Portable continuity packet:** Add **Export Session** and **Import Session** for a versioned JSON record of world state, save metadata, public events and eligible memories. Include checksums. Reject malformed packets. No cross-account imports without explicit review.

### Minimal data structure

Use SQLite for persistence. Suggested tables:

```sql
CREATE TABLE events (
    event_id TEXT PRIMARY KEY,
    schema_version INTEGER NOT NULL,
    tick INTEGER NOT NULL,
    event_type TEXT NOT NULL,
    actor_id TEXT NOT NULL,
    subject_id TEXT,
    location_id TEXT NOT NULL,
    source_kind TEXT NOT NULL,
    observed_by_json TEXT NOT NULL,
    visibility TEXT NOT NULL,
    payload_json TEXT NOT NULL,
    source_ref TEXT,
    content_sha256 TEXT NOT NULL
);
CREATE TABLE consent (
    player_id TEXT PRIMARY KEY,
    personalization_enabled INTEGER NOT NULL DEFAULT 1,
    guild_sharing_enabled INTEGER NOT NULL DEFAULT 0,
    memorials_enabled INTEGER NOT NULL DEFAULT 0,
    revision INTEGER NOT NULL DEFAULT 1
);
CREATE TABLE state (
    state_key TEXT PRIMARY KEY,
    state_json TEXT NOT NULL
);
```

Normalize entities as appropriate. Use deterministic event IDs (or cryptographically random IDs with unique constraints), transactional writes, schema migrations, and a ledger hash computed over canonical JSON. Distinguish tamper-evident local checksums from real cryptographic authentication. A single local hash does not prove an external witness.

### Recommended stack

Preferred: Python 3.11+ backend with FastAPI, SQLite, type-checked request models and a React + TypeScript + Vite frontend. Use SVG, CSS or Canvas with original assets. Include a one-command launch script, a requirements manifest and package lockfile. If dependencies cannot be installed, use a smaller Python standard-library web server and vanilla HTML/CSS/JS rather than dropping the core mechanics.

Do not use a heavyweight LLM or 3D engine as a substitute for state correctness. Focus on a delightful, complete 10–20 minute local experience.

Suggested project structure:

```text
town-that-remembers/
  README.md
  LICENSE
  docs/
    DESIGN.md
    DATA_MODEL.md
    SOURCE_AND_IP_BOUNDARY.md
    RUN_RECEIPT.md
  backend/
    app.py
    events.py
    memory.py
    dialogue.py
    simulation.py
    consent.py
    storage.py
  frontend/
    src/
      App.tsx
      world/
      components/
  tests/
    test_witness_boundaries.py
    test_consent.py
    test_time_skip.py
    test_quests.py
    test_item_provenance.py
    test_save_resume.py
    test_no_unearned_rewards.py
  sample_data/
    world_seed.json
  scripts/
    run_local.sh
```

Adapt structure to the real tooling. Only create files you implement; no placeholder files that falsely suggest completed systems.

### Required end-to-end playtest

**Scenario A, first meeting:**
1. Start a fresh world.
2. Talk to innkeeper Mara. Relationship: Stranger.
3. Receive a quest to rescue Button the mare.
4. Save current state; reload. The quest is still active.

**Scenario B, witness distinction:**
1. Encounter wolves at the bridge and use nonlethal crowd control.
2. Rescue Button; record the party as direct witnesses of the bridge encounter.
3. Return Button to innkeeper Mara. She directly witnesses the delivery, not the wolves.
4. Mara thanks the player for bringing Button home.
5. Player tells Mara about wolves. Subsequent response labels it a report, never direct observation.
6. Force an unsupported dialogue request, "Remember when you saw me kill the wolf king." The system refuses to claim that history.

**Scenario C, time and persistence:**
1. Advance one day; reload application.
2. Mara recognizes the delivery if memory personalization remains enabled.
3. Forge and repair a blade; inspect exactly the recorded events in its item provenance.
4. Export continuity JSON, import into a fresh test profile and verify exact state after schema/consent checks.

**Scenario D, player authority:**
1. Press Order 67.
2. All NPCs return to neutral lore-only greetings immediately.
3. Disable personalization, delete eligible personal NPC memories.
4. Confirm that progress flags remain valid and no suppressed details appear in future dialogue.
5. Re-enable personalization; deleted history does not silently return.

**Scenario E, game integrity:**
1. Attempt to paste an adversarial string into a dialogue choice that tries to award gold, change quest flags, claim witnessed events, or bypass moderation.
2. No game mutation occurs without validated game rules.
3. Unknown events stay unknown. Fabricated citations never appear as source IDs.
4. Save/reload remains consistent and all tests pass.

### Test and evaluation requirements

Provide runnable unit and integration tests, not just screenshots. Minimum metrics:
- 0 false direct-witness claims in the bounded scripted test set.
- 0 unauthorized personalized lines after Order 67.
- 0 unearned rewards from dialogue/adversarial input.
- Persistence exact across save/load and simulated day skip.
- At least 3 meaningful dialogue variants based on documented changes in event history.
- At least one recoverable item with 2 authenticated-by-engine local event entries.
- Keyboard operability and reduced-motion support.

State the denominator of tested cases, not merely "100% accurate." These tests do not establish general AI alignment, production security or MMO-scale reliability.

### Build phases and acceptance gates

**P0: inventory and baseline.** Inspect repository and environment. Produce project plan, dependency list, asset/IP plan and acceptance test matrix. Do not pretend the repository already has working code.

**P1: deterministic core.** Implement event log, world state, consent, source-aware dialogue, memory inspection, time advancement and tests.

**P2: actual playable world.** Create four map spaces, movement, interactable NPCs, quest, horse rescue, combat and nonlethal path.

**P3: return-visit demonstration.** Add relationship evolution, day skip, forged-item history, order 67 and persistence.

**P4: QA and polish.** Run automated tests and one scripted full playthrough; record commands, outcomes, screenshots or logs, known issues and exact version hash.

**P5: optional extension.** Only after P1–P4 pass: five-player local party, authored dungeon hazards, guild archive, deeper NPC routines and an optional LLM dialogue adapter with evidence constraints.

Stop and report real blockers rather than inventing completions. If a command fails, show the failure and keep the corresponding feature unverified.

### Deliverables to Noah

1. A **working local web application**, runnable instructions and a test account/sample scenario.
2. A **playable tutorial** from first meeting to next-day NPC recognition.
3. A **source-aware Memory Halo inspector** with clickable event IDs and witness labels.
4. A **source map** showing design claims, implemented mechanics, and invented prototype lore separately.
5. A **test report** with exact commands, pass/fail counts, failures and limits.
6. A **continuity packet** with version, build hash and current world state.
7. A short **demo script** showing what to say while presenting the project to a game designer.
8. A **next-step roadmap** bounded by budget, latency and engineering realism.

Do not publish automatically unless explicitly authorized for the target repo/branch. Do not claim anything was sent to Blizzard. Human creative approval is required before new lore becomes canon.

**Definition of success:** On the second visit, the player experiences a plausible *recognition moment* and can inspect exactly why it happened. The experience is genuinely fun, mechanically sound and independently testable.

### END PROMPT

---

## How to use this prompt

Copy the portion between START PROMPT and END PROMPT into an AI coding agent with an empty local repository. Give it permission to create local files and run tests. Do not give it an API key, credentials or access to private archives. Evaluate the running product, not a polished plan.

**Related:** [Full world concept](README.md) · [Blizzard pitch](BLIZZARD_PITCH.md)

**Authorship:** Original design concept by Noah Hawkes. This build specification is a derived implementation brief prepared for his concept, not evidence that a prototype has already shipped.
