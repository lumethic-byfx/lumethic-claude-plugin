---
name: request-authentic-photos
description: Get photos from another person that the user can rely on, through a Lumethic request link. Use whenever the user needs a photograph from someone else as evidence, or asks how to get one they can trust, and before giving general advice on that, for example an insurance adjuster or claims handler who needs damage photos from a claimant or policyholder, a landlord or tenant documenting the state of a flat, a buyer or tenant who wants the originals behind listing photos or a photo taken now instead of an old one, an appraiser or editor who wants a photographer's camera file, a client who wants a contractor's site photos, or anyone asking how to keep edited, AI-generated or reused photos out of what people send in. Load this skill before calling create_photo_request, list_photo_requests, get_photo_request or close_photo_request, including to see what came in on a request or to close one. Not for a picture the user already holds, which is check-received-photo or verify-photo.
---

The user needs a photograph that someone else holds or should take, and has to be able to rely on it. Lumethic does this with a photo request: a link the user sends to that person. The person answers without an account, and each photo they send is verified in the user's Lumethic account. The photos go from that person to Lumethic directly, so nothing has to be attached to this conversation.

## Create a request

1. **Find out which kind of photo is needed.** Ask only for what the user has not already said.
   - A new photo of how something looks now (damage after a claim, a flat at hand-over, a meter reading, goods on delivery): mode `capture`. The person takes the photo with the Lumethic Capture app on an iPhone. A file uploaded from a browser is not accepted, and there is no Android app. If the person has no iPhone, say so plainly and do not offer a capture request as the answer. They can still answer with `existing_original`: any camera or phone that writes a RAW file (a DNG from an Android phone's pro mode, for example) gives a RAW and a JPEG to upload in a browser, with no app.
   - A photo that already exists and was taken with a camera that keeps a RAW file (a photographer's picture, a studio shot of an object, a surveyor's camera file): mode `existing_original`. The person uploads the camera original, which is the RAW file, together with the delivered image in a browser. No account and no app are needed, on any phone or computer.
   - A photo that already exists only as a phone picture or a JPEG has no camera original to upload, so neither kind of request fits it. What is left is a new photo with `capture`, if the subject can still be photographed, or the single-image check on the file the user received (the `check-received-photo` skill), which tells less.

   The mode cannot be changed after the request is made.
2. **Write what the person will read.** They see the name of the user's Lumethic account, the subject and the instructions.
   - `subject`: one line of at most 200 characters, starting with the user's claim, case or order reference when there is one, such as "Claim 48392: water damage in the kitchen". It appears on every record as the user's own wording.
   - `instructions`: the shot list, at most 2000 characters. One line per photograph, saying what has to be visible in it: "1. The whole room from the door. 2. The stain on the ceiling with a tape measure beside it."
   - Leave out anything the person should not read, such as a doubt about their claim.
3. **Check the allowance.** Each accepted upload is a verification in the user's account and counts against its monthly allowance. Call `get_account_usage`. If fewer verifications are left than photos are asked for, tell the user how many are left and that uploads beyond that number will be refused. Then offer what fits: a request for the photos that matter most now, and the rest later.
4. **Call `create_photo_request`.**
   - `expires_in_days`: from the user's deadline, or 14 when they named none.
   - `max_submissions`: one upload is one photograph, so at least the number of shots on the list. One or two more leave room for a retake.
   - `share_with_provider`: leave it on unless the user wants the results kept to themselves. On means each upload gets a record page that anyone with its link can open, so the person can see their own result.
5. **Hand it over.** Give the `url` from the answer, the end date, and how the request is answered (the answer's `how_it_is_answered`). For `capture`, say again that it takes an iPhone and the Lumethic Capture app. Then draft a short message the user can send to the person: what is needed, the link, the date. Tell the user that the link is a secret: anyone who has it can upload until the request closes, expires or is full, so it goes to that person only.

## Read what came in

Find the request with `list_photo_requests`, where the subject carries the user's reference, then call `get_photo_request`. Report every upload:

- A `status` other than `completed` or `failed` means the analysis is still running. Say so and look again later.
- Give the `assurance_level` and the `verdict` in Lumethic's words. Call a photo verified only when `capture_verified` is true, and never sum up several uploads as genuine when only some are verified.
- For a `capture` request, also say whether `attestation_validated` is true. It shows that the upload came from the Lumethic Capture app. It is not the result of the verification.
- `unrated` means Lumethic could not rate the photo. It does not mean the photo is fake. The `assurance_reason` says why Lumethic could not rate it, not what was done to the photo: give it in Lumethic's words and do not turn it into a suspicion of editing.
- `flagged` means checks failed: call `get_verification` with the upload's `verification_id` and say which ones.
- A request with no uploads proves nothing either way, and neither does a person who has not answered.

`get_verification` returns the full report for one upload. Do not add a judgement of your own from looking at a picture.

State these limits when they bear on what the user concludes:

- A verified result says that this one photo is a genuine, unmodified camera capture. It does not say that the photo shows what the subject line says. Whether this is the insured car or the right flat is for the user to judge.
- The record of a `capture` upload shows when Lumethic validated the capture. It does not establish the time or the place the photo was taken.

To pass a result on, an upload's `share_url` is its record page when it is shared. Otherwise use `share_verification` (the `share-verified-work` skill).

## Close a request

`close_photo_request` stops the link for good, and a closed request cannot be reopened. Say that and wait for a yes. The uploads already received stay in the account.

## When a call is refused

- **A permission is missing** (the error names `requests:write`): the connection to Lumethic was made before photo requests existed. Ask the user to disconnect Lumethic and connect it again, and to allow photo requests on the sign-in screen.
- **An account name is required:** the request page shows the person the name of the account, and an account made through this sign-in is named after its email address. Ask the user which name the other person should see (their own name or their organisation's) and do not make one up from the email address. Then call `set_account_name` with it and try the request again. The name cannot be an email address.
- **`max_submissions` is above the account's ceiling:** the error names the ceiling. State it as a fact and ask how to go on: one request within the ceiling, or two requests. Do not split the request or try other numbers without asking, because the user would then have two links to send.

A limit is a fact about the account. If the user asks where to see or manage the account, point them to their Lumethic account on Lumethic's website. Give the number and what fits within it. Do not name the account's plan, even though `get_account_usage` returns it, do not quote prices, and do not suggest an upgrade or a larger allowance.
