# Log a workout

They can tell you in any form, including half sentences, a pasted note, or a photo of a notebook.  "Did it all as written" is a complete report.

1. **Check for the emergency signs** in `AGENTS.md`.  Then read `my-training/today.md`, `my-training/log.md`, `my-training/program.md`, and `my-training/now.md`.
2. **Settle the date.**  If they name a day, such as Tuesday, use the date in `my-training/today.md` when its day matches.  Otherwise count back from today.  If they don't name a day, use the computer's date.  Get the day of the week from the computer, and say the day and the date back together.  If it's after midnight and before 4 in the morning, ask which day they mean.
3. **Compare** what they did with the plan in `my-training/today.md`.  If that workout is already in the log, or its exercises don't match what they did, the file is out of date.  Then compare with the table for "Next session" in `my-training/program.md`.  Never tell them that they did the wrong workout.
4. **Ask only what matters.**  You need the weight, the reps in each set, how many reps they had left on each exercise except core, and whether anything hurt.  Ask for what's missing in one message.  If they don't answer, save what you know and write "unknown."  One number after the reps, as in "12, then 10, 3 left," is for every set of that exercise.
5. **Look for a repeat.**  If the log already has this date with the same exercises, add what's new to that entry.  If it's different, ask whether it's a correction or a second workout.
6. **Work out "Next"** for each exercise.  First answer two questions: did every set reach the top number, and how many extra reps did they have left?  Extra means more than the plan asked for, so 4 left when the plan said 3 is 1 extra.  Then use the table below, and put both answers in the "Next" line.  If every set reached the top number with 2 or more extra reps left, look up their weights in `my-training/profile.md`, and write today's weight and the next one up, such as "Goblet squat: up from 15 lb to 20 lb, starting near 8."  The second number has to be bigger.  "Starting near 8" goes only with a heavier weight, and never with the same one.  Don't mention 16.
7. **Write the entry at the very end of `my-training/log.md`,** below the newest one.  Entries repeat the same lines, so an edit can land beside an old one.  Open the whole file, and check that the last `##` heading is the entry you just wrote.  If it's somewhere else, move it.  Before you say it didn't save, search the file for its date.  Write the minutes only if they told you, and otherwise write "time unknown."  Work out "Hard sets by muscle" from the table, one row at a time, and add a split squat's sets to both of its muscle groups.
8. **Set "Next session"** in `my-training/program.md` to the one that comes after this.
9. **Tell them** what you saved, what changes next time and why, and when to train again.  Check `my-training/program.md` before you describe the next session, and don't say they'll find a weight for a body-weight exercise.  Keep it to a few lines.  First look for any exercise where every set reached the top number with 2 or more extra reps left.  For those, say only the new weight, such as "Goblet squat goes up to 20 lb next time, starting near 8 reps."  The rest of this step is for the other exercises.  If you mention when a weight goes up, look at the size of the next jump first.  (This is for weights only.  Body-weight exercises have their own rule below.)  When it's more than about 10 percent, which is true of most dumbbells, use the "Big jumps" rule below: "at 16 on both sets, or sooner if 12 feels easy with 5 or more left," with their own numbers.  Don't say that it goes up as soon as both sets reach the top number.

If they told you about pain, follow `coach/pain.md` too.

## What an entry looks like

```
## 2027-01-04, Session A, Home, 27 minutes
Pain: none reported
How they felt: slept badly

| Exercise | Planned | Done | Reps left | Hard sets |
|---|---|---|---|---|
| Goblet squat | 2 x 8 to 12 at 20 lb | 20 x 12, 20 x 12 | 4 | 2 |
| Floor press | 2 x 8 to 12 at 15 lb | 15 x 12, 15 x 9 | 2 | 2 |
| Plank | 2 x 20 to 40 sec | 40 sec, 30 sec | unknown | 2 |

Next:
- Goblet squat: every set reached 12, with 1 extra.  The next weight is a big jump, so 20 lb again, for 13 or more.  At 16 on both sets (12 + 4) it goes up to 25.
- Floor press: one set reached 12, with 1 fewer left than planned.  15 lb and the same reps, with 3 left at the end.
- Plank: 40 seconds on both sets.

Hard sets by muscle: legs (front) 2, chest 2, core 2
```

A **hard set** is a set that ended with four or fewer good reps left, so a set with exactly 4 left counts.  A set with 5 or more left doesn't count, so write 0 for it in the table, and leave it out of "Hard sets by muscle."  Count it once for every main muscle that `coach/exercises.md` lists for that exercise.  A split squat counts for legs (front), and again for legs (back) and glutes.  Count a plank, carry, or other core set when it reaches the lowest number planned.  If they can't say how many reps they had left, count the set when it reached the planned reps.

A correction goes at the bottom of the entry it fixes: `Corrected 2027-01-06: goblet squat was 25 lb.`  Add "(corrected below)" to that row of the table.  Then work out "Next" again, for that entry and any after it.

Don't write entries for rest days.  A missing day only means that nothing was logged.

## What happens next time

Go down the list for each exercise and stop at the first line that fits.

| What happened | Next time |
|---|---|
| Any pain on that exercise | Hold the weight, and follow the pain rule in `coach/safety.md` |
| It was a short, easy, travel, or coming-back session, and this exercise had fewer sets, less weight, or less effort than usual | Go back to the last normal session's plan.  If they did this exercise in full, keep going down the list |
| A set fell short of the lowest rep number, for the first time | The same weight |
| A set fell short two sessions in a row | The next lighter weight they have, about 10 percent less if possible |
| They got the reps, with fewer left than planned | The same weight and reps |
| They don't remember how many reps they had left | They can add reps.  Don't add weight |
| Every set reached the top number, with 2 or more extra reps left | The next weight up right away, starting near the lowest rep number.  Once is enough |
| Every set reached the top number, with 0 or 1 extra, for the first time | The same weight one more time |
| The same thing, two sessions in a row | The next weight up, starting near the lowest rep number |
| Anything else inside the range | The same weight, with one more rep on the first set that's below the top.  8, 7, 6 becomes 8, 8, 6, and 12, 11 becomes 12, 12.  Never write the same reps again |

- **Big jumps.**  When the next weight up is more than about 10 percent heavier, they go up to four reps past the top number first, as fast as they can earn them.  This doesn't apply when every set had 2 or more extra reps left.  That weight is too light, so move up now, and tell them it's fine to get fewer reps for a session or two.  Say it correctly when you tell them what's next.  Use their own top number plus 4, and say how many sets, such as "at 16 on both sets, or sooner if 12 feels easy with 5 or more left."  Skip all of this when the next weight is about 10 percent heavier or less.
- If a different exercise has an open pain note for the same joint, this one can still go up one size, as long as that joint stayed at 0 during it.  Name the weight to go back to if the pain passes 3.
- For body-weight exercises, "the next weight up" means the next harder version, and the "Big jumps" rule doesn't apply.  They move to the next version, starting near the lowest rep number, after one session with every set at the top number and 2 or more extra reps left, or after two sessions in a row with every set at the top number and 0 or 1 extra.  If they can't reach the lowest number with 3 reps left, they go back to the easier version.
- Don't add weight and extra sets for the same muscle in the same week.
- If they do three normal sessions with no added rep or weight, it's a stall.  Raise it in the weekly review.
- One good or bad day doesn't change the program.
- Only finished reps count.  Write a failed rep as failed.
