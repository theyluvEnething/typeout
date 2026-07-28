# Plugins and MCP servers

**Status: not open yet.** This page describes what is planned and how to
influence it while the interface can still change.

## What a plugin will be able to do

typeout's post-processing step already turns a raw transcript into a specific
shape — an email, a prompt, a set of notes. A plugin extends that step.

Three capabilities are planned, in this order:

**1. Custom profiles.** A profile is an instruction plus a language rule plus a
name. Today they ship with the app. A plugin will be able to add its own, so a
team can install "our support-ticket format" once and have everyone dictate into
it.

**2. Custom vocabulary.** Product names, drug names, colleagues' surnames — the
words speech recognition reliably gets wrong. A plugin will be able to supply a
list, scoped to a profile.

**3. MCP servers.** A profile will be able to call a registered
[MCP](https://modelcontextprotocol.io) server during post-processing. This is
the interesting one: dictate "log that as a bug against the updater" and have
the text both cleaned up and filed, because the profile had a tool available.

## What a plugin will not be able to do

Stated up front, because it shapes what is worth proposing:

- **Read your screen or your keystrokes.** Plugins operate on the transcript,
  not on the machine.
- **Run arbitrary native code.** Plugins are declarative plus a bounded MCP
  connection, not a code-execution surface.
- **See audio.** The transcript is the earliest thing a plugin ever touches.

These are deliberate. An extension surface that can read everything you type is
worth less than one you can install without thinking about it.

## Open questions

Genuinely undecided, and worth arguing about now rather than after the interface
is fixed:

- **Distribution.** A registry in this repository, or plain git URLs? A registry
  is discoverable and reviewable; URLs are open and unbureaucratic.
- **Trust.** Should MCP-calling plugins require explicit per-server consent on
  install, per session, or per call? Per call is safest and quickly infuriating.
- **Secrets.** Plugins that call an authenticated MCP server need credentials
  somewhere. In the OS keychain, scoped to the plugin, is the current thinking.
- **Versioning.** Whether a plugin declares a minimum typeout version, or the
  interface is frozen once published.

Open an issue tagged `plugins` with a concrete use case. Use cases beat opinions
about design when an interface is still being decided.

## When it opens

The specification, a reference plugin, the submission flow and the review
criteria will all appear in this directory. Watch this repository to be
notified.
