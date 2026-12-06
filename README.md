# LangGraph Learning & Customization | Radha Rani

<p align="center">
  <strong>Exploring Stateful AI Agents, Workflow Orchestration & Generative AI</strong>
</p>

<p align="center">
  <a href="https://github.com/RadhaRani07">GitHub Profile</a> •
  <a href="https://github.com/langchain-ai/langgraph">Original LangGraph Repository</a> •
  <a href="https://docs.langchain.com/oss/python/langgraph/overview">Official Documentation</a>
</p>

---

## About This Repository

Welcome to my **LangGraph Learning & Customization** repository.

I am Radha Rani, a B.Tech Computer Science student specializing in Artificial Intelligence and Machine Learning. I created this repository as a fork of the original [LangGraph](https://github.com/langchain-ai/langgraph) project maintained by LangChain.

My goal is to understand how modern AI agents work and explore how LangGraph can be used to build stateful, reliable, and structured AI applications.

This repository will serve as my learning space for exploring agent workflows, memory management, graph-based execution, and human-in-the-loop systems.

## My Learning Objectives

I am currently exploring the following areas:

- **LangGraph Fundamentals:** Understanding LangGraph architecture and its core concepts.
- **Stateful AI Agents:** Learning how to create AI agents that maintain and manage state.
- **Nodes and Edges:** Understanding graph-based workflow design and execution.
- **Agent Memory:** Exploring short-term and long-term memory concepts.
- **Human-in-the-Loop:** Understanding how human feedback can be integrated into AI workflows.
- **Checkpointing:** Learning how agent states can be saved and resumed.
- **LLM Integration:** Exploring how Large Language Models can be connected to agent workflows.
- **AI Application Development:** Understanding how to structure and develop practical AI applications.

## Repository Information

| Detail | Information |
|---|---|
| Repository Name | LangGraph Learning & Customization |
| Repository Owner | Radha Rani |
| GitHub Username | RadhaRani07 |
| Technology | Python |
| Framework | LangGraph |
| Domain | Artificial Intelligence / Generative AI |
| Repository Type | Open-Source Fork / Learning Repository |
| Original Project | LangChain LangGraph |

## Technology Stack

The technologies and concepts I intend to explore include:

- Python
- LangGraph
- LangChain
- Large Language Models (LLMs)
- Generative AI
- AI Agents
- Graph-Based Workflows
- Memory and State Management

## Getting Started

To install LangGraph in your Python environment:

```bash
pip install -U langgraph
```

To verify the installation:

```bash
python -c "import langgraph; print('LangGraph installed successfully!')"
```

For detailed installation instructions, refer to the [official LangGraph documentation](https://docs.langchain.com/oss/python/langgraph/overview).

## Learning Resources

I am using the following resources to understand LangGraph:

- [Official LangGraph Documentation](https://docs.langchain.com/oss/python/langgraph/overview)
- [LangGraph Quickstart](https://docs.langchain.com/oss/python/langgraph/quickstart)
- [LangChain Academy](https://academy.langchain.com/courses/intro-to-langgraph)
- [LangGraph GitHub Repository](https://github.com/langchain-ai/langgraph)
- [LangChain Documentation](https://docs.langchain.com/oss/python/langchain/overview)

## Future Plans

As I continue learning, I plan to:

- Build small AI agent experiments using LangGraph.
- Develop stateful AI workflows.
- Explore agent memory and checkpointing.
- Experiment with human-in-the-loop applications.
- Document my learning progress and original implementations.
- Improve my understanding through practical experimentation.

*These are future learning goals, not claims of already completed implementations.*

## Attribution & Credits

This repository is a fork of the original [LangGraph project](https://github.com/langchain-ai/langgraph), developed and maintained by [LangChain](https://github.com/langchain-ai).

All original source code, documentation, copyright notices, and license information belong to their respective owners.

I respect the original project's license and attribution requirements. My own learning notes, experiments, and modifications will be identified separately as I add them.

**Original Repository:** https://github.com/langchain-ai/langgraph

**License:** MIT License (refer to the original repository's LICENSE file).

---

## About Me

I am a Computer Science student specializing in Artificial Intelligence and Machine Learning, interested in Python development, Machine Learning, Deep Learning, Computer Vision, and Generative AI.

I am continuously improving my technical skills through practical projects, open-source exploration, and hands-on learning.

**GitHub:** https://github.com/RadhaRani07

---

*Learning step by step. Building practical skills. Exploring the future of AI.*

---

# Original LangGraph Documentation

The following documentation and project information are retained from the original LangGraph repository.

### Low-level orchestration framework for building stateful agents.

[PyPI - License](https://opensource.org/licenses/MIT) ([image](https://camo.githubusercontent.com/390f6bace8ad36a6a0f4493fd8bc38a9b7d7f6fda2067b2307d2373cab4020eb/68747470733a2f2f696d672e736869656c64732e696f2f707970692f6c2f6c616e676772617068)) [PyPI - Downloads](https://pypistats.org/packages/langgraph) ([image](https://camo.githubusercontent.com/f3a99cf4268c770b835b8b4447da3385ecd5ae8af2701173c8d0266b08090c89/68747470733a2f2f696d672e736869656c64732e696f2f706570792f64742f6c616e676772617068)) [Version](https://pypi.org/project/langgraph/) ([image](https://camo.githubusercontent.com/a4816472f36b508a31850866522aa65a39664783f8b5d305162257334ee83a9d/68747470733a2f2fimg.shields.io/pypi/v/langgraph.svg?label=%20)) [Twitter / X](https://x.com/langchain_oss)

Trusted by companies shaping the future of agents – including Klarna, Replit, Elastic, and more – LangGraph is a low-level orchestration framework for building, managing, and deploying long-running, stateful agents.

```bash
pip install -U langgraph
```

**Tip**

If you're looking to quickly build agents, check out [Deep Agents](https://docs.langchain.com/oss/python/deepagents/overview) — a higher-level package built on LangGraph for agents that can plan, use subagents, and leverage file systems for complex tasks.

For an equivalent JS/TS library, check out [LangGraph.js](https://github.com/langchain-ai/langgraphjs) and the [JS docs](https://docs.langchain.com/oss/javascript/langgraph/overview).

## Why use LangGraph?

LangGraph provides low-level supporting infrastructure for any long-running, stateful workflow or agent:

- [Durable execution](https://docs.langchain.com/oss/python/langgraph/durable-execution) — Build agents that persist through failures and can run for extended periods, automatically resuming from exactly where they left off.
- [Human-in-the-loop](https://docs.langchain.com/oss/python/langgraph/interrupts) — Incorporate human oversight by inspecting and modifying agent state at any point during execution.
- [Comprehensive memory](https://docs.langchain.com/oss/python/langgraph/memory) — Create stateful agents with short-term working memory and long-term persistent memory.
- [Debugging with LangSmith](https://www.langchain.com/langsmith) — Gain visibility into complex agent behavior with tracing and runtime metrics.
- [Production-ready deployment](https://docs.langchain.com/langsmith/deployments) — Deploy sophisticated agent systems using scalable infrastructure.

**Tip**

For developing, debugging, and deploying AI agents and LLM applications, see [LangSmith](https://docs.langchain.com/langsmith/home).

## LangGraph Ecosystem

LangGraph integrates with other LangChain products and tools:

- [Deep Agents](https://docs.langchain.com/oss/python/deepagents/overview) – Build agents that can plan, use subagents, and leverage file systems.
- [LangChain](https://docs.langchain.com/oss/python/langchain/overview) – Integrations and composable components for LLM application development.
- [LangSmith](https://www.langchain.com/langsmith) – Agent evaluation, observability, debugging, and monitoring.
- [LangSmith Deployment](https://docs.langchain.com/langsmith/deployments) – Deploy and scale long-running, stateful workflows.

## Documentation

- [LangGraph Documentation](https://docs.langchain.com/oss/python/langgraph/overview)
- [Python API Reference](https://reference.langchain.com/python/langgraph)
- [LangGraph Quickstart](https://docs.langchain.com/oss/python/langgraph/quickstart)
- [Chat LangChain](https://chat.langchain.com/)

**Discussions:** Visit the [LangChain Forum](https://forum.langchain.com/) to connect with the community.

## Additional Resources

- [Guides](https://docs.langchain.com/oss/python/learn) – Tutorials and practical examples.
- [LangChain Academy](https://academy.langchain.com/courses/intro-to-langgraph) – Free structured learning resources.
