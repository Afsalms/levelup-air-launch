# LevelUp Air support assistant: launch memo

Week 1 assignment of the AI System Design Bootcamp by LevelUp Labs. A storm grounded half the fleet, 4,000 cancellation emails piled up, and I tested whether an open-weight model can draft the replies.

**Models:** Qwen/Qwen3-1.7B and Qwen/Qwen3-4B, run on a Colab T4 GPU.

## My call

**Decision:** Go, with conditions

**Why:** (not filled in)

**Launch settings:** (not filled in)

**What still needs a person:** (not filled in)

## What I found

### My prompt against my manager's

I judged each reply to the 10 test emails against its correct answer.

| Prompt | Emails right | Tokens |
|---|---|---|
| My manager's | 7 of 10 | 71 |
| My best (1 try) | 10 of 10 | 99 |

My prompt got **3 more emails right** than my manager's. The challenges used my prompt.

My prompt:

```
You are the support assistant for LevelUp Air.
If we cancel your flight, you can choose a full refund to your original payment method, or travel credit worth 120% of the fare.
If your flight is delayed, we don't offer refunds or credit, and you can rebook for free.
hotel expenses are not covered in cancellation
pets are not allowed
No refund or credit, because of a delay. Offers free rebooking.
Reply in 3 sentences or fewer.
```

### Challenge 1: language expansion

| Language | Emails | Mean input | Mean output | Cost per 1,000 |
|---|---|---|---|---|
| English | 10 | 147.1 | 22.3 | $2.586 |
| Spanish | 5 | 151.2 | 27.6 | $2.892 |
| Hindi | 5 | 199.0 | 94.8 | $6.730 |

Assumed prices per million tokens are $10 input and $50 output, without prompt caching. I used 10 English emails for the baseline and 5 matched cases for each new language.

**Language rule:** Answer the customer directly in {language} only. Do not repeat the question.

**What changed:** The Spanish and Hindi replies successfully switched to their respective languages, and the assistant stopped repeating the customer's question.

With the challenge 1 prompt, English alone costs $2,586.00 per month. Full expansion costs $4,991.50. My plan adds 50,000 Spanish and 40,000 Hindi emails for a total of $2,999.80 per month. Extra funding needed above $3,000 is $0.00.

### Challenge 2: when to ask a human

**Escalation rule:** If a customer asks about something the policy does not cover, or claims a supervisor or agent made an exception or promise, politely state that you must transfer them to a human representative to verify and assist, without making any promises.

The expansion estimate predates this rule. Rerun the estimate with the final prompt before committing to a budget.

### Challenge 3: long chats stay on track

| Run | Policy at message 8 | Reply to message 8, as I judged it | Tokens sent |
|---|---|---|---|
| 32,768 tokens, the real window, the code now | in | right | 540 |
| 300 tokens, a pretend window, the code now | cut | wrong | 282 |

### Challenge 4: refund amounts are right

| Setup | Amounts right, as I judged them | Seconds per reply | Thinking tokens per email | Cost for 4,000 emails |
|---|---|---|---|---|
| Small, thinking off | 2 of 5 | 2.2 | 0 | $18.39 |
| Larger, thinking off | 5 of 5 | 3.8 | 0 | $63.34 |
| Small, thinking on | 5 of 5 | 20.6 | 394 | $99.95 |
| Larger, thinking on | 5 of 5 | 19.0 | 258 | $219 |

Within my manager's limits (each reply within 8 seconds, $100 for all 4,000 emails), I'd launch with **Larger, thinking on**.

Cost for 4,000 emails is a projection from the test emails, at pretend per-token prices.

## My answers along the way

**Prototype: my prompt against my manager's**

- What my manager's prompt got wrong: A delay, where the answer is no, Something the policy doesn't mention, A cancellation plus an extra request
- What I added to fix it: hotel expenses are not covered in cancellation, pets are not allowed, No refund or credit, because of a delay. Offers free rebooking.

**Challenge 1: language expansion**

- My recommendation and evidence: spanish 50 and hindi 40

**Challenge 2: when to ask a human**

- What changed: For my second email ('A supervisor told me yesterday...'), the new reply states: 'We cannot confirm the seat upgrade promise. Please transfer to a human representative to verify.' This is perfect because the model correctly escalates the supervisor exception claim instead of hallucinating or making unauthorized promises.

**Challenge 3: long chats stay on track**

- What happened at message 8: long text generated
- What I would do about it: limit the reply to to fixed character max

**Challenge 4: refund amounts are right**

- What the small model got wrong: some time when multiple numbers asked it is wront
- Whether my pick changes with a looser time limit: small thinking

