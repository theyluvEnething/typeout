# Changelog

Every released version of typeout, newest first.

Versions before **1.3.0** were released under the product's previous name,
**Wavely**. They are recorded here for completeness; their installers are not
published in this repository, because they install an application called Wavely
with its own settings directory and would be actively confusing to download from
a repository called typeout. Version 1.3.0 is the rename, and 1.3.0 is the
oldest build available here.

## 1.4.1 — 2026-07-28

**Official Release**

**This is the official first release of typeout.**

Everything before this was real software, but it was software with the seams
showing. This is the first build that behaves like a finished product from the
moment you download it to the moment you uninstall it.

#### It is a real Windows application now

- **The taskbar shows typeout.** The application now claims its own Windows
  identity, so the running window, the pinned shortcut and any notification all
  belong to the same app rather than to the framework it happens to be built on.
- **Right-click → Properties tells the truth.** The publisher read *GitHub, Inc.*
  in every previous build — an inherited default nobody had replaced. It reads
  **Enething** now, alongside the correct product name, version, copyright and
  trademark.
- **The icon is sharp at every size.** The icon set previously skipped 20, 40 and
  96 pixels, which are exactly the sizes Windows asks for at 125%, 150% and 200%
  display scaling — so Explorer downscaled a larger one and the result was soft
  on a high-DPI screen. All ten sizes are now drawn from the master artwork.
- **The installer and Add or Remove Programs entry** carry a proper display
  name, publisher, and start-menu and desktop shortcuts.

#### Smaller and cleaner

The application bundle shipped the entire brand kit — banners, wordmarks, every
logo variant — none of which the app reads at runtime; the interface compiles its
own copies into the interface bundle. Only the six icon files that are actually
loaded now ship.

#### Everything from 1.4.0

If you are coming from 1.3.x, this release also contains the update system
introduced in 1.4.0: updates download quietly in the background and are applied
the next time you quit, with no dialog and no forced restart. typeout only
interrupts you when it genuinely cannot update itself — and then it offers to
fix it rather than just complaining.

Settings also gained a *Check for updates* control beside the version, and Groq
now defaults to the faster Whisper Large V3 Turbo model.

#### Known limitations, stated plainly

- **Windows only for now.** The macOS build is configured — signing, hardened
  runtime, notarisation — but not yet published.
- **The installer is not code-signed**, so Windows SmartScreen will warn on first
  run. Choose *More info* → *Run anyway*. A signing certificate is the fix and it
  is coming.

---

## 1.4.0 — 2026-07-28

**updates that never interrupt you**

typeout now updates itself without ever interrupting you.

#### Install this one by hand

**Read this if you already run typeout.** Releases have moved to this
repository, and the address the old build checks no longer exists. Version 1.3.1
cannot reach the new one, so it will never offer you 1.4.0.

Download the installer below and run it once. Your profiles, transcripts,
settings and login all carry over — it installs over the top. This is the last
update you will ever have to install manually.

#### Updates that stay out of the way

Before, typeout stopped you the moment it found a version: a dialog asking
permission, and then the app quit on the spot the instant the download finished.
If you were mid-dictation, that dictation was gone.

Now:

- The update downloads **quietly in the background**.
- It is applied **the next time you quit typeout**, on your schedule.
- Nothing restarts underneath you, and no dialog appears.
- Only the parts that changed are downloaded, so a typical update is a few
  megabytes rather than the whole installer.

typeout also actually keeps checking now. It used to look exactly once, at
launch — which does nothing for an app that sits in the tray for weeks. It now
checks shortly after launch and every few hours.

#### It only speaks up when it genuinely cannot proceed

**If typeout was installed somewhere that needs administrator rights**, silent
updates cannot write there. typeout now detects this *before* downloading 90MB
that cannot be installed, and offers to run the installer instead — which asks
for permission and then updates normally.

**If a network check fails**, nothing happens at all. It is retried later.
typeout will not nag you about wifi it cannot reach.

Settings → Account now shows what the updater is doing, and a switch to turn
automatic updates off entirely.

#### Fixed

- **The manual "Check for updates" button could silently do nothing.** Two parts
  of the app listened for the same one-shot event, so whichever registered first
  consumed it and the other never fired. There is now a single state machine
  both read from.
- Failed updates were invisible. They were logged to a console nobody sees and
  never surfaced.

#### Groundwork for macOS

This release contains the build configuration macOS needs — signing, hardened
runtime, entitlements, notarisation, and the archive format the updater actually
requires. A Mac build is not published yet; the configuration landing first is
what makes it possible.

#### Everything else

No changes to dictation, transcription, profiles or insights in this release.
Upgrading from any 1.3.x is safe and in place.

---

## 1.3.1 — 2026-07-28

**the real logo, and a lot of fixes**

The brand is now the real artwork, the app is consistently **typeout**, and a batch of genuine bugs are fixed.

Updating from 1.2.x or 1.3.0 is safe and in-place — profiles, transcripts, settings and login all carry over.

#### Branding

- The real logo replaces the placeholder microphone glyph. The full icon set — Windows `.ico`, in-app icons and dedicated tray silhouettes — is generated from one master file, so every size is the same drawing rather than a redraw.
- The tray icon is now a purpose-built silhouette instead of the full-colour app icon squashed to 16px, which is why it used to look muddy.
- The name is written **typeout**, lowercase, everywhere: interface, all five languages, logs, installer, window titles.
- The version reads `typeout - 1.3.1`. No `v` prefix anywhere.
- The "Pro" badge is gone.

#### Fixes

- **Only one copy of typeout can run at a time.** Two instances both registered the push-to-talk key and both pasted, so a single dictation could be typed twice. They also fought over the same cache, filling the log with errors. Launching typeout again now focuses the running window.
- **Average speaking speed was wrong.** It counted words the AI *generated*, not words you *spoke*, so a profile like Prompt could report thousands of words per minute. It now measures the transcript as dictated. The gauge itself was also drawn incorrectly past the halfway mark.
- **"Your Voice" was an empty tab.** It is now a real dashboard: pace trend, typical and fastest pace, time-of-day activity, languages spoken, a vocabulary view and session statistics.
- **Dictation in one language no longer comes back in another.** Speak German, get German — including in rewritten email and notes. Choosing a language on a profile now genuinely produces output in that language.
- **A dead microphone no longer fails silently.** If your mic is missing, disabled or in use elsewhere, you get an error instead of a pill that flashes and does nothing, and click-to-record keeps working afterwards.
- The overlay pill no longer becomes click-through under a stationary cursor.
- Two charts that rendered as blank space now draw.

#### Changes

- Post-processing presets rewritten, and reordered to Default, E-Mail, Prompt, Notes. "AI Prompt" is now just "Prompt".
- The profile editor is wider and shorter — it used to run off the top and bottom of the window with the Save button out of reach. Picking a flag sets the language. The model override is gone.
- Settings are grouped rather than listed flat, and two settings that only existed in English now exist in all five languages.
- The tray menu gained a **Show floating pill** toggle.
- On the dashboard, the transcript list now widens to fill the page below the stats rail instead of leaving a column of empty space.

#### Known limitations

- Windows only. macOS is not built or signed.
- The backend still uses a placeholder shared secret; treat the deployment as unhardened.

**Full changelog:** https://github.com/theyluvEnething/speech-to-text/compare/v1.3.0...v1.3.1

🤖 Generated with [Claude Code](https://claude.com/claude-code)

---

## 1.3.0 — 2026-07-28

**Wavely is now typeout**

Wavely is now **typeout**. This release renames the application, moves the backend to `typeout.co`, and ships fixes from a full adversarial audit.

**Updating from 1.2.x is safe and in-place.** Your profiles, conversations, settings and login carry over automatically.

#### What's changed

##### Rebrand
- The app, window titles, tray tooltip, installer and all five UI languages are now typeout.
- Installer is now `typeout-installer.exe`.
- The app ID is deliberately unchanged, so 1.2.x installs upgrade in place rather than appearing as a second application.

##### Your data moves with you
Electron stores settings in a directory derived from the app name, so a rename would normally strand every profile, conversation and login in the old folder. This exact thing already happened once in this project's history.

1.3.0 ships a one-time migration that copies your data across on first launch. It copies rather than moves, so rolling back to 1.2.9 still finds everything where it left it, and it can never overwrite data a fresh install already has.

##### Backend
- The client now talks to `https://typeout.co`.
- `philipp.to` keeps serving the identical backend indefinitely, so existing installs are unaffected.

##### Fixes
- **A dead microphone no longer fails silently.** If your mic is missing, disabled or held by another app, you now get an error instead of a pill that flashes and does nothing — and click-to-record no longer stops working afterwards.
- **The overlay pill no longer goes click-through under a stationary cursor.** Leaked timers could make a click on the settings button land on the window behind it.
- **`whisper-large-v3-turbo` is selectable again.** Two dropdown entries shared a value, so the turbo model could never actually be chosen. It is now the default.
- **Backend hardening.** Rate limiting now applies to the key-distribution routes, is keyed per client rather than per proxy, and rejects throttled requests before reading the body.

#### Known limitations

- Icons are unchanged in this release. The typeout icon set is specified but not yet generated.
- macOS is not built or signed; this release is Windows only.
- The backend still uses a placeholder shared secret. Treat the deployment as unhardened until the Clerk migration lands.

Full audit: `docs/audit/CONFIRMED.md` and `docs/audit/DEFERRED.md`.

**Full changelog:** https://github.com/theyluvEnething/speech-to-text/compare/v1.2.9...v1.3.0

🤖 Generated with [Claude Code](https://claude.com/claude-code)

---

## 1.2.9 — 2026-07-26 · released as Wavely

**Wavely 1.2.9**

#### Summary

Wavely 1.2.9 restores the production backend connection, corrects the Groq Turbo model selection, and ships the Windows auto-update artifacts.

#### Fixed

- The desktop client now connects to the deployed Wavely backend at `https://philipp.to`, replacing the old domain that returned nginx 404 responses for API requests.
- Groq's `whisper-large-v3-turbo` option now sends the correct model identifier instead of silently selecting `whisper-large-v3`.
- New installations and reset settings now default to `whisper-large-v3-turbo`.
- Package lock metadata was refreshed so clean `npm ci` installations are reproducible again.

#### Release Assets

- `wavely-installer.exe` — Windows NSIS installer for Wavely 1.2.9.
- `wavely-installer.exe.blockmap` — differential update blockmap for the installer.
- `latest.yml` — Electron updater metadata used by the app for auto-updates.
- `latest.yaml` — duplicate YAML metadata asset for manual release consumers.

#### Validation

- `npm ci`
- `npm run typecheck`
- `npm exec vitest run` — 40 tests passed
- `npm run build`
- `electron-builder --win nsis --x64 --publish never`
- Installer file and product version verified as `1.2.9`
- Updater metadata verified as `1.2.9`

---

## 1.2.8 — 2026-07-10 · released as Wavely

**Wavely 1.2.8**

#### Summary
Wavely 1.2.8 packages the overlay stability fixes and the Windows auto-update artifacts.

#### Fixed
- Hidden or collapsed overlay no longer keeps a broad invisible click-capturing area at the bottom center of the screen. In the hidden idle state, overlay proximity capture is disabled unless a notification or menu interaction is active.
- Collapsed overlay hit area now matches the small visible pill more closely, using an 80x20 proximity zone instead of the old larger capture region.
- Overlay no longer slowly walks upward after long uptime, sleep/resume, unlock, or monitor/display metric changes. The Electron overlay window now recalculates its bounds from the active display work area and reanchors itself on display changes, resume/unlock, show, and the always-on-top refresh.
- Proximity debug overlay now uses the same shared hit-area dimensions as production logic, so debugging reflects the real click/proximity behavior.

#### Release Assets
- `wavely-installer.exe` - Windows NSIS installer for Wavely 1.2.8.
- `wavely-installer.exe.blockmap` - differential update blockmap for the installer.
- `latest.yml` - Electron updater metadata used by the app for auto-updates.
- `latest.yaml` - duplicate YAML metadata asset uploaded for manual release consumers.

#### Server Note
Run the newest backend version on the server. Older backend deployments can still break this frontend after the Docker/multi-app backend changes, so the server should be updated before relying on this client release.

#### Validation
- `npm run typecheck`
- `npm exec vitest run` - 40 tests passed
- `npm run build`
- `npm run dist`

---

## 1.2.7 — 2026-07-09 · released as Wavely

**AI Prompt refinements & backend hardening**

#### What's Changed

**AI Prompt preset improvements**
- Generated prompts now articulate the user's goal, requirements, and constraints more precisely instead of vague restatement.
- Always instructs the downstream assistant to ask clarifying questions first when the spoken request is underspecified, rather than guessing.
- Restrained formatting: light Markdown (an occasional heading, a few bullets) is allowed, but heavy or nested formatting is avoided.

**Backend**
- Container now runs as non-root, with a `.dockerignore` added.
- Backend repointed at a stable domain instead of a raw IP:port.
- Docker networking fix.

**Full Changelog**: https://github.com/theyluvEnething/speech-to-text/compare/v1.2.6...v1.2.7

🤖 Generated with [Claude Code](https://claude.com/claude-code)

---

## 1.2.6 — 2026-06-21 · released as Wavely

**AI post-processing & transcription profiles**

#### What's Changed

**AI post-processing per profile** — each profile can transform your dictation through a fast Groq model:
- **AI Prompt** — turn a rough spoken idea into a structured prompt.
- **Email** — turn dictation into a formatted email (greeting, body, sign-off; writes in another language if you ask).
- **Notes** — turn rambling into organized bullet points.

Pick a preset in the profile editor and tweak the instruction. Any failure falls back to the raw transcript.

**Transcription accuracy variants** — General (content-neutral) and Medical (rich drug/lab/abbreviation vocabulary) prompts, selectable per profile.

**New default profiles** — Medicine (fast/verbatim), Medicine AI (medical vocab + conservative cleanup), E-Mail, and Prompts.

**Full Changelog**: https://github.com/theyluvEnething/speech-to-text/compare/v1.2.5...v1.2.6

🤖 Generated with [Claude Code](https://claude.com/claude-code)

---

## 1.2.5 — 2026-06-20 · released as Wavely

**Auto-pause media during transcription**

#### What's Changed

**New: automatic media pause during transcription**
- Wavely now pauses any actively-playing media (Spotify, YouTube, and other apps) when you start recording, and resumes it when transcription finishes.
- It pauses **only** sources that are actually playing and resumes exactly those — it never starts media that was stopped or paused.
- Windows uses the System Media Transport Controls (SMTC); macOS controls Spotify and Apple Music.

**Full Changelog**: https://github.com/theyluvEnething/speech-to-text/compare/v1.2.4...v1.2.5

🤖 Generated with [Claude Code](https://claude.com/claude-code)

---

## 1.2.4 — 2026-06-08 · released as Wavely

**Paste Race Condition Fix**

#### What's Changed

##### 🐛 Bug Fix: Paste Race Condition

Fixed a race condition in the clipboard paste mechanism that caused old clipboard content to be pasted instead of the transcribed text. The paste function now includes proper timing delays:

- **Pre-paste delay (20ms):** Gives the OS time to sync the clipboard before firing the paste command
- **Keystroke spacing (5ms):** Prevents key-down/key-up events from being squashed — some applications ignore 0ms keystrokes
- **Post-paste delay (150ms):** Waits for the target application to process the keystroke and read the clipboard before restoring previous clipboard content

Previously, the caller would restore the old clipboard content immediately after dispatching `Ctrl+V`, often before the target app had a chance to read the transcribed text. The fix ensures the paste completes in the target application before the promise resolves.

##### Technical Details

- `keyboard.config.autoDelayMs` set from 0 → 5
- Three-phase delay strategy (pre-paste → keystroke → post-paste)
- No changes required in `index.ts` — the timing fix is self-contained within `pasteText()`

**Full Changelog:** https://github.com/theyluvEnething/speech-to-text/compare/v1.2.3...v1.2.4

🤖 Generated with [Claude Code](https://claude.com/claude-code)

---

## 1.2.3 — 2026-06-07 · released as Wavely

_No release notes were recorded for this version._

---

## 1.2.2 — 2026-06-05 · released as Wavely

#### Wavely v1.2.2

##### Preinstalled language profiles

Four default profiles ship with the app now, each pre-configured with the correct language:

| Profile | Icon | Language |
|---|---|---|
| Default | 🌎 | (global setting) |
| English | 🇬🇧 | en |
| Deutsch | 🇩🇪 | de |
| Italiano | 🇮🇹 | it |

All except Default can be deleted. Recent profiles include Default, Deutsch, and English for quick-swap access.

---

Built with Claude Code

---

## 1.2.1 — 2026-06-05 · released as Wavely

#### Wavely v1.2.1

##### Overlay fixes

- **Collapse button now toggles** -- ChevronDown to hide, ChevronUp to show. Clicking collapse while text is displayed immediately dismisses it (no more 3s wait).
- **Notifications always visible** -- Error popups and tips appear regardless of whether the pill is collapsed.
- **Right buttons clickable again** -- Proximity zone widened to 400px so the settings/collapse buttons stay within the click-through exemption area.
- **Pill max-width constrained** -- Prevents side buttons from being pushed off-screen by long transcribed text.

##### Error handling

- **Rate limit detection** -- 429 / credits exhausted errors now show a clear translated message instead of raw JSON.
- **Double-error bug fixed** -- Pre-fetch failure no longer triggers a second "Recording too short" error on top.
- **Error display** -- Red X icon + dark text for all error states (backend unreachable, no API key, silent audio, etc).

---

Built with Claude Code

---

## 1.2.0 — 2026-06-05 · released as Wavely

#### Wavely v1.2.0

##### What`s new

**Token cache with proactive refresh** -- API keys are now pre-fetched when you press the hotkey, not when you release it. By the time you stop speaking, the key is already cached -- zero network wait on the critical path. Tokens refresh automatically 60 seconds before expiry.

**xAI (Grok) transcription provider** -- Full WebSocket-based transcription via xAI`s realtime API with ephemeral token auth. Master key stays on the backend. Supports `grok-voice-latest` with server-side VAD and multi-language config.

**Unified backend API** -- All four providers (Deepgram, Groq, OpenAI, xAI) now have dedicated key-distribution endpoints returning a consistent `{api_key, expires_at}` shape. Shared-secret auth on all endpoints.

**Error handling overhaul** -- Every failure mode now shows a descriptive error popup with a red X icon instead of silently skipping. Includes specific messages for backend unreachable, rate limited, no audio detected, and more. All errors translated to 5 languages.

**OpenAI provider** -- Now functional via REST API with model support for `gpt-4o-transcribe`, `gpt-4o-mini-transcribe`, and `whisper-1`.

##### Changes

- Default model changed to `whisper-large-v3` (was turbo)
- Pill and notification popup perfectly centered -- side buttons use absolute positioning
- Settings button always opens settings (polish behavior removed)
- Transcribed text now uses dark text for better visibility
- Extensive debug logging across all providers and token cache
- "Backend" provider removed from UI, auto-migrated to Groq

---

Built with Claude Code

---

## 1.1.7 — 2026-06-05 · released as Wavely

#### 🚀 Wavely v1.1.7 — Multi-Provider API Key Distribution & xAI Integration

##### ✨ New Features

**🔐 Secure Backend API Restructured**
- **4 dedicated provider key endpoints** with shared-secret authentication (`x-api-key` header)
- xAI (Grok) ephemeral token support — `POST /api/xai-client-secret` fetches short-lived tokens from xAI, master key never leaves the server
- OpenAI ephemeral token support — `POST /api/openai-client-secret` for realtime API auth
- Deepgram & Groq endpoints now protected behind auth middleware
- Auth placeholder (`0xDEADBEEF`) with clear Clerk migration documentation

**🤖 xAI (Grok) Transcription Provider**
- Native WebSocket connection to xAI realtime API (`grok-voice-latest`)
- Dual-runtime support: uses `ws` package in Electron main process, native `WebSocket` in browser
- `Sec-WebSocket-Protocol` token auth (no custom headers needed)
- Multi-language support: English, German, French, Italian, Spanish
- Server-side VAD configured automatically

**🎙️ OpenAI Provider — Now Functional**
- REST-based transcription via `/v1/audio/transcriptions`
- Model support: `gpt-4o-transcribe`, `gpt-4o-mini-transcribe`, `whisper-1`
- Ephemeral token path available for realtime streaming via `RealtimeTranscriber`

##### 🔧 Improvements

- **Deepgram key fetch fixed** — eager pre-flight key check before transcription (was failing silently on first call)
- **OpenAI model selector** — no longer hidden; proper model dropdown in settings
- **xAI error passthrough** — upstream API errors now surfaced to client for debugging
- **Extensive debug logging** — every provider logs key fetch, API calls, and transcription results with timestamps

##### 🗑️ Removed

- **"Backend" provider** removed from UI and types — replaced by direct provider connections
- Users with "backend" stored are auto-migrated to "groq"

##### 📦 Build

- Windows `.exe` installer
- `latest.yml` + `.exe.blockmap` for auto-updates

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)

---

## 1.1.6 — 2026-06-04 · released as Wavely

_No release notes were recorded for this version._

---

## 1.1.5 — 2026-06-04 · released as Wavely

#### Changes

##### 🐛 Bug fixes
- **Fixed debug mode switch outline** — the toggle in Settings → System now has a visible border when unchecked, matching other switches in the app.
- **Fixed debug tab visibility** — the Debug tab sidebar entry is now purely controlled by the toggle in Settings → System. Previously it was permanently visible in development builds regardless of the setting.

##### ✨ Improvements
- **Persistent debug mode** — the debug mode toggle state is saved to disk and survives app restarts.
- **Full reset support** — the debug mode setting is properly reset to default when performing a full data reset.

---

## 1.1.4 — 2026-06-04 · released as Wavely

#### Changes

##### 🐛 Bug fixes
- **Fixed broken "Change Profile" button** — the profile quick-swap popover content (the pill showing other profiles) was accidentally removed during the i18n refactor in v1.1.3. Clicking the button did nothing because the `Popover.Content` was missing from the DOM.
- **Fixed notification close button** — the countdown timer no longer resets when the cursor hovers or leaves the bottom screen pill. The close button also stays clickable; previously moving the cursor up to dismiss a notification could cause the overlay window to become click-through, making the button unresponsive.

##### ✨ Improvements
- **Dynamic proximity collision zones** — the cursor detection zone now adapts to the pill state: `90×30` when collapsed (small pill), `260×52` when expanded. This makes hover detection more precise and prevents accidental expansion.
- **Accidental press guard** — recordings shorter than 0.75 seconds or containing only silence (RMS below -45 dB) are now silently skipped instead of wasting API credits on empty transcriptions.
- **Notification collision zone visible in debug overlay** — a purple bounding box now shows the notification card collision area when "Show bounds of Bottom Popup" is enabled.

##### 🛠 Internal
- Proximity zone dimensions are now dynamic and reflected in the debug overlay labels.
- Notification collision zone is fed into the proximity override chain so it works seamlessly with the existing profile menu and pill proximity logic.

---

## 1.1.3 — 2026-05-31 · released as Wavely

**Wavely v1.1.3**

_No release notes were recorded for this version._

---

## 1.1.2 — 2026-05-31 · released as Wavely

**Wavely v1.1.2**

_No release notes were recorded for this version._

---

## 1.1.1 — 2026-05-31 · released as Wavely

**Wavely v1.1.1**

- Fix auto-updater: await download + non-silent installer so users see progress instead of a silent crash-like restart
- Fix i18next interpolation: configure single-brace {placeholder} syntax so version numbers, names, and word counts render correctly

---

## 1.1.0 — 2026-05-31 · released as Wavely

#### What's new in v1.1.0

- Fixed hotkey subscriptions: changing the push-to-talk key now properly unregisters old listeners
- Fixed overlay translations showing literal keys (overlay.recording) instead of translated text
- Fixed Can't transcribe while Wavely is open notification now translated to all supported languages (en/de/it/es/ja)

**Full Changelog:** https://github.com/theyluvEnething/speech-to-text/compare/v1.0.5...v1.1.0

---

## 1.0.5 — 2026-05-29 · released as Wavely

**UI Overhaul & Sidebar Rework**

#### 🎨 UI Rework & Sidebar Improvements

This release brings a major visual refresh to the Wavely desktop app. The entire UI has been modernized with a cleaner, more polished look.

##### ✨ What's New

**Sidebar Redesign**
- Rounded corners and outlined styling for a modern look
- Removed unnecessary scroll elements for a cleaner appearance
- Fixed layout issues across different window sizes

**Settings Modal Revamp**
- Redesigned settings layout with improved visual hierarchy
- Fixed ComboBox dropdown appearance and interaction
- Refined color palette throughout the app for consistency

**Profile Switcher Improvements**
- Updated ProfileSwitcherPopover with smoother interactions
- Better user switching experience

**Theme System**
- 🔥 Theme setting now persists across app restarts
- Refined global CSS variables and theme tokens for visual consistency

##### 🛠 Technical
- Bumped electron to ^31.7.7
- Code cleanup and styling fixes across multiple components
- Refined CSS and shadcn/ui theme tokens

##### 📦 Full Commit History
- Update ProfileSwitcherPopover.tsx (805ffa5)
- Made Sidebar rounded and outlined again (7ad4812)
- Small Adjustments to Settings and UI (1c4fc7e)
- Fixed ComboBoxes in settings and adjusted some more Colors (a07737a)
- Removed Scroll Element from Sidebar (01553f8)
- Made Theme setting persistent (3d213bb)
- Made Sidebar (87d551d)
- Fixed Sidebar (640e37f)
- Update Sidebar.tsx (8bc7842)

---
🤖 Generated with Claude Code

---

## 1.0.4 — 2026-05-28 · released as Wavely

**Profile Quick-Swap Pill, Proximity Menu, Debug Overlay**

#### What's new in v1.0.4

##### Profile Quick-Swap Pill
- New vertical pill appears above the profile button on the overlay, showing up to 3 recently used profiles as circular emoji buttons
- Country flag emojis render as proper flag icons via `flag-icons` CSS
- Click any circle to instantly switch profiles without opening settings
- Tracks the last 3 used profiles in `electron-store` (`recentProfileIds`)
- "..." button appears only when a single profile exists to open full profile settings
- Default profile icon changed to world emoji

##### Proximity-Based Menu Closing
- Sophisticated multi-zone cursor tracking keeps the profile menu open while the cursor is in the trigger button, popover content, or the dynamic safe zone between them
- `menuOverrideActive` state with `cachedMenuZones` ref keeps the pill expanded after profile selection until the cursor moves away
- `useProximity` hook now accepts an `override` parameter to force the pill to stay expanded during menu interaction
- Dynamic safe zone computed as the bounding box from popover top to button bottom

##### Debug Tools
- Proximity Debug Overlay toggle in the Debug tab visualizes all bounding boxes as colored rectangles on the overlay
- Uses `electron-store` for cross-window state sync via IPC
- Cached zone rendering shows frozen boundaries even after the popover unmounts

##### Full Reset
- Debug tab "FULL RESET" button resets ALL data to factory defaults with confirmation dialog
- Both windows reload after reset; overlay re-fetches the active profile icon

##### Dynamic Version Display
- App version now reads from `package.json` via `app.getVersion()` instead of being hardcoded

##### Other Improvements
- Overlay window height increased from 180px to 260px
- `ProfileIcon` component used for proper flag emoji rendering in the trigger button
- `flag-icons` CSS added to overlay stylesheet
- Cleaned up localStorage-based recent profile tracking in favor of `electron-store`

#### Full Changelog
https://github.com/theyluvEnething/speech-to-text/compare/v1.0.3...v1.0.4

---

## 1.0.2 — 2026-05-20 · released as Wavely

**Added Update Button inside App Settings**

_No release notes were recorded for this version._

---

## 1.0.1 — 2026-05-19 · released as Wavely

#### Changes in v1.0.1

- **Single popup**: only one overlay visible at a time, even with rapid back-to-back recording
- **Dynamic resize**: popup scales for long transcriptions instead of clipping
- **Spring animations**: slide-up bounce enter + slide-down exit with more movement
- **Volume-reactive sound wave**: audio bars respond proportionally to speaking dB level
- **Updated docs**: README and CLAUDE.md reflect modular provider architecture

---

## 1.0.0 — 2026-05-18 · released as Wavely

First stable release of Wavely, a cross-platform desktop app that transcribes your speech and pastes it anywhere — no
    clicks, no friction.

    How it works:
    1. Hold your hotkey (default Alt)
    2. Speak
    3. Release — text is transcribed and pasted into the focused field

    Features:
    - System tray app — always ready, never in the way
    - Deepgram nova-2 / nova-3 transcription with medical and meeting model tiers
    - Multi-language support: English, German, Italian, Spanish, Japanese (auto-detect available)
    - Multiple profiles with per-profile language/model overrides
    - Floating pill overlay shows recording/transcribing status
    - Conversation history saved locally (500 entries max)
    - Frameless dark UI with custom titlebar
    - Auto-starts with Windows login

    Supported Platforms:
    - Windows (NSIS installer)
    - macOS (DMG)

    Includes auto-update support — future releases will be detected and downloaded automatically.

---
