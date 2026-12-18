# ⚡ Welcome to my Digital Playground



<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=30&pause=1000&color=00F2FF&center=true&vCenter=true&width=500&lines=Building+Digital+Realms;Solving+Complex+Puzzles;Coffee+Into+Code;Optimization+Addict" alt="Typing SVG" />
</p>

<p align="center">
  <em>“Indefinite fears about the far future shouldn't stop us from making definite plans today.”</em><br/>
  <sub>— <strong>Peter Thiel</strong>, <em>Zero to One</em></sub>
</p>

---

### 🚀 Tech Stack Matrix


<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=py,java,spring,mysql,postgresql,js,html,css,git,jenkins,ansible,docker&theme=dark" />
  </a>
</p>

---

### 🏆 Competitive Programming & Security

<p align="center">
  <a href="https://www.codewars.com/users/m000gg" target="_blank">
    <img src="https://www.codewars.com/users/m000gg/badges/large?theme=dark" alt="CodeWars" />
  </a>
</p>

<p align="center">
  <a href="https://leetcode.com/u/HZbYuLzB0Z/" target="_blank">
    <img src="https://img.shields.io/badge/LeetCode-Profile-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" />
  </a>
</p>

<p align="center">
  <a href="https://tryhackme.com/p/m000gg" target="_blank">
    <img src="https://img.shields.io/badge/TryHackMe-Profile-2C303E?style=for-the-badge&logo=tryhackme&logoColor=white" alt="TryHackMe" />
  </a>
</p>


---

### 🛠️ Featured Projects

#### 🌐 [Unit-Billing Ecosystem](https://github.com/m000gg/unit-billing)
<p>
  <a href="https://github.com/m000gg/unit-billing/releases/latest"><img src="https://img.shields.io/github/v/release/m000gg/unit-billing?style=flat-square&color=00F2FF&labelColor=161B22" alt="Unit-Billing Release" /></a>
  <a href="https://github.com/m000gg/unit-billing"><img src="https://img.shields.io/badge/Core-Java%2025%20%7C%20Spring%20Boot%203-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Core" /></a>
  <a href="https://github.com/m000gg/unit-billing-plugins"><img src="https://img.shields.io/badge/Plugins-Sandboxed%20SPI-00F2FF?style=flat-square&labelColor=161B22" alt="Plugins" /></a>
  <a href="https://github.com/m000gg/unit-billing-landing"><img src="https://img.shields.io/badge/Landing-Docs%20%26%20Site-58A6FF?style=flat-square&labelColor=161B22" alt="Landing" /></a>
</p>

> Open-source, multi-currency billing & subscriber management platform built for modular extensibility.

- **Core Platform** ([`unit-billing`](https://github.com/m000gg/unit-billing)) — RBAC admin & self-service portals, idempotent multi-currency ledger, PostgreSQL + Flyway, and strict plugin sandboxing (isolated per-plugin schemas, SQL & bytecode validation, `ClassLoader` isolation).
- **Plugin Suite** ([`unit-billing-plugins`](https://github.com/m000gg/unit-billing-plugins)) — Official modular extensions built against the Unit-Billing Plugin API.
- **Web & Docs** ([`unit-billing-landing`](https://github.com/m000gg/unit-billing-landing)) — Product landing page and documentation portal.

---

#### 📈 [quant-seasonality-strategy](https://github.com/m000gg/quant-seasonality-strategy)
<p>
  <a href="https://github.com/m000gg/quant-seasonality-strategy/releases/latest"><img src="https://img.shields.io/github/v/release/m000gg/quant-seasonality-strategy?style=flat-square&color=00F2FF&labelColor=161B22" alt="Release" /></a>
  <a href="https://arxiv.org/abs/2611.15657"><img src="https://img.shields.io/badge/Paper-arXiv%3A2611.15657-B31B1B?style=flat-square&logo=arxiv&logoColor=white" alt="Paper" /></a>
  <img src="https://img.shields.io/badge/Python-NumPy%20%7C%20Pandas%20%7C%20LSEG-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
</p>

> Out-of-sample replication of *Global Seasonality Factor Investing* across 21 global futures (`1990–2026`).

- Pure vectorized NumPy circular Gaussian Nadaraya–Watson kernel regression with strict walk-forward embargoes (`2000–2026` OOS) and exchange-calendar `c1`/`c2` roll stitching.
- Realistic Table A1 tick slippage & brokerage cost modeling — blending `25%` seasonality into classic factors (Momentum, Carry, Skewness) lifts Net Sharpe from **`0.65` → `0.79` (+22%)** (`+11.0%/yr` alpha, `t = 2.78`).

---

#### 🧠 [tail-risk-drl-portfolio](https://github.com/m000gg/tail-risk-drl-portfolio)
<p>
  <img src="https://img.shields.io/badge/Stage-Active%20Research-8957E5?style=flat-square&labelColor=161B22" alt="Active Research" />
  <a href="https://arxiv.org/abs/2607.06610"><img src="https://img.shields.io/badge/Paper-arXiv%3A2607.06610-B31B1B?style=flat-square&logo=arxiv&logoColor=white" alt="Paper" /></a>
  <img src="https://img.shields.io/badge/Quant%20RL-PPO%20%7C%20GARCH--EVT%20%7C%20CVaR%2FEVaR-FF6F00?style=flat-square&labelColor=161B22" alt="Quant RL" />
</p>

> Multi-objective reliability-based portfolio optimization under extreme tail risk and market frictions.

- Combines `GARCH(1,1)`-EVT marginals, Student's *t*-copula tail dependence, and Quasi-Monte Carlo stress scenarios with **PPO** & **NSGA-II** optimization under `CVaR`/`EVaR` constraints.

---

#### 🕵️ [camougg](https://github.com/m000gg/camougg)
<p>
  <a href="https://github.com/m000gg/camougg/stargazers"><img src="https://img.shields.io/github/stars/m000gg/camougg?style=flat-square&color=00F2FF&labelColor=161B22" alt="Stars" /></a>
  <img src="https://img.shields.io/badge/Python-TUI%20%7C%20Steganography%20%7C%20Crypto-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
</p>

> Hide any file inside ordinary-looking media — and recover it losslessly right from your terminal.

- Password-protected TUI steganography tool with fresh per-embed random salts so hiding the same payload twice never produces the same output.

---

#### 🚀 [Vitalis — NASA Space Apps 2026](https://github.com/m000gg/vitalis-nasa-hackathon-2026)
<p>
  <a href="https://vitalis-three-teal.vercel.app/"><img src="https://img.shields.io/badge/Live%20Demo-Vercel-00F2FF?style=flat-square&logo=vercel&logoColor=white&labelColor=161B22" alt="Live Demo" /></a>
  <img src="https://img.shields.io/badge/Next.js%2015-React%2019%20%7C%20TypeScript%20%7C%20Supabase-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="Next.js" />
</p>

> Full-stack Mars mission crew health & hazard decision-support telemetry dashboard for deep-space missions.

- Implements 5 NASA HRP hazard modules paired with a real-time Python telemetry simulator and Supabase/PostgreSQL backend.

---





### 🕹️ Vibe Zone


<p align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/m000gg/m000gg/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/m000gg/m000gg/output/github-snake.svg" />
  <img alt="github-snake" src="https://raw.githubusercontent.com/m000gg/m000gg/output/github-snake.svg" />
</picture>

<p align="right">
  <img src="https://komarev.com/ghpvc/?username=m000gg&label=SYSTEM+ACCESSES&color=00f2ff&style=flat" />
</p>
