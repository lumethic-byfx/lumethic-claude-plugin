# Lumethic

Lumethic tells you whether a photo is a real, unmodified camera capture, and gets you such a photo from someone else when you need one.

## Use it

**Ask someone for a photo you can rely on.** Tell Claude what you need and from whom: damage photos from a claimant, the original from a seller or a photographer, the state of a flat at hand-over. Claude writes the request and gives you a link to send. The other person answers without an account, by uploading the camera original or by taking the photo with the Lumethic Capture app on an iPhone. Each photo is verified in your account, and Claude reads you the results.

**Check a picture you received.** Attach a JPEG or PNG and ask whether it is genuine. Lumethic reads its C2PA Content Credentials and screens it for traces of editing. Claude tells you what that check can and cannot establish.

**Prove your own photo.** Attach the RAW file and the JPEG export of the same shot. Lumethic compares the two with independent forensic checks and returns a verdict with per-check findings.

**Pass the result on.** Ask for a link to the record for a claims handler, an editor or a client, file verifications under a case number with tags and notes, or add a verified photo to your public portfolio page.

The skills in this plugin tell Claude which of these fits, how to wait for the analysis, and when to ask you before making anything public or final.

## Data

The plugin connects to Lumethic at api.lumethic.com and stores nothing itself. The photos you ask Claude to verify are sent to Lumethic for analysis. Photos sent in through a request link go from the sender to Lumethic directly. The person who opens a request link sees the name of your Lumethic account and what you asked for. A record becomes visible to others only when you ask for it to be shared or published, or when a request is set to show each sender their own result.

## Connect

The first connection opens a Lumethic sign-in screen. Enter your email and the six-digit code Lumethic sends, and choose what Claude may do. A new address gets an account on first sign-in.

## Install

In Claude on the web or the desktop app, add the plugin from the directory, or add this repository as a marketplace: Plugins > Add > Add marketplace, `lumethic-byfx/lumethic-claude-plugin`.

In Claude Code:

```
/plugin install lumethic --marketplace lumethic-byfx/lumethic-claude-plugin
```
