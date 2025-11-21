<h1 align="center">Campana RA</h1> <p align="center"> <strong>Domain-Neutral Research Agent Framework built with LangGraph</strong> </p> <p align="center"> <img src="https://img.shields.io/badge/Python-3.10%2B-blue" /> <img src="https://img.shields.io/badge/LangGraph-enabled-brightgreen" /> <img src="https://img.shields.io/badge/uv-supported-orange" /> <img src="https://img.shields.io/badge/license-MIT-lightgrey" /> </p>
Overview

Campana RA is a modular, domain-neutral research agent framework built on top of LangGraph.
It provides the foundational workflow used by modern deep-research systems:

1. Scoping
2. Planning
3. Execution
4. Supervision
5. Reporting

The design is inspired by high-end research agents (OpenAI, Anthropic, Perplexity) and is fully extensible into any industry via “domain packs.”

Features

Multi-agent reasoning pipeline

Strongly-typed state management (Pydantic)

Modular graph architecture (LangGraph)

Domain-neutral prompts

Notebook-friendly development flow

Optional domain-specific packs (AV, legal, medical, etc.)

Designed for production and research experimentation

Repository Structure
campana_ra/
│
├── pyproject.toml
├── README.md
│
└── src/
    └── campana_ra/
        ├── __init__.py
        │
        ├── prompts/
        │   └── scoping.py
        │
        ├── state/
        │   └── scope_state.py
        │
        ├── scoping/
        │   └── scoping_graph.py
        │
        ├── planning/
        │   └── planner_graph.py
        │
        ├── execution/
        │   └── executor_graph.py
        │
        ├── supervisor/
        │   └── supervisor_graph.py
        │
        ├── reporting/
        │   └── reporter_graph.py
        │
        └── graph.py

Installation
Prerequisites

Python 3.10+

uv
 (recommended)

OpenAI API key (or modify to your model provider)

1. Clone the repository
git clone <https://github.com/><your-org>/campana_ra.git
cd campana_ra

2. Create and activate the environment
uv venv
source .venv/bin/activate

3. Install dependencies
uv pip install -e .

4. Set environment variables

Create a .env file:

OPENAI_API_KEY=your_key_here

5. (Optional) Install Jupyter for notebook development
uv pip install jupyterlab
uv run jupyter lab

Usage Example

Run the scoping module:

from langchain_core.messages import HumanMessage
from campana_ra.scoping.scoping_graph import scoping_graph

result = scoping_graph.invoke({
    "messages": [
        HumanMessage(content="What are the major AI tooling trends for 2025?")
    ]
})

print(result["research_brief"])

Roadmap

 Planning module

 Execution (retrieval + tool use) module

 Supervisor evaluation module

 Reporting / synthesis module

 Domain packs (AV, medical, legal, etc.)

 HTTP API wrapper

 Web UI / dashboard

Contributing

Pull requests are welcome!
Please open an issue to discuss major changes before submitting a PR.

License

MIT License © 2025
