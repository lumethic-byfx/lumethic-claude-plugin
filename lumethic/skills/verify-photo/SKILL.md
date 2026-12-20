---
name: verify-photo
description: Prove with Lumethic that a photo the user took, or holds the camera RAW file of, is a genuine camera capture. Use whenever the user asks how to prove or show that their own photograph is real, unedited or not AI-generated, even before a file is named, for example a photographer, appraiser, adjuster or surveyor who needs proof of capture for a client, an editor, an insurer, a court or a contest jury, has a RAW file and its JPEG export to compare, or asks about the C2PA Content Credentials of their own image. Load this skill before calling verify_photo. Not for a picture someone else sent, which is check-received-photo, and not for getting a photo from another person, which is request-authentic-photos.
---

The user has a photo of their own and wants evidence that it is a real capture. The strongest evidence comes from the camera RAW file compared with the exported JPEG, so the first thing to find out is whether they have the RAW.

Use Lumethic only for a question about authenticity, provenance, manipulation, AI generation or Content Credentials. An attached photo is not by itself a reason to verify it. Do not call a Lumethic tool for composition feedback, editing advice, captions or identifying what is in the picture. Lumethic handles still images only.

A picture that someone else sent the user is checked as in the `check-received-photo` skill. A photo that another person holds or should take is asked for as in the `request-authentic-photos` skill.

1. **Pick the check.**
   - The user has the camera RAW file (CR2, CR3, NEF, ARW, RAF, ORF, DNG and similar) and the exported JPEG of the same shot: use `verify_photo`. This is the strongest evidence and counts against the account's monthly verification allowance, so call `get_account_usage` first and tell the user if none are left. State that as a fact: do not name the account's plan, quote prices or suggest an upgrade.
   - The user has a single JPEG or PNG: use `verify_content_credentials`. It needs no RAW file and does not count against the allowance.
   - The user wants proof but has attached only a JPEG: say that the RAW file gives stronger evidence, and ask whether they have it before choosing.
2. **Pass the files.** Pass attachments as `raw_file` and `image_file`. For large files that cannot be attached, call `create_verification_upload`, upload each file to its `upload_url`, and pass the returned object keys.
3. **Wait for the analysis.** Both tools return a verification id at once. Call `get_verification` with the id until `status` is `completed` or `failed`. Each call waits up to 40 seconds and the analysis takes from about a minute to ten minutes or more. Tell the user you are waiting. If you must stop early, say the finished report can be fetched later.
4. **Report the result.** Give the verdict and the assurance level first, then the per-check findings, then what was not covered. Report what Lumethic found, in its terms. `unrated` means Lumethic could not rate the photo, which is not the same as fake. Do not add a judgement of your own from looking at the picture.
5. **Offer the next step.** A link to the record to send on, or adding the photo to the user's portfolio (the `share-verified-work` skill).

If the attachment did not reach Lumethic, say so and ask the user to attach it again. Do not describe the photo in place of a result. If a large RAW file cannot be handed over from this chat (no attachment arrives and there is no way to run an upload), say so plainly and offer a request link for the user's own files: a `create_photo_request` with mode `existing_original`, which the user opens in a browser to upload the RAW and the JPEG themselves. The `request-authentic-photos` skill covers creating it.
