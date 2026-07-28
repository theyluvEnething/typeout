# Contributing

typeout's source is not public, so this repository does not take code
contributions to the application. There is still plenty that helps.

## Report a bug

[Open a bug report.](https://github.com/theyluvEnething/typeout/issues/new?template=bug_report.yml)

The one thing that makes a report actionable is **what you did, in order, before
it went wrong**. "Sometimes the text is duplicated" is very hard to act on;
"hold the hotkey, release, then immediately hold it again within a second — the
previous phrase is typed twice" is a fix.

Attach the log if the app misbehaved rather than merely looked wrong:

- Windows — `%APPDATA%\typeout\logs\main.log`
- macOS — `~/Library/Logs/typeout/main.log`

Read it first and redact anything you would not want public. Logs record what
typeout did rather than what you dictated, but check rather than trust that
sentence.

## Request a feature

[Open a feature request.](https://github.com/theyluvEnething/typeout/issues/new?template=feature_request.yml)

Describe the problem before the solution. "I need X" narrows the answer to X;
"I keep having to do Y by hand" often has a better answer than the one you had
in mind.

## Improve the documentation

Everything under `docs/` accepts pull requests. Corrections, clarifications and
better troubleshooting steps are all welcome, and small ones need no discussion
first.

## Build a plugin

Not open yet. See [docs/plugins/](docs/plugins/) for what is planned and how to
influence the interface before it is fixed.
