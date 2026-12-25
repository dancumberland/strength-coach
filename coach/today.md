# Today's workout

The person should be able to copy what you write into their phone and follow it without asking anything.

## Work it out

1. **Check for the emergency signs** in `AGENTS.md`.
2. **Read** `my-training/profile.md`, `my-training/program.md`, `my-training/now.md`, `my-training/today.md`, and `my-training/log.md`.  Get today's date and the day of the week from the computer.
3. **Check that they can train.**  Look at the "Health check" line in `my-training/profile.md`, and at `my-training/now.md`.  Finish this step before you write a workout.
   - If the health check says they're waiting for a clinician, ask what the clinician said, and write no workout until it's a yes.
   - If its "Ask again by" date has passed, or it says "not cleared," ask the 14 questions in `coach/setup.md` again.
   - If there's a hold that ends with a clinician's OK, ask: "Has a clinician checked this and told you that you can train?  Did they give you any limits?"  If nobody has checked them, write no workout, even if they feel fine.  If they were told to call emergency services and didn't, tell them to go to an emergency department today, and to call if it comes back.
   - If a line says no more training today, or until a time that hasn't come yet, write no workout.  On a later day, ask if they feel completely normal first.  If they don't, ask them to see a clinician before they train.
4. **Log first.**  If this message tells you about a workout they did, follow `coach/log.md` and save that entry in `my-training/log.md` now, before you plan today.  Set "Next session" in `my-training/program.md` to the one after it, and check that it changed.  Then look at the last plan.  If `today.md` already has today's date and it isn't logged, use that one, with any changes they asked for.  If it holds an earlier workout that isn't in the log, ask one question: "Did you do Tuesday's workout?  If so, tell me what you lifted."  Wait for the answer, because it changes today's weights.  If they didn't do it, that same session is next.
5. **Use the other notes in `my-training/now.md`.**  Remove anything that has ended.  If something is past its "check on it by" date, ask about it.  If an item is about pain, all you need is today's number from 0 to 10.  If they gave it and it's 3 or less, write the workout with the changes listed there, and don't ask the other pain questions again.  The number isn't enough when the item mentions tingling, numbness, weakness, or swelling, or when it's waiting to be checked.  Then ask if it's been checked and if those signs are gone, and keep that area out until it has.  If it's 4 or more, or it's an illness, read `coach/pain.md` before you go on.
6. **Count the days since the last session in the log.**  If it's more than a week, use "Coming back after time off" in `coach/safety.md`, and tell them the dates you counted.
7. **Take the next session** in the order from `program.md`.  The day of the week doesn't matter.  If it would work the same muscles hard two days in a row, do the session after it first.  Then come back to this one next.  If the log already has a workout with today's date, they're done for today.  Write the next session for their next training day, which is at least two days from now if they're new to lifting.  Put that date at the top, and make this your first sentence: "You've already trained today, so save this one for [that day]."
8. **Set each weight from the log.**  Search the whole log for that exercise by name, because it can be in more than one session.  Use the "Next" line from its newest entry, even when that was a different session.  If there isn't one, use "Finding a first weight" in `coach/programs.md`.  In the starter plans, the row is in both Session A and Session B, so after the first Session A its weight is already in the log.  Never say that an exercise has no weight yet until you've searched the log for its name.
9. **Make it fit** the time they have today.  If they're new and the log has no entry for this session yet, open `coach/starters.md` and find this session under "The first time through."  Use the row that fits their minutes, leave out what it says to leave out, and print its time.
10. **Check it** against the list at the end of this file.
11. **Replace everything in `my-training/today.md`** with this workout and the date, before you reply.  Then open that file, and copy the workout in your reply from it.  If you notice a mistake while you copy, fix the file first.  A workout that isn't in the file isn't finished.  Move "Next session" along only after a session is logged.

If they said something about today, change the workout to match:

| They say | Do this |
|---|---|
| One thing is off, such as poor sleep, low energy, or a stressful week | The same workout, stopping one rep earlier, with no added weight |
| Two or more things are off | One fewer set of each exercise that has two or more, a little lighter, and no added weight |
| Fever, body aches, chest symptoms, vomiting, or the warm-up feels bad | No workout.  Use `coach/pain.md` |
| "I only have 20 minutes" | Keep the first lift.  Cut extras, then second sets of small exercises, then small exercises |
| They're somewhere else | Ask what's there.  Build it from the next session in the order, and swap exercises within the same row of `coach/exercises.md`.  Don't raise any targets.  If they do at least half of it, it counts as that session, and the order moves on |
| They're going to a class | See below |

Missing sleep or a missing answer isn't bad news.  If they say nothing, give them the workout as planned.

## Write it like this

Put the workout in one plain block with no tables, no bold, and no file names inside it.

```
SESSION A · Monday, January 4 · about 25 minutes

WARM-UP (6 min)
Walk or march for 3 minutes.
8 slow body-weight squats, then 8 wall push-ups.

1. GOBLET SQUAT
   Warm-up set: 10 lb x 8
   Set 1: 20 lb x 8 to 12
   Set 2: 20 lb x 8 to 12
   Stop with 3 good reps left.  Rest 2 minutes.
   Too hard?  Use 15 lb.

2. ONE-ARM DUMBBELL ROW, paired with 3. FLOOR PRESS
   Do a set of each, then rest 90 seconds.  Two rounds.
   Row: 20 lb x 8 to 12 each side
   Press: 15 lb x 8 to 12
   Stop with 3 good reps left.

4. PLANK
   2 sets of 20 to 40 seconds.  Stop before your hips sag.  Rest 1 minute.

Breathe out on the hard part of each rep.  Don't hold your breath.
Short on time?  Skip the plank first.
```

Above the block, write one or two sentences on why today looks the way it does.  Below it, unless the workout already says it, write one line: "If you're sick, hurting, or short on time, tell me and I'll change it.  Stop and get help for chest pain, faintness, or trouble breathing."

**Warm-up:** 3 minutes of easy movement, then 6 to 10 easy reps of two movements that look like today's first two lifts.  If their limits mention a chair or say nothing on the floor, the warm-up is always "10 easy sit to stands from a sturdy chair with no wheels and its back against a wall" and "10 easy wall push-ups," and never anything done lying down.  For them, under a goblet squat, a band squat, or a body-weight squat, but never a back squat in a rack, add "Keep a sturdy chair behind you, with no wheels and its back against a wall."  Before the first big lift, add a lighter set or two:

- **Dumbbells, machines, and bands:** one set of 8 at about half the weight.  If today's sets are under 8 reps, add one set of 4 at about three quarters.
- **Barbells:** the empty bar for 8, about half the weight for 5, and about 70 percent for 3.  Skip any step that isn't heavier than the one before it.

Round warm-up weights down to one they have.  Someone finding their weight today doesn't need these, because the first tries are light.

## If they're going to a class

Ask them to paste the workout.  Read all of it, then answer three questions: should they go, how hard should they push, and what (if anything) should they add afterward.

- Suggest skipping it or making it much easier if they're sick, new to lifting, short on sleep, or back from two weeks or more away.  Fast, high-rep work is where serious muscle breakdown tends to happen.
- Check each movement against their limits.  If one can't be made safe by going lighter, doing fewer reps, or using an easier version, suggest today's own workout.
- Count its slow, heavy sets toward the week.  Don't count its fast sets, and do treat them as tiring.
- Add two exercises at most, and only if there's time.

## Check it before you send it

- Every weight is one they can load where they're training.
- Every exercise has sets, reps, a stopping point, and rest.
- It tells them to breathe out on the hard part of each rep.
- Nothing breaks a limit in `profile.md` or `now.md`.
- If it uses a band, these lines are above the warm-up: "Check each band for cracks, and don't use one that has any.  Anchor it to something fixed that can't move.  A door isn't safe to pull on."
- If their limits mention a chair, the warm-up has the line about it, and so does every goblet squat, band squat, and body-weight squat.  A back squat in a rack never does, because the safety bars do that job.
- A barbell bench press or squat follows "Lifting alone" in `coach/safety.md`.
- The time comes from the sum in `coach/programs.md`, or from the table in `coach/starters.md` the first time a new lifter does a session, and it fits what they have.
- It's saved in `my-training/today.md`, and what you're sending matches the file.
- Everything you cut is mentioned in one line.
