# Showcase website: draft copy

Draft, 2026-11-21. Page copy for a single landing page, written for potential users (a recruiter who wants the product is the best case). Not for building until the launch gate below is met. [Product name] is a placeholder.

Editable working copy: the "Showcase Website: Draft Copy" doc in Claude. This file is a snapshot.

## Who it's for, and the launch gate

**Target user:** someone who lifts, tracks macros and cooks most meals, often sharing a kitchen. They already juggle a macro app, a notes list and a fridge they can't fully remember. They want to eat well around training without spending their evening planning it.

**Do not publish until these ship** (each one is a claim the page makes):

- [ ] Multiple users with their own login on every connector (kitchen-inventory: done 2026-11-20, emailed-code sign-in plus an allowlist, prompt #15; food-journal and workout-log still to check)
- [ ] Households: a shared kitchen two or more people can see and update (works today for one household: every allowed user shares the same inventory)
- [ ] Multiple kitchens or fridges per person, plus shared vs. personal items
- [ ] Shared shopping list and "this week" list
- [ ] A new user can install it without help (plugin plus hosted servers, or a clear self-host guide)
- [ ] Profile and guidance set up for a new person, not hand-written
- [ ] Real screenshots or short screen recordings for every moment below

## Hero and three pillars

**Headline:** Your kitchen, your training, your taste. Finally talking to each other.

**Subhead:** [Product name] is an AI kitchen companion that knows what's in your fridge, what your body needs today, and what you actually liked last time. Just tell it, in plain words.

**Three worries under the headline:**

- What can I make tonight with what's left?
- Does it fit today's workout?
- Is something about to go off?

Alternate headlines to test:

- Eat well around your training, without the planning.
- The fridge, the macros and the meal plan, in one conversation.

**Pillar 1: Know what you have.** Snap your grocery haul or receipt. Everything lands in your fridge, freezer or pantry with a realistic use-by date, and a weekly check-in tells you what to use first.

**Pillar 2: Eat what fits.** Ask what to cook and get a full recipe built from your kitchen, your leftovers, today's training and the macros you have left. Eating out instead? Get picks from places you already loved.

**Pillar 3: Remember what worked.** Every meal keeps how hungry you were, how full you got and whether you'd make it again. Over time, suggestions get more like you.

## Moments

Each moment is a caption under 10 words, plus a real screenshot or a short screen recording. Specific items make it feel real.

| Caption | What the visual shows | Ready today? |
| --- | --- | --- |
| Haul photo in. Kitchen updated. | A grocery photo, then items filed by fridge, freezer and pantry with use-by dates | Yes |
| Drumsticks expire tomorrow. Here's tonight's dinner. | Weekly review flags expiring items and turns them into a recipe | Yes |
| Leg day. Dinner adjusts. | Asking what to cook after a lower-body session; protein-heavy recipe that fits remaining macros | Yes |
| Craving noodles? Three places you rated highly. | Dine-out picks from saved places and past visits | Yes |
| Hungry before, full after, would make again. | A meal log with hunger and fullness check-ins | Yes |
| Saw it on RedNote. Saved it in one tap. | A shared post becomes a clean recipe | Yes |
| Your roommate used the eggs. You'll know. | Two people updating one shared kitchen | Yes, once the second user is on the allowlist |
| Two fridges, one list. | Items across a home kitchen and a second fridge, merged shopping list | No, needs multiple kitchens |

## How it works

**For users (four steps):**

1. **Set up your kitchen.** Add your fridge, freezer and pantry, and invite whoever you live with.
2. **Tell it about you.** Goals, how you train, what you avoid, and the experts you trust. One short profile.
3. **Just talk to it.** Send a grocery photo, a recipe link, "just finished leg day," or "used the last of the milk."
4. **Ask.** What should I cook, where should we eat, what's about to expire, what do I need to buy.

**Under the hood (for the curious):** a simple diagram here, built at launch.

1. **Connectors hold your data:** kitchen inventory, food journal, workout log. Each is a small server with its own database.
2. **Skills hold the know-how:** how to log a meal, suggest a recipe, run a weekly review, coach a session.
3. **Your profile and guidance hold you:** facts about you, plus rules drawn from experts you choose.
4. **Claude ties it together** in any chat, on any device.

Caption: Facts live in a database. Rules live in a file. The AI only does the reasoning.

## Principles, privacy, and the build story

**What we believe** (four short cards)

- **Remove friction, not fun.** It handles the chores: logging, tracking, remembering. Choosing a restaurant or a new recipe stays yours.
- **Advice you can trace.** Every nutrition and training rule comes from experts you picked, and you can see which one.
- **It never guesses your numbers.** Ratings, check-ins and amounts are asked, never inferred.
- **Built on real need.** Features ship when daily use shows a real problem, not before.

**Your kitchen, your data** (privacy, three cards)

- **Your own database.** Food, meals and workouts live in a database tied to your account, not in the AI's memory.
- **You decide who sees what.** Personal items stay personal; shared kitchens show only what's shared. Guests can see restaurant picks and nothing else.
- **Nothing hidden in the prompts.** Your profile and rules are files you can read and edit.

**How it started** (short, first person)

I built the first piece, a fridge tracker, in a class on AI agents in September 2026. I kept using it every day, and it grew into one system for how I cook, eat and train. This page is what it became. The design decisions are public [on GitHub](https://github.com/kayc26/personal-ai-system).

Optional numbers strip: in daily use since Sep 2026 · 3 connected databases · 9 skills · X meals logged · Y workouts logged (pull real counts from stats.json at launch).

## FAQ and call to action

**Do I need to code?** No. You need a Claude account. Setup is installing the plugin and answering a few questions about yourself. (Confirm this is true at launch.)

**Does it replace my macro app?** No. Keep logging in MacroFactor. [Product name] reads your remaining macros so suggestions fit your day.

**Can my roommate or partner use it?** Yes. Share a kitchen and a shopping list, and keep your meals, workouts and food notes private.

**I have more than one fridge.** Add as many kitchens and spaces as you have: a home fridge, a dorm fridge, a deep freezer.

**Can I use my own dietitian's or coach's advice?** Yes. Your guidance comes from experts you choose. Swap them and the advice follows.

**Can I keep the recipes I already save?** Yes. Links, RedNote and Instagram posts, YouTube, screenshots and cookbook photos all work.

**What does it cost?** Open question: a Claude plan plus hosting. Decide whether to host for users or have them self-host.

**Closing CTA**

- Headline: Stop keeping your kitchen in your head.
- Buttons: **Get started** (plugin install) · **See it on GitHub** · **Watch a 60-second demo**
- Footer line: Built by Kay Chen in Philadelphia. [Contact]
