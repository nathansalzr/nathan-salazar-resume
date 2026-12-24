<h1 align="center">
<picture>
<source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="images/name-dark-still.png">
<source media="(prefers-reduced-motion: reduce)" srcset="images/name-light-still.png">
<source media="(prefers-color-scheme: dark)" srcset="images/name-dark.png">
<img src="images/name-light.png" alt="Nathan Salazar" width="760">
</picture>
</h1>

<p align="center">Downey, CA | <a href="mailto:nathansalazar.work@proton.me">nathansalazar.work@proton.me</a> | <a href="https://github.com/nathansalzr">GitHub</a> | <a href="https://www.linkedin.com/in/nathandsalazar">LinkedIn</a> | U.S. Citizen, eligible for security clearance</p>

<h2>PROFESSIONAL SUMMARY</h2>

<p>Computer Science graduate (B.S., California State University, Long Beach, December 2026) targeting entry-level cybersecurity, secure software and software quality roles, including defense programs. Built end-to-end encryption (E2EE) that defeats a demonstrated man-in-the-middle attack, and delivered test-heavy full-stack projects through continuous integration (CI) pipelines on teams of 4 to 6. Brings three years as a director leading a 10-person sales team with monthly revenue accountability. Preparing for CompTIA Security+ (December 2026).</p>

<h2>EDUCATION &amp; CERTIFICATIONS</h2>

<h3>California State University, Long Beach — B.S. Computer Science</h3>
<em>Graduated December 2026</em>

<h3>CompTIA Security+</h3>
<em>Expected Dec 2026</em>

<h2>PROJECTS</h2>

| Project | What it shows | See it |
|---|---|---|
| **CipherWire** | Encryption, and a real attack it defeats | [Code](https://github.com/nathansalzr/CipherWire) |
| **Dime Detective** | Full-stack web app with account security | [Code](https://github.com/nathansalzr/Dime-Detective) |
| **Canvas+** | Integration lead on a larger team | [Code](https://github.com/H1bi-562/Canvas-plus) |
| **Detour LA** | Network analysis on real transit data | [Code](https://github.com/nathansalzr/metro-breakdown) |

<table><tr><td>
<img align="right" src="images/cipherwire.png" alt="A sealed envelope" width="150">
<h3>CipherWire: End-to-End Encrypted Terminal Chat</h3>
<em>Nov 2026</em><br>
CECS 378 Computer Security, CSULB | Lead developer, team of 4 (35 of 36 commits on the main branch)<br>
<code>Python 3.12</code> <code>cryptography</code> <code>Wireshark</code> <code>pytest</code> <code>ruff</code> <code>GitHub Actions</code><br>
<a href="https://github.com/nathansalzr/CipherWire">Code</a> · <a href="https://github.com/nathansalzr/CipherWire/blob/main/docs/security-story.md">Security story</a> · <a href="https://github.com/nathansalzr/CipherWire/blob/main/docs/protocol.md">Protocol</a> · <a href="https://github.com/nathansalzr/CipherWire/blob/main/docs/development-log.md">Development log</a> · <a href="https://github.com/nathansalzr/CipherWire/blob/main/docs/ROADMAP.md">Roadmap</a>
<ul>
<li>Designed a length-prefixed TCP message protocol (4-byte length prefix, UTF-8 JSON, 64 KiB cap), wrote the team's protocol specification, and built the relay server and client with tests</li>
<li>Hardened a teammate's man-in-the-middle (MITM) proxy, adding clean disconnects, error handling, tests and a tamper mode that modifies messages in transit; captured plaintext traffic in Wireshark as evidence of the vulnerability</li>
<li>Implemented end-to-end encryption with X25519 elliptic-curve Diffie-Hellman (ECDH) key exchange, HKDF-SHA256 session key derivation and AES-256-GCM authenticated encryption, so tampered messages and plaintext downgrade attempts are rejected</li>
<li>Added SHA-256 public key fingerprints and a trust-on-first-use (TOFU) key-change alarm, proven against a key-swap attack demo; wrote security tests showing no private key ever crosses the wire through the MITM</li>
<li>Ran pytest and ruff in GitHub Actions continuous integration (CI) on Ubuntu, Windows and macOS; fixed robustness bugs including corrupt key files, Ctrl+C during the handshake and unsafe concurrent socket sends</li>
<li>Built a localhost web UI for the live demo and documented each use case with a development log and evidence folder</li>
</ul>
</td></tr></table>

<table><tr><td>
<img align="right" src="images/dime-detective.png" alt="A dime" width="150">
<h3>Dime Detective: Personal Finance Web App</h3>
<em>Sep 2026 – Dec 2026</em><br>
CECS 443 Software Project Management &amp; Testing, CSULB | Top contributor, team of 5 (40 of 62 commits during the course); developed further independently since<br>
<code>Node.js</code> <code>Express</code> <code>MongoDB</code> <code>React</code> <code>Three.js</code> <code>Vitest</code> <code>Supertest</code> <code>GitHub Actions</code><br>
<a href="https://github.com/nathansalzr/Dime-Detective">Code</a> · <a href="https://github.com/nathansalzr/Dime-Detective#readme">Screenshots and architecture</a> · <a href="https://github.com/nathansalzr/Dime-Detective/blob/main/docs/API.md">API reference</a> · <a href="https://github.com/nathansalzr/Dime-Detective/blob/main/docs/data-model.md">Data model</a> · <a href="https://github.com/nathansalzr/Dime-Detective/blob/main/docs/auth-and-sessions.md">Security decisions</a> · <a href="https://github.com/nathansalzr/Dime-Detective/blob/main/docs/README.md">All documentation</a>
<ul>
<li>Set up the project the team built on: Express API, React client, tests, CI pipeline and roadmap. Teammates built budgets, savings goals and recurring bills</li>
<li>Built the account security: server sessions stored in MongoDB, bcrypt password hashing, protected routes and per-user data isolation, then email verification, password reset by email, limits on login attempts, and AES-256-GCM encryption of names and emails in the database</li>
<li>Built transaction editing with duplicate-safe saves, monthly reports, a 6-month trend API, and a dashboard whose panels load independently with error, retry and slow-load states</li>
<li>Built Case Files, which checks each month against four fixed rules and the user's own history, shows the evidence behind every finding, and forecasts a month-end range only when the data is clear; no AI service is involved</li>
<li>Drew the dashboard charts in 3D with Three.js, loaded on demand with a flat fallback, and added a motion setting that follows the device's reduced-motion preference</li>
<li>Remediated npm audit vulnerabilities by updating body-parser, qs, vite and undici; fixed code-review findings including expired-session handling, failed-save rollback and double submits</li>
<li>Grew the test suite with the team to more than 900 automated tests (Vitest, Supertest, React Testing Library, mongodb-memory-server), gated by a GitHub Actions pipeline (lint, test, build)</li>
<li>Ran Agile sprints with user stories, task IDs, sprint walkthroughs and feature branches merged by pull request</li>
</ul>
</td></tr></table>

<table><tr><td>
<img align="right" src="images/canvas-plus.png" alt="A calendar with busy days standing up" width="150">
<h3>Canvas+: Student Productivity Platform</h3>
<em>Sep 2026 – Dec 2026</em><br>
Team project (CECS 491B), CSULB | Integration lead, team of 5+<br>
<code>TypeScript</code> <code>Next.js</code> <code>React</code> <code>PostgreSQL</code> <code>Drizzle ORM</code> <code>Better Auth</code> <code>Turborepo</code> <code>GitHub Actions</code><br>
<a href="https://github.com/H1bi-562/Canvas-plus">Code</a> · <a href="https://github.com/H1bi-562/Canvas-plus#readme">Overview</a> · <a href="https://github.com/H1bi-562/Canvas-plus/blob/main/docs/onboarding-wizard.md">Onboarding wizard</a>
<ul>
<li>Led final-release integration: merged four teammate feature branches (Google Calendar sync, site blocker, reward settings, smart scheduler and job queue), connected the Smart Scheduler to the background job queue and removed about 500 lines of legacy code</li>
<li>Built Canvas learning management system (LMS) sync: connection by OAuth2 or personal access token with encrypted token storage, and assignment and submission sync that feeds the dashboard and calendar</li>
<li>Built a study timer tied to assignments, and study analytics covering study time, streaks, at-risk work and estimated versus actual time</li>
<li>Built customizable dashboard widgets, selectable themes, an onboarding wizard and an in-app walkthrough</li>
<li>Delivered work through a seven-stage CI pipeline (install, migrate, lint, typecheck, test, integration test, build) in a pnpm/Turborepo monorepo with a web app, Chrome/Firefox extension and job worker, backed by 47 test files, 11 of them integration tests</li>
<li>Updated the team's Requirements Specification (51 pp), Design Document (31 pp) and Test Specification (32 pp) for the final release with version tables and marked changes, and kept the README, User Manual and Developer Guide current</li>
</ul>
</td></tr></table>

<table><tr><td>
<img align="right" src="images/detour-la.png" alt="A rail map with a line around a closed station" width="150">
<h3>Detour LA: Transit Network Resilience Analysis</h3>
<em>Oct 2026 – Dec 2026</em><br>
CECS 427 Dynamic Networks, CSULB | Project manager, team of 6; wrote most of the code (35 of 38 commits)<br>
<code>Python 3.11</code> <code>NetworkX</code> <code>GTFS</code> <code>Streamlit</code> <code>Plotly</code> <code>pytest</code><br>
<a href="https://github.com/nathansalzr/metro-breakdown">Code</a> · <a href="https://github.com/nathansalzr/metro-breakdown#readme">Overview and results</a> · <a href="https://github.com/nathansalzr/metro-breakdown/blob/main/docs/ROADMAP.md">Use-case walkthrough</a> · <a href="https://github.com/nathansalzr/metro-breakdown/tree/main/docs/screenshots">Screenshots</a>
<ul>
<li>Modeled LA Metro's rail network from General Transit Feed Specification (GTFS) schedule data as a NetworkX graph (110 stations, 112 segments), with a data loader, merge rules and sample-data tests</li>
<li>Identified single points of failure using betweenness centrality, articulation points and bridges</li>
<li>Built a resilience simulation comparing random closures (mean of 20 seeded runs) with targeted closures (most connections, busiest station)</li>
<li>Built a Streamlit map app (trip planner, critical stations, stress test) with all logic kept in tested modules</li>
<li>Wrote the requirements, user stories and use cases with acceptance criteria and "done when" checklists, plus the US-2 acceptance tests; reviewed and merged a teammate's rerouting pull request; a teammate's final QA run passed all 98 tests</li>
</ul>
</td></tr></table>

<h2>LEADERSHIP &amp; PROCESS</h2>

<ul>
<li>Held team roles from lead developer (team of 4) and integration lead (team of 5+) to project manager (team of 6) and director (team of 10)</li>
<li>CipherWire: wrote a roadmap of six use cases with "done when" criteria and a Definition of Done, and traced each acceptance criterion to named tests</li>
<li>CipherWire: built the Agile backlog workbook (53 tasks, 89 hours) and use case documentation with acceptance criteria and task breakdowns, and cut scope from four sprints to one, recorded in a scope-change log</li>
<li>Dime Detective: verified every Sprint 1 acceptance criterion manually in the browser against the real database, alongside automated tests</li>
</ul>

<h2>PROFESSIONAL EXPERIENCE</h2>

<h3>Camp Downey Transformation Center — Director</h3>
<em>Sep 2023 – Aug 2026</em>
<ul>
<li>Led a sales team of 10 employees for three years, hiring and training new staff onto the team</li>
<li>Generated an average of $45K per month in revenue by planning and running monthly sales strategies</li>
<li>Managed sales reports, new-member records and fitness programs in the GymSales customer relationship management (CRM) system and Excel spreadsheets</li>
<li>Managed financial records alongside sales and customer data</li>
</ul>

<h2>TECHNICAL SKILLS</h2>

<p><strong>Security:</strong> applied cryptography (X25519, ECDH, AES-256-GCM, HKDF-SHA256, SHA-256), threat modeling, man-in-the-middle (MITM) attack and defense, trust-on-first-use (TOFU) key pinning, authentication and session security, password hashing, dependency vulnerability remediation (npm audit), secret management</p>

<p><strong>Networking:</strong> TCP sockets, protocol design and message framing, Wireshark packet analysis, client/relay/server architecture, graph-based network analysis (NetworkX)</p>

<p><strong>Languages:</strong> Python, JavaScript, TypeScript, SQL</p>

<p><strong>Web/Backend:</strong> Node.js, Express, Next.js, React, REST APIs, MongoDB, Mongoose, PostgreSQL, Drizzle ORM, Three.js, Streamlit</p>

<p><strong>Testing &amp; Quality:</strong> pytest, Vitest, Supertest, React Testing Library, unit, integration, API and acceptance testing, linting (ruff, ESLint), type checking, code review, requirements-to-test traceability</p>

<p><strong>DevOps &amp; Process:</strong> GitHub Actions CI/CD, Git branching and pull requests, Agile/Scrum, user stories and acceptance criteria, database migrations, monorepos (Turborepo, pnpm)</p>

<p><strong>Platforms:</strong> Linux, Windows, macOS</p>
