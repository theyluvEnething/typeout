<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/wordmark-white.png">
  <img src="docs/assets/wordmark-black.png" alt="typeout" width="260">
</picture>

**Push-to-talk dictation that types wherever you type.**

[Website](https://typeout.co) · [Download](https://github.com/theyluvEnething/typeout/releases/latest) · [Changelog](CHANGELOG.md) · [Docs](docs/)

[![Latest release](https://img.shields.io/github/v/release/theyluvEnething/typeout?label=latest&color=2A3138)](https://github.com/theyluvEnething/typeout/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/theyluvEnething/typeout/total?color=2A3138)](https://github.com/theyluvEnething/typeout/releases)
[![Windows](https://img.shields.io/badge/Windows-10%2B-2A3138)](https://github.com/theyluvEnething/typeout/releases/latest)
[![macOS](https://img.shields.io/badge/macOS-12%2B-2A3138)](https://github.com/theyluvEnething/typeout/releases/latest)

</div>

---

Hold a key, talk, let go. The text lands in whatever field your cursor is already
in — an email, a terminal, a chat box, a code comment. There is no window to
switch to and nothing to copy and paste.

This repository is where typeout is **released**. It carries the installers, the
changelog, the documentation and the issue tracker. The application source is
not public.

## Install

| Platform | Download | Notes |
|---|---|---|
| Windows 10/11 (x64) | [`typeout-installer.exe`](https://github.com/theyluvEnething/typeout/releases/latest) | Installs per-user, no administrator rights needed |
| macOS 12+ (Apple silicon & Intel) | [`typeout.dmg`](https://github.com/theyluvEnething/typeout/releases/latest) | Signed and notarised |

Updates install themselves in the background and apply the next time you quit.
Nothing interrupts you mid-sentence. See [docs/updates.md](docs/updates.md) for
what happens when an automatic update cannot be applied.

## What it does

- **Global push-to-talk.** One hotkey, anywhere in the operating system.
- **Types into the focused field.** No clipboard, no intermediate window.
- **Post-processing profiles.** The same words come out as a clean email, a
  structured prompt, or terse notes — you choose per profile.
- **Multilingual.** Dictate in one language, keep the output in that language;
  formatting instructions never bleed the wrong language into your text.
- **Speaking insights.** Pace over time, most-used words, when you dictate most.
- **A floating pill** that stays out of the way and can be hidden entirely.

## Pricing

| | Free | Pro | Enterprise |
|---|---|---|---|
| **Price** | €0 | €11.99 / month, €119.99 / year, or €349.99 once for life | Custom |
| Words | 2,000 per week | Unlimited | Unlimited |
| Built-in profiles | 4 | 4 | 4 |
| Custom profiles and instructions | — | Yes | Yes |
| Dictation languages | 8 + auto-detect | 8 + auto-detect | 8 + auto-detect |
| Speaking insights | Last 7 days | Full history | Full history |
| Support | Email | Priority | Dedicated |
| Signed Data Processing Addendum | — | — | Yes |

The first 14 days after you install are the whole product, with no account and
no card. After that Free carries on, still with no card. Yearly costs ten months
of the monthly price. Paddle shows the final total, including any local tax,
before you pay, and every paid plan has a 30-day refund. Current prices are on
[typeout.co/pricing](https://typeout.co/pricing).

## How it works

Audio is captured locally while the hotkey is held and released to a hosted API
the moment you let go. That service brokers speech recognition and, if the
active profile asks for it, a second pass that reshapes the raw transcript into
the format you picked. The finished text is typed into the focused field by the
desktop client.

Deliberate design choices worth knowing:

- **Recognition runs server-side, not on your machine.** Local models are either
  much slower or much worse at the accents, punctuation and proper nouns people
  actually dictate. The trade-off is that dictation needs a connection.
- **Only the audio for the phrase you just spoke leaves the device.** The client
  does not stream continuously and does not listen when the hotkey is up.
- **The raw transcript is kept alongside the processed one.** That is what makes
  the speaking-pace numbers honest — post-processing changes the word count, so
  measuring the processed text would measure the editor, not you.

The desktop client is an Electron application; the release channel is this
repository, and update metadata is served from its releases.

## Plugins and MCP servers

Planned, not yet shipped. typeout will expose an extension surface so third
parties can add post-processing profiles, custom vocabularies and integrations,
and can register [MCP](https://modelcontextprotocol.io) servers that the
post-processing pass can call.

The specification, the review process and the submission flow will all live in
[docs/plugins/](docs/plugins/). Watch this repository to be notified when it
opens; issues tagged `plugins` are the right place to argue for a particular
capability before the interface is fixed.

## Support

- **Something is broken** → [open a bug report](https://github.com/theyluvEnething/typeout/issues/new?template=bug_report.yml)
- **Something is missing** → [request a feature](https://github.com/theyluvEnething/typeout/issues/new?template=feature_request.yml)
- **Something is sensitive** → see [SECURITY.md](SECURITY.md); do not open a public issue
- **Something is confusing** → [docs/troubleshooting.md](docs/troubleshooting.md)

## Licence

The typeout application is proprietary. Installing or using it means accepting
the [end-user licence](EULA.md). The documentation in this repository is
published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) so you
can quote and adapt it freely.
