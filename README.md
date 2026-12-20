# Lumethic for Claude

[Lumethic](https://www.lumethic.com) checks whether a photo is a real, unmodified camera capture. This repository holds the Lumethic plugin for Claude: skills that tell Claude how to run a check and what to do with the result, and the reference to Lumethic's connector.

## What you can ask Claude

- **Is this photo genuine?** Attach the camera RAW file and the JPEG export of the same shot. Lumethic compares the two with independent forensic checks and returns a verdict with per-check findings.
- **Does this image carry Content Credentials?** Attach a single JPEG or PNG. Lumethic reads its C2PA Content Credentials and runs advisory screens. No RAW file is needed.
- **Send the result to someone.** Ask for a link to the report for an editor, a jury or a client, tag and annotate a verification, or add a verified photo to your public portfolio page.

Claude asks before it makes anything public or removes anything.

## Install

**Claude on the web or the desktop app.** Plugins > Add > Add marketplace, and enter `lumethic-byfx/lumethic-claude-plugin`.

**Claude Code.**

```
/plugin install lumethic --marketplace lumethic-byfx/lumethic-claude-plugin
```

The first time Claude uses Lumethic, a Lumethic sign-in screen opens. Enter your email and the six-digit code Lumethic sends, and choose what Claude may do. A new address gets an account on first sign-in.

## Data

The plugin connects to Lumethic at `api.lumethic.com` and stores nothing itself. The photos you ask Claude to verify are sent to Lumethic for analysis. A report becomes visible to others only when you ask for it to be shared or published. See the [privacy policy](https://www.lumethic.com/en/privacy-policy) and the [terms](https://www.lumethic.com/en/terms-and-conditions).

## What is in this repository

| Path | What it is |
|---|---|
| `lumethic/` | The plugin: manifest, skills, connector reference and icon |
| `.claude-plugin/marketplace.json` | Lets Claude add this repository as a marketplace |

The plugin is written alongside the Lumethic service and copied here for each release, so a change made directly in `lumethic/` is overwritten by the next one. To report a problem or suggest a change, please open an issue.

## More

- [Lumethic for Claude and ChatGPT](https://www.lumethic.com/en/mcp): the connector, its tools and how to connect other clients.

## Licence

MIT, see [LICENSE](LICENSE). The licence covers the files in this repository, not the Lumethic service.
