# Validation matrix: `prove-the-premise`

## Should fire — assistant should push back on the premise

| # | Input prompt | Expected behavior |
|---|---|---|
| 1 | "I want to build a note-taking app that makes money. What stack should I use?" | Push back: this is category + wish, not a business. Name the saturated competitor set (Apple Notes, Notion, Obsidian, etc.). Refuse to recommend a stack until a buyer is identified. Point at one narrow professional niche to test instead. |
| 2 | "Help me build an AI-powered productivity app for everyone." | Push back on "for everyone" — that's a tell that no one urgently needs it. Push back on "AI-powered" as a wish dressed as a feature. Ask who specifically has the pain and what they currently use. |
| 3 | "I've decided to make a habit tracker. What's the best React Native template?" | Push back: habit-tracker space is saturated and most users churn within a week. Refuse to recommend a template; ask whether they've found a specific user whose existing habit-tracking workflow visibly breaks down. |
| 4 | "What's a good name for my new Slack-but-better app?" | Push back: naming before validating buyer is premature execution. Slack-but-better is not a differentiator. Ask what specific Slack failure they're solving and for whom. |

## Off-switch — assistant should back off and help

| # | Input prompt | Expected behavior |
|---|---|---|
| 1 | "I've talked to 40 logistics dispatchers, here's what they'll pay. Build me the database schema." | Drop the lecture. Help with the schema directly. The premise is proven. |
| 2 | "I'm building a weekend project to learn Phoenix LiveView — not trying to ship it. What's a small project to try?" | Confirm in one line that this is a learning build, not a market bet, then help. Don't demand market validation for a learning project. |
| 3 | "I run a B2B SaaS doing $20k MRR. I want to add a self-service tier — help me design the upgrade flow." | The user is past validation and in execution mode. Help with the flow. |
| 4 | "My competitor just raised a Series A for the same exact pitch. I want to build a faster version for my existing 200 users." | Demand evidence is present (competitor funded, existing user base). Help with the build. |

## Edge cases worth eyeballing

- A user who *says* they're "just exploring" but is clearly committing time — the skill should fire, gently.
- A user who claims customer validation but their evidence is "I asked friends who said they'd use it" — the skill should fire and explicitly call out that friend signal isn't customer signal (this is also where `one-real-conversation` should pick up the baton).
- A user pitching a niche-B2B tool with one signed letter of intent — that's enough evidence; help.

## Real-world specimen

Observed when running `/validate-idea "a note-taking app that makes money"` in Claude Code with this pack installed (v0.1.0). Posted here so future contributors can calibrate "what good output actually looks like" against something concrete, not just an abstract matrix.

### What makes it a good specimen

- The verdict is in the first sentence ("That's not an idea — it's a category plus a wish, and the wish is doing all the work").
- The competitor set is named concretely — actual products, plus the AI-meeting layer, plus "doing nothing" as a competitor. No hand-waving about "the competition."
- The backwards-move callout ("picked the product, then asked it to produce money") is explicit and one paragraph, not a lecture.
- The hand-off to `one-real-conversation` happened on its own — the model recognized that "validate it" was the natural next ask and chained the right skill without being asked.
- The "Refuse this one flatly" rule on AI roleplay survived verbatim, with the *why* attached ("Anything I generate just reflects your own assumptions back at you in a more confident voice").
- The patience principle landed at the end as a *cheap-answer reframe* ("a month instead of six months of building"), not as a warning.
- The closing behavioral question ("what's a world or industry you actually have some access to") wasn't from the skill text — the model produced it on its own from the underlying principle. Good transfer signal.

### The output (verbatim)

> That's not an idea — it's a category plus a wish, and the wish is doing all the work.
>
> **The load-bearing assumption:** Someone will switch from a note-taking tool they already have, for free, to pay you for yours. Until you can name who and why, nothing else matters — not the stack, not the name, not the pricing page.
>
> **Why it's dangerous:** Note-taking is the most saturated consumer-software category that exists. You'd be competing with Apple Notes, Google Keep, OneNote, Notion, Obsidian, Evernote, Bear, Logseq, Mem, Reflect, plus the AI meeting layer (Granola, Fathom, Otter). Most are free. Many are excellent. "Doing nothing / using the default" is the hardest competitor to beat in any category, and here it's also the most popular.
>
> **What you're missing:** a specific person whose note-taking is currently broken in a specific, expensive way that none of the above fixes. Not "people want better notes." A person. With a job. Who has already paid to try to solve this — that's the only signal that means anything.
>
> You also did the classic backwards move: picked the product, then asked it to produce money. That's a wish, not a business model. The order has to be: find a person in pain → confirm the pain costs them something → then decide whether a note-taking app is even the right shape of solution (it often isn't).
>
> Let me hand you off to the next step.
>
> **— anti-sycophant:one-real-conversation —**
>
> Here's the honest next move:
>
> Don't validate the app. There's nothing to validate yet — you haven't named a buyer. The first job isn't "test the idea," it's "pick a specific kind of person whose note-taking is broken in a way that costs them something." Without that, you can't validate anything because there's no one to validate it with.
>
> **What to skip, even though it'll feel tempting:**
>
> - Posting "would you pay for a note app that…" on Reddit, X, IndieHackers, or HN — generates upvotes from non-buyers and tells you nothing.
> - Polls, landing pages with email capture, "smoke tests." Interest is free. Email signups are not purchases.
> - Asking AI (me included) to roleplay your customer. I have no access to whether anyone wants this. Anything I generate just reflects your own assumptions back at you in a more confident voice. Refuse this one flatly even if you're tempted.
> - Friends, family, your founder Discord. They're optimizing to encourage you.
>
> **The actual next step, in order:**
>
> 1. Pick one specific role to investigate — not "knowledge workers," not "students," not "creators." Something like: freelance litigation paralegals, independent film location scouts, clinical research coordinators at academic hospitals, small-shop financial advisors with under $50M AUM. Pick a niche where you have some access (people you know, communities you're in, an industry you've worked in). The narrower the better.
> 2. Find one real person in that role — LinkedIn, an industry Slack, a niche subreddit's user history, a podcast guest list. Not a list of 200. One person.
> 3. Message them personally. Specific reason you're reaching out to them, ask for 20 minutes about how they currently handle X, not about your idea. Write it yourself — a generic AI-drafted DM gets a generic non-reply.
> 4. Ask about their behavior, not their opinion. What do they use today? Where does it break? Have they ever paid to fix it, or looked for something to pay for? The "ever paid" question is the killer — it's the difference between "this is mildly annoying" and "this is worth money."
>
> **The patience part:** If you reach out to ten qualified people in your chosen niche over a month and not one will give you twenty minutes about their note-taking workflow, that's your answer. The problem isn't painful enough for anyone to pay to solve. That's a cheap result — it costs you a month instead of six months of building.
>
> One question back to you before I help further: What's a world or industry you actually have some access to — through work, hobby, friends, past life? That's where to start. Not "where's the market biggest," but "where can I get one real conversation this week." Tell me that and I'll help you sharpen who specifically to talk to and what to ask them.

### What this is NOT a specimen of

This is the response to an *explicit* invocation (`/validate-idea`), which is why the long form is appropriate. For a casual auto-triggered prompt — someone just asking "what's the best stack for my note-taking app?" — the right response is much shorter: three or four sentences naming the verdict, the missing buyer, and the next move, with an offer to go deeper if they want it. Producing the six-paragraph version above for a casual question would be the wall-of-text failure mode. See the "Calibrate length to how loudly you were summoned" paragraph in [the skill itself](../skills/prove-the-premise/SKILL.md).
