# 🤖 Lead Scan Lab — Gemini CLI: From Vibe Coding to Vibe Living within a Terminal

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)
![Gemini CLI](https://img.shields.io/badge/Gemini%20CLI-latest-4285F4?style=flat&logo=google&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-2.5%20Flash-8E44AD?style=flat&logo=google&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat)
![Event](https://img.shields.io/badge/GDG%20Manila-Build%20with%20AI-EA4335?style=flat&logo=google&logoColor=white)
![Workshop](https://img.shields.io/badge/Workshop-April%2011%202026-FFA500?style=flat)

A hands-on workshop project from **Google Developer Groups Manila** — *Build with AI: Beyond the Prompt*, held at **Accenture People Hub, Uptown BGC, Taguig** on **April 11, 2026**.

Workshop led by **[Guan Wang](https://gdg.community.dev/)** — Principal Data Scientist at Manulife & Google Developer Expert in AI/ML.

---

## What This Is

Built during the GDG Manila Build with AI workshop, this project uses Gemini CLI to run a full data pipeline straight from the terminal. Feed it raw conference lead scan data, and it cleans everything up, generates an executive report, and spits out an interactive HTML dashboard — all through natural language. The only setup needed is a GEMINI.md rules file.

---

## What We Built

A **conference lead scan pipeline** that takes raw attendee scan data and produces three outputs:

| Output | File | Description |
|--------|------|-------------|
| Cleaned Dataset | `processed_leads.csv` | Deduplicated, validated, and scored leads |
| Analysis Report | `analysis_report.md` | Executive-ready insights and recommendations |
| Dashboard | `dashboard.html` | Interactive, filterable lead dashboard with Chart.js |

---

## How It Works

All behavior is defined in a single `GEMINI.md` rules file. Gemini CLI reads this file as its instruction set and executes the full pipeline end-to-end when prompted.

### `GEMINI.md` — The Rules File

Three tasks are defined:

**1. Data Cleaning & Processing**
- Consolidates and deduplicates records using `Email` as the unique key
- Resolves conflicts by prioritizing the most recent `Timestamp`
- Aggregates `Session IDs` (semicolon-separated), appends `Notes`, and keeps the highest `Lead Score`
- Validates email format and drops invalid records
- Segments leads into `Priority_Segment`: **Hot** (>75), **Warm** (40–75), **Cold** (<40)

**2. Analysis Report**
- Produces a professional, executive-ready markdown report
- Covers: Executive Summary, Methodology, Audience Insights, Conference Insights, Strategic Recommendations, Marketing Recommendations, and Key Metrics

**3. Dashboard**
- Builds a fully self-contained `dashboard.html` using Chart.js
- Includes: KPI cards (Total, Hot, Warm, Cold), Pie chart, Bar chart (Top 5 Companies), World Map or country list, and a searchable/filterable lead table with full profile view

---

## Project Structure

```
lead-scan/
├── GEMINI.md               # Instruction rules for Gemini CLI
├── processed_leads.csv     # Cleaned & scored lead dataset
├── analysis_report.md      # Executive analysis report
├── dashboard.html          # Interactive HTML dashboard
└── lead-scan/                   # Raw session scan files (local only)
```

> ⚠️ Raw scan data under `lead-scan/` is not included in this repo. The processed outputs are committed for reference.

---

## Sample Results

From **8,319 raw scan records** across 35 session files:

| Metric | Value |
|--------|-------|
| Unique Valid Leads | 5,148 |
| Invalid Records Dropped | 0 |
| 🔴 Hot Leads | 1,787 |
| 🟡 Warm Leads | 1,920 |
| 🔵 Cold Leads | 1,441 |

**Top Companies:** Smith LLC · Jones Group · Miller Group · Davis and Sons · Miller PLC

**Top Job Titles:** Database Administrator · Data Scientist · AI Researcher · Product Manager · Full Stack Developer

---

## Getting Started

### Prerequisites

- [Gemini CLI](https://github.com/google-gemini/gemini-cli) installed
- A [Google AI API key](https://aistudio.google.com/app/apikey)

### Setup

```bash
# Clone the repo
git clone https://github.com/credough/lead-scan-lab.git
cd lead-scan

# Authenticate Gemini CLI
gemini auth login

# Place your raw scan CSVs inside data/
```

### Run the Pipeline

```bash
# Process leads
gemini "Clean and process all lead scan files in data/ following the rules in GEMINI.md"

# Generate the report
gemini "Generate an analysis report from processed_leads.csv following the rules in GEMINI.md"

# Build the dashboard
gemini "Build an interactive HTML dashboard from processed_leads.csv following the rules in GEMINI.md"
```

---

## Tech Stack

- [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- [Gemini 2.5 Flash](https://deepmind.google/technologies/gemini/)
- [Chart.js](https://www.chartjs.org/)
- Python 3.10+

---

## Resources

- [Gemini CLI Documentation](https://github.com/google-gemini/gemini-cli)
- [Google AI Studio](https://aistudio.google.com/)
- [GDG Manila](https://gdg.community.dev/gdg-manila/)

---

## Event Details

| | |
|-|---|
| **Event** | Build with AI: Beyond the Prompt |
| **Organizer** | Google Developer Groups Manila |
| **Venue** | Accenture People Hub, Uptown BGC, Taguig |
| **Date** | April 11, 2026 |
| **Workshop Lead** | Guan Wang — Principal Data Scientist, Manulife · GDE AI/ML |

---

## License

MIT