# How updates work

typeout keeps itself current. In normal operation you will never see an update
prompt.

## Normal operation

1. The app checks for a new version shortly after launch, and every few hours
   while it runs.
2. If one exists it downloads in the background. Only the parts that changed are
   transferred, so a typical update moves a few megabytes rather than the whole
   installer.
3. The downloaded update is **applied when you next quit typeout**. Nothing
   restarts underneath you and nothing interrupts a dictation.

If you want it sooner, Settings shows when an update is staged and offers to
restart. That is an offer, never a demand.

## When typeout asks

The app only interrupts you when it genuinely cannot update itself.

**"typeout needs permission to update."** The app was installed somewhere only
an administrator can write to — usually `C:\Program Files`, because that path
was chosen during installation. Silent updates cannot write there. Either let it
relaunch with administrator rights, or download the installer and run it
yourself. Installing to the default per-user location avoids this permanently.

**"This copy of typeout could not be verified."** On macOS an update is applied
only if its signature matches the installed app. A mismatch means the copy on
disk was modified, or did not come from an official release. Reinstall from the
[releases page](https://github.com/theyluvEnething/typeout/releases/latest).

**Nothing at all, on a metered or offline connection.** Failed checks are silent
by design and retried later. typeout will not nag you about a network it cannot
reach.

## Turning it off

Settings → Updates → *Install updates automatically*.

With it off, typeout still tells you when a version exists but never downloads
anything. Old clients can stop working when the hosted service changes, so this
is a "not right now" switch rather than a "never" one.

## Where updates come from

Only from releases published in this repository, over HTTPS, verified against
the checksum in the release metadata before anything is applied.
