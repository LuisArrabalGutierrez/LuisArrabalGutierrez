Skip to content
LuisArrabalGutierrez
LuisArrabalGutierrez
Repository navigation
Code
Issues
Pull requests
Agents
Actions
Projects
Wiki
Security and quality
Insights
Settings
LuisArrabalGutierrez/LuisArrabalGutierrez is a special repository: its README.md will appear on your profile!
LuisArrabalGutierrez
/
README.md
in
main

Edit

Preview
Indent mode

Spaces
Indent size

2
Line wrap mode

Soft wrap
Editing README.md file contents
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
### AI & Backend Systems Engineer

I build deterministic backend infrastructure around non-deterministic models—focusing on low-latency retrieval, multi-agent orchestration, and hardened execution sandboxes.

- **Currently:** Software & AI Engineer Intern at **Cívica Software** (multi-agent LangGraph & MCP benchmark pipelines, SHA-256 deduplication, and production LLM observability in PostgreSQL) + B.S. in Computer Engineering at the **University of Granada**.
- **Research:** Published technical benchmark report on Zenodo — [*Isolation versus Interactive Latency: Evaluating a Warm-Pool Docker Sandbox for an LLM Programming Tutor*](https://doi.org/10.5281/zenodo.24987062).
- **Portfolio:** [luisarrabalgutierrez.vercel.app](https://luisarrabalgutierrez.vercel.app) · **LinkedIn:** [linkedin.com/in/luis-arrabal](https://www.linkedin.com/in/luis-arrabal)

---

### Featured Systems

| Project | Architecture & Engineering Focus | Key Metrics |
| :--- | :--- | :--- |
| **[Tutor AI](https://tutor-ai-ugr.vercel.app)** | Cloud-native C++/Linux IDE & Socratic tutor (`FastAPI`, `WebSockets`, `pgvector`, single-use `Docker` warm pool, `gVisor` benchmarks) | **65% lower** median container startup (`258 ms → 89.8 ms`), **100/100** adversarial attacks blocked, **78 ms** hybrid RAG retrieval (`0.94 Recall@3`) |
| **[GeoRide AI](https://georide-ai.vercel.app)** | Asynchronous ride-hailing routing platform (`TypeScript`, `Node.js`, `Redis`, `BullMQ`, `Groq`) | Decoupled slow geospatial & LLM inference workers from the main event loop under traffic spikes |
| **[AI Web Scanner](https://aiwebscanner.vercel.app)** | Automated web performance diagnostic engine (`PageSpeed API` + conditional LLM optimization strategies) | Rule-based pre-filtering to trigger LLM synthesis only on actionable bottlenecks |

---

### Core Stack

- **AI & Retrieval:** LangGraph, Model Context Protocol (MCP), PostgreSQL (`pgvector` HNSW), Gemini API, Groq, Input/Output Guardrails
- **Backend & Systems:** Python (`FastAPI`, `Pydantic`, `uv`), C++, TypeScript, Node.js, WebSockets, Redis, BullMQ
- **Infrastructure:** Docker (`cgroups`, read-only rootfs, `tmpfs`), Podman, gVisor, Linux, GitHub Actions

Use Control + Shift + m to toggle the tab key moving focus. Alternatively, use esc then tab to move to the next interactive element on the page.
Ningún archivo seleccionado
Attach files by dragging & dropping, selecting or pasting them.
