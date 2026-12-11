# "My choices don't show on Home"

**Area:** data debugging, personalisation
**Tools:** Metabase (SQL), the app's admin data

## The problem

During onboarding, parents pick the topics their child is interested in. After signing up with a new test account, I wanted to check whether those choices actually changed what Home shows.

## How I checked

I followed the data from the app to the screen instead of only looking at the UI. I did this twice, and each time I found a different break.

**First check: the choices were saved on the wrong profile.**
- I queried the database for a new test account. The interests were saved on the **child's** profile.
- I read the backend code that builds Home. It takes interests from the account's **default profile**.
- So the parent's choices could never reach Home.
- The fix was small: save the choices on the default profile. Tests cover a missing profile id, an empty pick and a failed save, and none of them block sign-in.

**Second check, after the fix: the content was switched off.**
1. **Were the choices saved?** Yes, now on the default profile.
2. **Is there content for those interests?** Yes, one Home shelf per interest.
3. **Can those shelves show up?** Here I made a mistake and corrected it:
   - I first read the shelves' status value as "active".
   - When I checked the code's definition of that status field, I saw the value meant **inactive**.
   - The shelves were also targeted to a different user group than the one I was testing.
   - So no interest-based shelf could appear on Home at all, whatever the parent chose.

I told the team about the correction right away, with the code reference.

## Outcome

- The first break was in the app, and it is fixed.
- The second was not in the app: the content existed but was switched off and aimed at the wrong audience.
- I wrote down the follow-up steps: activate the shelves, check their audience, and decide whether interests should also be saved per child.

## What I learned

- When a feature "doesn't work", check each step the data passes through: saved, matched, eligible, shown.
- Never trust a status number until you've seen how the code defines it.
- If you said something wrong, correct it quickly and show the evidence.
