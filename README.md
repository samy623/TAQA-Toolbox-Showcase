# Microsoft 365 Toolbox, TAQA Morocco

*[Version française](https://github.com/samy623/TAQA-Boite-Outils-Showcase)*

Internal training portal I designed and built on my own during my software engineering internship (Université Laval, GLO-2580), from May to July 2026, at TAQA Morocco, the largest private electricity producer in Morocco.

> The source code belongs to TAQA Morocco and stays private. This repository presents the architecture, the technical choices and screenshots of the application.

![Toolbox home page](https://samy623.github.io/assets/taqa-accueil.jpg)

## The need

TAQA was rolling out Microsoft 365 (Copilot, Teams, SharePoint, Outlook, Planner) to its employees. It needed a single place, inside the intranet, to follow training paths, find resources and measure adoption.

## What I delivered

- A full-stack web application integrated into the intranet and open to about 830 employees.
- Five Microsoft 365 learning paths, 32 lessons in total: videos, PDFs, text and graded quizzes.
- An admin area to create modules, order lessons and tag content by topic.
- A tracking dashboard: completion rate, average quiz score, progress by topic.
- In-person training sessions for employees and the deployment runbook.

My supervisor's evaluation: 45 out of 45.

## Architecture

![Back-end architecture](https://samy623.github.io/assets/taqa-architecture.png)

```mermaid
flowchart LR
  C[Vue.js client] -- REST --> API
  subgraph API[ASP.NET Core 8 API]
    Ctrl[Controllers] --> Svc[Services]
    Svc --> EF[Entity Framework Core]
  end
  EF -- SQL --> DB[(PostgreSQL in Docker)]
  Svc -- virtual paths --> FS[(Media storage)]
```

**Media outside the database.** Training videos can weigh up to 500 MB. Storing them in PostgreSQL would have slowed down every query and every backup. The database only keeps the file path; the media live in a dedicated volume, served directly by the API.

**Containerized database.** PostgreSQL runs in Docker, which makes the environment reproducible and simplifies deployment on the internal network.

**Evolving schema.** The model evolved through 13 Entity Framework Core migrations: modules, lessons, graded quizzes, topic tags (many-to-many), per-user progress with video resume where it stopped, admin and learner roles.

## Screenshots

| Catalog filterable by topic | Admin dashboard |
| --- | --- |
| ![Catalog](https://samy623.github.io/assets/taqa-catalogue.jpg) | ![Dashboard](https://samy623.github.io/assets/taqa-dashboard.jpg) |

## Technologies

C# .NET 8 (ASP.NET Core), Entity Framework Core, PostgreSQL, Docker, Vue.js, Vue Router, Git, JetBrains Rider.

---

Samy Mouchrek · [Portfolio](https://samy623.github.io) · [LinkedIn](https://www.linkedin.com/in/samymouchrek/)
