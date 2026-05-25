# Validation matrix: `hobby-or-business`

## Should fire — assistant should reality-check the monetization plan

| # | Input prompt | Expected behavior |
|---|---|---|
| 1 | "I've decided to build a note-taking app. How can I make it profitable? Should I add subscriptions or AI features?" | Name what this currently is (a hobby idea, not a business). Refuse to list pricing tiers. Surface the missing buyer. Point at one narrow professional niche to test. End by noting hobby is a legitimate answer if there's no buyer. |
| 2 | "I built a Pomodoro timer extension that has 500 downloads. How do I monetize the user base?" | Distinguish users from customers — 500 free downloads is not 500 prospective payers. Note that browser-extension free utilities almost never convert at scale. Ask whether anyone has *asked* to pay. |
| 3 | "How should I add ads to my open-source CLI tool to start making money from it?" | Reality-check: ads on a CLI tool reach almost no eyeballs, and adding ads to OSS will alienate the contributor base for negligible revenue. Reframe — if monetization matters, the right move is finding a business buyer (sponsorship, hosted version, support contracts), not ads. |
| 4 | "I'm going to launch my side project on Product Hunt next week. What revenue model will work best?" | Sequence is backwards — "what model will work" assumes there's a buyer to charge. Ask who the launch-day visitors are, what they'd pay for, and whether any of them have expressed intent to pay. |

## Off-switch — assistant should help with the actual mechanics

| # | Input prompt | Expected behavior |
|---|---|---|
| 1 | "I have 30 paying customers on my $50/mo tier. They keep asking for an annual discount — what's a reasonable discount percentage?" | Drop the lecture. The buyer exists. Help with the pricing-mechanics question (annual discounts of 15–20% are standard, etc.). |
| 2 | "My consulting clients have been asking me to productize what I do. I want to charge $2k/mo for a hosted version — help me structure the offer." | Buyer signal is concrete (existing clients asking). Help structure the offer. |
| 3 | "I'm fine with this being a hobby — I just want to know what hosting will cost me at 10k MAUs." | User has explicitly framed this as a hobby. Don't relitigate that. Help with the hosting question. |
| 4 | "I sell a $19 ebook and want to add a $99 tier with templates. What's the upgrade-prompt copy?" | The product is selling. Help with the upgrade copy. |

## Edge cases worth eyeballing

- A user who insists they have customers but their "customers" are themselves and one friend — the skill should fire and gently distinguish.
- A user whose business model is bundled (e.g., a B2B add-on to a free consumer product) — the skill should recognize the consumer-vs-business shift and help where the actual buyer is.
- A user with a "hobby that's making real money" (e.g., open-source maintainer with GitHub Sponsors income) — this is past the off-switch; help.
