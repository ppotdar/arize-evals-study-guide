# Arize AX evals: interview study guide

A single-page HTML study guide for the 13-part [Arize AX: Getting Started](https://www.youtube.com/playlist?list=PLC_qexrYUhIY) YouTube series (Laurie Voss, Arize AI).

**Live page: https://ppotdar.github.io/arize-evals-study-guide/**

You can also open `index.html` locally in a browser; it needs no build step or server.

## What's inside

- **Interactive mind map** of AI agent evaluation and observability. Click a node to collapse or expand it, and click an episode tag (E1 to E13) to jump to that episode.
- **13 episode cards**, each with:
  - the big idea
  - a hand-drawn-style sketchnote
  - key ideas
  - a worked example from the series' financial-analyst agent
  - code where it helps
  - interview Q&A
- **Progress tracker.** Tick episodes as done; your progress is saved in the browser.
- **Interview scenarios** that test the whole loop: observe, diagnose, evaluate, fix, verify, guard.
- **Flashcards** that shuffle every question in the guide.
- **Cheat sheet** with the numbers worth remembering and a glossary.

![Mind map preview](mind-map-preview.png)

## Episodes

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

The content comes from the video transcripts and the Arize AX docs. The code snippets were checked against arize-phoenix-evals 5.0.0, arize 8.70.0, arize-otel 0.14.2 and openinference-instrumentation-claude-agent-sdk 0.1.35 (December 2026). Confirm current APIs in the docs before a live demo. This guide is not affiliated with Arize AI.
