# Manuel Ambrosio

Full Stack Developer · Software Engineering Student · Oaxaca, Mexico

[GitHub](https://github.com/Dropxni) · [Email](mailto:dropxni@icloud.com)

---

### About

I build full-stack applications with an emphasis on the backend: API design, system architecture, and data models that keep business rules correct. Lately I have been moving critical logic into PostgreSQL, where it can be tested on its own, and connecting it to web dashboards and messaging channels. I also build web and mobile interfaces, and I care about database design and query performance.

### Tech Stack

| Area | Technologies |
| --- | --- |
| Backend | TypeScript, Node.js, NestJS, Python, Flask |
| Frontend & Mobile | Angular, Ionic, Next.js, React, Progressive Web Apps, Flutter (learning) |
| Databases & Infrastructure | PostgreSQL (PL/pgSQL), MySQL, TypeORM, SQLAlchemy, Docker, Firebase |
| Tools | Git, GitHub Actions, pnpm, Jest, scikit-learn |

### Selected Projects

**[OrderIA](https://github.com/Dropxni/ordenaria-sitio)** — AI-assisted order intake for restaurants

An academic project. Customers place orders through WhatsApp, web chat, Telegram, or a phone call; an AI agent takes the order and restaurant staff confirm and manage it from a web dashboard. The application source lives in private repositories; the public repository hosts the project site, privacy policy, and data-deletion page.

- **Stack:** NestJS · Angular · PostgreSQL · Docker
- Business rules are implemented as PL/pgSQL functions with their own SQL test suite. The API authenticates, validates input, and calls those functions, so every channel shares one source of truth.
- Modular monolith in a single process, with architecture decisions recorded as ADRs.
- The dashboard updates in real time through Server-Sent Events driven by PostgreSQL `LISTEN/NOTIFY`.
- Orders stay under human control: staff approve them, and conversations are handed to a person when the agent is unavailable.

**[Foodly](https://github.com/Dropxni/foodly)** — REST API for a food catalog

- **Stack:** NestJS · TypeORM · MySQL · Cloudinary
- Feature modules for users, categories, and foods, with DTO validation through `class-validator`.
- JWT authentication with Passport; image uploads go directly to Cloudinary through a Multer storage engine.

**[Wine Quality](https://github.com/Dropxni/wine-quality)** — Machine-learning web app

- **Stack:** Python · scikit-learn · pandas · Flask · SQLAlchemy · PostgreSQL
- Random Forest classifier that predicts whether a wine scores 7 or higher, trained on the combined red and white UCI Wine Quality datasets and evaluated with accuracy, precision, recall, and F1.
- Every prediction is stored in PostgreSQL through SQLAlchemy.

Also: [Weather PWA](https://github.com/Dropxni/weather-pwa) (Next.js, OpenWeatherMap, [live](https://weather-pwa-two.vercel.app)) · [MovieApp](https://github.com/Dropxni/MovieApp) (Ionic + Angular)

### Contribution Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Dropxni/Dropxni/output/github-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Dropxni/Dropxni/output/github-snake.svg">
  <img alt="Snake animation moving across my GitHub contribution graph" src="https://raw.githubusercontent.com/Dropxni/Dropxni/output/github-snake.svg" width="100%">
</picture>

### GitHub Statistics

<p align="center">
  <img src="https://raw.githubusercontent.com/Dropxni/Dropxni/output/stats.svg" alt="GitHub statistics for Dropxni" width="49%">
  <img src="https://raw.githubusercontent.com/Dropxni/Dropxni/output/top-langs.svg" alt="Most used languages in Dropxni's public repositories" width="49%">
</p>

### Contact

[Email](mailto:dropxni@icloud.com) · [GitHub](https://github.com/Dropxni) · CraftDevs

---

<sub>I prefer systems that are simple to reason about and hard to misuse.</sub>
