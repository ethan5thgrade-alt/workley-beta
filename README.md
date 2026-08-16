# workley — beta builds

Distribution channel for the [workley](https://workley.ai) beta. Builds only —
the product's own repository is elsewhere and stays private.

## What's here

`Workley-0.1.0-beta.3.dmg` — macOS 14+, Apple Silicon. Same app as beta.2 with
a valid code-signature seal; beta.2 was uninstallable on any Mac (broken
resource seal → macOS's "damaged" refusal, which has no user-side bypass) and
should not be used.

Verify what you downloaded before you run it:

```
shasum -a 256 Workley-0.1.0-beta.3.dmg
3bb71c3a44c146b6da77087a2463f650efca774f153949f1d2d85c8d0ee1e8b9
```

## Two things to know before installing

**It is not signed by Apple.** The machine that built it signed it. macOS will
refuse the first launch — clear it in System Settings → Privacy & Security →
**Open Anyway**. On macOS 15 and later, right-click → Open no longer works for
this. A Developer ID build is coming.

**It needs screenpipe already installed.** This build cannot install its
capture engine for itself, so on a machine without screenpipe, Workley runs and
observes nothing. Owned capture is the next milestone and removes this entirely.

## What it does

Watches how you work, finds what you repeat, counts the hours it costs you, and
proposes the automation. Everything stays on your machine — no cloud, no
account, no telemetry. The full story, the walkthrough, and the download gate
are at [workley.ai](https://workley.ai).
