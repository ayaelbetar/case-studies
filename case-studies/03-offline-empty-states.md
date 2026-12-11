# Empty cards when the device is offline

**Area:** offline behaviour, caching, resilience
**Platforms:** found on iOS, checked against Android
**Status:** fix confirmed on a real iPad; review follow-ups planned

## The problem

While testing the new image wall from [case study 1](01-ios-image-sharpness-and-jank.md), I turned on airplane mode and opened the app again. On iOS the wall showed **only empty cards**. Android looked fine.

## Finding the root cause

- The app remembers the list of cover URLs from its last session (a cached query), so offline it still knows *which* images to show.
- The old view-based wall loaded images through an image library with a **disk cache**, so the covers were already on the device.
- The new Skia wall loaded each image **straight from the network**. With no connection every request failed, and every card stayed empty.
- Android looked fine only because that test build still had the old wall. While checking the library's native code, I also found that on Android a failed request **never answers at all**, neither success nor error. So the same bug would have reached Android too, just in a quieter form.

## The fix

Each cover now tries three sources in order:

1. **The image library's disk cache** (the covers are pre-downloaded there while the user is on the previous screen, and offline it is all there is).
2. **The network**, if the cache doesn't have it.
3. **A bundled cover** that ships with the app, if both fail, so no card is ever empty.

I added unit tests for each path: cache hit, unreadable cache file falling back to the network, offline falling back to a bundled cover, and nothing shown after the screen has closed.

Then I made a new iOS build and tested it on a real iPad.

## Follow-ups from code review

The reviewer found two real problems in the loader, and I agreed with both:

- On a fresh install, a cover could be **downloaded twice**: once by the image library and once by Skia.
- Keeping every image decoded at full size used **more memory** than needed while the user moves on to sign-up.

The planned fix is to make the image library the only downloader, decode each image at the size it is shown, and release the images when the screen is covered.

## What I learned

- Test new features offline. "It works on Wi-Fi" is only half the test.
- When two platforms behave differently, check the library's native code too, not only your own.
- A good default (a bundled image) beats an empty state the user can't do anything about.
