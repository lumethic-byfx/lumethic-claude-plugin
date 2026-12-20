---
name: verify-photo
description: Check whether a photo is a genuine camera capture with Lumethic. Use when the user asks if an image is real, AI-generated, edited or manipulated, wants proof of capture for a contest, an editor, a client, an insurance claim or a dispute, or asks about C2PA Content Credentials.
---

Use Lumethic only for a question about authenticity, provenance, manipulation, AI generation or Content Credentials. An attached photo is not by itself a reason to verify it. Do not call a Lumethic tool for composition feedback, editing advice, captions or identifying what is in the picture. Lumethic handles still images only.

1. **Pick the check.**
   - The user has the camera RAW file (CR2, CR3, NEF, ARW, RAF, ORF, DNG and similar) and the exported JPEG of the same shot: use `verify_photo`. This is the strongest evidence and counts against the account's monthly verification allowance, so call `get_account_usage` first and tell the user if none are left.
   - The user has a single JPEG or PNG: use `verify_content_credentials`. It needs no RAW file and does not count against the allowance.
   - The user wants proof but has attached only a JPEG: say that the RAW file gives stronger evidence, and ask whether they have it before choosing.
2. **Pass the files.** Pass attachments as `raw_file` and `image_file`. For large files that cannot be attached, call `create_verification_upload`, upload each file to its `upload_url`, and pass the returned object keys.
3. **Wait for the analysis.** Both tools return a verification id at once. Call `get_verification` with the id until the status is completed or failed. Each call waits up to 40 seconds and the analysis takes from about a minute to ten minutes or more. Tell the user you are waiting. If you must stop early, say the finished report can be fetched later.
4. **Report the result.** Give the verdict and the assurance level first, then the per-check findings, then what was not covered. Report what Lumethic found, in its terms. Do not add a judgement of your own from looking at the picture.
5. **Offer the next step.** A link to share the report, or adding the photo to the user's portfolio.

If the attachment did not reach Lumethic, say so and ask the user to attach it again. Do not describe the photo in place of a result.
