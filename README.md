# Sayback

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

**Live: https://rizalaslams.github.io/sayback/**

Practise speaking English: hear a target sentence spoken by a model, say it
back out loud, and get word-level feedback — which words you hit, which you
missed or skipped — plus a score and one coach tip. Built for
[Pollinations](https://gen.pollinations.ai) (quest #20022 origin; now in the
[app catalog](https://enter.pollinations.ai/apps) pipeline), one static HTML
file, no build step, no server.

## How it works

- Pick a difficulty (Easy, Medium, Hard) or type your own sentence.
  24 curated sentences: short everyday lines, longer consonant-cluster
  practice, and tongue twisters for /s sh/, /v w/, /θ s/ contrasts.
- "Hear it" plays the target through `GET /audio/{text}` with
  `model=openai/tts-1` and `voice=alloy` (`paid_only: false` on the
  model registry, so free balances work). If that call fails — or you
  haven't signed in yet — the browser's built-in speech synthesis plays
  the sentence instead, so you can always listen.
- "Start recording" captures your voice with `MediaRecorder`
  (webm/mp4/ogg, whichever the browser supports) and posts it to
  `POST /v1/audio/transcriptions` with `model=openai/whisper-large-v3`
  (`paid_only: false`), `language=en`, `response_format=verbose_json`,
  `temperature=0`. Transcription is a real server API — the browser
  SpeechRecognition API was considered as a fallback and dropped: it is
  Chrome-only, sends audio to the browser vendor, and has no
  timestamps. The API path is the primary and only transcription route.
- The transcript is diffed word by word against the target with a
  longest-common-subsequence alignment (case- and punctuation-blind):
  matched words turn cobalt-underlined, missed or skipped words are
  struck through in red, leftover transcript words are listed as a
  daggered margin note, and the score is the percentage of target words
  matched. Segment timestamps from `verbose_json` show how long the
  model heard you speak. You can replay your own recording next to the
  model's audio.
- One coach tip comes from `POST /v1/chat/completions` with
  `openai/gpt-5.4-nano` (`paid_only: false`) and
  `response_format: json_object` — the model sees the target, the
  transcript, the missed words, and returns a one-sentence tip plus a
  pronunciation example for one problem word.
- Sign in with the `<polli-connect>` drop-in (OAuth code flow, BYOP) so
  every transcription and tip bills the visitor's own Pollinations
  balance; keys are never asked for or stored. The app runs no custom
  auth code — the official element handles connect, consent, and the
  balance menu; practice resumes by itself once the key arrives. Best
  scores per sentence live in `localStorage`.

## Run it

It is one file. Mic access needs a secure context — open it via
localhost or HTTPS:

```bash
npx serve .            # or any static server, then open the URL
```

Deployed on GitHub Pages from `main`. Also hostable via the Pollinations
sites host:

```bash
polli sites deploy ./ --name sayback
```

## Design

Pocket phrasebook: cobalt two-ink print on bright newsprint white,
Archivo Narrow for the shell, Spectral for the phrases, and a word-level
"say-it line" as the signature. See [DESIGN.md](DESIGN.md);
product truth in [PRODUCT.md](PRODUCT.md).

## Stack

Vanilla HTML/CSS/JS in a single file. No framework, no dependencies
beyond the `polli-connect` element from
[`@pollinations/ui`](https://www.npmjs.com/package/@pollinations/ui)
(CDN script tag) and two Google Fonts.
API surface verified against the upstream `pollinations/pollinations`
docs (`APIDOCS.md`: `/v1/audio/transcriptions`, `GET /audio/{text}`,
`/v1/chat/completions`) and the model registry (`shared/registry/`).
