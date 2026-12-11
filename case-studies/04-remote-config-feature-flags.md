# Splitting one feature flag into two

**Area:** feature flags, A/B testing, rollout
**Tools:** Firebase Remote Config, Firebase A/B Testing
**Status:** ready to merge, CI green

## The problem

The new onboarding has two parts:

1. An animated **welcome screen** that a signed-out visitor sees before signing up.
2. A **post-registration flow** that asks a new parent a few questions and sets up their children's profiles.

Product wanted to control the post-registration flow for new users from Firebase, with conditions, **without** turning the welcome screen on or off with it.

## What I found

- **In the code**, both parts read the **same** Remote Config parameter. Turning it off would also bring back the old welcome slides.
- **In the Firebase console**, the parameter **did not exist**. Every user was running on the app's built-in default (on), and nothing could be switched off from Firebase.
- The post-registration flow already shows only to users who just registered on that device, so existing users are never affected.

I also flagged a targeting limit: the welcome screen is decided **before sign-in**, so a Firebase condition based on account data (for example, subscription status) can't apply to it. Only device-level conditions work there (platform, app version, country, language, random percentage).

## The fix

- **A new parameter for the welcome screen.** On shows the animated welcome; off shows the old slides.
- **The existing parameter** now controls only the post-registration flow.
- **Both default to on**, so with no value in Firebase nothing changes for users. Product can now run each part on its own conditions, or its own A/B test.
- **Tests:** unit tests cover the default, switching off from the console, reading the A/B experiment wrapper, ignoring a malformed value, and that the two flags don't affect each other.
- **Only what's needed changed:** no changes to the flows themselves, the analytics events or the backend.

I wrote down what product has to do in Firebase after the release (add both parameters), because a flag that only exists in code can't be controlled.

## What I learned

- Check the console, not just the code. A flag missing in Firebase looks fine until you try to use it.
- One flag for two features means you can't test either one alone.
- Make defaults match today's behaviour, so the release itself changes nothing.
