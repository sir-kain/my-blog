---js
const title = "Projects";
const description = "Case studies: designing and architecting digital platforms for the public sector in Senegal, and taking over legacy projects for European clients.";
---
[About](/en/) · [Services](/en/services/) · [Articles](/en/blog/) · [Version française](/realisations/)

# Projects

For each project: the problem I started from, what I designed, and the decisions that matter. Code is only the last step.

## Case studies

### A shared tools platform for the Ministry of Public Service

<p class="cas-meta">Ministry of Public Service, Senegal · 2026 · Architect and lead developer · Go, OpenID Connect (Ory Hydra), LiveKit, ONLYOFFICE, Matrix, GlitchTip, Docker, Traefik</p>

**The problem.** Every application at the ministry needed the same building blocks: signing civil servants in, running a video call, co-editing a letter, tracking errors. Rebuilding them in each project is costly and scatters the data.

**What I designed.** A platform of shared tools, hosted by the ministry, that any application can embed with a simple iframe:

- **FP-identité**: single sign-on for civil servants over OpenID Connect, with a one-time code sent by email or SMS;
- **FP-visio**: video conferencing;
- **FP-word**: collaborative editing of Word documents;
- **FP-monitoring**: error tracking for every platform;
- **FP-chat**: messaging for civil servants;
- **FP-Bot**, a prototype: an assistant that answers questions about legal texts and careers, citing its sources, with an AI model running on premises.

**Key decisions.**

- **Assemble proven open source components instead of rewriting everything.** Ory Hydra (OpenID certified) handles the sign-in protocol, LiveKit the video, ONLYOFFICE the editing, Matrix the chat, GlitchTip the error tracking. My code focuses on what is specific to the ministry.
- **Keep the data at the ministry**: everything is self-hosted, including the assistant's AI model.
- **One shared foundation for every service** (configuration, admin, visual identity, clickjacking protection) in a single repository. A new tool inherits all of it from day one.
- **Reproducible releases**: each service ships from a Git tag through GitHub Actions.

**Status.** Video, document editing and error tracking are in production. Single sign-on and chat are online. The assistant still runs locally.

### FP-Services: a configurable workflow engine for administrative procedures

<p class="cas-meta">Ministry of Public Service, Senegal · 2026 · Architect and lead developer · Laravel, Filament, PostgreSQL, Astro, React</p>

**The problem.** Each administrative procedure (filing a request, processing it, approving a letter, answering the citizen) is usually hand-coded, one application at a time. Adding a procedure means starting a new project.

**What I designed.** An engine where **a procedure is configuration, never code**: request type, versioned form, required documents, approval circuit made of stations, letter templates. Citizens file on a portal, staff process the file in a back-office, and the circuit ends with a letter delivered as a PDF.

**Key decisions**, each recorded in an architecture decision record (40+ ADRs):

- **A modular monolith** split into nine business domains (organisation, circuit, case file, committee…) rather than microservices: simpler to run for a small team, without mixing responsibilities.
- **A 37-table data model**, with forms stored as JSON (jsonb) rather than a hard-to-query EAV model.
- **Integrity enforced by the database**, not only by application code.
- **An append-only audit log**, and role-based masking of identities, enforced server-side.
- **Reuse of the ministry's shared tools** for sign-in, letter templates, committee video calls and error tracking.

**Status.** In design and development, not yet in production. It is also the subject of my Master's thesis, with a first real case at the ministry's DACED division.

### Bewi: taking over and evolving a large legacy project

<p class="cas-meta">Client of TheCodingMachine (Paris), remote · 2022 – 2026 · Tech lead · Symfony, Vue.js</p>

**The problem.** A large, ageing application that had to keep evolving without a rewrite.

**My role.** As tech lead I owned technical decisions, code reviews and team coordination: stabilise what exists, then evolve it step by step.

### e-senegal.sn: the national portal for online procedures

<p class="cas-meta">Sénégal Numérique (formerly ADIE) · 2020 – 2022 · Front-end developer · HTML/CSS, Nuxt (Vue.js), AWS</p>

Senegal's national portal for online administrative procedures, first launched as Sénégal Services, now [e-senegal.sn](https://e-senegal.sn). The back end was a team effort; I built the front end alone from a blank page in about three months: hand-coded HTML/CSS from the mockup, then moved to Nuxt for the dynamic parts. I also worked on the AWS deployment.

In August 2024, someone shared a page of the portal on X. I replied "I built this site from A to Z": [the post](https://x.com/_sir_kane/status/1829916996718252103) passed 100,000 views. Good proof that people do use a well-designed public service.

### Cloud Resource Manager: provisioning AWS from a web interface

<p class="cas-meta">Exam project · 2026 · Laravel, Filament, Terraform, GitLab CI/CD, AWS</p>

An application that creates and deletes AWS resources (EC2, S3, RDS) without the AWS console. The architectural idea: the application never touches AWS directly, it **triggers a CI/CD pipeline** that runs Terraform, so the infrastructure stays described as code and every action is traced. [Write-up, in French](/blog/examcloud/).

## Other projects

- **GIRAFE and e-Service** (Ministry of Public Service, since 2022): evolving the government's civil servant management system (Java microservices, Angular) and the online procedures for civil servants.
- **MET and Atlas Blue** (clients of TheCodingMachine, 2022 – 2026): full-stack Symfony / Vue.js development.
- **PGDE** (Ministry of Public Service, internship, 2018): platform where candidates apply online for civil service jobs, with a back-office and statistics. Symfony, Sonata Admin.
- **CMSFP** (civil service health centre, internship, 2018): patient records with consultations, prescriptions, lab tests, pharmacy and PDF printing. Symfony.
- **Cargovizion** (2024): shipping container tracking application, also the subject of my Bachelor's thesis.
- **CoinAfrique** (2018 – 2020): front-end lead on a classified ads platform operating in several African countries.

## Open source

- **[vscode-mediaplayer](https://github.com/sir-kain/vscode-mediaplayer)**: a VS Code extension to play podcasts and music from the editor, over 7,000 installs.
- Contributions to **Symfony** and **Doctrine**.
- More on [GitHub](https://github.com/sir-kain).
