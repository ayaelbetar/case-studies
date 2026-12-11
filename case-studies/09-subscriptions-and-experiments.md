# Subscriptions: annual plan and free-trial experiment

**Area:** in-app purchases, A/B testing
**Tools:** React Native, App Store and Google Play billing, Firebase Remote Config and A/B Testing, Ruby on Rails

## 1. Launching the annual plan

The app had a monthly subscription only. I brought the approved annual plan work into a release branch as **one clean commit**:

- **Scope audited:** only the annual-related files, with no unrelated edits or CI changes.
- **Kept what already worked:** the parental gate before Subscribe and Restore, and monthly-only behaviour where the annual plan isn't offered.
- **Merge conflicts resolved, and stale test fixtures updated.**
- **Full gate passed** before review: more than 1,700 unit and component tests, typecheck, lint, import-cycle check and preview checks.

## 2. Free-trial length experiment (7 / 3 / 0 days)

Product wanted to know how the trial length affects subscriptions.

- **One Remote Config parameter sets only the trial length** for each group. The paywall design and visible plans stay controlled by a separate parameter, so the two experiments don't interfere.
- **Separate store products per group** on both stores, because the trial length is part of the store product.
- **The offer is decided once per paywall open,** from the first store catalog that arrives, and held, so it never changes while the user is looking at it.
- **Safe fallback:** if the store returns an error, an unusable offer, or nothing within 10 seconds, the paywall falls back to today's products. A user is never left without a way to subscribe.
- **New analytics event** records which trial length was assigned, which was actually offered, and which the user picked.
- **No change outside the experiment:** users outside it, and older app versions, keep today's behaviour.

## 3. Force-paywall experiment (built, in review)

An experiment where new users in one group must subscribe before reaching Home:

- no close button and no "later" link
- back gestures blocked
- a relaunch goes straight back to the paywall
- deep links ignored while locked, except gift redemption

Decided once at registration, so flipping the experiment later never changes an existing account. Off by default.

## What I learned

- Billing changes need the clearest possible scope, so reviewers can trust them.
- Every experiment needs a safe fallback. A store hiccup must not cost a sale.
