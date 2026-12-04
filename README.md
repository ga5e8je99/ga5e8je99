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

## Flagship Projects

<table>
  <thead>
    <tr>
      <th width="28%">Project</th>
      <th width="50%">What it is and what was checked</th>
      <th width="22%">Links</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <b>Masar ERP (مسار)</b><br/>
        <sub>Full-stack ERP: accounting, inventory, sales, HR</sub>
      </td>
      <td>
        • <b>Next.js 15, React 19, TypeScript, Prisma, PostgreSQL, Auth.js v5</b><br/>
        • Double-entry accounting with journal posting, purchasing, sales, payroll and reports (48 Prisma models).<br/>
        • Stock updates use <code>SELECT ... FOR UPDATE</code> row locks to avoid race conditions.<br/>
        • Arabic and English UI, database-backed rate limiting, 21 unit test files and 13 Playwright e2e specs in the repo.
      </td>
      <td>
        <a href="https://erp-system-one-alpha.vercel.app"><b>Live demo</b></a><br/>
        <a href="https://github.com/ga5e8je99/erp-system"><b>Source</b></a>
      </td>
    </tr>
    <tr>
      <td>
        <b>Network VLAN Lab</b><br/>
        <sub>VLANs and inter-VLAN routing (IT / networking)</sub>
      </td>
      <td>
        • <b>Linux network namespaces, iproute2; Cisco IOS configs</b><br/>
        • 14 checks run and passing: gateway reachability, inter-VLAN routing, trunk and access ports, layer 2 isolation, guest policy.<br/>
        • Limits stated in the README: the Cisco configs were not run on real devices or Packet Tracer.
      </td>
      <td>
        <a href="https://github.com/ga5e8je99/network-vlan-lab"><b>Source and test notes</b></a>
      </td>
    </tr>
    <tr>
      <td>
        <b>Zabbix Monitoring Lab</b><br/>
        <sub>Monitoring stack with templates and dashboards</sub>
      </td>
      <td>
        • <b>Zabbix 7.0, Docker Compose, Linux and Windows templates</b><br/>
        • Templates import into Zabbix through the API; trigger examples and docs included.<br/>
        • Not tested yet: the full compose stack, ICMP items, systemd discovery and the Windows template on a real agent.
      </td>
      <td>
        <a href="https://github.com/ga5e8je99/zabbix-monitoring-lab"><b>Source and test notes</b></a>
      </td>
    </tr>
    <tr>
      <td>
        <b>Linux Server Admin Baseline</b><br/>
        <sub>Ubuntu server hardening scripts</sub>
      </td>
      <td>
        • <b>Bash, SSH hardening, ufw, fail2ban, unattended upgrades, Nginx, backup rotation, health check</b><br/>
        • Scripts run in dry-run mode and have a test runner.<br/>
        • Not tested yet: a real <code>--apply</code> run on an Ubuntu VM, ufw and fail2ban banning.
      </td>
      <td>
        <a href="https://github.com/ga5e8je99/linux-server-admin"><b>Source and test notes</b></a>
      </td>
    </tr>
    <tr>
      <td>
        <b>Windows Server Home Lab</b><br/>
        <sub>Active Directory lab in VirtualBox</sub>
      </td>
      <td>
        • <b>Windows Server 2019, Windows 10, AD DS, DNS, Group Policy</b><br/>
        • Domain controller (lab.local), organizational units, users and groups, client domain join, shared folders and Group Policy, with troubleshooting notes.
      </td>
      <td>
        <a href="https://github.com/ga5e8je99/home-lab"><b>Documentation</b></a>
      </td>
    </tr>
    <tr>
      <td>
        <b>Face Recognition Attendance</b><br/>
        <sub>Python web app with a public demo mode</sub>
      </td>
      <td>
        • <b>Python, Streamlit, OpenCV (YuNet + SFace), SQLite, Plotly</b><br/>
        • Dashboard, attendance log, CSV/Excel export, admin login with PBKDF2 password hashing.<br/>
        • Tested locally: pipeline and demo mode. Accuracy on other people and lighting was not tested. The demo has sample faces only.
      </td>
      <td>
        <a href="https://attendance-hmxddk6e2mrhvwjrysolyy.streamlit.app/"><b>Live demo</b></a><br/>
        <a href="https://github.com/ga5e8je99/attendance"><b>Source and tests</b></a>
      </td>
    </tr>
    <tr>
      <td>
        <b>JobMatch AI</b><br/>
        <sub>Resume builder and ATS score checker</sub>
      </td>
      <td>
        • <b>Next.js 16, React 19, TypeScript, Tailwind CSS, MongoDB</b><br/>
        • Deterministic ATS scoring, in-browser PDF text extraction, A4 resume preview, cover letter generator.<br/>
        • Unit tests for the ATS analyzer and cover letter code are in the repo.
      </td>
      <td>
        <a href="https://ai-resume-nine-tau.vercel.app/"><b>Live demo</b></a><br/>
        <a href="https://github.com/ga5e8je99/AI-Resume"><b>Source</b></a>
      </td>
    </tr>
    <tr>
      <td>
        <b>Sky: 3D Weather Globe</b><br/>
        <sub>Interactive globe with live weather data</sub>
      </td>
      <td>
        • <b>React 19, Three.js (react-three-fiber), Vite, weather API</b><br/>
        • Interactive 3D globe that shows weather data per location (humidity among the fields).
      </td>
      <td>
        <a href="https://sky-five-sage.vercel.app"><b>Live demo</b></a><br/>
        <a href="https://github.com/ga5e8je99/sky"><b>Source</b></a>
      </td>
    </tr>
  </tbody>
</table>

<sub>The lab repositories and the attendance app list what was tested and what was not in their READMEs. More work: <a href="https://github.com/ga5e8je99/pizza-lab">Pizza Lab</a>, <a href="https://github.com/ga5e8je99/book-store">BookStore</a>, <a href="https://github.com/ga5e8je99/dawati-wedding-invitations">Dawati wedding invitations</a> (static demo, fake data).</sub>

---

## 🐍 Contribution Graph & Activity

<div align="center">

<!-- Animated Contribution Snake -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ga5e8je99/ga5e8je99/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ga5e8je99/ga5e8je99/output/github-contribution-grid-snake.svg">
  <img alt="GitHub Contribution Snake Animation" src="https://raw.githubusercontent.com/ga5e8je99/ga5e8je99/output/github-contribution-grid-snake-dark.svg" width="100%">
</picture>

<br/>

<!-- Animated Activity Graph -->
<img src="https://github-readme-activity-graph.vercel.app/graph?username=ga5e8je99&theme=tokyo-night&bg_color=070b14&color=14b8a6&line=06b6d4&point=ffffff&area=true&hide_border=true" width="100%" alt="Contribution Activity Wave" />

<br/>

<!-- GitHub Analytics Cards with Fire Animation -->
<img src="https://github-readme-stats.vercel.app/api?username=ga5e8je99&show_icons=true&theme=tokyonight&hide_border=true&bg_color=070b14&title_color=14b8a6&icon_color=06b6d4&text_color=94a3b8" height="165" alt="GitHub Stats" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=ga5e8je99&layout=compact&theme=tokyonight&hide_border=true&bg_color=070b14&title_color=14b8a6&text_color=94a3b8" height="165" alt="Top Languages" />

<br/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=ga5e8je99&theme=tokyonight&hide_border=true&background=070b14&ring=14b8a6&fire=06b6d4&currStreakLabel=14b8a6" alt="Streak Stats with Fire Animation" />

</div>

---

<!-- Animated Footer Wave Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0F766E,0D9488,14B8A6,06B6D4&height=120&section=footer" width="100%" alt="Footer Wave" />

<div align="center">
  <b>Let's build something exceptional together!</b><br/>
  💼 Available for Full-Time & Contract Roles • ✉️ <a href="mailto:gamal.ahmed.dev@gmail.com">gamal.ahmed.dev@gmail.com</a> • 🌐 <a href="https://gamal-iota.vercel.app">gamalahmed.dev</a>
</div>
