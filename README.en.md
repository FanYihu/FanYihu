<img src="./assets/ridge.svg" width="100%" alt="FanYihu · Backend and AI Agents">

[中文](https://github.com/FanYihu) · [Repositories](https://github.com/FanYihu?tab=repositories) · [Merged pull requests](https://github.com/search?q=author%3AFanYihu+is%3Amerged+is%3Apublic&type=pullrequests)

Hi, I’m **FanYihu**. I build backend services in Java and Python. I’m writing a coding agent from scratch to explore a question: **If it fails at step ten, can it pick up where step nine left off?**

### Projects

**[MiCode](https://github.com/FanYihu/MiCode)**　`Python`　`MCP`  
A tool-calling loop that grew into a coding agent with memory, permission checks, and checkpoints. Replay a session to inspect each tool call and its result.

**[AI Quote Bot](https://github.com/FanYihu/ai-quote-bot-langgraph)**　`LangGraph`　`FastAPI`  
The agent asks for missing details about a certification audit. A rules engine calculates the audit days and fees so each line of the quote can be checked. See the [earlier version](https://github.com/FanYihu/ai-quote-bot).

**[Paper Format Skill](https://github.com/FanYihu/paper-format-skill)**　`DOCX`　`PDF`  
Extracts formatting rules from a thesis template, applies them to a Word document, and reports what still needs attention.

### Merged into LangGraph4j

- **[Preserving state across hash collisions · #448](https://github.com/langgraph4j/langgraph4j/pull/448)** — In Java, `"FB"` and `"Ea"` share a hash code. I used that pair to reproduce a dropped value, fixed the equality check, and added a regression test.
- **[Corrective RAG tutorial · #472](https://github.com/langgraph4j/langgraph4j/pull/472)** — What happens when retrieval misses? A runnable notebook and tests walk through grading documents, rewriting the query, and falling back to web search.
