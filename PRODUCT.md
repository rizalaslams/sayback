# PRODUCT.md — Sayback

## Product
Sayback is a browser pronunciation coach: hear an English sentence, say it back,
and get word-level feedback — which words you hit, which you missed — plus a
score and one AI coach tip. One static HTML file, no build step, no server.

## Users
- Primary: English learners practising pronunciation alone, on a phone, in short
  sessions (a few sentences at a time). [inferred from feature set + quest copy]
- Secondary: curious Pollinations users trying a community app that bills their
  own free balance. [inferred from quest context]

## Jobs
- Pick or type a target sentence; hear a model voice say it.
- Record an attempt; get a word-by-word diff (hit / missed / extra), score,
  and one actionable tip.
- Keep per-sentence best scores locally.

## Mechanism (meaningfully different)
Word-level diff of a real transcription against the target via LCS alignment —
not a single waveform or a vague score. Everything runs on the visitor's own
Pollinations balance through `<polli-connect>` (OAuth code flow, BYOP); the app
never holds keys.

## Stack
Vanilla HTML/CSS/JS in a single `index.html` plus `README.md`. Only external
code: the `polli-connect` element from `@pollinations/ui` (CDN script tag).
APIs: `GET /audio/{text}` (tts-1), `POST /v1/audio/transcriptions`
(whisper-large-v3), `POST /v1/chat/completions` (gpt-5.4-nano) — all
`paid_only: false`. Mic requires a secure context.

## Constraints
- Single `index.html`; mobile-first; accessible (WCAG AA contrast, focus
  states, reduced-motion respected). No framework, no build step.
- "Made with pollinations.ai" badge visible in the UI and README (submission
  requirement).
- Deployed as a static site (sayback.pollinations.app via `polli sites`).
- Browser speech synthesis may replace model TTS on failure; transcription has
  exactly one route: the Pollinations API.

## Durable facts
- Quest origin: Pollinations quest #20022 (closed; new target: "App listed on
  Pollinations", $10).
- Rejected submission #21565 said: no live deployment, custom sign-in broken —
  both fixed 2026-12-14 (polli sites deploy; custom RFC 8628 modal removed in
  favor of the official `<polli-connect>` element).
