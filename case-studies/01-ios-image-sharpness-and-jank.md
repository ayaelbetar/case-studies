# Blurry images and jank on iOS only

**Area:** performance, rendering, root-cause analysis
**Platforms:** iOS (iPhone and iPad), Android as the reference
**Status:** confirmed on real devices through TestFlight; the review follow-ups are next

## The problem

The app opens with an animated welcome: a light bursts into a wall of ~120 book covers that fly out, grow and settle while the camera zooms in.

On Android it looked right. On iOS, on both iPhone and iPad:

- The covers started sharp and turned **blurry** as they grew.
- The animation **froze** for about a second right when the burst started.

It was reported as high priority, because it is the first screen a new parent sees.

## Finding the root cause

"Blurry" and "slow" are opinions, so first I made them measurable:

- **Video analysis.** I recorded the screen on a real iPhone and analysed it frame by frame with ffmpeg and OpenCV: repeated frames in each 0.5 s window, and the longest freeze. That turned "it feels slow" into numbers I could compare between builds (for example, a ~0.5 s and a ~0.4 s freeze at the start of the burst).
- **Crop comparison** of the same cover across frames, to see exactly when it turned soft.
- **Code comparison, iOS against Android.** Android was fine, so I compared what each platform does with the same code instead of guessing.

What I found:

- Each cover was its own native view with an image, a shadow and 3D transforms.
- **iOS** draws a view's layer once, then **stretches that bitmap** when a transform scales it up. A cover drawn small and then grown comes out blurry.
- **Android** redraws the view at its new size, so it stays sharp.
- When the burst starts, iOS has to prepare ~120 layers and their shadows in the same frame, which caused the freeze.

## What we tried

Every attempt went to a real device through TestFlight before we judged it.

| Build | What it tried | Result on device |
|---|---|---|
| 1 | Lay the covers out at their final zoomed size | iPhone still blurry; iPad better, still soft in landscape |
| 2 | Remove the cover shadows | Freeze still there |
| 3 | Pause the animated sky behind the wall, warm the next graphic before the tap | ~1 s freeze, large covers soft |
| 4 | Mount everything before the tap, decode images at full size, no downscaling | Freeze and blur both still there |
| 5 | **Draw the whole wall in one Skia canvas** | Cards empty (an image-loading bug, see below) |
| 6 | Skia + fixed loading | **Sharp and smooth** |

The lighter fixes treated symptoms. The cause was the view-per-cover model itself.

## The fix

The wall became **one React Native Skia canvas** instead of ~120 views:

- Skia redraws every cover each frame at the size it is shown, the way Android already did, so nothing gets stretched.
- Images are sampled with mipmaps, so a cover stays sharp whether it is small in the distance or large after the zoom.
- No per-cover views or layers means nothing heavy to prepare when the burst starts.
- The motion, timing, zoom and shadows stayed the same: the user sees the same design, just sharp and smooth.

The first Skia build showed **empty cards**. My loader waited for *all* images before showing *any*, so one slow image held back the wall. I changed it to show each cover as soon as its image loads.

## Code review

A reviewer suggested shipping only the small first fix and moving Skia to a separate change. I answered with a table like the one above: every build number, what it tried, and the result on a real device. It showed the small fix alone did not solve the problem on iPhone.

The reviewer also raised valid concerns about memory use and duplicate downloads, which went on the follow-up list.

## What I learned

- Make a vague complaint measurable before you touch the code.
- When one platform works and the other doesn't, the difference between them is the best clue.
- Test every attempt on a real device. Simulators hid both problems.
- Evidence (build numbers, frame timing) settles a review faster than arguments.
