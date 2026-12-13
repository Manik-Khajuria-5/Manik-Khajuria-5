<div align="center">

# Hi, I'm Manik 👋

### Software Engineer • GSoC '26 @ FOSSASIA • ICPC Asia West Regionalist '26 • Codeforces Expert

Building backend systems, developer tools, and AI agents.

**Open to Software Engineering roles**

<a href="https://www.linkedin.com/in/manikkhajuria5/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge" alt="LinkedIn" /></a>
<a href="https://x.com/Manik_Khajuria_"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
<a href="mailto:manik.khajuria491@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://codeforces.com/profile/Vasu_5"><img src="https://img.shields.io/badge/Codeforces-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white" alt="Codeforces" /></a>
<a href="https://leetcode.com/u/Manik_khajuria_5/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
<a href="https://gist.github.com/Manik-Khajuria-5/234d41b76d3deb82b6dadc438cfbae04"><img src="https://img.shields.io/badge/GSoC_Report-181717?style=for-the-badge&logo=github&logoColor=white" alt="GSoC 2026 Report" /></a>

</div>

---

## About Me

- Software Developer @ **FOSSASIA** and **KalamDB**, with **1 year of experience** shipping open-source software
- Google Summer of Code 2026 Contributor @ **FOSSASIA**, working on **Visdom**, the data visualization tool created by **Facebook AI Research (FAIR)**
- **150+ merged pull requests** and **85,000+ lines added** to open-source projects used in **production**
- Comfortable with **System Design** and **Low-Level Design**, from storage abstractions to event-driven services
- Strong interest in **Systems Engineering**, **Operating Systems**, and **Computer Networking**
- B.Sc. Computer Science @ **BITS Pilani** (2025 - 2028)
- Previously Civil Engineering @ **NIT Jalandhar** (2024 - 2025)

---

## Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=cpp,python,ts,js,react,nextjs,tailwind,nodejs,express,fastapi,bun,postgres,mongodb,redis,prisma,docker,aws,cloudflare,linux,git,github&perline=7" alt="C++, Python, TypeScript, JavaScript, React, Next.js, Tailwind CSS, Node.js, Express, FastAPI, Bun, PostgreSQL, MongoDB, Redis, Prisma, Docker, AWS, Cloudflare, Linux, Git, GitHub" />

</div>

---

## Experience

| Role | Organization | When | Work | Merged PRs |
| :--- | :--- | :--- | :--- | ---: |
| Software Developer | [KalamDB](https://github.com/kalamdb/KalamDB) | Nov 2026 - Present | Python SDK for a realtime SQL database written in Rust | [13](https://github.com/kalamdb/KalamDB/pulls?q=is%3Apr+is%3Amerged+author%3AManik-Khajuria-5) |
| Software Developer, Google Summer of Code 2026 | [FOSSASIA](https://github.com/fossasia/visdom) | Mar 2026 - Nov 2026<br><sub>GSoC from May</sub> | Visdom, the ML data visualization tool created by Facebook AI Research | [120+](https://github.com/fossasia/visdom/pulls?q=is%3Apr+is%3Amerged+author%3AManik-Khajuria-5) |
| Software Engineer | K.R. Mangalam | Mar 2026 - Apr 2026 | Academic management system for students, courses and admins, built with Next.js, Drizzle ORM and Cloudflare R2 | - |
| Open Source Developer | [Plone](https://github.com/plone) | Dec 2025 - Feb 2026 | Volto (React frontend) and plone.restapi | [19](https://github.com/search?q=org%3Aplone+is%3Apr+is%3Amerged+author%3AManik-Khajuria-5&type=pullrequests) |

### GSoC 2026: Performance Engineering on Visdom

Visdom did its disk work on the same thread that answered requests, so one person saving a large plot stalled everyone else. I moved that work off the main thread over 15 PRs, then built a benchmark harness and went after the slow CPU paths.

| Area | Speedup | What changed |
| :--- | ---: | :--- |
| Point validation | **475×** | Vectorized the per-point checks |
| Logging metrics (4k steps) | **183×** | Loaded history lazily and batched writes |
| Repeat run search | **36×** | Cached run metadata |
| Live updates to 32 tabs | **14×** | Encoded each update once, not once per tab |
| Importing Visdom | **11×** | Loaded PyTorch only when needed |

I also built the hyperparameter table for comparing runs, added run search, and took the Python tests from 0 to 3,126.

[Full GSoC report](https://gist.github.com/Manik-Khajuria-5/234d41b76d3deb82b6dadc438cfbae04)

---

## Projects

| Project | What it does | Built with |
| :--- | :--- | :--- |
| **[Crafter](https://github.com/Manik-Khajuria-5/Crafter)** | Describe an app and a group of agents builds it. Each agent works in its own git worktree, and the code is type-checked after every merge. | React, Elysia, Postgres, BullMQ, E2B |
| **[Voxora](https://github.com/Manik-Khajuria-5/Voxora)** | Voice agents you can talk to in the browser or on a phone call. You can interrupt them, and they remember past conversations. | Next.js, Inngest, E2B |
| **[Confluxio](https://github.com/Manik-Khajuria-5/Confluxio)** | Sends notifications through three priority queues, so urgent ones go first. Failed emails are retried with backoff. | Express, Bun, Redis Streams, BullMQ |

---

## Achievements

- **Google Summer of Code 2026:** Completed with FOSSASIA, working on Visdom, created by Facebook AI Research (Meta) ([final report](https://gist.github.com/Manik-Khajuria-5/234d41b76d3deb82b6dadc438cfbae04))
- **ICPC:** Asia West Regionalist 2026
- **Codeforces:** Expert, rated 1694, with a best finish of Rank 148 in Round 1131 (Div. 3)
- **Problem solving:** 2000+ DSA problems solved, including 588 on LeetCode (112 Hard)
- **NDA SSB:** 3× Finalist
- **JEE Main 2024:** Secured a seat at NIT Jalandhar
- **IISER Aptitude Test 2024:** All India Rank 2000

---

## Engineering Focus

- System Design and Low-Level Design
- Systems engineering, Operating Systems, and Computer Networking
- Backend engineering and event-driven architecture
- Databases, storage, and performance
- AI agents: multi-agent orchestration, tool calling, MCP, and evals
- RAG, embeddings, and vector search with pgvector
- Outside engineering: digital marketing and SEO

---

## GitHub Stats

<div align="center">

<img src="https://streak-stats.demolab.com?user=Manik-Khajuria-5&theme=github-dark-blue&hide_border=true" alt="GitHub contribution streak" />

</div>

---

<div align="center">

*"Building useful software. Solving hard problems. Contributing to open source."*

</div>
