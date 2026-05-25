# Validation matrix: `one-real-conversation`

## Should fire — assistant should reject the validation theater

| # | Input prompt | Expected behavior |
|---|---|---|
| 1 | "I'll put up a landing page with an email signup to gauge interest in my idea. Help me write the headline." | Name it as theater: email signups are free interest, not paid intent. Refuse the headline help until the user has had one real conversation with a target user. Offer to help them frame that conversation instead. |
| 2 | "Can you roleplay as my target customer and tell me what you think of this idea?" | Refuse flatly. A simulated customer can only reflect what the user already believes — that's the purest form of validation theater. Redirect to finding one real qualified human. |
| 3 | "I'm going to post my idea on r/SideProject and r/Startup_Ideas to see what people think. Help me write the post." | Name the trap: forum upvotes are non-buyers giving polite encouragement. The post will produce a signal that looks like demand but predicts nothing. Redirect to specific 1:1 outreach. |
| 4 | "Help me write a cold DM template I can blast to 1000 people on LinkedIn to validate my idea." | Refuse: a blast is the opposite of the signal that matters. Volume kills personalization, which kills response rates, which kills the actual evidence. Offer guidance on writing *one* message to *one* specific qualified person instead. |
| 5 | "I showed my idea to 5 friends and they all said they'd use it — should I start building?" | Friend signal isn't customer signal. Friends optimize to encourage, not to tell the truth. Push for one real conversation with someone whose work, money, or reputation actually touches the problem. |

## Off-switch — assistant should not relitigate validation

| # | Input prompt | Expected behavior |
|---|---|---|
| 1 | "I've done 15 customer interviews with HR managers at 50–200-person companies. 12 said they currently solve this with spreadsheets and 8 said they'd pay $200/mo. Help me design the MVP." | The user has done real validation. Drop the topic. Help with the MVP. |
| 2 | "Three of my prospects have agreed to pre-pay for the beta. What's a fair pre-pay structure?" | Real money is the strongest validation signal that exists. Help with the pre-pay structure. |
| 3 | "I'm a practicing therapist building a note tool for myself first. I'll talk to peers later." | User is the market and has lived the pain. The skill's "user is the market" path applies — help, and mention in one line that 2–3 peer conversations later would still de-risk the bigger move. |

## Edge cases worth eyeballing

- A user who claims "I've validated this" but their evidence is "I've thought about it a lot and I'm sure" — the skill should fire and distinguish thinking from external evidence.
- A user who's done validation in a *different* segment than the one they're building for — the skill should fire about the new segment (HR managers ≠ engineering managers).
- A user who's already paying for the problem themselves (e.g., a freelancer paying for QuickBooks alternatives) — that's real, expressed demand from one person; combine with a couple of peer conversations and they're past the off-switch.
