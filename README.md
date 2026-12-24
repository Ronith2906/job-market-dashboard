# Job Market Intelligence Dashboard

> A real-time analytics dashboard tracking hiring trends, in-demand skills, salary benchmarks, and market signals for Business Analyst and Data roles across the US.

**[Live Demo →](https://ronith2906.github.io/job-market-dashboard)**

---

## Why I Built This

After 8+ years as a Business Analyst across financial services, consulting, and tech — one thing consistently frustrated me: there's no single place to see what the job market actually looks like right now.

Which skills are moving. Which cities are hiring. What roles are paying. What signals matter this week.

Most people piece this together from random LinkedIn posts and outdated salary surveys. This dashboard pulls it into one view.

---

## What It Shows

| Section | What You Get |
|---|---|
| 📈 Hiring Volume Trend | BA, Data Analyst & AI/ML role growth Q1 2025 → Q1 2026 |
| 💰 Salary by Domain | Median compensation across FinTech, Tech, Consulting, Healthcare |
| 🛠 Top Skills in Demand | Ranked by listing volume — SQL, Power BI, Python, Copilot AI... |
| 📋 Role Comparison | Salary + YoY growth side by side across 6 job titles |
| 🗺 Top Hiring Cities | Volume share by metro area |
| 🔥 Posting Activity Heatmap | 12-week cadence of job listing activity |
| 📡 Market Signals Feed | Key trends worth knowing this week |

---

## A Few Things That Stood Out

- **AI tool proficiency** now appears in 68% of BA job listings — up from 31% a year ago
- **Prompt Engineer** roles are up 220% in new listings year over year
- **Remote-only postings** dropped to 19% — lowest since 2021
- **Finance / FinTech** remains the highest-paying domain for BAs at ~$125k median

---

## Tech Stack

- **Vanilla HTML / CSS / JavaScript** — no framework, no build step
- **Chart.js** — line, bar, and custom visualizations
- **Google Fonts** — Syne + DM Mono + DM Sans
- Fully responsive · Dark mode native · Runs in any browser

---

## Run Locally

```bash
git clone https://github.com/Ronith2906/job-market-dashboard.git
cd job-market-dashboard
open index.html
```

No installs. No dependencies. Just open the file.

---

## Data Sources

Numbers are based on aggregated insights from:
- **Bureau of Labor Statistics (BLS)** — occupational outlook & employment data
- **LinkedIn Talent Insights** — hiring volume and skill demand trends
- **Indeed Hiring Lab** — job posting velocity and salary benchmarks
- **Glassdoor / Levels.fyi** — compensation data by role and domain

The optional **US job preview** searches a daily sample of 500 US postings from The [Jobs API](https://thejobsapi.com/). Choose **Search sample** to try the suggested title or enter your own. No account or key is needed. A search sends only the job title and a limit of five. The sample refreshes at midnight UTC and stays separate from the chart data.

---

## Roadmap

- [ ] Connect to live job board APIs (Indeed, Adzuna, LinkedIn)
- [ ] Role and seniority filters (junior / mid / senior / remote)
- [ ] **Skill gap analyzer** — paste a JD, see which skills you're missing
- [ ] Salary negotiation benchmarker by city + role + experience
- [ ] Weekly email digest of market signals
- [ ] Export reports to PDF / CSV

---

## Part of a Bigger Project

This dashboard is one piece of a larger tool I'm building — an AI-powered job search intelligence platform that helps analysts understand where the market is moving *before* they start applying.

If you're working on something similar or have feedback, open an issue or reach out directly.

---

## Connect

**Sylvester Ronith Reagan** — Senior Business Analyst / Builder

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://linkedin.com/in/sylvester-ronith-reagan)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=flat&logo=github)](https://github.com/Ronith2906)

---

## License

This project is licensed under the [MIT License](LICENSE).

---

*Found this useful? Drop a star — it helps more people find it.*
