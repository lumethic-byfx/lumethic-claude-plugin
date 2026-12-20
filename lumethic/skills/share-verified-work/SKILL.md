---
name: share-verified-work
description: Pass on a Lumethic verification record, file it, or publish verified photos. Use whenever the user wants a link to a verification to send to a claims handler, an adjuster, a lawyer, an editor, a client or a jury, wants a verification made public or private again, wants to file verifications under a claim or case number with tags and notes, asks for a layered PSD export, or wants to put photos on their public portfolio page, take them off it, or publish it. Load this skill before calling any Lumethic tool that shares, unshares, tags, comments on, exports or publishes a verification, or changes the portfolio, because several of them make a record public or cannot be undone.
---

The user has a verification and wants someone else to see it, or wants it filed where they will find it again. Photos received through a photo request are verifications too and are handled the same way.

Find the verification first with `list_verifications`, and confirm which one the user means when more than one fits. A verification made without an account cannot be shared.

**A link to send.** Call `share_verification`. Use `anyone_with_link` for a public link, or `restricted` with `invite_emails` for named people only. Ask which the user wants before you make a record public. Give the share URL from the answer. `get_verification_share` shows how a verification is shared now.

**Tags and notes.** Tags file verifications under a claim number, a case or a job, so they can be found together later. `list_tags` shows the account's tags. `add_verification_tags` adds tags and keeps the others. `set_verification_tags` replaces the whole set, so use it only when the user asked to replace them. `add_verification_comment` adds a note, for example what the photo shows and who sent it, or a remark for a jury.

**Portfolio.** `get_portfolio` shows the user's portfolio, and `create_portfolio` makes one where none exists. `add_portfolio_item` adds a verified photo and makes that verification publicly viewable: a public share link is created, or an invite-only share becomes public. Tell the user this and wait for a yes before calling it, then say what the answer's `share_effect` reports. Publishing the page is done with `update_portfolio` and makes it public, so ask first.

**Layered PSD.** `create_psd_export` requests the export and `get_psd_export_status` reports when it is ready.

Ask before anything that removes or exposes: `unshare_verification`, `remove_portfolio_item`, `delete_portfolio`, `delete_tag`, `delete_verification_comment`, `set_verification_tags`, a public link, adding a photo to the portfolio, and publishing the portfolio. Say what will happen and wait for a yes.
