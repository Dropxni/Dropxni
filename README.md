<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img alt="Manuel Ambrosio — Full Stack Developer. Backend engineering, system architecture and database design. Oaxaca, Mexico." src="./assets/header-light.svg" width="100%">
</picture>

[GitHub](https://github.com/Dropxni) &nbsp;·&nbsp; [Email](mailto:dropxni@icloud.com)

<br>

I build full-stack applications with an emphasis on the backend: API design, system architecture, and data models that keep business rules correct. Lately I have been moving critical logic into PostgreSQL, where it can be tested on its own, and connecting it to web dashboards and messaging channels. I also work on web and mobile interfaces, and I care about database design and query performance.

<br>

## Stack

**Backend** &nbsp; TypeScript · Node.js · NestJS · Python · Flask<br>
**Frontend & Mobile** &nbsp; Angular · Ionic · Next.js · React · PWA · Flutter <sub>(learning)</sub><br>
**Data & Infrastructure** &nbsp; PostgreSQL · PL/pgSQL · MySQL · TypeORM · SQLAlchemy · Docker · Firebase<br>
**Tools** &nbsp; Git · GitHub Actions · pnpm · Jest · scikit-learn

<br>

## Selected work

### [OrderIA](https://github.com/Dropxni/ordenaria-sitio)

AI-assisted order intake for restaurants. Customers order through WhatsApp, web chat, Telegram, or phone; an AI agent takes the order and staff confirm and manage it from a web dashboard. Academic project — application source is private; the public repository hosts the site and privacy pages.

- Business rules live in PL/pgSQL functions with their own SQL test suite, so every channel shares one source of truth.
- Modular NestJS monolith with architecture decisions recorded as ADRs.
- Real-time dashboard over Server-Sent Events driven by PostgreSQL `LISTEN/NOTIFY`; conversations fall back to a person when the agent is unavailable.

<sub>NestJS · Angular · PostgreSQL · Docker</sub>

### [Foodly](https://github.com/Dropxni/foodly)

REST API for a food catalog with feature modules for users, categories, and foods. JWT authentication with Passport, DTO validation, and image uploads sent directly to Cloudinary through a Multer storage engine.

<sub>NestJS · TypeORM · MySQL · Cloudinary</sub>

### [Wine Quality](https://github.com/Dropxni/wine-quality)

Random Forest classifier that predicts whether a wine scores 7 or higher, trained on the combined red and white UCI datasets and evaluated with accuracy, precision, recall, and F1. Served through Flask, with every prediction stored in PostgreSQL.

<sub>Python · scikit-learn · pandas · Flask · SQLAlchemy · PostgreSQL</sub>

<br>

**Also** &nbsp; [Weather PWA](https://github.com/Dropxni/weather-pwa) — Next.js PWA, [live demo](https://weather-pwa-two.vercel.app) &nbsp;·&nbsp; [MovieApp](https://github.com/Dropxni/MovieApp) — Ionic + Angular

<br>

## Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Dropxni/Dropxni/output/github-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Dropxni/Dropxni/output/github-snake.svg">
  <img alt="Snake animation moving across my GitHub contribution graph" src="https://raw.githubusercontent.com/Dropxni/Dropxni/output/github-snake.svg" width="100%">
</picture>

<p>
  <img src="https://raw.githubusercontent.com/Dropxni/Dropxni/output/stats.svg" alt="GitHub statistics for Dropxni" width="49%">
  <img src="https://raw.githubusercontent.com/Dropxni/Dropxni/output/top-langs.svg" alt="Most used languages in Dropxni's public repositories" width="49%">
</p>

<br>

## Contact

[dropxni@icloud.com](mailto:dropxni@icloud.com) &nbsp;·&nbsp; [GitHub](https://github.com/Dropxni) &nbsp;·&nbsp; CraftDevs

<br>

<sub>I prefer systems that are simple to reason about and hard to misuse.</sub>
