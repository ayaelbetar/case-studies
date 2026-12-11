# Arabic diacritics cut off at the top of text

**Area:** i18n, RTL, typography
**Platforms:** iOS and Android
**Status:** fix and tests ready, review passed with no blockers

## The problem

In the onboarding flow, the marks above Arabic letters (the harakat, like fatha and shadda) were **cut off at the top** of the first line of text, on both platforms. Readers of Arabic notice this at once, and it makes a children's app look careless.

The task had clear limits: fix it on **every onboarding screen**, and **change nothing outside onboarding**. No changes to the app-wide theme or shared components.

## Finding the root cause

I started from the font, not from the screens:

- The app uses an Arabic font (Baloo Bhaijaan 2, a public Google Font).
- Its metrics put the ascent at 1080 and the descent at 632 units per 1000 em. A full line therefore needs **1.712 × the font size**.
- Several onboarding styles set `lineHeight` to 1.3–1.6 × the font size. Anything below 1.712 cuts the top of the line, which is exactly where the marks sit.

So one rule explained every case. It was not a different bug on each screen.

## The fix

- I listed every onboarding screen and every Arabic text style on them.
- I raised each `lineHeight` that was below the font's real line height, and left alone the ones that only hold symbols or digits (they have no marks above them).
- Everything stayed inside the onboarding feature, so nothing changed for the rest of the app.
- I added a **unit test** that checks the main titles and subtitles against `fontSize × 1.712`, so a future style change can't quietly bring the bug back.

```ts
// Generic example: the smallest line height that keeps Arabic marks visible
// for a font whose ascent + descent = 1.712 em.
const ARABIC_LINE = 1.712;
const lineHeightFor = (fontSize: number) => Math.ceil(fontSize * ARABIC_LINE);
```

## A small product change in the same flow

Product asked for the youngest age option to read «1-2» instead of «2», with no backend change. The app already had a helper that formats age labels, so I reused it for the label only. The value sent to the server stayed the same, so no API or data migration was needed.

A reviewer then pointed out that the same age still reads «2» on another screen of the app. I raised it as a product decision instead of changing it silently.

## What I learned

- Typography bugs often come from one number (here, the font's real line height), not from each screen.
- Keep a fix inside the agreed scope, and say clearly what is left outside it.
- Guard visual fixes with a test that checks the rule, not a screenshot.
