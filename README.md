<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:1f6feb,100:58a6ff&height=200&section=header&text=Hi%2C%20I'm%20Jane&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Computer%20Science%20Student%20%7C%20Data%20Systems%20%7C%20Project%20Coordination&descSize=16&descAlignY=60" alt="Header banner" width="100%"/>

<a href="https://github.com/jaysweet-143">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3200&pause=900&color=58A6FF&center=true&vCenter=true&width=640&lines=Final-year+Computer+Science+student+%F0%9F%8E%93;Learning+to+build+reliable+data+pipelines+%E2%9A%99%EF%B8%8F;Bridging+code+and+real+business+goals+%F0%9F%A7%A9;Open+to+learning%2C+collaborating+and+growing+%F0%9F%8C%B1" alt="Typing animation"/>
</a>

<br/>

![Location](https://img.shields.io/badge/Based%20in-Accra%2C%20Ghana-0d1117?style=flat-square&logo=googlemaps&logoColor=58a6ff)
![Status](https://img.shields.io/badge/Focus-Data%20Engineering-1f6feb?style=flat-square)

</div>

---

## 👋 About Me

I am a final-year Computer Science student with a strong interest in data systems, automated transaction workflows and clean technical design. I enjoy pairing solid code with structured project management, so that complex software ends up serving real people and real business needs.

I work best with a clear head and a quiet workspace, delivering tidy code, readable documentation and automation that does its job without fuss.

**What I am focused on right now**

- 🔭 Building cloud-automated ELT pipelines (Python, DuckDB, PostgreSQL)
- 🧠 Strengthening my understanding of algorithms and search optimisation
- 🗂️ Practising Agile and Scrum through the Google Project Management track
- 🎯 Working toward scalable data architectures for high-volume transaction data

---

## 🛠️ Tech Stack

<div align="center">

**Languages and Data**

![Python](https://img.shields.io/badge/Python-0d1117?style=for-the-badge&logo=python&logoColor=3776AB)
![Pandas](https://img.shields.io/badge/Pandas-0d1117?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-0d1117?style=for-the-badge&logo=numpy&logoColor=4DABCF)
![SQL](https://img.shields.io/badge/SQL-0d1117?style=for-the-badge&logo=postgresql&logoColor=4169E1)
![DuckDB](https://img.shields.io/badge/DuckDB-0d1117?style=for-the-badge&logo=duckdb&logoColor=FFF000)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0d1117?style=for-the-badge&logo=postgresql&logoColor=4169E1)
![Parquet](https://img.shields.io/badge/Parquet-0d1117?style=for-the-badge&logo=apacheparquet&logoColor=50ABF1)

**Tools and Workflow**

![Excel](https://img.shields.io/badge/Excel-0d1117?style=for-the-badge&logo=microsoftexcel&logoColor=217346)
![Git](https://img.shields.io/badge/Git-0d1117?style=for-the-badge&logo=git&logoColor=F05032)
![GitHub](https://img.shields.io/badge/GitHub-0d1117?style=for-the-badge&logo=github&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-0d1117?style=for-the-badge&logo=visualstudiocode&logoColor=007ACC)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-0d1117?style=for-the-badge&logo=githubactions&logoColor=2088FF)
![pytest](https://img.shields.io/badge/pytest-0d1117?style=for-the-badge&logo=pytest&logoColor=0A9EDC)

**Methodologies**

![Agile](https://img.shields.io/badge/Agile-0d1117?style=for-the-badge&logo=jira&logoColor=0052CC)
![Scrum](https://img.shields.io/badge/Scrum-0d1117?style=for-the-badge&logo=trello&logoColor=0079BF)

</div>

---


## 🚀 Recent Work

| Project | What it does | Highlights |
| :-- | :-- | :-- |
| **Retail ELT Medallion Pipeline - `retail-elt-pipeline`** | Automated Bronze → Silver → Gold ELT pipeline ingesting retail cart data via Python, transforming it with DuckDB SQL into Parquet, and loading it via idempotent UPSERT into Neon Serverless PostgreSQL (`gold_user_spend_summary` analytical view). | Built a CI/CD quality gate with `pytest` and GitHub Actions that validates schemas before database writes on a daily 06:00 UTC schedule. |
| **Daily Automations CLI Toolkit - `daily-automations`** | Lightweight command-line utilities (`clean_sheet.py` and `notes_to_tasks.py`) built with Python, DuckDB, and Pandas to automate CSV/Excel cleaning, data profiling, and Jira/Trello task extraction from Markdown notes. | Standardizes messy headers to `snake_case`, outputs null statistics and `.xlsx`/`.csv` reports, and exports prioritized Jira/Trello CSV imports with built-in `--demo` modes. |
| Power-of-Two Max Heap - 'walmart-advanced-software-engineering-job-simulation' (`PowerOfTwoMaxHeap.java`) | Implements a high-throughput, array-backed d-ary priority queue where every parent node has \(2^{x}\) children, designed to eliminate ingestion bottlenecks in high-volume shipping and event-streaming systems. It dynamically configures the tree's branching factor at instantiation and manages priority ordering through contiguous index arithmetic (insert and popMax) without object pointer overhead. | Engineered single-cycle bitwise left-shifting (1 << branchingPower) and long intermediate casting to prevent 32-bit integer overflow when benchmarking extreme branching exponents. Built defensive boundary checks to handle empty heap states, single-element removals, and partial child blocks without off-by-one errors. Learnt how flattening tree depth accelerates high-frequency write operations at the trade-off of wider scan loops during maximum extraction. |
| **'XX' Global Telemetry Engine - 'XX_telemetry'** (`ingest_shield.py`, `telemetry_bench.py`, `metrics_manifest.txt`)| Processes continuous, high-volume event streams using defensive data governance filters modeled after Google Site Reliability Engineering patterns. It automatically repairs missing regional parameters with unassigned-edge tracking flags and routes corrupted records into an isolated Dead Letter Queue without halting ingestion. | Engineered a live latency monitor that tracks system response times and flags service level agreement breaches when performance slows past 100ms. Implemented an automated file-writing layer that outputs a metrics manifest log detailing total events processed and system health status. Learnt that  real-world pipelines require automated alerting monitors so data transformations can run completely unattended without dropping tracking records. |
| **Inbound File Router** (`data_router.py`) | Checks incoming data batches and runs structural validation before ingestion | Safe key lookups with `.get()` so missing fields no longer crash the run |
| **Mobile Money Validation Shield** (`momo_shield.py`) | Validates mixed-provider transaction batches and applies a 5% fee calculation before staging | Dead Letter Queue pattern isolates bad records without stopping the pipeline |
| **Search Optimisation Models** (`search_models.py`) | Binary search over large sorted datasets using low and high index pointers | Logarithmic lookups, with an operator precedence bug found and fixed |


> 📝 I keep a running worklog of what I build, what breaks and what I learn along the way. Updates go on LinkedIn.

---

## 🌱 Currently Learning

- Cloud-automated ELT pipelines with CI/CD quality gates
- DuckDB and PostgreSQL analytics, SQL performance and schema design
- Open-source collaboration and leading small teams with Agile and Scrum

---

### 🌐 Open Source Contributions

#### [Meshery](https://github.com) *(CNCF Incubating — Cloud Native Infrastructure Management)*
- **Light-Mode Hyperlink Contrast & WCAG Accessibility ([PR #24575](https://github.com/pull/24575) — Merged):** Scoped light-mode content link styling (`--sidebar-text-color`), added underline and `:focus-visible` accessibility cues, and preserved `.btn-primary` CTA contrast across Meshery Docs (`docs/assets/scss/_elements.scss`).
- **Contributing Documentation Improvements ([PR #24642](https://github.com/pull/24642) — Merged):** Fixed grammar, punctuation, and technical terminology in the *General Contribution Flow* guide (`docs/content/en/project/contributing/_index.md`).
- **Meshery Playground & Kanvas:** Built and published a multi-component Kubernetes service design (`My First Web Service`) and earned the Layer5 **Design Pioneer** badge.

---

## 🏅 Badges & Achievements

<div align="center">
  <a href="https://cloud.layer5.io/user/066ef739-7b39-44a8-b979-a9ea54e4a300?tab=badges&badge=first-design">
    <img width="175px" height="252px" src="https://badges.layer5.io/assets/badges/first-design/first-design.png" alt="First Design" />
  </a>
  <br />
  <sup><a href="https://badges.layer5.io">Get your own badge</a></sup>
</div>


## 🤝 Let's Connect

<div align="center">

<a href="https://www.linkedin.com/in/jane-ashon-12a48b350">
  <img src="https://img.shields.io/badge/LinkedIn-0d1117?style=for-the-badge&logo=linkedin&logoColor=0A66C2" alt="LinkedIn"/>
</a>
<a href="https://github.com/jaysweet-143">
  <img src="https://img.shields.io/badge/GitHub-0d1117?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</a>
<a href="mailto:janeashon16@gmail.com">
  <img src="https://img.shields.io/badge/Email-0d1117?style=for-the-badge&logo=gmail&logoColor=EA4335" alt="Email"/>
</a>

<br/><br/>

Thanks for stopping by. If you are working on something around data, automation or clean system design, I would love to hear about it. 💙

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:58a6ff,50:1f6feb,100:0d1117&height=110&section=footer" alt="Footer banner" width="100%"/>

</div>
