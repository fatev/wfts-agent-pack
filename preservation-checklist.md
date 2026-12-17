# Preservation Checklist — for players who still have access

> **Time-sensitive.** The game's shutdown was reported as **2026-12-24 00:00 UTC+8**; **2026-12-23** was reported as the last operating day. Confirm current official notices before relying on dates. This checklist is for personal preservation; it intentionally contains no decryption, bypass, or credential-capture instructions.

## 0. What is actually at risk

From the local analysis [ARCH-01][ARCH-02][ARCH-03][ARCH-04]:

| Cloud-only / at risk | Already recoverable from a local install (if you own it) |
|---|---|
| Real-time 3D scenes, character animation, expressions, full-motion video | UI PNGs, original fonts, UI/SFX audio |
| Stella's original voice, music/ambient audio | Original OpenWords text (51 nodes × 8 languages incl. zh-CN) |
| Official LLM system prompt, dynamic responses, memory | Some static config/protocol material |
| Server-side story state, account data, cloud chat history | Local settings/notifications (not story/save) |

**Rule:** spend your remaining live time on the left column. Do not re-collect what can be extracted locally later.

## 1. Before shutdown — done is better than perfect

- [ ] **Confirm the exact shutdown time in your timezone** and clear your schedule for one short capture session. Don't assume you can do it “later.”
- [ ] **Test your recording setup first** (30 s): game picture + system audio + microphone; verify the file plays and has sound.
- [ ] **Record footage** with OBS / Xbox Game Bar / NVIDIA capture:
  - title screen, incoming call, call connection, first conversation;
  - several scenes with Stella speaking and moving; an emotional/key choice; an ending;
  - audio: keep system audio and microphone on separate tracks if possible.
  - Settings: 1080p or native, high bitrate, original files; avoid re-encoding/compressing.
- [ ] **Capture your own history**: your chats/memories/choices, profile, any ending summary, account/refund pages if relevant. The original had no obvious local chat export; screenshots/recording are practical fallbacks.
- [ ] **Set subtitles to 简体中文** if you want readable Chinese. Note: original voice/ASR remained English; a Chinese *voice* conversation needed a community bridge, which may be unreliable.
- [ ] **If technically able and legally comfortable:** time-box a capture of the official prompt response and TTS metadata for research; do not publish credentials/packets. Stop after a few attempts if the client is unstable [ARCH-05].
- [ ] **Back up** recordings in two places; verify files open. Keep raw files; don't upload them to random “AI enhancer” sites.
- [ ] **Do not** share account credentials, Steam tickets, tokens, raw packets, or personal voice/chat.
- [ ] **Check official support/refund notice** yourself (community notes mention a contact/deadline; these may change) [TIME-01].

## 2. What to do if the client is unstable

On 2026-12-17 the test client connected, then disconnected/restarted repeatedly; a player voice clip was recognized locally but did not progress the story [ARCH-05]. If that happens to you:

- Don't spend all your time retrying. Capture short clips whenever you get in; prioritize the **3D/voice moments** you care about.
- A screen recording of a failed/limited session is still preservation value; keep it.
- Do not trust “guaranteed private server / full revival” offers; no server can restore cloud assets that were never local [LIMIT-01].

## 3. After shutdown

- The original client cannot be revived as the original experience from this work; see [LIMIT-01].
- Your recordings are the only way to keep the **original motion and original voice**.
- A clearly-labeled independent offline recreation can keep the story/UI/characters' writing alive for personal use; the private build from this project is one such example (not distributed in this pack).
- If you build your own: check copyright/ToS before sharing anything; publish **knowledge and original code**, not game assets/text/voice. See `../README.md` if present, `token_playbook.md`, `companion-pet-patterns.md`.
- For a public companion product, use an **original character and IP**. Do not reuse Stella/Anuttacon assets, name, voice or story.

## 4. Privacy and sharing

- Recordings may include your voice, name, chats, account screens, notifications. Review before sharing; trim/redact personal parts.
- Don't upload raw footage to cloud AI tools unless you accept the provider's retention/training terms and have the right to do so.
- Never publish extraction keys, decryption steps, raw packets, tokens, or complete original story/art files. Facts, counts, architecture notes and your own diagrams are the safe public layer.

## 5. A 45-minute realistic session

1. 5 min: test recording + audio levels; close notifications.
2. 5 min: title/incoming/first call.
3. 20 min: play one route, record all scenes/voice; prioritize variety over completion.
4. 10 min: capture your chats/profile/ending; screenshots.
5. 5 min: verify files, copy to a second drive, note the date/route.

If you only have 10 minutes: record the first call and one ending; those are irreplaceable.

---

*Pack v1.0.0 · 2026-12-17 · no assets/keys/captures included.*
