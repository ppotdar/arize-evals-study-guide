# AI Evals: the complete course (foundations + Arize AX)

A single-page HTML course on evaluating AI products, in two parts:

- **Part 1, Foundations (9 modules):** the tool-neutral method, adapted and summarised from [AI Evals for Everyone](https://github.com/aishwaryanr/awesome-generative-ai-guide/tree/main/free_courses/ai_evals_for_everyone) by Aishwarya Naresh Reganti and Kiriti Badam.
- **Part 2, Hands-on (13 episodes):** the [Arize AX: Getting Started](https://www.youtube.com/playlist?list=PLC_qexrYUhIY) YouTube series (Laurie Voss, Arize AI), applied to one financial-analyst agent.

**Live page: https://ppotdar.github.io/arize-evals-study-guide/**

You can also open `index.html` locally in a browser; it needs no build step or server.

## What's inside

- **Course map** of both parts, with a progress tracker for all 22 units.
- **Interactive mind map** of AI evaluation. Click a node to collapse or expand it; click a tag (M1 to M9, E1 to E13) to jump to that module or episode.
- **9 foundation modules** (what evals are, model vs product evals, Input-Expected-Actual, reference datasets, humans/code/LLM judges, the production challenge, monitoring strategies, the 7-step process, misconceptions), each ending with links to the Arize episodes that put it into practice.
- **Bridge section:** a table mapping each of the 7 process steps to the module, episodes and Arize AX features, plus 12 common misconceptions and what to say instead.
- **13 episode cards**, each with:
  - the big idea
  - a hand-drawn-style sketchnote
  - key ideas
  - a worked example from the series' financial-analyst agent
  - code where it helps
  - interview Q&A
- **Progress tracker.** Tick modules and episodes as done; your progress is saved in the browser.
- **20-question quiz** across both parts, with explanations.
- **Interview scenarios** that test the whole loop: observe, diagnose, evaluate, fix, verify, guard.
- **Flashcards** that shuffle all 118 questions in the course.
- **Cheat sheet** with the numbers worth remembering and a glossary.

![Mind map preview](mind-map-preview.png)

## Part 1 modules

| # | Module | Source chapter |
|---|---|---|
| M1 | What AI Evals Are | 1 |
| M2 | Model Evals vs Product Evals | 2 |
| M3 | Building Blocks: Input, Expected, Actual | 3 |
| M4 | Building a Reference Dataset | 4 |
| M5 | Three Ways to Measure: Humans, Code, LLM Judges | 5 |
| M6 | The Production Challenge | 6 |
| M7 | Production Monitoring Strategies | 7 |
| M8 | The Complete Evaluation Process (7 Steps) | 8 |
| M9 | Common Misconceptions | 9 |

Chapter 10 (glossary) is merged into the cheat sheet.

## Part 2 episodes

| # | Title |
|---|---|
| 1 | Why AI Agents Break in Production (and Why You Need Evals) |
| 2 | Traces and Evals Explained: The Building Blocks of AI and Agent Testing |
| 3 | How to Set Up LLM Tracing in Minutes with OpenTelemetry |
| 4 | How to Build a Real AI Agent (Financial Analyst) with the Claude Agent SDK |
| 5 | Before You Write Evals for Agents, Read Your Data |
| 6 | Your First Code Eval for Agents: Catch Bugs in 5 Lines of Python |
| 7 | LLM-as-a-Judge for Agents: How to Build a Custom Eval Rubric That Works |
| 8 | 5 LLM and Agent Eval Mistakes That Turn Metrics Into Noise |
| 9 | Is Your LLM Judge Right? Calibrate with Meta-Evaluation |
| 10 | How to Turn Failing Traces Into a Better Agent |
| 11 | How to Run LLM Evals on Live Production Traffic with your Agents |
| 12 | How to Catch AI Agent Failures Fast with Monitors and Alerts |
| 13 | How to Build Self-Improving AI Agents with Coding Agents |

## Credits and license

Part 1 is adapted from *AI Evals for Everyone* by Aishwarya Naresh Reganti and Kiriti Badam, part of [awesome-generative-ai-guide](https://github.com/aishwaryanr/awesome-generative-ai-guide), used under the MIT License (Copyright (c) 2024 Aishwarya Naresh Reganti). The original course includes slides and a certification quiz; see the source repository.

Part 2 comes from the video transcripts and the Arize AX docs. The code snippets were checked against arize-phoenix-evals 5.0.0, arize 8.70.0, arize-otel 0.14.2 and openinference-instrumentation-claude-agent-sdk 0.1.35 (December 2026). Confirm current APIs in the docs before a live demo. This course is not affiliated with Arize AI or the original course authors.
