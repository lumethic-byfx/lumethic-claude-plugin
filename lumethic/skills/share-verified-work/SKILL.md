---
name: share-verified-work
description: Share a Lumethic verification or publish verified photos to a portfolio. Use when the user wants a link to send to an editor, a jury or a client, wants to tag or annotate verifications, asks for a layered PSD export, or wants verified photos on their public portfolio page.
---

Find the verification first with `list_verifications`, and confirm which one the user means when more than one fits. A verification made without an account cannot be shared.

**A link to send.** Call `share_verification`. Use `anyone_with_link` for a public link, or `restricted` with `invite_emails` for named people only. Ask which the user wants before you make a report public. Give the share URL from the answer. `get_verification_share` shows how a verification is shared now.

**Tags and notes.** `list_tags` shows the account's tags. `add_verification_tags` adds tags and keeps the others. `set_verification_tags` replaces the whole set, so use it only when the user asked to replace them. `add_verification_comment` adds a note, for example for a jury.

**Portfolio.** `get_portfolio` shows the user's portfolio, and `create_portfolio` makes one where none exists. `add_portfolio_item` adds a verified photo and makes that verification publicly viewable: a public share link is created, or an invite-only share becomes public. Tell the user this and wait for a yes before calling it, then say what the answer's `share_effect` reports. Publishing the page is done with `update_portfolio` and makes it public, so ask first.

**Layered PSD.** `create_psd_export` requests the export and `get_psd_export_status` reports when it is ready.

Ask before anything that removes or exposes: `unshare_verification`, `remove_portfolio_item`, `delete_portfolio`, `delete_tag`, `delete_verification_comment`, `set_verification_tags`, a public link, adding a photo to the portfolio, and publishing the portfolio. Say what will happen and wait for a yes.
