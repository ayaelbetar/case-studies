# Quality practices on the project

**Area:** flaky tests, performance budgets, accessibility, end-to-end testing, AI-assisted review

Real fixes and practices from the project, grouped by topic.

## Flaky tests fixed

Each one failed only sometimes. The fix came from finding why it was random, not from adding retries.

**1. Time precision: Ruby against PostgreSQL**
- **Symptom:** a spec compared `updated_at` before and after a task, and failed now and then.
- **Cause:** the value before was read from the in-memory record, where Ruby keeps **nanoseconds**. The value after came from the database, which keeps only **microseconds**. Any run with a non-zero nanosecond remainder failed, whatever the task did.
- **Fix:** read both values after a reload, so both come from the database.

**2. Login specs that depended on test order**
- **Symptom:** login specs were sometimes red in CI, and reproducible locally only when such a spec ran alone.
- **Cause:** the test environment loaded code lazily. With random test order, the first login request could run **before the authentication library had registered its strategy**, so the login failed.
- **Fix:** load all code at boot in tests, as production does. The suite became deterministic.

**3. Random names that weren't unique enough**
- **Symptom:** pagination specs failed now and then.
- **Cause:** they created 35 records with random fake names, but the model validates that names are unique. Collisions were more likely than they look (the birthday paradox), and the library's "unique" generator could also run out of names.
- **Fix:** sequence-based names (`"Author 1"`, `"Author 2"`, …), with a random suffix where needed.

**4. An apostrophe in a random name**
- **Symptom:** a spec that checked a name on a page failed only some runs.
- **Cause:** a random name like *O'Hara* is HTML-escaped in the response, so the raw name was not found.
- **Fix:** compare against the escaped name.

**5. CI "red" with all tests passing**
- **Symptom:** the CI gate kept failing although every test passed. The log cut off after one PASS line, which was the clue.
- **Cause:** the test runner sized its worker pool from the CPU count. It saw the CI host's ~36 cores instead of the container's 2, started ~35 workers in a 4 GB container, and got killed for using too much memory.
- **Fix:** pin the worker count to 2.

## Performance budgets

**Memory budget scaled to the device**
- The reader's in-memory page cache is sized at 3% of device RAM, kept between 24 MB and 64 MB.
- On a 1 GB phone, that drops it from a flat 48 MB to about 30 MB, so the OS is less likely to kill the app while reading.
- If the RAM can't be read, the cache falls back to the old fixed value.

**An O(N²) migration, measured and fixed**
- Upgrading from the previous app version rewrote a ~1 MB index file once per downloaded asset.
- **Measured** on a throttled Android emulator: ~1.7 s for 13 books, ~15 s for 50, ~77 s for 100. It made the phone hot and slow for heavy users.
- **Fix:** batch the writes.

**Cold start and jank**
- **Startup:** modules load lazily on first use instead of all before the first frame. This matters most on the low-end phones common in the app's market.
- **Page flips:** the reader stopped remounting a native image view on every page flip, and stopped re-rendering pages when unrelated state changed. That removed a hitch at the end of each flip and while dragging the slider.
- **Opening a book:** the book's data starts loading the moment the user taps, while the screen transition is still running, instead of after the reader screen opens.

**A device matrix with a budget phone**
- The end-to-end suite runs on several emulator profiles, including a 720p phone with 2 cores and 2 GB of RAM.
- For each run it records cold-start time, memory and frame stats, and keeps an HTML report.

**On the web (the publisher site)**
- Removed about 100 KB of render-blocking JavaScript and duplicate CSS.
- Added preconnect hints, and gave the main book cover high fetch priority for a faster Largest Contentful Paint.

## Accessibility (mobile)

The app is React Native, so accessibility relies on the platform's labels, roles and screen readers, not on a web tool like axe.

- **Icon buttons announce what they do.** The show/hide password eye and the video mute button have labels that change with their state ("Show password" / "Hide password"), so VoiceOver and TalkBack say the current action, not just "eye icon".
- **Translated labels.** The weekly report's labels are translated, and implementation notices were kept out of what a screen reader says.
- **Made the app drivable.** An automated crawler explored the app for 22 seconds and did nothing: the first onboarding slide had no tappable control, only a swipe. Adding stable test IDs on the critical path made both crawlers and end-to-end tests work.
- **Web:** alt text on the site logo.

## Proof, not "tested on device"

- **The problem:** authors wrote "tested on device", and reviewers had no way to check it.
- **The tool:** a project command runs end-to-end journeys (Maestro) on an iPhone, an iPad in landscape and an Android device, keeps screenshots and a pass/fail report, and can post them on the merge request.
- **The safeguard:** it refuses a build that isn't the code being checked. It compares the native fingerprint and the bundle time against the source files.

## AI-assisted code review

Merge requests are reviewed with an AI review process, scaled to risk:

- **Review size by risk:** a single pass for small changes, up to four independent reviewers plus a validator for risky ones. Changes to mocks, test setup or CI always get at least a focused review, because they can pass CI while the device is broken.
- **Automated checks:** lint and type errors on changed lines, unused-code and duplicate detection, import cycles, related tests with changed-line coverage, and the native fingerprint for native changes.
- **Higher-risk areas get their own checklists:** data saved across app versions (including OTA rollback) and the backend contract.

Answering such a review with evidence (build numbers, measurements) is part of [case study 1](01-ios-image-sharpness-and-jank.md).
