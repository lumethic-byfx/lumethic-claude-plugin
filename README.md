# Lumethic for Claude

[Lumethic](https://www.lumethic.com) checks whether a photo is a real, unmodified camera capture. This repository holds the Lumethic plugin for Claude: four skills that tell Claude how to request photos from other people, check what it receives, verify your own photos and share the result, and the reference to Lumethic's connector.

## What you can ask Claude

- **Get a photo you can rely on from someone else.** Tell Claude what you need and from whom: damage photos from a claimant, the original from a seller or a photographer, the state of a flat at hand-over. Claude creates a request link with instructions. The other person needs no Lumethic account: they take a new photo with the Lumethic Capture app on an iPhone, or upload the camera's RAW file and the JPEG in a browser. You ask Claude what came in and get each photo's result in Lumethic's words.
- **Is this picture someone sent me real?** Attach the image. Lumethic reads its Content Credentials (C2PA) and runs advisory forensic screens. It tells you what it could and could not establish, and offers to ask the sender for the original.
- **Is my own photo genuine?** Attach the camera RAW file and the JPEG export of the same shot. Lumethic compares the two with independent forensic checks and returns a verdict with per-check findings.
- **Send the result to someone.** Ask for a link to the report for an editor, an adjuster or a client, file verifications under a claim or case number with tags and notes, or add a verified photo to your public portfolio page.

Claude asks before it closes a request, makes anything public or removes anything. Lumethic checks that a photo is an unmodified camera capture. It does not check that the photo shows what was asked for: that judgement stays with you.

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
