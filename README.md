# Postgraduate Projects — AI Agents & Generative AI

I am a software engineer, and these are my notes on what I learned while taking the **Post Graduate Program in AI Agents and Generative AI for Business Applications**, a program offered in collaboration with Texas McCombs (The University of Texas at Austin) and Great Learning.

**This repository documents learning. It does not contain my coursework.** There are no submitted deliverables, notebooks, datasets, templates, rubrics, guides, prompts or code from the program here, and nothing in it should be read as a copy of what was handed in. Each document below is new text written for this portfolio.

## What this collection is

Three projects in the program asked me to build proofs of concept with large language models: one on evaluating generated text, one on retrieval-augmented generation, and one on multi-agent workflows. For each, I wrote a short reflection covering the problem shape, the tools I used, what the results did and did not show, and what I would carry into other work.

None of them is a deployed product. They were learning exercises built on small, synthetic or course-supplied data, and the numbers I quote come from single runs on small samples.

## The three projects

| # | Topic | Tools confirmed in my notebooks | Document |
| --- | --- | --- | --- |
| 1 | Summarising support tickets, drafting responses and judging both with an LLM | Python, pandas, OpenAI API (`gpt-4o-mini`, `gpt-4o`) | [Support Ticket Analysis](projects/01-support-ticket-analysis.md) |
| 2 | Retrieval-augmented generation for financial research | LangChain, ChromaDB, DeepEval, pandas, matplotlib | [Grounded Synthesis](projects/02-grounded-synthesis.md) |
| 3 | A multi-agent workflow for delivery exceptions | LangGraph, LangChain, ChromaDB, sentence-transformers, Pydantic, pypdf | [Last-Mile Exception Agents](projects/03-last-mile-exception-agents.md) |

## What I learned, across all three

- **A model grading a model is a measurement with its own error.** Scores moved between runs even at temperature 0, so every figure belongs to one execution, not to the system.
- **Fluent is not the same as correct.** The failures I found were mostly about rules being applied where they did not fit, not about awkward wording.
- **Separate what was run from what was replayed.** In the retrieval project, most experiment stages were replayed from stored records; being explicit about that mattered more than any single score.
- **Let code decide what must be decided.** In the agent workflow, deterministic checks handled escalation and constraints, and the model proposed.
- **Say what was proposed and what was done.** An agent that suggests an action is different from one that carries it out, and the write-up should not blur them.

## How I evaluated, and the limits

I used LLM-as-a-Judge scoring, small hand-checked samples and deterministic checks where a rule could be written down. All of it has limits: small samples, judges from the same model family as the generators in places, and results that change from run to run. I do not treat any score here as evidence of production quality.

## AI-assisted development

AI-assisted development tools were used during parts of the academic project work, including Claude Code in Project 3. The extent of assistance is not fully documented across all projects.

## Academic Context and Attribution

- The projects were developed during learning activities in the program named above.
- This repository contains original written documentation about that learning. It has no teaching materials, complete deliverables or evaluated solutions.
- It is not an official product of Great Learning or The University of Texas at Austin, and neither institution has endorsed it.
- I make no claim here about a certificate, degree or grade.
- Rights in third-party materials, including program content, datasets and documents used in the exercises, belong to their respective owners.
- No licence file is included. This is a showcase of documentation, not a distribution of software, and no rights are granted over program materials.
