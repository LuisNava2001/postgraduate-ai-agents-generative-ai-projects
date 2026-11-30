# Project 1 — Support Ticket Analysis

*A learning reflection. It does not contain the tickets, company policies, prompts, code or outputs from the exercise.*

## The problem shape

The exercise asked for a proof of concept for a fictional e-commerce company: take raw, messy customer tickets, produce a short summary an agent can read at a glance, draft a customer response that follows the company's stated policies, and score both outputs automatically with an LLM acting as a judge. It was a small exercise on 30 tickets, not a service.

## Tools confirmed in my notebook

Python, pandas and the OpenAI API, using `gpt-4o-mini` to generate summaries and responses and `gpt-4o` as the judge. I chose a different, stronger model for judging so a model was not grading its own output directly. That reduces one kind of bias; it does not remove it, because both models belong to the same family.

## What I did, at a high level

1. Loaded and inspected the ticket data.
2. Generated a summary for each ticket and scored it with the judge.
3. Generated a policy-grounded response for each ticket and scored it.
4. Combined everything into one consolidated table and wrote up findings.

I constrained model output with structured schemas and parsed it as JSON rather than scraping text, and I piloted prompts on a handful of tickets before running all of them.

## What the results showed

These are figures from one execution of my notebook, on 30 tickets, scored by an LLM judge:

- Summaries scored high on average, about 4.9 out of 5. Most of the few points lost came from one cause: I had told the summariser to strip threats and complaint language, and the judge counted that as missing information. Two stages disagreed about what "complete" meant, and neither was wrong on its own terms.
- Draft responses scored much lower, about 3.5 out of 5 on average, and 10 of the 30 received the lowest score any response got, 2 out of 5. The cause was not tone or fluency. It was policy misapplication: a rule was applied where its conditions did not hold, or a threshold was asserted from facts that did not establish it.

I would not read these as stable numbers. The same judge, at temperature 0, scored the same outputs differently in two places inside a single execution, and a re-run changes both what is generated and what is scored.

## What I learned

- **Sample size shapes trust.** A seven-ticket pilot suggested policy application was accurate. Across all 30, it was not. Pilots find prompt bugs; they do not estimate rates.
- **Rules that are arithmetic should not be left to language.** Thresholds and strict conditions are better resolved by deterministic code before generation, with the model drafting around the result.
- **An LLM judge misses subtle problems.** It also drifts. It is useful as a regression test with deliberate boundary cases, not as an oracle.
- **Scores compress at the top.** When most outputs score the maximum, the metric separates broken from sound but cannot rank sound ones.
- **A "holistic" score may not be independent.** In my run the overall score equalled one of its component scores on every row, so it added no information of its own.
- **Where this belongs.** The responses were useful as drafts for a person to review, not as messages to send on their own.

## Limits

Thirty fictional tickets, one run, one judge model family, a judge whose own consistency I could not guarantee. No claim is made about production readiness, cost savings or business impact.
