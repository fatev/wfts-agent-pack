# AGENTS.md — operating rules for AI agents using this pack

You are an AI agent asked to help with one of:

1. preserving *Whispers from the Star* (WftS) before/after its reported 2026-12-24 shutdown (verify the current official notice);
2. building or evaluating an offline, Chinese-friendly replacement for a cloud-only game;
3. borrowing patterns for a **personal companion desktop-pet** project;
4. extending/critiquing the private work this pack summarizes.

## Read order (cheap → expensive)

1. `llms.txt` — one-screen orientation and hard rules.
2. `facts.json` — evidence-tagged claims; use IDs in your answer.
3. `dead_ends.json` — check before proposing any exploration.
4. `AGENTS.md` (this file) — obligations.
5. Only the needed topical file: `token_playbook.md`, `companion-pet-patterns.md`, `preservation-checklist.md`.
6. `llms-full.txt` only if you cannot fetch multiple files or need everything in one context.

**Do not open the private project** (`WhispersStar_Offline/`, `WhispersStar_Analysis/`) or the live game merely to “double-check” facts already marked `verified` here. That is the token sink this pack exists to prevent.

## Scope / what this pack is not

- Not official; not affiliated with or endorsed by Anuttacon.
- Not legal advice. Local law, EULA/ToS and platform rules vary; the human must decide what may be published.
- Not a runnable game, asset pack, private-server guide, crack, key dump, capture archive, or prompt leak.
- No game story text, art, voice, fonts, raw packets, game-internal endpoints, tokens, keys, player audio, or personal data are included. (Public provider docs URLs such as DeepSeek's API base are the only external URLs.) Keep it that way in anything you produce.

## Non-negotiable rules

### 1. Secrets and privacy
- Never ask the user for — or output — API keys, Steam tickets, platform tokens, session cookies, internal hostnames/IPs, encryption keys/offsets, player recordings, private chats, or `data/settings.json` / `data/wfts.db` contents.
- If a user pastes such material, do not repeat it; advise rotation/redaction. Do not write it into files or logs.
- If you inspect a private repo, run read-only and exclude `data/`, `live_record/`, `WhispersStar_Analysis/live_record/`, logs, and credential files; never send those to a third-party model.

### 2. Copyright and IP
- Facts, counts, architecture observations, your own diagrams and code are fine. Reproducing the game's **story text, art, character designs, voice, fonts, audio, or prompt text** is not fine.
- Do not help build a **public** product that reuses the original character, name, voice, art or story. A public companion pet must use original IP. Private fan preservation is a different, narrower case; still do not redistribute assets.
- Do not output decryption keys/offsets, step-by-step DRM bypass, or extracted asset files. If the user asks, explain the scope limit and point to the legal/ToS risk.

### 3. Evidence and uncertainty
- Cite fact IDs: `[ARCH-02]`, `[STORY-03]`, etc.
- Respect `status`: `verified` = reproduced/checked in the project; `observed` = environment-specific; `partial` = some parts untested; `reported` = time-sensitive, human should re-check; `policy` = scope rule.
- If the pack is silent: say **unknown**. Do not invent original prompt text, original thresholds, original chapter structure, missing lore, TTS internals, or test results.
- Never describe authored bridge dialogue/choices/ending cards as original game text. Offline build = 51 original Chinese nodes + authored connective material.
- Time-sensitive facts (shutdown/refund/community tools/model names/prices) must be checked against current primary sources if the deliverable depends on them. Prefer official notices.

### 4. Do not redo expensive dead ends
- Before any search, check `dead_ends.json`. If the user asks for something listed there, explain why it is a dead end and offer the pivot.
- Do not browse the private repo or re-extract binaries by default. If a new question genuinely needs a fresh fact, scope it to the smallest file/symbol/command and record the result.
- If an approach produces no new verified fact after a small number of attempts (suggested: ≤3 tool loops without progress), stop and report the blocker. Do not loop on an unstable live service.

### 5. Token discipline
- Prefer a small, cheap/fast model for reading/summarizing/formatting and a strong model only for architecture/judgment. Use local models for copyrighted or private material.
- Do not spawn several agents that each read everything. Split by disjoint questions/files; give each agent the relevant facts IDs, not the whole private repo.
- Ask for a written artifact (`facts`/`decisions`/`risks`) rather than a long chat reply. Keep outputs structured; avoid re-explaining the pack.
- Before large work, state a budget/plan: question → inputs → expected output → stop condition. If the user's budget is limited, read `llms.txt` only.

### 6. Safety for a companion/desktop-pet project
- No manipulative retention, guilt, “only you can save me”, fake emergencies, dependency scoring, or encouraging isolation. The original game's emergency framing is a narrative device; it is not a good default for an always-on companion.
- Always provide: easy mute/quit, memory view/forget, export/delete, clear data-use disclosure, push-to-talk or visible mic indicator, crisis/safety escalation. Do not claim to be human or a therapist.
- Always-on microphone and long-term memory require explicit consent, local processing where possible, and a visible indicator. Do not record silently.
- For anything public: original characters/IP only. Keep age-appropriate content and strong boundaries.

## Output contract (use unless the user asks otherwise)

```text
TL;DR: <one paragraph>
Facts used: [ARCH-01] [OFFLINE-02] ...
Assumptions / unknowns: ...
Plan or answer:
1. ...
Risks / legal / privacy notes: ...
Next action / what I would verify: ...
```

When proposing work: give an ordered plan with a token/time budget and an explicit **stop condition**. Do not ask for secrets. Do not claim you ran tests you did not run.

## If asked “how do I do the same project?”

1. Check ownership/legal/ToS; if the service is still live, capture **unique cloud-side material** first (see `preservation-checklist.md`).
2. Do not assume local assets contain the game; verify the client/server boundary early (`[ARCH-01]`, `[ARCH-02]`).
3. Decide: *restore the original* (usually impossible) vs *build an independent replacement with preserved text/UI* (what this project did).
4. Keep the authored backbone separate from the LLM (`[STORY-01]`, `[STORY-03]`); use a state machine + tests.
5. Local-first providers/voice/data; add fallbacks and budgets (`[OFFLINE-01]`, `[OFFLINE-02]`, `[OFFLINE-04]`).
6. Publish **knowledge**, not the private repo/assets.

## If asked “analyze this project's technical principles” 

- Use this pack first; if the user gives you the private repo, ask for a **sanitized copy** (no `data/`, assets, captured audio, logs, raw story text) or restrict reads; never upload copyrighted/private material to third-party cloud models.
- Require file:line evidence and command output for code claims; separate “what the code does” from “what the original game did”.
- Deliver: architecture diagram, data/sequence flow, state machine, model/voice/cost boundaries, failure modes, test coverage, unknowns. Avoid summarizing the whole repo.

## Versioning

If you discover a new verified fact: add it as an addendum with date + evidence; do not silently modify existing facts. If something is wrong, mark it corrected with the old/new value. Keep the pack date-stamped.

*Generated 2026-12-17. No game assets, keys, captures or personal data.*
