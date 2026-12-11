# iPad app frozen and killed after rotating

**Area:** native iOS debugging, concurrency
**Tools:** iOS crash logs, Xcode, patch-package

## The problem

On iPad, a tester switched to another app and came back. The screen rotated, the app **froze**, and about 20 seconds later iOS **killed it**.

**Nothing showed up in Crashlytics.**

## Finding the root cause

- **Why Crashlytics missed it:** the device's crash log showed the iOS watchdog had killed the app (`0x8BADF00D`, a scene-update watchdog timeout). A watchdog kill is a SIGKILL, so the app never gets a chance to report it. That's why the crash reporter saw nothing.
- **The stack traces showed a classic deadlock** inside a screen-orientation library:
  - The **main thread**, in the middle of a rotation, was waiting to get into the library's private queue.
  - The **library's queue** was waiting for the main thread, to read the current orientation.
  - Each was waiting for the other, forever.
- **It was already in production.** Tablets unlock rotation, so any iPad user could hit it.

## The fix

A small patch to the library, applied with patch-package so it survives reinstalls:

- Copy the list of listeners while holding the queue.
- Notify them **on the main queue**, outside the lock.

Now nothing on the library's queue ever waits for the main thread, so the two can't block each other.

## Testing

It's a native change, so it can only be tested in a device build. On an iPad:

- Open the app, switch to another app, rotate, and come back, on several screens.
- Check the app no longer freezes or closes.
- Check the reader still rotates and locks orientation as before.

## What I learned

- A crash with no report is still a crash. Read the device's own crash logs.
- Two threads waiting on each other is easy to spot once you read both stacks side by side.
- Patching a dependency can be the right fix, if the patch is small and explained.
