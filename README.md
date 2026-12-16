# Hi, I'm Akshat 👋

Software engineer in the Netherlands, building **Android Automotive** apps in **Kotlin** for in-car navigation.
Lately I've been digging into **retrieval-augmented generation (RAG)** and the **Model Context Protocol (MCP)**:
how to make AI assistants give answers about real codebases that you can actually trust and check.

## 🔭 Featured project

### [docs-code-rag-mcp](https://github.com/apgenius1001/docs-code-rag-mcp)
A local RAG assistant and MCP server that answers questions about a codebase and its Confluence pages and Jira tickets, with sources.

- Hybrid search (keywords + vectors) over docs, tickets, commits and Kotlin code, all running locally with Ollama
- MCP server, so Claude Code or Claude Desktop can use it as a tool, including code tools that look up real API signatures and check names before showing code
- An evaluation harness with paired runs and confidence intervals, so changes are judged by measurement, not by feel
- On a private set of coding questions, Claude with these code tools scored **0.97**, compared with **0.40** for the local one-shot answerer

`Python` · `Ollama` · `Chroma` · `tree-sitter` · `MCP` · `pytest`

## 🛠️ What I work with

- **Daily:** Kotlin, Jetpack Compose, Android Automotive OS, Gradle, multi-module codebases
- **Also:** Python, C++, LLM tooling (RAG, MCP, local models), evaluation of AI systems

## 📫 Reach me

- LinkedIn:
