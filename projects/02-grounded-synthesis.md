# Project 2 — Grounded Synthesis

*A learning reflection. It does not contain news, filing extracts, benchmark questions, answers, code or outputs from the exercise.*

## The problem shape

The exercise was about grounded synthesis for financial research: answering analyst-style questions from a mixed corpus of regulatory filings, news items and price data, with answers that stay tied to retrieved evidence. The work was a sequence of experiments: a baseline retrieval-augmented generation (RAG) pipeline, prompt optimisation, retrieval configuration experiments, a targeted fix for one gap, and a final pipeline.

## Tools confirmed in my notebook

LangChain, ChromaDB, DeepEval, pandas and matplotlib, with a chat model and text embeddings served through the course's OpenAI-compatible endpoint. DeepEval supplied the LLM-based metrics and a prompt optimiser.

## What I did, at a high level

- Built a vector index over the corpus and a baseline question-answering chain.
- Scored answers on relevance, faithfulness to retrieved context and completeness.
- Optimised the answering prompt on a training split and checked it on a held-out split I kept out of the optimiser.
- Compared several retrieval configurations on a development sweep, chose one with a rule written down beforehand, then evaluated it on the held-out set.
- Added a routing step to handle questions that needed structured price data.

## What the results showed

- On the questions I tested, no tabular price record appeared in the retrieved results under any of the four retrievers I tried, even though price rows made up about a quarter of the index. A candidate explanation is that a table row does not embed like prose, but I left four possible causes open instead of declaring one, because my tests did not separate them. A dedicated routing step did retrieve price records for the questions I tried; I did not establish that it improved answer quality in general.
- Changing how many chunks were retrieved did not fix that gap. Depth was not the lever.
- Different measurements of the "same" baseline did not agree exactly, because generation and judging both vary between runs. I came to treat the difference as a result to report, not noise to hide.

## What I learned

- **Replay is not the same as a live run.** Most stages of my final notebook replayed stored records instead of recomputing them; only one step ran live. I learned to label every step as live or replayed and to check that the narrative claims matched that log.
- **Consistency checks are not quality evidence.** I wrote automated checks so that the prose and tables of my write-up could not drift apart. They show the document agrees with itself. They do not show the system is good, and they are not independent tests.
- **Be careful about what a metric rewards.** A faithful answer can still be incomplete, so I read the metrics together instead of in isolation.
- **Freeze the selection rule before looking at held-out data.** It is easy to fool yourself otherwise.
- **Fail fast on credentials.** An early export of my notebook ran without credentials available and produced a cascade of dependent errors. A preflight that makes real calls and stops with one clear message is worth the extra cell.
- **Libraries have defects too.** The live prompt-optimisation path could not be re-run end to end in my environment because of a defect in how a library handled its model settings. I documented it instead of presenting the replayed result as if it were live.

## Limits

A small development and held-out split, one corpus, answers judged by an LLM, and experiment stages that were largely replayed. Nothing here shows the pipeline would hold up on new questions, new data or in production.
