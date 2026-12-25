---
name: today
description: Gives today's workout, based on what the person did last time. Use for "what's my workout", "I only have 20 minutes", "I'm traveling", or "here's my class workout".
---

This command belongs to the strength coach in this folder.  Read `AGENTS.md` in the top folder if you haven't read it in this chat.  Then read `coach/today.md` all the way through, and follow it.

Use anything the person typed along with the command.

Before you reply with a workout, open `my-training/today.md`.  If its first line isn't the same as the first line of the workout you're about to print, save the workout now, and open the file again.  Don't print a workout that isn't in that file.

List the `my-training` folder first.  If `profile.md` and `program.md` are there and any of the other four files is missing, make the missing ones now, without asking anything.  `now.md` says "Nothing different," `log.md` starts with "# Log," `weeks.md` starts with "# Weeks," and `today.md` gets the first workout.  Then print that workout.

If `my-training/profile.md` says they're cleared and `my-training/program.md` is missing, setup didn't finish.  Don't send them back to setup.  If the profile has their goal and equipment, follow sections 3, 4, and 5 of `coach/setup.md` now, and print the first workout in this reply.  If it doesn't, your reply is the five questions from section 2, word for word, after one line: "I need five quick answers, and then I'll write your first workout."
