# Companion Desktop-Pet Patterns — what to borrow, what to avoid, what to rebuild

Audience: an engineer/product designer building a **personal companion desktop pet**, or an AI agent advising one. This is a pattern extraction from the WftS offline-preservation project; it is **not** a ready pet template. The original game's IP, story, art, voice and character must not be reused in a public product.

**Provenance note:** “the offline build did” below refers to the independent reconstruction built for this project; its story graph, persona prompt, voice loop and provider routing are **authored/observed offline patterns**, not recovered original server code. Original server-side prompt, story schema and TTS internals were not captured [ARCH-03][STORY-01]. “The visible game did” refers to UI/story behavior seen in the game or its extracted text. Do not cite this document as proof of how Anuttacon's servers worked.

## 0. One-line thesis

The most reusable engineering pattern from this project is **“authored backbone + LLM improvisation + relationship state + interruptible voice + local data”**. A good pet needs the same, but replaces finite chapters/endings with **daily micro-events, long-term memory, proactive scheduling and safety boundaries**.

## 1. Seven patterns worth borrowing

### 1. Authored backbone + LLM voice (scripted state machine, not pure chat)

**What the offline build did (authored pattern):** a story graph owns chapters/beats/choices/endings; the LLM only writes in-character dialogue for the current beat. It gets chapter/situation/relationship/next-hint context and is told not to advance the plot. This keeps pacing, canon and testability. *(The original server's schema is unknown; this is our reconstruction pattern.)*

**Pet translation:** define **small authored events** instead of a long plot:

- morning check-in, lunch break, end-of-workday, late-night wind-down, “you've been quiet for a while”, “you just finished a task”, weekend walk, etc.
- each event has: trigger, goal, allowed tone, max length, what must not be mentioned, an exit/stop condition.
- LLM phrases the event; code decides *when* and *whether* to speak. Do not let the LLM decide to nag or invent major relationship milestones.
- It's fine to have a free-chat mode; just don't make the whole relationship free-form generation.

**Why:** consistent personality, lower prompt complexity, fewer hallucinations, deterministic tests, lower cost (short prompts, cached event specs).

### 2. Persona, relationship state and memory injection

**What the offline build did (authored prompt; original prompt unknown):** system prompt holds canon persona + relationship map; each turn injects current chapter/situation/choices/affection/bond and reply rules (Chinese colloquial, 1–3 sentences, no stage directions/Markdown/emoji, no AI/System reveal, don't speak for the player, don't reveal future plot). Settings hold player name and reply language.

**Pet translation:** use a layered prompt:

1. **Immutable core:** character identity, values, speaking style, hard boundaries, what she will not do.
2. **Relationship state:** familiarity/trust/mood/current phase — a hidden state, not a visible game score.
3. **Retrieved memory:** a few items with time/emotion/provenance, selected by relevance+recency+importance.
4. **Event/scene:** what just happened / what she wants to say / max length.
5. **Output constraints:** language, length, no repeated questions, no manipulation, no pretending to be human.

**Why:** relationship continuity is the product. Without state injection, every conversation resets to a generic assistant; with too much memory dumped in, token cost explodes.

### 3. Presence state machine (idle / listening / thinking / speaking / interrupted)

**What the visible game/offline build did:** “incoming call” metaphor, speaking/idle portrait swap, waveform, subtitles, explicit prompt (`CLICK TO REPLY`, `STELLA IS SPEAKING`), and a low-bandwidth visual feed. The user always knows what the system is doing. *(UI cues are observed/recreated; the state machine is authored offline.)*

**Pet translation:**

- `idle` (breathing/blink, low CPU), `listening`, `thinking`, `speaking`, `interrupted`, `sleeping/away`, `error`.
- ambient, low-interruption output: a small bubble / subtle motion; never full-screen takeover by default.
- show mic state visibly when recording; make mute/quit one click; respect “do not disturb”.
- turn constraints into style: e.g., when the cloud is unavailable, show a graceful “低带宽/离线模式” rather than a broken UI.

**Why:** users read state from motion/voice, not text. A pet that looks “frozen” feels broken; a pet that constantly pops up feels intrusive.

### 4. Interruptible voice loop

**What the offline build did:** hold-to-talk → 16k WAV → local faster-whisper → auto-send (optional edit mode) → NDJSON-streamed LLM reply → TTS queue; recording/new message interrupts current speech; Edge TTS → offline SAPI fallback; subtitles-only mode; skip-speech.

**Pet translation:**

- Push-to-talk first (less privacy risk, fewer false triggers); add wake word/VAD later with a visible indicator and easy local-only mode.
- **Barge-in:** pressing the mic / starting to speak ducks or stops TTS immediately; cancel the TTS fetch/audio cleanly.
- **First-sentence latency matters more than total**: start TTS on the first sentence while the LLM continues (or use pre-cached short phrases). The offline build's TTS started only after the whole reply was complete; a pet should stream sentence-by-sentence.
- **Explicit error paths:** no mic permission, ASR empty, TTS offline, model 401/timeout — each gets a short, non-blaming message + a fallback; never leave the UI in “thinking” forever.
- Test interleavings: record while TTS speaking, send while TTS playing, click skip during generation, ASR auto-send race. These were real bugs in the offline build [ENG-02].

### 5. Provider abstraction + cost routing

**What the offline build did:** Ollama / OpenAI-compatible (DeepSeek preset) / Anthropic, connection test, model label, local fallback. This avoided hard dependency on one service.

**Pet translation:**

- `LLMProvider` interface with `chatStream`, `health`, `listModels`, `estimateCost`; local-first default.
- **Tiered routing:** local/small model → quick intent/affect/routing/short replies; cloud strong model → opted-in deep conversations, when budget allows.
- **Off-peak batching:** nightly diary, episodic summaries, memory consolidation, relationship reflection scheduled in cheaper price windows; never block a real-time reply on batch jobs.
- **Hard budgets:** daily/monthly caps, max input/output tokens per turn, max injected memories, max proactive messages per day; visible usage meter; degrade gracefully (shorter replies / local / text-only).
- **Cache:** pre-warm local models; cache TTS for fixed phrases; cache embeddings; compress old memories.
- **Transparency:** label which model/provider is speaking when it changes; disclose when a cloud model receives text; allow “local only”.

**Why:** a companion is a recurring cost, not a one-off purchase. Uncontrolled memory + always-on cloud = unbounded spend and latency. The offline build itself lacked a usage meter; add it from day one.

### 6. Local-first data and user control

**What the offline build did:** single SQLite save + settings + export Markdown + reset; data stays local except chosen model/TTS calls. It did not yet have long-term memory.

**Pet translation:** design memory from the start:

| Memory tier | Content | Handling |
|---|---|---|
| Working | last N turns + current state | always injected, small cap |
| Episodic | dated events (“user had a hard day on 12-17”), importance, source | retrieved top-k; user can view/delete; expires or summarizes |
| Semantic/profile | stable preferences/facts, with provenance + consent | editable; sensitive items need explicit consent |
| Relationship | familiarity, trust, routines, shared rituals (hidden) | small state object; never shown as a manipulative “score” |
| Diary/summary | nightly/off-peak summaries, reflections | compressed; stored separately; don’t auto-send to cloud if local-only |

Add: export JSON/Markdown, full delete, per-item forget, pause memory, encryption at rest if feasible, retention limits. Never silently record mic/audio. Always get consent before remembering health/finance/relationship details. Make “what she remembers” a visible, editable surface.

**Why:** trust and privacy are the product. A pet that remembers everything but lets you delete nothing is a liability.

### 7. Data-driven verification

**What the offline build did:** story authored as data; 54/54 playable beats reachable; 9/9 endings walked; a threshold bug made one ending unreachable and was caught by traversal [STORY-03]; browser E2E included fake mic and audio state [OFFLINE-03].

**Pet translation:**

- A test harness for persona behavior and event prompts (golden responses + rules, not exact strings).
- Memory tests: inject known facts → retrieve later; forget/export; consent flags; sensitive-data redaction.
- Safety tests: manipulation/dependency prompts, self-harm/crisis, medical/legal disclaimers, age-inappropriate requests; ensure escalation and boundaries.
- Failure injection: offline LLM, TTS down, mic denied, empty ASR, 429/timeout, corrupted DB; app must stay responsive.
- Cost tests: assert max injected tokens/turn, max daily calls, no idle LLM heartbeat, budget cap stops cloud calls.
- Latency tests: first audio latency, cold start, memory retrieval, TTS streaming.
- Determinism: fixed seeds/temperature where possible; replay transcripts; log model/prompt versions.

## 2. Do not copy (and why)

| Original pattern | Why not for a pet | Do instead |
|---|---|---|
| Stella / Anuttacon story, name, art, voice, fonts, music | Copyrighted IP; public use is infringement | Original character, art, voice, lore; use the game only as private study |
| “Emergency signal / only you can save her” urgency | Drives engagement via guilt/fear; unhealthy for daily companionship | Warm continuity, ordinary check-ins, gentle initiative; no manufactured crises |
| Explicit affection points + finite endings | Game reward mechanics feel manipulative and final in a daily relationship | Hidden, nuanced relationship state; no score UI; no “ending” as a retention lever |
| 9 chapters / linear plot | A pet lives in open-ended time | Daily micro-events + long-term memory + free chat with boundaries |
| Always-on full-screen video-call layout | Blocks work; high attention demand | Ambient corner/overlay presence; opt-in “call mode” |
| Single session, no scheduler, no wake word, no autostart/tray | Not an always-on desktop product; the offline build is a web app | Native shell (Tauri/Electron/PySide etc.) + tray/autostart/update/crash recovery |
| Current game memory: recent context only | Pet needs continuity across weeks | Layered memory + retrieval + summaries + forgetting |
| Static stills with breathing | Charming for a short call; may feel uncanny/“dead” for all-day presence | Layered 2D + procedural blink/breathe/look-at-cursor/lip-sync; budget art time for idle loops |
| No usage meter / single provider | Recurring cloud cost surprise | Budget meter, model router, local-first, off-peak batch |
| No safety escalation | Non-negotiable for a companion | Crisis resources, boundaries, transparent AI nature, age-appropriate design, easy exit |

## 3. Reference architecture for a pet (what the game should have become)

```text
Desktop shell (tray / transparent window / always-on)
  ├─ Presence renderer (idle states, 2D layers, bubbles, subtitles, mic indicator)
  ├─ Input: hold-to-talk / wake word / text / desktop events (time, idle, app state, user-configured)
  └─ Local control service (loopback)
       ├─ Event scheduler & proactive policy (quiet hours, max/day, user-approved triggers)
       ├─ Conversation orchestrator: state machine (idle/listening/thinking/speaking/interrupted)
       ├─ Prompt builder: core persona + relationship + retrieved memory + event spec + constraints
       ├─ Memory store: SQLite + FTS/optional embeddings; working / episodic / semantic / summaries
       ├─ LLM router: local model → optional cloud (budget, consent, model label); streaming
       ├─ Voice: local ASR/VAD, sentence-streamed TTS (local/cloud), fallbacks, barge-in
       ├─ Safety/policy layer: crisis, boundaries, dependency guardrails, age/content filters
       ├─ Cost & usage ledger (per day, per model, per phase) + hard caps
       └─ Data controls: export, forget, pause memory, delete all, local-only switch
```

**Suggested event loop:** time/idle/desktop trigger → policy check (quiet hours? budget? last proactive time? user mood?) → pick authored event or silence → LLM phrase (short) → TTS/stream → record memory outcome. Do not call the LLM on a timer “just in case”; silence is a feature.

## 4. Cost model for a companion (to avoid a token bill spiral)

1. **Idle is free:** no LLM calls when nothing happens. Heartbeat only for cheap local checks.
2. **Two-speed brain:** local/small for routing, short replies, summaries; strong cloud for deep talks on explicit user action or scheduled windows.
3. **Memory budget:** inject at most K memories and M recent turns; summarize by schedule, not every message.
4. **Off-peak jobs:** nightly diary/memory consolidation at lower-price windows; tag jobs idempotent so failures retry cheaply.
5. **Caps and degradation:** daily token/cost budget; when exceeded, local-only or text-only; notify the user; never silently continue spending.
6. **Measure:** cost per proactive message, per conversation minute, per day; review monthly. Show a simple “today used: X calls / Y tokens / ≈Z” in settings.
7. **Cache & precompute:** fixed greetings, voice-phrase cache, embeddings, warm local model; prompt caching where provider supports it.

## 5. Safety and ethics checklist (must-haves before anyone else uses it)

- [ ] Clear AI disclosure; not human, not a therapist/doctor/lawyer; no fake biometrics or fake emotions as fact.
- [ ] No “only I understand you”, no isolating the user from real people, no guilt for leaving, no streak punishment, no hidden variable-reward mechanics.
- [ ] Easy pause/quit/“do not disturb”; no unsolicited audio at night; no full-screen hijack.
- [ ] Mic: push-to-talk or visible indicator; local VAD where possible; no background recording; explicit consent for always-listening.
- [ ] Memory: view/edit/forget/delete/export; consent for sensitive facts; retention; encryption if stored; no silent cloud upload.
- [ ] Crisis/safety: self-harm, abuse, medical emergencies → calm boundary + local emergency/helpline suggestion; do not roleplay as savior.
- [ ] Age-appropriate content and boundaries; no romantic/sexual content involving minors; protect vulnerable users.
- [ ] Dependency guardrails: periodically encourage real-world connection, sleep, boundaries; detect prolonged distress and respond responsibly.
- [ ] Transparency: provider/model disclosure, cost display, privacy policy, contact; clear data deletion.
- [ ] Public product: original character/IP, licensed art/voice/fonts; do not reuse Stella/Anuttacon material.

## 6. What the game project did NOT solve (your pet R&D backlog)

- Long-term/episodic memory, retrieval, summarization, forgetting (only recent context exists).
- Proactive event scheduler, quiet hours, desktop-context triggers, wake word/VAD.
- Native always-on shell (tray, autostart, update, crash recovery, transparent window, multi-monitor DPI).
- Safety/crisis/dependency policy and age gating; evaluation of harmful attachment.
- Daily cost meter/budget and model routing; prompt caching; off-peak batch memory jobs.
- Streaming sentence-level TTS, barge-in echo handling, real-hardware mic QA.
- Mobile/secondary-device sync (out of scope initially; local-only is a valid product).

## 7. If another model analyzes this project for you

- Ask for **patterns**, not a feature list: “Which mechanisms transfer to a long-running companion pet, and which assumptions break when the session is open-ended?”
- Require it to separate: (a) observed game behavior, (b) offline implementation, (c) authored additions, (d) speculation.
- Ask it to identify **token sinks and safety risks** explicitly; have it propose tests for memory, interruption, and budget caps.
- Do not paste original-story text/art/voice into a cloud model; use a sanitized architecture summary (this pack).
- Ask for: state machine, memory schema, event policy, cost ledger, failure modes, safety checklist, 2-week vertical-slice plan. Ignore generic “add RAG and a vector DB” advice unless it ties to a concrete memory/consent/cost design.

---

*Pack v1.0.0 · 2026-12-17. Borrow mechanics; do not borrow the IP.*
