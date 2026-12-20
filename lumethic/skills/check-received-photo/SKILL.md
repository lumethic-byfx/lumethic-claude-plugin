---
name: check-received-photo
description: Check a picture that someone else sent the user, or that the user found or downloaded, when the user does not have the camera original. Use whenever the user asks whether such an image is real, edited, AI-generated or taken from somewhere else, or whether it carries C2PA Content Credentials, for example a claimant's damage photo, a tenant's or landlord's picture, a seller's listing photo, a contractor's proof of work, or a picture from a message, a news site or social media. Still images only, not video or audio. Load this skill before calling verify_content_credentials on a picture the user did not take. It says what the single-image check can and cannot tell, and offers to ask the sender for an original that can be verified. Not for the user's own photo, which is verify-photo.
---

The user holds a picture they did not take and wants to know whether to believe it. They have the delivered file only, so the strong check, which compares the camera RAW file with the JPEG, is out of reach. With one file Lumethic can read its Content Credentials and screen it for traces of editing. Often that cannot settle the question, and the honest answer then is to ask the sender for an original.

Use Lumethic only for a question about authenticity, manipulation, AI generation or where a picture comes from. Do not call a tool for anything else about the picture. Lumethic handles still images only.

1. **Run the single-image check.** Call `verify_content_credentials` with the attachment as `image_file`. It needs no RAW file and does not count against the account's monthly allowance. If the user turns out to have the camera RAW file as well, use `verify_photo` instead (the `verify-photo` skill).
2. **Wait for the analysis.** The call returns a verification id at once. Call `get_verification` with it until `status` is `completed` or `failed`. Each call waits up to 40 seconds, and the analysis takes from about a minute to ten minutes or more. Tell the user you are waiting.
3. **Report what Lumethic found, in its terms.** Give the verdict first, then the findings, then what was not covered.
   - `provenance_verified`: the picture carries Content Credentials signed by a trusted camera or device. This is provenance. It is not the forensic check of the capture.
   - `ai_declared`: signed Content Credentials or a watermark mark the picture as AI-generated.
   - `self_declared_ai`: the file's own metadata says it was generated, with no verified signer behind that statement.
   - `modified_after_signing`: the picture carries Content Credentials whose signature is invalid or no longer matches the picture.
   - `unrated`: Lumethic could not rate the picture. Most photos carry no Content Credentials, so this is the usual result for a picture sent by phone or by mail. It does not mean the picture is fake, and it does not mean it is genuine. Say both halves to the user in so many words, because someone deciding on a claim or a deposit will otherwise read "unrated" as "suspicious".

   The screens for traces of editing are advisory. Report what they noted as hints, never as proof of manipulation.
4. **Do not fill the gap yourself.** Give no verdict of your own from looking at the picture, and do not turn "nothing found" into "looks genuine".
5. **Offer the way to a result the user can rely on.** Whenever the result is `unrated`, or the user has to act on the picture (a claim, a deposit, a purchase), end by offering to ask the sender for it properly with a photo request: the sender uploads the camera original, or takes the photo again with the Lumethic Capture app. That is the `request-authentic-photos` skill, which starts with `create_photo_request`. A sender who declines has proved nothing either way.

Several pictures are checked one at a time, and each has its own result. This check is not a screen for a stack of received photos: never sum up a run of `unrated` results as "all clear".

If the attachment did not reach Lumethic, say so and ask the user to attach it again. Do not describe the picture in place of a result.
