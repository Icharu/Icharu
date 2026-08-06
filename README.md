<div align="center">

<!-- Swap this for your dithered hedge GIF once uploaded:
     <img src="assets/hedge.gif" width="100%" alt="" /> -->
<img src="https://capsule-render.vercel.app/api?type=rect&color=22c55e&height=4&section=header" width="100%" alt="" />

# Ícaro de Jesus

**Computer Engineering** &nbsp;•&nbsp; **Scientific Researcher @ UEMA**

<sub>📍 São José de Ribamar — Maranhão, Brasil</sub>

<a href="https://github.com/Icharu">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=2800&pause=900&color=22C55E&center=true&vCenter=true&width=720&lines=Building+reliable+systems+for+ecological+research;Java+%2B+Spring+Boot+%2B+TypeScript+full-stack;Geospatial+data+%E2%80%94+PostgreSQL+%2F+PostGIS;Trilingual+%E2%80%94+PT+%C2%B7+EN+%C2%B7+FR" alt="typing" />
</a>

<br/><br/>

<a href="https://www.linkedin.com/in/icarodejesus/"><img src="https://img.shields.io/badge/LinkedIn-0d1117?style=for-the-badge&logo=linkedin&logoColor=22c55e" alt="LinkedIn" /></a>
&nbsp;
<a href="http://lattes.cnpq.br/9220843520438459"><img src="https://img.shields.io/badge/Lattes-0d1117?style=for-the-badge&logo=googlescholar&logoColor=22c55e" alt="Lattes" /></a>
&nbsp;
<a href="https://icarodejesus.com"><img src="https://img.shields.io/badge/Portfolio-0d1117?style=for-the-badge&logo=firefoxbrowser&logoColor=22c55e" alt="Portfolio" /></a>
&nbsp;
<a href="https://www.instagram.com/aliveicarus/"><img src="https://img.shields.io/badge/Instagram-0d1117?style=for-the-badge&logo=instagram&logoColor=22c55e" alt="Instagram" /></a>

<img src="https://komarev.com/ghpvc/?username=Icharu&label=Profile+views&color=22c55e&style=flat-square&labelColor=0d1117" alt="views" />
&nbsp;
<img src="https://img.shields.io/github/followers/Icharu?label=Followers&style=flat-square&color=22c55e&labelColor=0d1117" alt="followers" />

<img src="https://capsule-render.vercel.app/api?type=rect&color=22c55e&height=2&section=footer" width="100%" alt="" />

</div>

## 👋 Introduction

I'm a **Computer Engineering student** and **scientific researcher at UEMA** (Universidade Estadual do Maranhão), working where software engineering meets environmental science.

My focus is the unglamorous half of research software: **data integrity, observation provenance, and systems that stay correct as datasets grow.** Most of my work lands on ecological and biodiversity data — including contributions to platforms supporting the **Reserva Biológica do Gurupi**, the only biological reserve in northeastern Brazil.

I build across the stack, but I'm happiest in the backend and the database layer, where the guarantees live.

## 🚀 Projects

### 🔬 LAPS — Signal Acquisition & Processing Laboratory

> Full-stack platform for UEMA's **Laboratório de Aquisição e Processamento de Sinais**: public site, researcher network visualization, manager dashboard, and member portal — all backed by a single Spring Boot API.

<table>
<tr>
<td valign="top" width="52%">

**🧩 Highlights**
- 🎨 Interactive **researcher constellation** — seeded-random anchors, draggable nodes with spring-back, pan + cursor-anchored zoom, tier-cascade hover (head ↔ doctorate ↔ master ↔ undergrad)
- 🌐 **Tri-lingual public site** (PT / EN / FR), live-switching i18n via `useSyncExternalStore` — no reloads
- 🤖 **Auto-translation pipeline** — managers write Portuguese bios; the backend fills EN/FR on save
- 🔐 **JWT-cookie auth** (`SameSite=Lax`, HttpOnly), MANAGER-gated `/admin/**`, audit log on every mutation
- 📷 **Photo-upload pipeline** — multipart endpoint, UUID-named files, path-traversal-safe
- 🔍 **Searchable researcher picker** — dependency-free weighted matcher (word-prefix + substring + initials + slug + email)

</td>
<td valign="top" width="48%">

**🛠️ Stack**

| Layer | Tech |
|---|---|
| Backend | Java 21 · Spring Boot 3.4 · Spring Security · JPA · Flyway |
| Database | MySQL 8 |
| Frontend | React 18 · TanStack Start / Router / Query · TypeScript · Vite |
| Visuals | framer-motion · Canvas2D (Langevin dynamics) · SVG |
| Tooling | Maven · Bun · Cloudflare Workers · Tailwind · shadcn/ui |

</td>
</tr>
</table>

### ⚙️ [Slipstream](https://github.com/Icharu/slipstream) — CI/CD Pipeline Events Dashboard

> Real-time pipeline observability: webhook → signature check → Kafka → Redis + Postgres → live SSE dashboard, with DORA metrics computed on top.

- 🔐 **HMAC-SHA256 / token signature validation** — constant-time, fails closed
- 🔀 **Normalizes GitHub + GitLab webhooks** into a single `CiEvent` schema
- 📨 **Kafka** producer (`acks=all`, idempotent, partitioned by `repo:branch`) with Redis `SETNX` dedup and a dead-letter topic after 3 retries
- 📡 **Server-Sent Events** broadcast — 15s heartbeat, 30-min emitter timeout
- 📊 **DORA metrics** — deploy frequency, lead time, change failure rate, MTTR; snapshotted every 15 min
- 🚦 **Per-IP token-bucket rate limiter** on webhook endpoints
- ✅ Unit tests on both normalizers, signature validation and DORA math + a **Testcontainers** integration test

`Java 17` · `Spring Boot 3` · `Kafka` · `Redis` · `PostgreSQL` · `Docker`

### 🧠 [Retrieval-Augmented Generation](https://github.com/Icharu/retrieval-augmented-generation) — Local RAG Assistant

> A fully local retrieval-augmented generation stack — no external API calls, no data leaving the machine.

- 🗂️ Document ingestion → embedding → vector retrieval → grounded answers
- 🔁 **SSE token streaming** for responsive output
- 🖥️ Runs entirely offline on local models

`Ollama` · `Llama` · `AnythingLLM` · `Python`

## 🔬 Current Focus

- 🌿 **Ecological data systems** — data integrity, observation provenance, geospatial modeling
- 🗺️ **Spatial data science** — PostGIS, sampling design, geostatistics
- 🎓 **Scientific research at UEMA** — signal processing, applied AI, biodiversity informatics
- 🧪 **Graph-based scientific visualization** — see the LAPS researcher constellation above

## 🧠 Tech

**Backend**

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![Hibernate](https://img.shields.io/badge/JPA_/_Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

**Frontend**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TanStack](https://img.shields.io/badge/TanStack-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwindcss&logoColor=white)

**Data & Infrastructure**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![PostGIS](https://img.shields.io/badge/PostGIS-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

## 🗣️ Languages

![Portuguese](https://img.shields.io/badge/Português-Native-009C3B?style=for-the-badge&logoColor=white)
![English](https://img.shields.io/badge/English-C2-012169?style=for-the-badge&logoColor=white)
![French](https://img.shields.io/badge/Français-B2-002395?style=for-the-badge&logoColor=white)

## 📊 Stats

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=Icharu&show_icons=true&theme=github_dark&hide_border=true&icon_color=22c55e&title_color=22c55e&count_private=true" alt="stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Icharu&layout=compact&theme=github_dark&hide_border=true&title_color=22c55e&langs_count=8" alt="languages" />

<img src="https://streak-stats.demolab.com?user=Icharu&theme=dark&background=0d1117&ring=22c55e&fire=22c55e&currStreakLabel=22c55e&hide_border=true" alt="streak" />

</div>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=22c55e&height=2&section=footer" width="100%" alt="" />

<sub>Open to research collaborations, internships, and developer roles.</sub>

</div>
