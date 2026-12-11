# Keeping QA builds moving

**Area:** CI/CD, release, TestFlight
**Tools:** CircleCI, GitLab CI, Fastlane, TestFlight, Firebase App Distribution

## Context

QA builds were produced by CI from dedicated branches: one flow built iOS and Android together, another built iOS only. During a day of fast iteration on a critical iOS bug, I was making and testing several builds in a row. Each failure cost about 30 minutes, so I treated build failures as bugs too.

## Problems I found and fixed

**1. Two builds at once, one rejected by Apple.**
Two QA builds started close together got the **same build number**, and TestFlight rejected the second as a duplicate. I moved test builds to a separate iOS-only branch and flow, so experiments no longer raced the main QA build.

**2. A lint error that wasted a build.**
A test change failed the pipeline's lint gate on an unnecessary hook dependency, and I only noticed after the time was lost. After that, I **watched the first 5 minutes of every build**, where the gate fails fast, instead of waiting for the end.

**3. "Failed" that wasn't our code.**
One iOS build failed during code signing. I read the Fastlane log: Apple's developer portal had answered with a **server error 500**. The code was fine, so I re-ran the same commit instead of changing anything, and it went through to TestFlight.

**4. Knowing which build is which.**
For every attempt I kept a list: commit, CI pipeline number, TestFlight build number, and what that build was testing. It answered "is the latest build on my phone the one with the fix?" and later backed up a code review (see [case study 1](01-ios-image-sharpness-and-jank.md)).

## How I worked

- **Read the actual log** before deciding anything. "Failed" can mean a test, lint, signing or an outage.
- **Check the gate early**, because that is where most failures happen.
- **Ask before** creating release branches or merging. Release branches affect the whole team.

## What I learned

- A slow pipeline makes every mistake expensive, so catch failures early.
- Know which failures are yours and which are infrastructure.
- Keeping build numbers organised makes testing and reviews much easier.
