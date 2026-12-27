<div align="center">

<img src="./assets/profile-banner.svg" alt="baonoob1011 — Java Backend Developer | Full-stack Developer" width="100%" />

<br />

<a href="https://github.com/baonoob1011">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=3200&pause=1100&color=818CF8&center=true&vCenter=true&width=720&height=36&lines=Java+Backend+Developer+%7C+Full-stack+Developer;Building+3D+Multiplayer+Web+Apps+with+Spring+Boot+%26+React;Focused+on+Clean+Architecture%2C+Security+%26+Real-time+Systems" alt="Typing animation" />
</a>

</div>

---

## About Me

Hi, I'm **baonoob1011** — a **Java Backend & Full-stack Developer** who enjoys designing clean, modular backend architectures and bringing them to life in interactive web applications.

- **Areas of Interest**: Modular Monolith & Clean Architecture, Spring Security & RBAC, Real-time WebSocket Systems, and Interactive 3D Web Experiences.
- **Currently Exploring**: Distributed Caching with Redis, High-throughput Real-time Simulation Loops, and Production CI/CD Automation.
- **Featured Work**: Building [**LifeLingo**](https://github.com/baonoob1011/LingoLife) — a 3D multiplayer city for real-life English immersion.

---

## Tech Stack

**Backend**

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)

**Database & Cache**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

**Frontend & 3D**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)

**DevOps & Tooling**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

## Featured Project

### [LifeLingo](https://github.com/baonoob1011/LingoLife) — 3D Multiplayer English Immersion World

An interactive browser-based 3D city (**Maple City**) where learners walk through streets, enter 35 building interiors, interact with seeded NPCs, and practice real-life English conversations with multiplayer presence.

<div align="center">
  <a href="https://github.com/baonoob1011/LingoLife">
    <img src="https://raw.githubusercontent.com/baonoob1011/LingoLife/main/assets/blender/Maple.png" alt="LifeLingo — Maple City 3D Overview" width="100%" />
  </a>
</div>

<br />

- **3D World & Frontend**: React 19, TypeScript, Three.js / React Three Fiber, orthographic MiniMap & A* sidewalk pathfinding, spatial culling, and `.glb` asset streaming.
- **Backend Architecture**: Java 21, Spring Boot, PostgreSQL 17 (code-first JPA), permission-based RBAC, AWS Cognito auth, and ArchUnit architecture checks.
- **Real-time Multiplayer & NPCs**: WebSocket `/api/ws/world` with 20 TPS server-authoritative loop, 12 Hz AOI-filtered snapshots, and 80 seeded NPCs across 36 scenes.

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
