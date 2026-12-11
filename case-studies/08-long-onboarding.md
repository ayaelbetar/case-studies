# A new onboarding for new parents

**Area:** product flow, data integrity, API design, large-change delivery
**Tools:** React Native, TypeScript, Ruby on Rails, PostgreSQL, Firebase Remote Config

## The goal

Replace the old intro slides with a guided onboarding for new parents:

- an animated welcome
- the child's profile (name, age, avatar)
- the child's interests
- a weekly reading goal
- a sample of the weekly report

All behind a feature flag, and only for users who just registered.

## Delivering a large change

The first version was one large merge request, too big to review well. I split it into **five stacked parts**, each reviewable alone and merged in order:

1. Shared form rules (avatars, age options) moved out of an existing screen, plus a new «13+» age option.
2. The onboarding theme and shared UI parts.
3. The logic only, with no screens: flow, saved progress, profile sync, interests, the gate and the flag.
4. The screens.
5. The sample report and turning it on.

Together the parts equal the original, except for the fixes the review asked for.

## The hard part: never lose or duplicate a child

The onboarding creates the child profiles on the server while the parent is still filling in the flow. If the app is killed or the network drops at the wrong moment, a retry could create the **same child twice**.

**In the app:**
- Progress is saved on the device and read tolerantly, so older saved shapes still load after an update.
- Each create is recorded, together with what was sent, **before** it goes out.
- On resume, a pending create is first looked up in the server's profile list before it is sent again.
- Every create carries a **deterministic idempotency key**: a hash of the draft and what is being sent. The same child sent again gives the same key, across retries and app restarts, and nothing new has to be stored on the phone.

**On the server:**
- The create endpoint accepts an optional `Idempotency-Key` header. If the account already has a profile made with that key, it returns that profile instead of creating a new one.
- A **unique partial index** on (account, key) settles two requests that arrive at the same moment.
- Keys are scoped per account, and a deleted profile frees its key.
- With no header, the endpoint behaves exactly as before, so app versions already in stores are unaffected and the two sides can ship in any order.

## Smaller decisions that mattered

- **Weekly reading goal:** a new optional field on profiles, validated to 1–7 times a week. The app keeps its friendly ranges ("1-2", "3-4", …) and sends the lowest number of the range.
- **Interests on the right profile:** I checked production data with a test account and found the picks saved on the child's profile, while Home reads interests from the account's default profile. So they never reached Home. A small fix moved the save to the default profile (see [case study 6](06-data-debugging-personalisation.md)).
- **Only new users:** the flow is decided once, right after registration on that device. If the flag is off at that moment, the account keeps the old flow and is never asked again.
- **Database changes** used short lock timeouts and concurrent indexes, so deploys didn't block a busy table.

## What I learned

- Split a big feature into parts small enough to review properly.
- When retries can create data, make the server idempotent. The client alone can't fully prevent duplicates.
- Design API changes so old app versions keep working without them.
- Check real data after launch, not just the UI.
