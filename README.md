<div align="center">

<img src="assets/header.svg" width="100%" alt="Gamal Ahmed, IT specialist, systems administrator and full-stack developer" />

<!-- Social & Portfolio Badges -->
<p align="center">
  <a href="https://gamal-iota.vercel.app"><img src="https://img.shields.io/badge/Portfolio-gamalahmed.dev-0F766E?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://linkedin.com/in/gamal-ahmed--"><img src="https://img.shields.io/badge/LinkedIn-gamal--ahmed-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:gamal.ahmed.dev@gmail.com"><img src="https://img.shields.io/badge/Email-gamal.ahmed.dev@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://github.com/ga5e8je99"><img src="https://img.shields.io/badge/GitHub-ga5e8je99-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
</p>

<br/>

<p align="center">
  <a href="https://attendance-hmxddk6e2mrhvwjrysolyy.streamlit.app/"><img src="https://img.shields.io/badge/Try%20it-Attendance%20live%20demo-0F766E?style=for-the-badge&logo=streamlit&logoColor=white" alt="Try the attendance live demo" /></a>
  <a href="https://github.com/ga5e8je99/attendance"><img src="https://img.shields.io/badge/Read-Attendance%20source%20and%20tests-181717?style=for-the-badge&logo=github&logoColor=white" alt="Attendance source" /></a>
</p>
<p align="center"><sub>The demo uses sample faces only. Photos are processed in memory and nothing is stored. It may take a few seconds to wake up.</sub></p>

<p align="center">
  <img src="assets/terminal.svg" width="860" alt="Terminal summary of lab projects: what was tested and what was not" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/ga5e8je99/ga5e8je99/output/github-snake.svg" alt="Contribution graph snake animation" />
</p>

```typescript
const gamalAhmed: SoftwareEngineer = {
  name: "Gamal Ahmed",
  role: "Lead Full-Stack Engineer & System Architect",
  location: "Cairo, Egypt",
  education: "B.Sc. in Computer Science & Informatics (2025)",
  focus: ["Enterprise ERP Systems", "ACID Transactions", "Concurrency Control", "3D WebGL & AI"],
  stack: ["Next.js 15", "React 19", "TypeScript", "Prisma ORM", "PostgreSQL", "Node.js", "Tailwind CSS"],
  status: "Open to High-Impact Full-Time Engineering Roles & Enterprise Contracts"
};
```

</div>

---

## 🛠️ Animated Tech Stack & Tools

<div align="center">

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,postgres,prisma,nodejs,express,mongodb,docker,git,vite,redux,threejs&theme=dark" alt="Animated Tech Stack Icons" />
  </a>
</p>

</div>

---

## 🏛️ System Architecture & Engineering Blueprint

As a full-stack engineer, I design applications around **data consistency, transactional integrity (ACID), zero race conditions**, and smooth, responsive UI/UX across RTL and LTR locales:

```mermaid
flowchart TD
  subgraph Client ["Client & Presentation Layer (RTL / LTR)"]
    direction TB
    UI["Next.js 15 App Router & React 19"]
    STYLING["Tailwind CSS v4 + shadcn/ui"]
    I18N["next-intl (Bilingual ar-EG / en-US)"]
    VIZ["Interactive Recharts & 3D WebGL"]
  end

  subgraph Gateway ["Edge & Security Middleware"]
    direction TB
    EDGE["Edge Routing & CSP Nonce Guard"]
    AUTH["Auth.js v5 (Edge Session Validation)"]
    RATELIMIT["Postgres-Backed Persistent Rate Limiting"]
    RBAC["Granular Role-Based Access Control (RBAC)"]
  end

  subgraph Domain ["Domain & Transaction Engine"]
    direction TB
    TX["ACID $transaction Coordination"]
    LOCK["Row-Level Locks (SELECT FOR UPDATE)"]
    ACCOUNTING["Automated Double-Entry General Ledger"]
    MONEY["Fixed Precision Money Engine (Decimal 15,2)"]
  end

  subgraph Data ["Data & Storage Layer"]
    direction TB
    PRISMA["Prisma ORM (Schema & Migrations)"]
    POSTGRES[("PostgreSQL 16 Engine")]
    MONGO[("MongoDB Collections")]
    BLOB["Vercel Blob Storage"]
  end

  Client --> Gateway
  Gateway --> Domain
  Domain --> Data
```

---

## 🚀 Flagship Projects

<table>
  <thead>
    <tr>
      <th width="30%">Project</th>
      <th width="45%">Architecture & Technical Highlights</th>
      <th width="25%">Links & Live Demos</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <b>🏢 Masar ERP (مسار)</b><br/>
        <sub>Enterprise Resource Planning & Financial System</sub>
      </td>
      <td>
        • <b>Next.js 15 App Router + React 19 + TypeScript + Prisma ORM + PostgreSQL</b><br/>
        • Full double-entry financial accounting with automated general ledger posting.<br/>
        • Multi-warehouse inventory with <code>SELECT FOR UPDATE</code> row-level concurrency locks.<br/>
        • Edge-compatible Auth.js v5, DB-backed rate limiting, and bilingual RTL/LTR dashboards.
      </td>
      <td>
        <a href="https://erp-system-one-alpha.vercel.app"><b>🌐 Live Application</b></a><br/>
        <a href="https://github.com/ga5e8je99/erp-system"><b>💻 Source Code</b></a>
      </td>
    </tr>
    <tr>
      <td>
        <b>🌍 Sky – 3D Weather Globe</b><br/>
        <sub>Interactive Atmospheric Telemetry Platform</sub>
      </td>
      <td>
        • <b>React + Three.js + WebGL + Tailwind CSS + OpenWeather API</b><br/>
        • Real-time 3D interactive globe with day/night terminator lighting at 60 FPS.<br/>
        • Geographic latitude/longitude to 3D sphere coordinate vector projection.<br/>
        • Granular 7-day predictive forecasts, UV tracking, wind velocity & humidity metrics.
      </td>
      <td>
        <a href="https://sky-five-sage.vercel.app"><b>🌐 Live Application</b></a><br/>
        <a href="https://github.com/ga5e8je99/sky"><b>💻 Source Code</b></a>
      </td>
    </tr>
    <tr>
      <td>
        <b>🤖 JobMatch AI</b><br/>
        <sub>Smart ATS Resume Analyzer & Builder</sub>
      </td>
      <td>
        • <b>Next.js 15 + TypeScript + Tailwind CSS + Framer Motion</b><br/>
        • Real-time ATS parser evaluating keyword density, formatting, and structural compliance.<br/>
        • Missing keyword extraction matrix mapped against target job descriptions.<br/>
        • Clean single-column ISO A4 machine-readable PDF resume export.
      </td>
      <td>
        <a href="https://ai-resume-lilac-seven.vercel.app"><b>🌐 Live Application</b></a><br/>
        <a href="https://github.com/ga5e8je99/AI-Resume"><b>💻 Source Code</b></a>
      </td>
    </tr>
    <tr>
      <td>
        <b>🍕 PizzaHouse Delivery</b><br/>
        <sub>E-Commerce Food Ordering Platform</sub>
      </td>
      <td>
        • <b>React + Redux Toolkit + Node.js + Express + MongoDB</b><br/>
        • Interactive stone-baked pizza customizer with dynamic multi-topping calculations.<br/>
        • Persistent Redux Toolkit cart state with promo-code validation and delivery math.<br/>
        • Responsive mobile-first interface with sub-second cart updates.
      </td>
      <td>
        <a href="https://pizza-delivery-app.vercel.app"><b>🌐 Live Application</b></a><br/>
        <a href="https://github.com/ga5e8je99/pizza-lab"><b>💻 Source Code</b></a>
      </td>
    </tr>
    <tr>
      <td>
        <b>📚 BookStore</b><br/>
        <sub>Curated Digital Reading & Book E-Commerce</sub>
      </td>
      <td>
        • <b>Next.js + Node.js + Express + MongoDB (MVC Architecture)</b><br/>
        • High-speed multi-criteria catalog search across 15,000+ curated literature titles.<br/>
        • Secure JWT authentication, quick preview modal spotlight, and encrypted checkout.
      </td>
      <td>
        <a href="https://dashboard-mu-ochre-23.vercel.app"><b>🌐 Live Application</b></a><br/>
        <a href="https://github.com/ga5e8je99/book-store"><b>💻 Source Code</b></a>
      </td>
    </tr>
    <tr>
      <td>
        <b>💬 NeoChat</b><br/>
        <sub>Multimodal AI Assistant & Visual Studio</sub>
      </td>
      <td>
        • <b>React 19 + Material-UI (MUI v7) + Google Gemini 2.5 + FLUX AI</b><br/>
        • Multimodal visual image reasoning via drag-and-drop 