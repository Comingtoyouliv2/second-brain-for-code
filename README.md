# second-brain-for-code

A mouse-side coding coach for developers who use AI tools (Cursor, Claude
Code, Codex, ChatGPT, the lot). Built as a fork of
[Clicky](https://github.com/farzaa/clicky) with a different brain.

> The product is not "another AI to talk to." It is the colleague sitting
> next to you who taps your shoulder right before you send a bad prompt
> and asks "wait — what files? how will you know it worked?"

## What it does

When you pause typing a prompt into Cursor / Claude desktop / ChatGPT, a
small dark speech bubble fades in next to your mouse cursor. It contains:

1. A one-sentence **nudge** naming the weakest axis of your prompt
   (goal / constraints / done-criteria / verification).
2. A **rewrite** of your prompt as a concrete task spec (`GOAL`, `TOUCH`,
   `DO NOT TOUCH`, `CONSTRAINTS`, `DONE WHEN`, `VERIFY BY`,
   `ASSUMPTIONS I MADE`).
3. A `⇥ Tab to copy` affordance — press <kbd>Tab</kbd> and the rewrite
   lands on your clipboard, ready to paste with <kbd>⌘V</kbd>.

The bubble streams in token-by-token (typewriter effect), follows your
cursor smoothly, auto-dismisses after 17 seconds, and disappears on
<kbd>Esc</kbd>. There is no reply input. No chat history. No follow-up.
Read it, act on it (or don't), move on.

The companion is silent the rest of the time. It only fires when the
frontmost app is a known AI-coding context (Cursor, Claude, ChatGPT,
VS Code, terminals, browsers on AI-chat hosts) and your screen has been
stable for ~0.4s, indicating you actually paused.

## Why it exists

Two ingredients:

- **Clicky** gives us the *form factor* — a menu-bar companion that
  lives next to your cursor, can see your screen, and stays out of your
  way until you give it a signal.
- **Karpathy's coding-with-AI rules** give us the *behaviour* — make
  assumptions explicit, ask one question if unsure, prefer minimal
  changes, no unnecessary abstraction, keep existing style, always
  define verifiable success.

Mashed together: a sub-agent that watches what you are about to send to
your AI coding tool and nudges you toward **better questions, smaller
changes, more verifiable success**.

## Architecture (one screen)

```
   You type into Cursor / Claude / ChatGPT
                ↓
   Swift app (menu-bar only, LSUIElement)
   ├─ AutoCoachObserver — frontmost-app gate + 0.4s screen stability
   ├─ CoachAPIClient    — POST /coach-stream (SSE)
   ├─ NudgeBubbleWindow — full-screen NSWindow overlay,
   │                      typewriter SwiftUI bubble glued to cursor
   └─ TabKeyInterceptor — CGEventTap, swallows Tab only when a
                          rewrite is on screen
                ↓
   Cloudflare Worker (TypeScript)
   ├─ /coach        — non-streaming round-trip (validated JSON)
   ├─ /coach-stream — SSE proxy to Anthropic (used by the Swift app)
   ├─ /classify     — Haiku one-word mode classifier
   └─ /spec         — vague prompt → plain-text task spec
                ↓
   Anthropic Claude Sonnet 4.6 (vision)
```

API keys live exclusively on the worker. Nothing sensitive ships in the
app binary.

## Setup

### Prerequisites

- macOS 14.2+ with Xcode 15+ (for the Swift app)
- Node.js 18+ (for the worker)
- An Anthropic API key — get one at
  <https://console.anthropic.com/settings/keys>
- (Optional) A Cloudflare account if you want to deploy the worker
  publicly. For local development you don't need one — `wrangler dev`
  runs a local-only Cloudflare runtime.

### 1. Configure the worker

```bash
cd worker
npm install
cp .dev.vars.example .dev.vars
# Edit .dev.vars and paste your real ANTHROPIC_API_KEY.
# (.dev.vars is gitignored — your key never enters the repo.)
```

Run it locally:

```bash
npx wrangler dev
# → Ready on http://localhost:8787
```

Leave that terminal running. Verify in another shell:

```bash
curl -sX POST http://localhost:8787/coach -d '{}'
# → {"error":"screenshots[] required"}
```

That's the worker confirming it can route. Empty body is meant to fail.

### 2. Configure the Swift app

```bash
cp clicky-upstream/leanring-buddy/Info.plist.example \
   clicky-upstream/leanring-buddy/Info.plist
```

The default `WorkerBaseURL` is `http://localhost:8787`, which matches
`wrangler dev`. If you deploy the worker (see below), change that value
to the deployed URL.

Then open Xcode:

```bash
open clicky-upstream/leanring-buddy.xcodeproj
```

In Xcode:

1. Select the `leanring-buddy` scheme.
2. Set your signing team under *Signing & Capabilities*.
3. Press <kbd>⌘R</kbd>.

> **Do not run `xcodebuild` from the terminal.** Upstream's `AGENTS.md`
> warns this invalidates TCC permissions (Screen Recording,
> Accessibility) and you will have to re-grant them every build. Build
> via the Xcode GUI only.

### 3. Grant permissions on first run

When the app launches, macOS will prompt for:

- **Screen Recording** — required. The coach reads pixels from the
  frontmost AI-chat app to understand your draft prompt.
- **Accessibility** — required for the <kbd>Tab</kbd>-to-copy shortcut.
  Without it the Tab keypress is not intercepted and falls through to
  your editor as an indent.

After granting them in System Settings → Privacy & Security, Cmd+R the
app again so macOS re-attaches the permissions.

### 4. Try it

1. Open Cursor (or claude.ai in a browser, or the Claude desktop app).
2. In the chat input, type something vague like `make a login button`.
3. **Don't press Enter.** Wait one second with your hand off the
   keyboard.
4. A dark bubble fades in next to your mouse. The nudge streams in
   character-by-character, then a `GOAL: / TOUCH: / DO NOT TOUCH: ...`
   spec types itself out below.
5. Press <kbd>Tab</kbd>. The spec is now on your clipboard. Click into
   Cursor's chat input and <kbd>⌘V</kbd>.

That's the whole pitch in 10 seconds.

## Deploying the worker (optional)

For local development `wrangler dev` is enough. To run the worker
publicly so the app can talk to it from anywhere:

```bash
cd worker
npx wrangler secret put ANTHROPIC_API_KEY
# (paste the same key you put in .dev.vars)
npx wrangler deploy
```

Wrangler prints the deployed URL — copy it. Update
`clicky-upstream/leanring-buddy/Info.plist` so `WorkerBaseURL` points
at that URL (and remove the `NSAppTransportSecurity` localhost
exception, since the deployed worker is over HTTPS). Then Cmd+R the
app.

## Customizing the brain

All system-prompt text lives in **`PROMPTS.md`** and
**`worker/src/prompts.ts`**. The two are intentionally separate copies:
`PROMPTS.md` is the prose source of truth (easy to edit and review),
`worker/src/prompts.ts` is the TypeScript constant the worker actually
sends to Claude. When you change one, update the other.

There are only three prompts on purpose, to keep them coherent:

- `SECOND_BRAIN_SYSTEM` — the main coaching prompt
- `CLASSIFIER_SYSTEM` — single-word mode classifier (Haiku)
- `SPEC_REWRITE_SYSTEM` — vague request → plain task spec

Validation scenarios are in `tests/prompt-scenarios.md`. Run them
against your worker after any prompt change.

## Performance notes

End-to-end latency on the streaming path, measured on a Mac mini with
home wifi:

- Stability gate (we wait for the screen to stop changing): ~400 ms
- Screen capture + JPEG downscale + base64 upload: ~150 ms
- Anthropic time-to-first-token (Sonnet 4.6, ~720 px screenshot): ~700–1200 ms
- Streaming the rest of the JSON envelope: ~1.5–2.5 s

So the user sees the bubble appear and start typing **roughly 1.2–1.7
seconds** after they stop typing themselves. The full rewrite typically
finishes within ~3 s. The typewriter effect means the user never stares
at a blank loading state — they see characters flow as they arrive.

If you want it faster, the levers are:
- Smaller screenshot (`screenshotMaxLongEdgePixels` in
  `AutoCoachObserver.swift`). 720 px is the current sweet spot for
  legibility vs vision tokens.
- Smaller `max_tokens` in `worker/src/index.ts`. Currently 768; vague
  Korean rewrites need this much, but English-only setups can go lower.
- Swap `COACH_MODEL` in `worker/wrangler.toml` to Haiku 4.5. Faster
  but worse at finding the chat input field on busy screens — try and
  see.

## Voice mode (opt-in, off by default)

Upstream Clicky ships a push-to-talk voice pipeline (AssemblyAI →
Claude → ElevenLabs TTS). second-brain-for-code keeps the code so it
can be re-enabled, but it is **off by default** because coding context
is overwhelmingly text. To turn it on, flip
`UserDefaults.standard.set(true, forKey: "isVoiceModeEnabled")` and
restart the app. You will also need `ASSEMBLYAI_API_KEY` and
`ELEVENLABS_API_KEY` in `.dev.vars` (or as wrangler secrets).

## Repo layout

```
.
├── README.md                ← you are here
├── ARCHITECTURE.md          ← system design, data flow, trigger rules
├── PROMPTS.md               ← canonical text of every system prompt
├── AGENTS.md                ← agent instructions (mirrors CLAUDE.md)
├── clicky-upstream/         ← the macOS app (Swift, SwiftUI + AppKit)
│   └── leanring-buddy/
│       ├── leanring_buddyApp.swift      ← menu-bar entry point
│       ├── CompanionManager.swift       ← central state
│       ├── AutoCoachObserver.swift      ← screen-diff trigger loop
│       ├── CoachAPIClient.swift         ← /coach + /coach-stream client
│       ├── NudgeBubbleWindow.swift      ← cursor-following speech bubble
│       ├── TabKeyInterceptor.swift      ← Tab → clipboard CGEventTap
│       ├── MenuBarPanelManager.swift    ← status item + panel
│       ├── CompanionPanelView.swift     ← SwiftUI panel content
│       └── Info.plist.example           ← copy to Info.plist before building
├── worker/                  ← Cloudflare Worker (TypeScript)
│   ├── src/
│   │   ├── index.ts         ← /coach /coach-stream /classify /spec routes
│   │   ├── prompts.ts       ← system prompts as TS constants
│   │   ├── triggers.ts      ← cheap heuristics (allow-lists, looksVague)
│   │   └── validators.ts    ← parse + repair Claude's JSON
│   ├── package.json
│   ├── wrangler.toml
│   └── .dev.vars.example    ← copy to .dev.vars and fill in keys
├── swift-patches/           ← reference diffs for upstream Clicky forks
└── tests/
    └── prompt-scenarios.md  ← validation scenarios + expected outputs
```

## What is intentionally not built

- **Browser extension client.** The worker is ready (`/coach` and
  `/coach-stream` both accept CORS), but no extension exists yet.
- **VS Code / Cursor extension client.** Same — straightforward to add
  once someone needs it. Would call `/coach-stream` with the editor's
  current chat-input text and a rendered screenshot.
- **Accessibility-based instant path.** Instead of screenshotting, the
  app could pull the AI chat input's text through the macOS
  Accessibility API and skip the vision round-trip entirely for vague
  prompts. Would cut latency to ~200 ms but requires per-app a11y
  navigation code (Claude desktop, Cursor, Chrome, Safari each differ).
- **Follow-up turn.** The bubble is one-shot by design. If the model
  asked you a clarifying question, you answer by editing your own
  prompt in your AI tool of choice, not by talking back to the bubble.

## Security

- **No secrets in the binary.** The deployed Swift app contains only
  the worker URL. The Anthropic key lives as a wrangler secret on the
  worker (and in your local `.dev.vars` during development).
- **`.gitignore` covers** `Info.plist`, `worker/.dev.vars`, and the
  usual `.env*` patterns. Templates (`Info.plist.example`,
  `.dev.vars.example`) are committed so the repo is buildable.
- **If you accidentally leak a key**, rotate it immediately at
  <https://console.anthropic.com/settings/keys>. The old key will keep
  working until you click Delete.
- **The bubble overlay window is excluded** from the screenshots fed
  back to `/coach`, so the model never sees its own previous nudge.

## Credit

- [Clicky](https://github.com/farzaa/clicky) by
  [Farza](https://x.com/FarzaTV) — the companion / cursor-overlay form
  factor and the entire Swift app foundation.
- The coaching rules are an opinionated read of Andrej Karpathy's
  guidance on working with AI coding tools.

## License

MIT, same as upstream Clicky.
</content>
