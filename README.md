<div align="center">

<img src="./assets/profile-banner.svg" alt="Trần Đình Bảo (@baonoob1011) — Java Backend Developer | Full-stack Developer" width="100%" />

<br />

<a href="https://github.com/baonoob1011">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=3200&pause=1100&color=818CF8&center=true&vCenter=true&width=760&height=36&lines=Java+Backend+Developer+%7C+Full-stack+Developer;Building+Scalable+Microservices%2C+Web+Platforms+%26+3D+Worlds;Spring+Boot+%E2%80%A2+PostgreSQL+%E2%80%A2+Redis+%E2%80%A2+React+%E2%80%A2+Next.js+%E2%80%A2+Docker" alt="Typing animation" />
</a>

</div>

---

## About Me

Hi, I'm **Trần Đình Bảo** (**[@baonoob1011](https://github.com/baonoob1011)**) — a **Java Backend & Full-stack Developer** focused on building scalable backend services, clean modular architectures, and interactive full-stack web applications.

- **Core Focus**: Java / Spring Boot Backend, Microservices & Event-driven Systems, Identity & Access Management (Spring Security, AWS Cognito, RBAC), and Full-stack Web Development (React, Next.js, TypeScript).
- **Currently Exploring**: Distributed Caching with Redis, Real-time WebSocket Simulation, Cloud-native Deployment, and Automated Quality Gates (ArchUnit, CI/CD).
- **Portfolio**: Spanning **3D Multiplayer EdTech** ([LifeLingo](https://github.com/baonoob1011/LingoLife)), **Japanese Learning Ecosystem** ([Learning Japan](https://github.com/baonoob1011/Learning_Japan_project)), **E-Commerce Microservices** ([Nexora Commerce](https://github.com/baonoob1011/nexora-commerce)), and **Data/Document Platforms**.

---

## Tech Stack

**Languages**

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)

**Backend & Microservices**

![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/Spring_Cloud-6DB33F?style=flat-square&logo=spring&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-1E293B?style=flat-square&logo=socketdotio&logoColor=white)

**Frontend & 3D**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

**Database, Cache & DevOps**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=FF9900)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

## Featured Projects

### 1. [LifeLingo](https://github.com/baonoob1011/LingoLife) — 3D Multiplayer English Immersion World
**Links**: [Repository](https://github.com/baonoob1011/LingoLife) · [Live Demo](https://fe-jet-gamma.vercel.app)

An interactive 3D city (**Maple City**) in the browser where learners explore 35 buildings, interact with 80 seeded NPCs, and practice real-life English conversations with real-time multiplayer synchronization.

<div align="center">
  <a href="https://github.com/baonoob1011/LingoLife">
    <img src="https://raw.githubusercontent.com/baonoob1011/LingoLife/main/assets/blender/Maple.png" alt="LifeLingo — Maple City 3D Overview" width="100%" />
  </a>
</div>

```mermaid
flowchart LR
    FE["React 19 + TypeScript\nThree.js / R3F"]
    API["Spring Boot API\nREST (/api/*) • RBAC"]
    WS["WebSocket GameLoop\n20 TPS • AOI Grid • NPCs"]
    DB[("PostgreSQL 17")]
    AUTH["AWS Cognito"]

    FE <-->|"REST + JWT"| API
    FE <-->|"WebSocket Ticket"| WS
    API --> DB
    WS --> DB
    API <--> AUTH
```

---

### 2. Selected Backend, Microservices & Full-stack Projects

| Project | Stack | Description | Links |
| :--- | :--- | :--- | :--- |
| **Learning Japan Platform** | Java 21, Spring Boot, PostgreSQL, AWS, Next.js, TypeScript, Tailwind CSS, Zustand | Full-stack Japanese learning ecosystem with an Identity Access Management backend and interactive multimedia/AI frontend. | [Backend](https://github.com/baonoob1011/Learning_Japan_project) · [Frontend](https://github.com/baonoob1011/Learning_Japan_project_fe) · [Live](https://learning-japan-project-fe.vercel.app) |
| **Nexora Commerce** | Java, Spring Boot, Microservices | Modular e-commerce backend decomposed into `product`, `inventory`, `order`, `payment`, and `notification` services. | [Repository](https://github.com/baonoob1011/nexora-commerce) |
| **Microservice Project** | Java, Spring Cloud, Eureka, API Gateway, Config Server, Docker | End-to-end Spring Cloud microservices platform (`User`, `Profile`, `Product`, `Cart`, `Order`, `Notification`) orchestrated with Docker Compose. | [Repository](https://github.com/baonoob1011/Microservice_Project) |
| **LivingDocs Platform** | Java, Spring Boot, Maven | Backend platform for structured living documentation workflows. | [Repository](https://github.com/baonoob1011/livingdocs-platform) |
| **Publication Quality System** | Java, Spring Boot, Maven | Backend system for publication review and quality management. | [Repository](https://github.com/baonoob1011/publication-quality-system) |
| **Kinderlan Store** | TypeScript, React, Vite, Google OAuth | E-commerce toy storefront with responsive catalog UI and OAuth authentication. | [Repository](https://github.com/baonoob1011/KinderlanFE) · [Live](https://kinderlan-fe.vercel.app) |
| **Lab System** | Java, TypeScript, React | Full-stack laboratory management web application (`be` + `fe`). | [Repository](https://github.com/baonoob1011/Lab_System) |
| **Crawl Service** | Python, Java, Docker | Containerized web crawling and data extraction service. | [Repository](https://github.com/baonoob1011/crawl-service) |

---

## GitHub Statistics

<div align="center">

<a href="https://github.com/baonoob1011">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=baonoob1011&show_icons=true&hide_border=true&bg_color=0d1117&title_color=818cf8&icon_color=c084fc&text_color=c9d1d9&ring_color=818cf8" alt="baonoob1011 GitHub Stats" />
</a>
<a href="https://github.com/baonoob1011">
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=baonoob1011&layout=compact&hide_border=true&bg_color=0d1117&title_color=818cf8&text_color=c9d1d9" alt="Most Used Languages" />
</a>

<br />

<a href="https://github.com/baonoob1011">
  <img src="https://streak-stats.demolab.com?user=baonoob1011&hide_border=true&background=0D1117&stroke=30363D&ring=818CF8&fire=C084FC&currStreakNum=F8FAFC&sideNums=F8FAFC&currStreakLabel=818CF8&sideLabels=C9D1D9&dates=8B949E" alt="GitHub Streak" />
</a>

</div>

---

## Contribution Activity

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/baonoob1011/baonoob1011/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/baonoob1011/baonoob1011/output/github-contribution-grid-snake.svg" />
    <img alt="GitHub contribution grid snake animation" src="https://raw.githubusercontent.com/baonoob1011/baonoob1011/output/github-contribution-grid-snake-dark.svg" />
  </picture>
</div>

---

## Contact

[![GitHub](https://img.shields.io/badge/GitHub-baonoob1011-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/baonoob1011)
[![Email](https://img.shields.io/badge/Email-trandinhbao222%40gmail.com-6366F1?style=flat-square&logo=gmail&logoColor=white)](mailto:trandinhbao222@gmail.com)
