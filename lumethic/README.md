# Lumethic

Lumethic checks whether a photo is a real, unmodified camera capture.

## Use it

Attach the RAW file and the JPEG export of the same shot and ask Claude whether the photo is genuine. Lumethic compares the two with independent forensic checks and returns an authenticity verdict with per-check findings. With a single JPEG or PNG, Claude can check its C2PA Content Credentials instead. Afterwards you can ask Claude for a link to send to an editor, a jury or a client, tag and annotate the verification, or add the photo to your public portfolio page.

The skills in this plugin tell Claude which check to run, how to wait for the analysis, and when to ask you before making anything public.

## Data

The plugin connects to Lumethic at api.lumethic.com and stores nothing itself. The photos you ask Claude to verify are sent to Lumethic for analysis. A report becomes visible to others only when you ask for it to be shared or published.

## Connect

The first connection opens a Lumethic sign-in screen. Enter your email and the six-digit code Lumethic sends, and choose what Claude may do. A new address gets an account on first sign-in.

## Install

In Claude on the web or the desktop app, add the plugin from the directory, or add this repository as a marketplace: Plugins > Add > Add marketplace, `lumethic-byfx/lumethic-claude-plugin`.

In Claude Code:

```
/plugin install lumethic --marketplace lumethic-byfx/lumethic-claude-plugin
```
