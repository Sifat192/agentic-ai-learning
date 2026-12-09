# Agentic AI Learning

Coursework and hands-on exercises from **Agentic AI**, taught by **Andrew Ng** on **DeepLearning.AI**.

This repository preserves a completed graded lab as evidence of practical work with LLM-powered agent workflows.

## Graded Lab: Agentic Workflows

Notebook: [`C1M5_Assignment.ipynb`](./C1M5_Assignment.ipynb)

The assignment builds an agentic workflow that plans a research task, gathers information using external tools, drafts content, and improves the result through editorial feedback.

### Implemented agents

- **Planner Agent** — generates a structured sequence of research steps.
- **Research Agent** — uses tool calling to gather information from research and reference sources, including arXiv, Tavily, and Wikipedia.
- **Writer Agent** — generates academic or technical content from a task and supplied context.
- **Editor Agent** — critiques, reflects on, and revises generated content.

### Workflow orchestration

The notebook also demonstrates an **Executor Agent** that selects which specialized agent should handle each planned step, passes context from earlier steps, and collects the results in a shared history.

The Executor Agent implementation is supplied by the course notebook; the graded work focuses on the four agents listed above.

## Concepts practiced

- LLM API integration with AISuite
- Prompt design and role-based agent behavior
- Tool calling and external information retrieval
- Planning and multi-step task execution
- Specialized agents and agent routing
- Passing context between workflow steps
- Testing agent functions

## Tools and libraries

- Python
- Jupyter Notebook
- AISuite
- arXiv, Tavily, and Wikipedia research tools
- Course-provided `research_tools` and `unittests` modules

## Running the notebook

The notebook was completed in the DeepLearning.AI course environment. Its `research_tools` and `unittests` imports are course-provided dependencies and are not included in this repository, so the notebook is **not a standalone, plug-and-play project**.

To run the LLM-backed cells, configure the relevant provider credentials in your environment. Do not commit API keys, tokens, or other secrets.

## Scope and attribution

This repository documents course-based learning and implementation work. It is not presented as an independently developed agent framework or production-ready application. Course-provided scaffolding and orchestration are identified where applicable.

**Learning source:** DeepLearning.AI — Agentic AI  
**Instructor:** Andrew Ng
