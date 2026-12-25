# Mohamed Aziz Tabakh — Personal Portfolio Website

[![Live Demo](https://img.shields.io/badge/Live_Site-mrtbk.github.io%2Fportfolio-0ea5e9?style=for-the-badge&logo=google-chrome&logoColor=white)](https://mrtbk.github.io/portfolio/)
[![License: MIT](https://img.shields.io/badge/License-MIT-38bdf8?style=for-the-badge)](LICENSE)
[![GitHub](https://img.shields.io/badge/GitHub-MrTBK-slate?style=for-the-badge&logo=github)](https://github.com/MrTBK)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mohamed_Aziz_Tabakh-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/aziz-tabakh)

Welcome to the official repository for **Mohamed Aziz Tabakh's** personal portfolio website.

This website showcases technical projects, professional experience, competitive programming honors, and leadership in data systems and algorithmic training.

🌐 **Explore the Live Website**: **[https://mrtbk.github.io/portfolio/](https://mrtbk.github.io/portfolio/)**

---

## 👨‍💻 About Mohamed Aziz

**Business Intelligence Student & Data Developer** based in Tunis, Tunisia.

- 🎓 **Education**: Bachelor’s in Business Computing (BI Specialization) at **ESEN Manouba** (Sep 2024 – Present).
- 💼 **Industry Experience**: Former Business Intelligence & AI Intern at **COFICAB Group** (Automotive Cable Manufacturing).
- 🤖 **Leadership & Mentorship**: Robotics Trainer at **Youth Yes We Care Association**; former Project Manager & Problem Solving Department Leader at **ESEN HiVE Club**.
- 🏆 **Competitive Programming**: **Codeforces Specialist** (200+ solved algorithmic challenges), **TCPC 2026 National Finalist** (Rank 32 / 100 elite teams), and **1st Place Winner** at Hackathon Monopoly 5.0 (ENACTUS TBS).

### Primary Technical Focus
- **Data Warehousing & ETL**: Kimball dimensional modeling, star schemas, automated Python & SSIS pipelines, data marts, PostgreSQL, SQL Server.
- **Business Intelligence & Dashboards**: Power BI interactive KPI reports, DAX modeling, executive analytics.
- **Applied AI in BI**: Retrieval-Augmented Generation (RAG), local LLM deployments, natural-language Text-to-SQL querying.
- **Software Development**: Python (FastAPI, Flask), Angular, React 19, TypeScript, Docker, SQLite.

---

## 🌟 Featured Projects in this Portfolio

| Project | Domain | Tech Stack | Highlights |
| :--- | :--- | :--- | :--- |
| **[COFICAB BI Platform](https://github.com/MrTBK/coficab)** | Data & BI / AI | Python, SQL Server, Power BI, Flask, Angular | Enterprise automated ETL pipeline, dimensional warehouse, executive Power BI reports, and AI query chatbot. |
| **[Offline DOMjudge Cluster & ICPC Resolver](https://github.com/MrTBK/hivejudge)** | Contest Infrastructure | Docker Compose, MariaDB 11.4, DOMjudge 9.0.1, Python, Twig & CSS | Offline judging cluster for Bee Battle (47 teams, 16 institutions, no Internet), 8 CPU-pinned judgehosts, 60s standby failover, Polygon package converter, and animated ICPC scoreboard resolver. |
| **[Customer360](https://github.com/MrTBK/Customer360)** | Customer Analytics | Python, PostgreSQL, Power BI, Streamlit | Comprehensive customer intelligence analyzing 95k+ customers across the Olist dataset with RFM segmentation and cohort retention. |
| **[DataForge Engine](https://github.com/MrTBK/DataForge)** | Data Engineering | Python, PostgreSQL, DuckDB, FastAPI | Lightweight ETL orchestration engine with schema validation, automated deduplication, and pipeline health observability. |
| **[SupplyChainIQ](https://github.com/MrTBK/SupplyChainIQ)** | Operations & Analytics | Python, scikit-learn, Power BI, FastAPI | Predictive demand forecasting with Prophet/ARIMA, safety stock optimization, and supplier performance scoring. |
| **[MaintIQ](https://github.com/MrTBK/MaintIQ)** | Predictive Analytics | FastAPI, React 19, PostgreSQL, scikit-learn | Industrial equipment anomaly detection using rolling z-scores and maintenance lifecycle management. |
| **[Masroufi (مصروفي)](https://github.com/MrTBK/Masroufi)** | Mobile Application | Flutter / Mobile, SQLite Local | 100% offline, privacy-first personal budgeting and expense tracking app with local SQLite storage. |
| **[TunisPack Industries](https://github.com/MrTBK/tunisPack)** | Industrial BI | Power Query M, DAX, Star Schema, LaTeX | 6-fact-table dimensional model, 12 DAX measures, and 5-page executive dashboard covering 27.7M produced units. |
| **[SalesPulse](https://github.com/MrTBK/SalesPulse)** | Commercial BI | React, TypeScript, SQLite, Star Schema, RBAC | Sales intelligence platform on Sample Superstore with data quality ledger, 5-step CSV import wizard, and audit logs. |
| **[Olist E-Commerce BI](https://github.com/MrTBK/Olist-E-Commerce)** | E-Commerce BI | Power BI (PBIP/TMDL/PBIR), DAX, Python, SQLite, FastMCP | Constellation warehouse on 99,441 Olist orders, 45 DAX measures, 6-month forecast, FastMCP tools, LaTeX report, and Swiss Modern slides. |
| **[Tarikhi](https://github.com/MrTBK/tarikhi)** | 3D & Applied AI | Three.js, React Three Fiber, FastAPI, SQLite FTS5, Docker | Interactive 3D historical learning app following Fatima al-Fihriya with Arabic lip-sync dialogue, offline audio, and quiz. |
| **[Human Proteome Word Search](https://github.com/MrTBK/mots-anglais-proteome-humain)** | Algorithms & Bioinformatics | Python, Aho-Corasick, Tkinter, LaTeX | Exact multi-pattern search across 20,588 UniProt sequences (10.1x speedup) with desktop GUI and complexity report. |

---

## 🎨 Website Architecture & Features

This portfolio is built with modern frontend engineering principles designed for maximum speed, accessibility, and visual elegance:

- **Executive Dark Aesthetic**: Dark slate background with cyan ambient glows, glassmorphism panels, and clean typographic hierarchy.
- **Zero-Dependency Core**: Pure HTML5, Tailwind CSS, and lightweight Vanilla JavaScript for lightning-fast loads.
- **Interactive Project Filtering**: Instant categorization across *Data & BI*, *Web & Applications*, and *Applied AI & Analytics*.
- **Scrollspy Navigation**: Real-time active section indicator tracking user scroll position.
- **High-Resolution Lightbox**: Tap- or click-to-zoom modal for inspecting project previews and contest photographs in full resolution.
- **Mobile-First Responsiveness**: Tailored layouts for seamless browsing across smartphones, tablets, and ultra-wide desktop monitors.
- **Quick-Action Utilities**: One-click clipboard copy with animated toast notifications for contact info, and direct PDF CV download.
- **Open Graph Ready**: Rich metadata tags providing clean link preview cards when shared on LinkedIn, WhatsApp, X/Twitter, and Discord.

---

## 📁 Repository Structure

```text
portfolio/
├── index.html            # Main semantic markup & layout
├── style.css             # Glassmorphism, animations, and custom scrollbar
├── script.js             # Filter engine, scrollspy, lightbox, clipboard copy
├── favicon.svg           # Database stack vector favicon
├── profile.jpg           # Portrait photo
├── resume.pdf            # Curriculum Vitae (PDF)
├── catemer360.png        # Customer360 dashboard preview
├── coficab.png           # COFICAB BI platform preview
├── domjudge.png          # Offline DOMjudge contest portal preview
├── dataforge.png         # DataForge pipeline engine preview
├── supplychainiq.png     # SupplyChainIQ logistics preview
├── masroufi.png          # Masroufi mobile budgeting preview
├── salespulse.png        # SalesPulse commercial BI preview
├── tunispack.png         # TunisPack industrial BI dashboard preview
├── competitions/         # Photographic highlights from competitions & hackathons
│   ├── monopoly-hackathon.jpg
│   ├── tcpc-2026.jpg
│   ├── esen-hive-contest.jpg
│   ├── winter-cup.jpg
│   ├── codex-cp.jpg
│   └── bee-battle.jpg
└── README.md             # Project documentation
```

---

## 🛠️ Running Locally

Anyone can clone and run this portfolio locally without requiring Node.js or external package managers:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/MrTBK/portfolio.git
   cd portfolio
   ```

2. **Serve with any local web server:**
   ```bash
   # Using Python 3:
   python3 -m http.server 8000
   ```

3. **View in your browser:**
   ```text
   http://localhost:8000
   ```

---

## 📬 Contact & Connect

Feel free to connect or reach out regarding internship opportunities, data engineering projects, or technical collaboration:

- **Email**: [Mohamedaziz.tabakh@esen.tn](mailto:Mohamedaziz.tabakh@esen.tn)
- **LinkedIn**: [linkedin.com/in/aziz-tabakh](https://www.linkedin.com/in/aziz-tabakh)
- **GitHub**: [@MrTBK](https://github.com/MrTBK)
- **Phone / WhatsApp**: +216 56 597 139
- **Location**: Tunis, Tunisia
