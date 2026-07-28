# Troubleshooting

## Nothing is typed when I release the hotkey

Check, in order:

1. **Is the pill showing a level meter while you hold the key?** No meter means
   the audio device is not being captured — pick a different input in Settings.
2. **Did the field still have focus?** typeout types into whatever is focused at
   the moment the text is ready. Clicking away in between sends it elsewhere.
3. **Is another copy running?** Only one instance can hold the hotkey. The tray
   is the place to check.
4. **Is the target an elevated window?** A normal-privilege application cannot
   send keystrokes to a window running as administrator. That is an
   operating-system rule, not a typeout limitation.

## The same phrase is typed twice

Almost always two running copies, from before that was prevented. Quit both from
the tray and start typeout once. If it recurs on a current version, that is a bug
worth reporting with the exact key timing.

## Dictation feels slow

Time is dominated by the round trip rather than by your machine, so a slow or
distant connection shows up directly as latency. Post-processing profiles add a
second pass — Notes is the cheapest, and turning post-processing off entirely is
the fastest possible path.

## The text comes back in the wrong language

Set the language on the profile rather than relying on detection. A profile
pinned to a language keeps both the transcript and any formatting in it.

## macOS says the app cannot be opened

Right-click the app and choose *Open* once. If macOS reports that the developer
cannot be verified, on a build downloaded from the releases page here, do not
bypass it — report it, because official builds are signed and notarised.

## Where the logs are

- Windows — `%APPDATA%\typeout\logs\main.log`
- macOS — `~/Library/Logs/typeout/main.log`

## Where settings and transcripts live

- Windows — `%APPDATA%\typeout`
- macOS — `~/Library/Application Support/typeout`

Deleting that folder resets typeout completely, transcript history included.
There is no undo.
