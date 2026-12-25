<p><picture>
  <source media="(max-width: 600px)" srcset="assets/banner-phone.svg">
  <img src="assets/banner.svg" width="840" alt="Strength Coach.  This AI coach remembers every workout and writes the next one.  A barbell has two yellow suns for its weights.">
</picture></p>

You answer some questions about your health and your training, and the coach writes your first workout.  After each session you tell it what you did, and it adjusts.

I built one for myself, and I've logged more than 200 workouts with it.  This is a fresh version, written for anyone to use.

The coach is free, and you don't need to know how to code.  It runs inside the Claude or ChatGPT app on your computer.

> **This isn't medical advice.**  The coach is an AI.  It can't see you lift or examine you, and no doctor has reviewed it.  It starts with a health check, and for some answers it will ask you to talk with a clinician before it writes a workout.  It's for adults, and it won't write workouts during pregnancy or in the first 12 weeks after a birth.  If you have chest pain, faint, or can't catch your breath, stop and call emergency services.  If the coach ever tells you to stop training or get help, do that, even if a new chat offers you a workout.

## How it works

<p><picture>
  <source media="(max-width: 600px)" srcset="assets/steps-phone.svg">
  <img src="assets/steps.svg" width="840" alt="Four steps along a barbell.  One, set up: answer a health check and five questions.  Two, today: get a workout you can copy to your phone.  Three, log: say what you did, in your own words.  Four, week: look back, and change one thing if you need to.  An arrow leads from week back to today.">
</picture></p>

## What a workout looks like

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
   Breathe out on the hard part of each rep.
```

That's the warm-up and the first exercise.  You can also read [how the first two weeks went for a made-up beginner](example/README.md), including a day when their knee hurt.

## Set it up

You need one of these on your computer.  Both can save files in a folder, and that's how the coach remembers you.

- **Claude Code** is the better choice.  It's in the Code tab of the [Claude desktop app](https://claude.com/download), and it needs a paid Claude plan.
- **Codex** is in the [ChatGPT desktop app](https://chatgpt.com/download/), and it works with a free account.  In tests with the AI that free accounts use, the coach made more mistakes than it did in Claude Code.  It sometimes got the length of a workout wrong, or said it had saved something when it hadn't.

Once you have the app:

1. On this page, click the green **Code** button, then **Download ZIP**.
2. Open the ZIP file to unpack it.  On Windows, right-click it and choose **Extract All**.  You'll get a folder called `strength-coach-main`.  Put it somewhere you'll find it, such as Documents.
3. Open the app.  In the Claude app, click the **Code** tab.  In the ChatGPT app, choose **Codex** from the menu that switches between ChatGPT and Codex.
4. Start a new session and choose that folder.  If there's another folder with the same name inside it, choose the inner one.  If the app asks whether you trust the folder, say yes.
5. Type `/setup` in Claude Code, or `$setup` in Codex.  If nothing happens, type "set me up" instead.

The coach should introduce itself and ask you 14 health questions.  If none of them apply to you, you can reply "no to all."  Then it asks five questions about your goal, your schedule, and your equipment, and writes your first workout.  If you don't see the health questions, you've probably opened the wrong folder.  You want the one with `README.md` directly inside it.

If you use Codex and you don't get a workout after you answer the five training questions, or the reply is blank, type "make the missing files," and type it again if the next reply is blank too.  If it asks you the same questions again, send the same answers.

Once Codex has given you a workout, type "show me what you saved."  It should name six files, and if it names fewer than six, type "make the missing files."  Ask again each time you get a new workout or log one, and make sure the new one is there.  If it isn't, ask the coach to save it.

The app may ask for your permission several times as it saves files.  Say yes each time, so it can save your answers and your workouts.  If Codex says the folder is read-only, use the permissions menu under the message box to let it edit files there.

## Use it

Each time you come back, open the app and choose the same folder.  You can use your old chat or start a new one, because the coach reads your files either way.

| Type this | To do this |
|---|---|
| `/today` | Get today's workout |
| `/log` | Say what you did |
| `/pain` | Say that something hurts, or that you're sick |
| `/week` | Look back at your week and plan the next one |
| `/setup` | Change your goal, your days, or your equipment |

In Codex, start each one with `$` in place of `/`.

You can also just talk to it.  "I only have 20 minutes," "I'm at a hotel with no gym," and "How am I doing on squats?" all work.

The coach runs on your computer, so you won't have it with you at the gym.  You can text or email the workout to yourself, write down what you did, and log it when you're back.  Now and then, type "show me what you saved," because an AI can say it saved something when it didn't.

## What it does with your answers

- **It adds weight when you're ready.**  The weight goes up after you've hit all your reps with some to spare.  When the next dumbbell is a big jump, you usually add a few extra reps first.  You get more sets after a few good weeks.
- **It asks about pain.**  If something hurts a little, the coach changes that exercise and keeps the rest of your workout.  If the pain is strong or doesn't go away, it stops that exercise and asks you to see a clinician or physical therapist.
- **It adjusts when you miss a workout.**  You do that workout on your next training day, and you don't have to make up anything extra.  After a trip or an illness, it eases you back in.
- **It won't put you on a diet.**  It doesn't count calories, ask for your weight, or set a goal weight.

## Your information

The coach saves your answers and workouts as plain text in a folder called `my-training`, inside the folder you downloaded.  You can open, change, or delete any of it.  What you type also goes to the company that makes the AI you're using, the same as in any other chat.

It's worth making a copy of `my-training` now and then, because the one on your computer is the only one there is.  If you share this project with anyone, or put it on GitHub yourself, take `my-training` out first.

The folder you downloaded is a set of instructions in plain language, so there's nothing to install besides the app.  You can read all of it, starting with [AGENTS.md](AGENTS.md).  The health rules are in [safety.md](coach/safety.md), and [sources.md](coach/sources.md) lists where they came from.

## When there's a new version

Download it again, and move your `my-training` folder into the new `strength-coach-main` folder.  Then choose the new folder the next time you open the app.

## About me

I'm [Dan Cumberland](https://dancumberland.com/), and I help leaders and their teams learn to use AI.  I write [a newsletter](https://dancumberland.com/newsletter/) about what I see inside companies as they put AI to work.  I also made an [AI board of directors](https://github.com/dancumberland/ai-board-of-directors), which argues about your decisions and votes on them.

You're welcome to use this, change it, and share it.  It comes with the [MIT license](LICENSE).

<p><a href="https://dancumberland.com"><picture>
  <source media="(max-width: 600px)" srcset="assets/footer-phone.svg">
  <img src="assets/footer.svg" width="840" alt="Made by Dan Cumberland.  See more at dancumberland.com.">
</picture></a></p>
