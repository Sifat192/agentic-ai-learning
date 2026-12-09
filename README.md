# Agentic AI Learning

Coursework and graded assignments from **Agentic AI** by **DeepLearning.AI**, instructed by **Andrew Ng**.

This repository documents hands-on work across three graded labs, progressing from reflective LLM workflows to tool-using research agents and coordinated multi-agent workflows.

## Graded assignments

| Assignment | Focus | What the notebook demonstrates |
|---|---|---|
| [C1M2 — Reflection in a Research Agent](./C1M2_Assignment.ipynb) | Reflective writing workflow | Implements LLM-based draft generation, critique, and revision. |
| [C1M3 — Tool Use and Reflective Agents](./C1M3_Assignment.ipynb) | Research agent with external tools | Implements OpenAI tool calling with arXiv and Tavily search, structured reflection and rewriting, and HTML report generation. |
| [C1M5 — Agentic Workflows](./C1M5_Assignment.ipynb) | Multi-agent workflow | Implements specialized Planner, Research, Writer, and Editor agents, with workflow execution and context passing. |

## Concepts practiced

- Prompt design and LLM API integration
- Drafting, critique, reflection, and iterative revision
- Tool calling and external information retrieval
- Academic search with arXiv and web search with Tavily
- Structured outputs and JSON parsing
- Converting generated reports into HTML
- Specialized agents, task planning, routing, and shared context
- Testing individual agent and workflow functions

## Tools and libraries

- Python and Jupyter Notebook
- AISuite and the OpenAI Python client
- arXiv and Tavily research tools
- Course-provided `research_tools` and `unittests` modules

## Validation

The notebooks retain their executed outputs. The saved outputs show passing unit-test messages for the three reflective-writing functions in C1M2, and for the reflection/rewrite and HTML-conversion functions in C1M3. C1M3's tool-calling exercise also retains a generated research-report output. C1M5 retains its own exercise outputs and test results.

These are notebook-level results from the course environment, not a claim of independent production testing.

## Running the notebooks

These notebooks were completed in the DeepLearning.AI course environment. Some imports (including `research_tools` and `unittests`) are course-provided dependencies and are not included here. Therefore, the notebooks are **not standalone, plug-and-play projects**.

LLM-backed cells require the relevant provider credentials and, where applicable, Tavily access. Configure credentials through environment variables or a local `.env` file. **Never commit API keys, tokens, or other secrets.**

## Scope and attribution

This repository is a record of course-based learning and graded implementation exercises. The notebooks follow course-provided instructions, scaffolding, and test utilities; they should not be presented as independently developed production systems.

**Course:** DeepLearning.AI — Agentic AI  
**Instructor:** Andrew Ng
