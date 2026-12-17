# Hazret Saçan

**Full-Stack Software Engineer · Backend, Automation & AI-Assisted Development**

[Portfolio](https://hzsacan.github.io/en/) · [LinkedIn](https://www.linkedin.com/in/hazret-sacan) · [Email](mailto:sacanhazret@gmail.com)

## About Me

I'm a Computer Engineering graduate from Istanbul Medeniyet University. I build web, mobile and desktop applications, from the first database schema through deployment and maintenance.

I co-founded [HyperfocusHQ](https://hyperfocushq.net/), a two-person engineering team, and lead development of our first product, **Hyperfocus Pusula**. I shipped the first web release in about six weeks. We're now testing the Android app in a closed pilot.

## Featured Projects

### <img src="assets/pusula.svg" width="26" height="26" alt=""> Hyperfocus Pusula

[Web app](https://pusula.hyperfocushq.net/) · [HyperfocusHQ](https://hyperfocushq.net/) · [GitHub organization](https://github.com/HyperfocusHQ)

Pusula helps students preparing for Türkiye's university entrance exam (YKS) track practice scores, spot weak topics and decide what to study next.

- **Offline sync.** Students can save results without a connection. I built a SQLite queue on Android and made API writes idempotent so retries don't create duplicate results.
- **API design.** I designed the NestJS API and PostgreSQL schema. Versioned TypeScript contracts and a shared API client keep React and React Native in sync across four repositories.
- **Operations.** I deployed the web app on Cloudflare Workers and the API on Render. I added Google sign-in, two-factor authentication and database readiness checks. I also manage schema migrations. GitHub Actions runs integration tests and scheduled maintenance.

<details>
<summary>Preview the web and mobile layouts · Sample data</summary>

<p align="center">
  <img src="assets/pusula-preview.jpg" width="460" alt="Pusula sample screens showing a student's score trend and results by subject">
</p>
</details>

### <img src="assets/labelgun.png" width="24" height="26" alt=""> LabelGun

[Web demo](https://app.labelgun.dev/) · [Web source](https://github.com/BoundlessJuniors/data-labeling-platform-web) · [Desktop source](https://github.com/BoundlessJuniors/data-labeling-platform-desktop)

My **TÜBİTAK 2209-A** undergraduate research project connects clients with image annotators through a web marketplace and an offline desktop editor.

- I built the marketplace, from dataset uploads and contracts to quality review, revisions and export.
- I used time-limited task leases to coordinate annotators. The API checks a hash of each submission so retries don't duplicate work. BullMQ workers backed by Redis normalize annotations before review.
- I co-developed the Electron editor. It saves work locally in SQLite and runs the Segment Anything Model (SAM) on the user's machine with ONNX Runtime.

<details>
<summary>Explore the desktop editor · Illustrated example</summary>

<p align="center">
  <img src="assets/labelgun-example.svg" width="720" alt="Diagram of the LabelGun editor with a bounding box around a cylinder and a polygon around a cube">
</p>
</details>

### Nurederm · Workflow Automation

[Source code](https://github.com/HzSACAN/nurederm-case) · [n8n workflow](https://github.com/HzSACAN/nurederm-case/blob/main/B-n8n/workflow.json) · [Run results](https://github.com/HzSACAN/nurederm-case/blob/main/B-n8n/tarama-sonucu.png)

For a technical assessment, I built a rule-based TypeScript CLI that classifies customer messages, drafts replies and flags cases for human review when needed. A separate n8n price-tracking workflow collected **117 products across 20 pages** in a test run.

## How I Work with AI Coding Agents

I write architecture decision records (ADRs) and define acceptance criteria for each task. I use OpenAI Codex and Claude Code to implement changes and write tests, then ask a separate agent to review the diff. I make the final technical decisions, check CI results and test critical flows manually before release.

## Tech Stack

| Area | Technologies |
| --- | --- |
| Languages | TypeScript, JavaScript, C#, SQL |
| Backend | Node.js, NestJS, Express.js, ASP.NET Core |
| Web & mobile | React, Vue 3, Vite, Tailwind CSS, React Native, Expo |
| Desktop | Electron, Konva.js, SQLite |
| Data & background jobs | PostgreSQL, Prisma, Redis, BullMQ |
| Architecture | REST APIs, modular monoliths, background jobs, offline sync |
| Infrastructure | Docker, GitHub Actions, Cloudflare Workers, R2, Render |
| AI & automation | Codex, Claude Code, ONNX Runtime, SAM, n8n |

## Currently Exploring

I'm learning Rust through [systems programming exercises](https://github.com/HzSACAN/rust-systems-lab) and [PyrusFlow](https://github.com/HzSACAN/PyrusFlow), a visual workflow engine where I'm experimenting with graph validation and execution.

## Opportunities

I'm based in **Istanbul** and open to **junior backend or full-stack roles**. I'd like to work with an experienced team building products that people use every day. [Get in touch](mailto:sacanhazret@gmail.com).<img src="https://hazret-profile-counter.asklanhazret51.workers.dev/badge.svg?source=profile" width="1" height="1" alt="">
