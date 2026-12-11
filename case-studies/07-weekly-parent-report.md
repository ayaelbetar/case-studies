# Weekly Parent Report, end to end

**Area:** full-stack feature: backend API, mobile app, notifications, email, experiment
**Tools:** Ruby on Rails, PostgreSQL, RSpec, React Native, Firebase Remote Config and A/B Testing

## The goal

Parents wanted to see what their child read and listened to each week. The feature had to show:

- minutes per day, books, reading days and shelves
- the child's favourite books
- a card on Home that opens the full report

It had to be easy to switch on and off, and measurable as an experiment.

## What I built

**1. The report API (backend)**
- A weekly report per child profile, calculated from the reading sessions the app records.
- Kept to a clean core first: the week's range, minutes, books, days and shelves. Email, push and experiment logic came later in separate changes, so each one could be reviewed and rolled back on its own.
- A data quality rule: a book day under one minute doesn't count. Without it, short accidental opens showed as a full minute and made the week look busier than it was.
- Request specs cover the report, the session data and the edge cases.

**2. Recording reading time reliably (app)**
The report is only as good as the reading time behind it, so I treated recording as the critical part:
- Reading and listening time is saved in a **per-user offline queue**, with a checkpoint at most every 15 seconds and right away on pause, close or going to the background.
- Only **active** time counts: the app in the foreground, the book not covered, not on the end page.
- If the server fails, the app retries with backoff (30 s → 2 min → 10 min → 1 h). A session is dropped **only** when the server permanently refuses it. A wrong device clock, a CDN error page or a 5xx keeps the session and retries.
- Recording works even when the report is hidden, so turning the report on later shows real data right away.

**3. The report screen and Home card (app)**
- Everything sits behind one Remote Config switch, off by default: on/off for the whole feature, plus a separate option to hide only the Home card.
- Arabic number grammar done properly. Arabic nouns change form with the number: «دقيقتان» for two minutes, and «كتاب واحد / كتابان / 3 كتب / 11 كتابًا» for one, two, three and eleven books.
- Full Arabic weekday names, and Home stays scrolled to the top when the card appears.

**4. The weekly push notification**
- Built as a new use case inside the existing notification scheduler, not as a separate job. Each use case got its own send hour, its own days and its own "one per day" key, so the new push could never take the day of an existing re-engagement push.
- Sent on the user's own **local** day and time, with a retry an hour later.
- **Tied to the experiment:** the app forwards the report's experiment group when it registers for push. Users in the report group get the push; users in the control group are recorded as held out. One switch decides both, so the report and its push can never drift apart.
- A deep link opens the right place: a child's report, or the parents' area if the family profile is active.

**5. The weekly email** (built, waiting for release)
- Sent on Thursday evening in each account's **local timezone**. The job runs hourly and picks the accounts whose local time is in the window, with extra hours to catch a missed run.
- Only to children who actually read that week. No empty-week emails.
- No tracking pixels or redirect parameters.

## How I shipped it

- **Release order written down:** backend first, then the app version that depends on it. That way no app build ever calls an endpoint that doesn't exist yet.
- **Database changes safe to deploy:** new indexes added concurrently, old constraints dropped in a separate step after all servers ran the new code.
- **Experiment first:** the A/B test ran at 0% exposure until a real profile had been checked on a current build, then opened up.
- **Rollback:** turn the switch off. Nothing is stored on the device for the report itself.

## What I learned

- In a data feature, recording correctly matters more than the screen.
- Split big features into layers that can be reviewed and reverted on their own.
- Put a feature and its notifications behind the same experiment switch, so the results stay clean.
