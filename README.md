# workley — beta builds

Distribution channel for the [workley](https://workley.ai) beta. Builds only —
the product's own repository is elsewhere and stays private.

## What's here

`Workley-0.1.0-beta.2.dmg` — macOS 14+, Apple Silicon.

Verify what you downloaded before you run it:

```
shasum -a 256 Workley-0.1.0-beta.2.dmg
1af5caf4ce9db41c50454c57d02e09324871af6c0cd8656cfdb8cc8f70df805e
```

## Two things to know before installing

**It is not signed by Apple.** The machine that built it signed it. macOS will
refuse the first launch — right-click the app and choose Open. A Developer ID
build is coming.

**It needs screenpipe already installed.** This build cannot install its
capture engine for itself, so on a machine without screenpipe, Workley runs and
observes nothing. Owned capture is the next milestone and removes this entirely.

## What it does

Watches how you work, finds what you repeat, counts the hours it costs you, and
proposes the automation. Everything stays on your machine — no cloud, no
account, no network calls.
