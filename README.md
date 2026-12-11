# Aya Elbetar: Technical Product Engineer

Case studies from my work on a **children's reading app**: a React Native app for iOS and Android (Arabic first, RTL) with a Ruby on Rails backend.

Each case study covers the user problem, how I found the root cause, what was tried, the fix and its status, and what I learned. They contain no proprietary code, internal links, user data or business figures. Small code snippets are generic examples I wrote for this page.

## What I do

I work between product, engineering and QA:

- Turn a vague bug report ("it looks blurry", "it feels slow") into a measurable problem.
- Find the root cause in the code before choosing a fix.
- Keep fixes as small as the problem allows, with tests that guard them.
- Run QA builds, test on real devices, and give evidence (videos, frame timing, build numbers) to the team.
- Answer code reviews with data, not opinions.
- Split large features into small changes that can be reviewed and rolled back on their own, and write down the release order.

## Case studies

| # | Case study | Area |
|---|---|---|
| 1 | [Blurry images and jank on iOS only](case-studies/01-ios-image-sharpness-and-jank.md) | Performance, rendering, root-cause analysis |
| 2 | [Arabic diacritics cut off at the top of text](case-studies/02-arabic-diacritics-clipping.md) | i18n, RTL, typography |
| 3 | [Empty cards when the device is offline](case-studies/03-offline-empty-states.md) | Offline, caching, resilience |
| 4 | [Splitting one feature flag into two](case-studies/04-remote-config-feature-flags.md) | Feature flags, A/B testing, rollout |
| 5 | [Keeping QA builds moving](case-studies/05-release-pipeline-triage.md) | CI/CD, TestFlight, release |
| 6 | ["My choices don't show on Home"](case-studies/06-data-debugging-personalisation.md) | Data debugging, SQL, personalisation |
| 7 | [Weekly Parent Report, end to end](case-studies/07-weekly-parent-report.md) | Full-stack feature, notifications, email, experiments |
| 8 | [A new onboarding for new parents](case-studies/08-long-onboarding.md) | Product flow, idempotent APIs, large-change delivery |
| 9 | [Subscriptions: annual plan and trial experiment](case-studies/09-subscriptions-and-experiments.md) | In-app purchases, A/B testing |
| 10 | [iPad app frozen and killed after rotating](case-studies/10-ipad-rotation-deadlock.md) | Native iOS debugging, concurrency |
| 11 | [Quality practices on the project](case-studies/11-quality-practices.md) | Flaky tests, performance budgets, accessibility, E2E proof, AI review |

## Tools

React Native, TypeScript, React Native Skia, Reanimated, Ruby on Rails, PostgreSQL, RSpec, App Store and Google Play billing, Firebase Remote Config and A/B Testing, CircleCI, GitLab CI, Fastlane, TestFlight, Firebase App Distribution, Jest, ESLint, Metabase (SQL), Jira, patch-package, iOS crash logs, Maestro (E2E), ffmpeg and OpenCV for video analysis.
