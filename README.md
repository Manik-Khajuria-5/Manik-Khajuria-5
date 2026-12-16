<div align="center">

# Hi, I'm Manik Khajuria 👋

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

- Software Developer @ **FOSSASIA** and **KalamDB**, with **1 year of experience** shipping production code
- **Google Summer of Code 2026** @ **FOSSASIA**, working on **Visdom**, created by **Facebook AI Research (FAIR)**
- **ICPC Asia West Regionalist 2026**
- **150+ merged pull requests** and **85,000+ lines added** to open-source projects used in **production**
- **Codeforces Expert** (1694), with a best finish of **Rank 148** in Round 1131 (Div. 3) and **2000+ DSA problems** solved
- Comfortable with **Distributed Systems**, **System Design**, and **Low-Level Design**, from storage to event-driven services
- Strong interest in **Systems Engineering**, **Operating Systems**, and **Computer Networking**
- **AI agents:** multi-agent orchestration, tool calling, MCP, and evals
- **3× NDA SSB Finalist** and **All India Rank 2000** in the IISER Aptitude Test 2024
- B.Sc. Computer Science @ **BITS Pilani** (2025 - 2028)
- Previously Civil Engineering @ **NIT Jalandhar** (2024 - 2025), through JEE Main 2024

---

## Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=cpp,python,ts,js,react,nextjs,tailwind,nodejs,express,fastapi,bun,postgres,mongodb,redis,prisma,docker,aws,cloudflare,linux,git,github&perline=7" alt="C++, Python, TypeScript, JavaScript, React, Next.js, Tailwind CSS, Node.js, Express, FastAPI, Bun, PostgreSQL, MongoDB, Redis, Prisma, Docker, AWS, Cloudflare, Linux, Git, GitHub" />

</div>

---

## Experience

<table>
<thead>
<tr><th align="left">Role</th><th align="left">Organization</th><th align="left">When</th><th align="left">Work</th><th>Merged PRs</th></tr>
</thead>
<tbody>
<tr>
<td>Software Developer</td>
<td><a href="https://github.com/kalamdb/KalamDB">KalamDB</a></td>
<td>Nov&nbsp;2026&nbsp;&#8209;&nbsp;Present</td>
<td>Building the Python SDK for a realtime SQL database written in Rust, and fixing bugs in its SQL parsing and admin UI</td>
<td align="center"><a href="https://github.com/kalamdb/KalamDB/pulls?q=is%3Apr+is%3Amerged+author%3AManik-Khajuria-5">13</a></td>
</tr>
</tbody>
<tbody>
<tr>
<td>Software Developer, Google Summer of Code 2026</td>
<td><a href="https://github.com/fossasia/visdom">FOSSASIA</a></td>
<td>Apr&nbsp;2026&nbsp;&#8209;&nbsp;Present</td>
<td>Performance, async I/O and experiment tracking for Visdom, the ML visualization tool created by Facebook AI Research (Meta)</td>
<td align="center"><a href="https://github.com/fossasia/visdom/pulls?q=is%3Apr+is%3Amerged+author%3AManik-Khajuria-5">120+</a></td>
</tr>
</tbody>
<tbody>
<tr>
<td>Software Engineer</td>
<td>K.R. Mangalam</td>
<td>Mar&nbsp;2026&nbsp;&#8209;&nbsp;Apr&nbsp;2026</td>
<td>Academic management system for students, courses and admins, using Next.js, Drizzle ORM and Cloudflare R2</td>
<td align="center">-</td>
</tr>
</tbody>
<tbody>
<tr>
<td>Open Source Developer</td>
<td><a href="https://github.com/plone">Plone</a></td>
<td>Dec&nbsp;2025&nbsp;&#8209;&nbsp;Feb&nbsp;2026</td>
<td>Moved Volto components from React classes to functional components, plus fixes in plone.restapi</td>
<td align="center"><a href="https://github.com/search?q=org%3Aplone+is%3Apr+is%3Amerged+author%3AManik-Khajuria-5&amp;type=pullrequests">19</a></td>
</tr>
</tbody>
</table>

---

## GSoC 2026: Performance Engineering on Visdom

Saving one large plot used to stall the server for everyone. I moved the disk work off the main thread over 15 PRs, then benchmarked the slow CPU paths and fixed them.

- **475x** faster point validation, by vectorizing the per-point checks
- **183x** faster metric logging, by loading history lazily and batching writes
- **36x** faster repeat searches, by caching run metadata
- **14x** faster live updates to 32 tabs, by encoding each update once
- **11x** faster import, by loading PyTorch only when needed

I also built the hyperparameter table for comparing runs and took the Python tests from 0 to 3,126. Details are in the [full GSoC report](https://gist.github.com/Manik-Khajuria-5/234d41b76d3deb82b6dadc438cfbae04).

---

## Projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://crafter-swart.vercel.app"><img src="https://raw.githubusercontent.com/Manik-Khajuria-5/Manik-Khajuria-5/main/crafter.png" alt="Crafter home page" width="100%" /></a>
<h3><a href="https://crafter-swart.vercel.app">Crafter</a></h3>
<p><b>AI app builder</b></p>
<p>Turns natural language prompts into working web apps. An autonomous coding agent creates the project, writes the code, runs commands, and fixes errors.</p>
<p>
<a href="https://crafter-swart.vercel.app"><img src="https://img.shields.io/badge/Live_Website-E0502A?style=for-the-badge" alt="Crafter live website" /></a>
<a href="https://github.com/Manik-Khajuria-5/Crafter"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Crafter source code" /></a>
</p>
</td>
<td width="50%" valign="top">
<a href="https://voxora-six-hazel.vercel.app"><img src="https://raw.githubusercontent.com/Manik-Khajuria-5/Manik-Khajuria-5/main/voxora.png" alt="Voxora home page" width="100%" /></a>
<h3><a href="https://voxora-six-hazel.vercel.app">Voxora</a></h3>
<p><b>Real-time voice AI</b></p>
<p>Voice agent platform for browser and phone, with streaming STT, LLM, and TTS, interruptible conversations, multi-agent orchestration, and long-term memory.</p>
<p>
<a href="https://voxora-six-hazel.vercel.app"><img src="https://img.shields.io/badge/Live_Website-007E85?style=for-the-badge" alt="Voxora live website" /></a>
<a href="https://github.com/Manik-Khajuria-5/Voxora"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Voxora source code" /></a>
</p>
</td>
</tr>
<tr>
<td colspan="2" valign="top">
<h3><a href="https://github.com/Manik-Khajuria-5/Confluxio">Confluxio</a></h3>
<p><b>Event-driven notification microservice</b></p>
<p>Built on Redis Streams and BullMQ priority queues. Workers send email via Resend with retries, backoff, and delivery tracking.</p>
<p>
<a href="https://github.com/Manik-Khajuria-5/Confluxio"><img src="https://img.shields.io/badge/Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Confluxio source code" /></a>
</p>
</td>
</tr>
</table>

---

## GitHub Stats

<div align="center">

<img src="https://streak-stats.demolab.com?user=Manik-Khajuria-5&theme=github-dark-blue&hide_border=true" alt="GitHub contribution streak" />

</div>
