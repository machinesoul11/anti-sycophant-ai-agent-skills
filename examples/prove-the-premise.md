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
