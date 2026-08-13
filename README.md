<div align="center">

# 🎬 TMDB API Testing Project

**End-to-end API testing suite for The Movie Database (TMDB) API**
Built and executed with Postman & Newman — from test design to defect reporting.

</div>

---

## 📌 Overview

This project is a complete **API testing suite** for the [TMDB API v3](https://www.themoviedb.org/documentation/api), covering the full QA workflow: test analysis, test case design, automated assertions, data-driven execution, and formal defect reporting.

It was built to demonstrate practical, hands-on API testing skills — not just theory — using the same tools and processes used in real QA teams.

**What this project shows:**
- ✅ Ability to design test cases from requirements/scenarios
- ✅ Ability to automate assertions using Postman's scripting layer (`pm.test`)
- ✅ Understanding of authentication (Bearer Token), environment management, and variable scoping
- ✅ CLI-based test execution and reporting via Newman
- ✅ Professional defect/bug reporting with severity, priority, and reproducible steps

---

## 🗂️ Project Structure

```
TMDB-API-Testing/
├── README.md
├── TMDB.postman_collection.json          # Requests + automated test scripts
├── TMDBEnv.postman_environment.json      # Environment config (credentials removed)
├── reports/
│   └── TMDB-newman-report.html           # Newman HTML Extra execution report
└── bug-reports/
    └── TMDB_Bug_Reports.xlsx             # Logged defects with repro steps


---

## 🎯 Test Scope

| Area | Endpoints Covered |
|---|---|
| **Search** | Search Movies by Keyword, Search TV Shows by Name |
| **Movies** | Get Movie Details, Get Movie Credits, Get Popular Movies, Get Now Playing, Discover by Genre, Add to Watchlist |
| **TV Shows** | Get TV Show Details |
| **People** | Get Person Details |
| **Auth** | Verify Authentication |

**11 scenarios · 55 automated assertions**

---

## ⚙️ Tech Stack

| Tool | Purpose |
|---|---|
| **Postman** | Request design, scripting, environment management |
| **Newman** | CLI test execution & CI-style reporting |
| **newman-reporter-htmlextra** | Rich HTML test reports |
| **Excel** | Structured bug/defect reporting |

---

## 🚀 How to Run

**1. Import into Postman**
Import `TMDB.postman_collection.json` and `TMDBEnv.postman_environment.json`.

**2. Add your credentials**
In the `TMDBEnv` environment, set:
- `key` → your TMDB API Key
- `token` → your TMDB Read Access Token (Bearer)

*(Get both for free from [TMDB API Settings](https://www.themoviedb.org/settings/api))*

**3. Run the tests**

Via Postman Collection Runner (optionally load `test-data/tmdb_test_data.csv` for data-driven runs), or via CLI:

```bash
newman run TMDB.postman_collection.json \
  -e TMDBEnv.postman_environment.json \
  -r htmlextra
```

---

## 📊 Results

<div align="center">

| Metric | Result |
|---|---|
| Total Assertions | 55 |
| ✅ Passed | 53 |
| 🐞 Known Issues | 2 (logged & documented) |

</div>

Full report: [`reports/TMDB-newman-report.html`](./reports/TMDB-newman-report.html)

---

## 🐞 Defects Found

| ID | Title | Severity | Status |
|---|---|---|---|
| BUG-001 | Popular Movies results not sorted by popularity (descending) | Low | Open |
| BUG-002 | Now Playing includes a movie outside the valid release date range | Medium | Open |

Full defect details (steps to reproduce, expected vs. actual results): [`bug-reports/TMDB_Bug_Reports.xlsx`](./bug-reports/TMDB_Bug_Reports.xlsx)

---

## 🔐 Security Note

No credentials are committed to this repository. The environment file ships with empty `key` and `token` fields — add your own TMDB credentials locally before running.

---

## 👩‍💻 About Me

**MARIAM** — Junior QA Engineer | ISTQB® CTFL Certified

Manual & API testing, with a frontend development background. Actively building hands-on QA projects to demonstrate real-world testing skills.

📍 Cairo, Egypt
🔗[ [LinkedIn](#)](https://www.linkedin.com/in/mariam-hesham-88m/) · 📧 mariam.hesham.ramadan@gmail.com

</div>
