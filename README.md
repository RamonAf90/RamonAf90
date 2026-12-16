<h1 align="center">Rahman Amani Fard</h1>

<p align="center">
  <b>Full-stack engineer</b> &nbsp;·&nbsp; Python / Go / TypeScript &nbsp;·&nbsp; kood/Sisu graduate
</p>

<p align="center">
  I build production-shaped web systems — authentication, payments, real-time messaging,
  AI features — and I ship them tested, containerised and documented.
</p>

<p align="center">
  <a href="https://linkedin.com/in/ramon-amanifard"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Rahman%20Amani%20Fard-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:R.Amanifard@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-R.Amanifard@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white"></a>
</p>

---

## What I work on

I came to software from a background in **digital marketing**, which is why I care as much about
the product a user meets as about the system behind it. Most of what you will find here is
**full-stack**: a real database, a real auth layer, a real test suite, and a `docker compose up`
that brings the whole thing up on your machine.

Three themes run through the work:

- **Systems that have to be safe to put on the internet** — HTTPS, 2FA, encryption at rest,
  input validation, accessibility, load profiles with measured bottlenecks.
- **Real-time** — WebSocket game state, live chat, race timing, presence.
- **Generative AI as a feature, not a demo** — function calling, RAG over pgvector,
  sequential prompting, with deterministic fallbacks when the model is unavailable.

---

## Featured projects

### 🛒 [i-love-shopping](https://github.com/RamonAf90/i-love-shopping3) — B2C e-commerce platform
> `Python` `FastAPI` `PostgreSQL` `Next.js 16` `React 19` `Stripe` `Docker` `nginx` `k6`

My largest project: a complete home-and-furniture storefront plus the admin back office that runs
it — catalogue tree, order book, refund desk, roles, review moderation, bulk upload.

What makes it more than a CRUD app:

- **HTTPS end to end**, TOTP two-factor required of every administrator
- **Encryption at rest** across all 26 personal-data columns
- **WCAG 2.1 AA** with contrast *computed* in the test suite rather than asserted in prose
- **Stripe payments**, a background job queue, CDN delivery and full-text search
- **4 k6 load scenarios** whose thresholds are the specification's own performance objectives —
  including a bottleneck that was found, fixed, and measured again
- **~3,300 automated tests** (2,070 backend, 859 frontend, 372 browser) and a `make clean-clone`
  target that re-runs everything inside a *fresh clone of the remote*, because passing on my
  laptop proves less than people think — it caught two real defects that 42 stages of green runs
  had missed
- **19 design documents** covering the ERD, threat model, encryption, TLS, load testing and more

*Built in three cumulative stages — [Foundation](https://github.com/RamonAf90/i-love-shopping1) →
[Commerce](https://github.com/RamonAf90/i-love-shopping2) →
[Experience](https://github.com/RamonAf90/i-love-shopping3). The third repository contains all of the
first two, so start there.*

---

### 🤖 [Wellness Platform](https://github.com/RamonAf90/ai-assistant) — generative-AI health suite
> `Python` `FastAPI` `PostgreSQL` `pgvector` `OpenAI` `Docker`

A three-stage platform that turns health data into advice, ending in a conversational assistant
that answers questions about a user's own data **entirely through function calling** — the model
never touches the database directly.

- **Health analytics** — BMI and a weighted Wellness Score, with goal-aware AI insights and a
  deterministic fallback when no model is reachable
- **AI meal planning** — recipe management and nutritional analysis using sequential prompting
  and **RAG over pgvector**
- **A hardened auth layer** — email verification, JWT with refresh-token rotation, session
  idle-timeout, password reset, optional TOTP 2FA and two OAuth providers
- A strict **two-layer architecture** keeping the AI layer and the data layer apart

*Cumulative in the same way — [numbers-dont-lie](https://github.com/RamonAf90/numbers-dont-lie) →
[counting-calories](https://github.com/RamonAf90/counting-calories) →
[ai-assistant](https://github.com/RamonAf90/ai-assistant).*

---

### 💬 [Match-Me](https://github.com/RamonAf90/matchMe) — recommendation & real-time chat
> `React` `TypeScript` `Vite` `Express` `Prisma` `PostgreSQL` `Socket.IO`

A team-built platform that matches users on profile data and opens a real-time chat once they
connect. Bcrypt password hashing, JWT sessions, profile-completion gating, private email
addresses, typing indicators and online presence over WebSockets.

---

### 💣 [Bomberman-Lite](https://github.com/RamonAf90/Bomberman-lite) — real-time multiplayer game
> `Node.js` `Express` `Socket.IO` `DOM rendering`

A 2–4 player Bomberman arena rendered in the **DOM rather than canvas**, built in a team of
three. Multi-room support, bomb timers, lives, scoring, draw detection, and server-authoritative
state kept stable across clients. Deployed on Render.

---

### 🏎️ [RaceTrack](https://github.com/RamonAf90/RaceTrack) — live race management
> `JavaScript` `Node.js` `Socket.IO`

Real-time timing and race control for a go-kart track, with separate interfaces for the front
desk, the safety official, the lap observer and the public leaderboard — all staying in sync as
race modes change between Safe, Hazard, Danger and Finish.

---

### ⚙️ [dot-js](https://github.com/RamonAf90/frontend-framework) — a frontend framework from scratch
> `JavaScript` `ES Modules`

A minimal SPA framework written with **no libraries, no bundler and no build step** — virtual
DOM, routing, state and event handling — plus an example application that exercises every
feature. Written to show how modern frameworks actually work underneath.

---

### 📚 [Literary Lions Forum](https://github.com/RamonAf90/literary-lions-forum) — Go web forum
> `Go` `SQLite` `Docker`

A discussion platform for book lovers, written against the Go standard library: cookie-based
sessions, encrypted passwords, image uploads, categories, likes and personal dashboards.

---

## Go & C fundamentals

Lower-level work, mostly standard library only:

| Project | What it is |
|---|---|
| [stations-pathfinder](https://github.com/RamonAf90/stations-pathfinder) | Train routing over a station graph — multiple **non-overlapping, collision-free** paths |
| [cars-viewer](https://github.com/RamonAf90/cars-viewer) | Car catalogue and comparison site on a Go stdlib backend |
| [ASCII_Art](https://github.com/RamonAf90/ASCII_Art) | ASCII banner generator with a web interface |
| [cypher](https://github.com/RamonAf90/cypher) · [notes](https://github.com/RamonAf90/notes) | Go CLI tools built as group tasks |
| [sprint](https://github.com/RamonAf90/sprint) | Go algorithm and exercise collection |
| [Piscine](https://github.com/RamonAf90/Piscine) | The C piscine — shell and C00–C07 |

---

## Tech

**Languages** &nbsp;
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**Backend** &nbsp;
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)

**Frontend** &nbsp;
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

**Data & infra** &nbsp;
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![nginx](https://img.shields.io/badge/nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

**Testing & quality** &nbsp;
![Pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![k6](https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white)

**AI** &nbsp;
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
&nbsp;·&nbsp; function calling · RAG · sequential prompting · prompt engineering

---

## How I work

- **Tests are part of the deliverable**, not an afterthought — unit, integration, browser and load.
- **Decisions get written down.** Most repositories carry a `docs/` folder explaining the ERD,
  the architecture and why the trade-offs went the way they did.
- **It runs on your machine too** — `docker compose up` or a `Makefile`, with a `.env.example`
  that is enough to start from.
- **Most of this was team work**, under Git with code review — kood/Sisu is a peer-to-peer school.

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=RamonAf90&layout=compact&langs_count=6&hide=perl,c&hide_border=true&card_width=400&theme=github_dark&bg_color=00000000">
    <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=RamonAf90&layout=compact&langs_count=6&hide=perl,c&hide_border=true&card_width=400&title_color=0A66C2" alt="Most used languages: Python, TypeScript, JavaScript, Go, HTML, CSS">
  </picture>
</p>

<p align="center">
  <i>Open to junior / graduate full-stack and backend roles.</i><br>
  <a href="https://linkedin.com/in/ramon-amanifard">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:R.Amanifard@gmail.com">R.Amanifard@gmail.com</a>
</p>
