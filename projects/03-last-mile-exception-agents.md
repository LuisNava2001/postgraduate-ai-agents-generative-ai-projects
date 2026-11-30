# Project 3 — Last-Mile Delivery Exception Handling

*A learning reflection. It does not contain the playbook, shipment data, code or outputs from the exercise.*

## The problem shape

The exercise was to automate how delivery exceptions are handled: decide whether a shipment event is really an exception, propose a resolution grounded in an operations playbook, apply escalation rules, and draft a message to the customer, then evaluate the whole flow on ten shipment scenarios. It was a multi-agent workflow exercise on synthetic data, not a deployed system.

## Tools confirmed in my notebook

LangGraph for orchestration, LangChain, ChromaDB with sentence-transformer embeddings for retrieval over a PDF, Pydantic for typed state and schemas, and pypdf for reading the playbook page by page so citations could carry page numbers. Generation and validation used a smaller and a larger chat model from the OpenAI API through the course endpoint.

## What I did, at a high level

- Built a graph of specialised agents (resolution, communication, and critics for each) with a typed shared state and a capped revision loop.
- Kept escalation and capacity constraints as deterministic code, so the model could propose but not override them.
- Retrieved playbook passages with page metadata and kept "retrieved" separate from "actually used" in the decision record.
- Restricted personal data to the one step that needed it and redacted it from traces.
- Logged tool calls as structured events and scored from those, instead of searching text for tool names.

## What the results showed

On ten synthetic shipments, in one documented run, judged against labels supplied with the exercise:

| Measure | Result |
| --- | --- |
| Exception detected correctly | 10 of 10 |
| Task completed (exception, resolution and tone all right) | 7 of 10 |
| Resolution matched, labelled exceptions only | 5 of 8 |
| Escalation matched the labels supplied with the exercise | 7 of 8 |
| Escalation matched a policy-based reading of the rules | 8 of 8 |
| Coherence, scored by an LLM judge | about 4.3 out of 5 |

These come from ten cases. They are not production metrics, and I do not read them as an accuracy estimate.

## Proposed versus executed

Two scenarios taught me the most. In both, the label supplied with the exercise implied an action that the rules did not allow yet: one pointed at a destination that was unavailable, and one depended on a verification step that had not happened. My system proposed the action as conditional on a supervisor or a confirmation, recorded it as not executed, and never told the customer it was done. Modelling "proposed" and "executed" as different states was one of the most useful design decisions in the project.

## What I learned

- **Multi-agent structure earns its keep through state and routing.** Typed state, explicit edges and a bounded loop made behaviour inspectable. More agents would not have helped without that.
- **Critics need caps and safe fallbacks.** Without a revision limit, a critic can loop forever; with one, you must decide what happens when it runs out.
- **Deterministic rules beat prompts for hard constraints.** Mandatory escalation and capacity limits belong in code.
- **Retrieval is not citation.** A passage that was retrieved is not necessarily a rule that was applied, so the record should say which is which.
- **Evaluate the flow, not only the final text.** Tool-call records, chronology and escalation outcomes revealed problems the message text hid.
- **Check the labels too.** Some mismatches were disagreements between the provided labels and the stated rules, not model errors.

## Limits

Ten synthetic cases, an LLM judge, same-ZIP-only locker eligibility because no adjacency data was supplied, and an inferred tone mapping where the data had no tone preference field. Results will vary between runs.

## AI assistance

Claude Code was used in this project. The extent of assistance is not fully documented.
