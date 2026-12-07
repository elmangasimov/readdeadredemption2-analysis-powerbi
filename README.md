# 🤠 The Wild West Analytics
### Red Dead Redemption 2 — Power BI Portfolio Project

An interactive Power BI dashboard inspired by **Red Dead Redemption 2**, exploring the game's characters, gangs, wildlife, and story missions through data analytics.

The project combines data analysis with a cinematic Wild West visual design to create an engaging and interactive reporting experience.

---

## 📊 Project Overview

The report is organized into five interactive pages:

| Page | Description |
|---|---|
| **The Intro** | Custom landing page with interactive navigation and game information |
| **The Frontier** | Overall project overview and key statistics |
| **The World** | Wildlife, plants, and legendary animals analysis |
| **The Outlaws** | Character, gang, gender, and nationality analysis |
| **The Journey** | Story chapters, missions, stranger missions, and mission givers |

## 🔍 Key Statistics

| Metric | Value |
|---|---:|
| Characters | 405 |
| Animals & Plants | 182 |
| Gangs | 30 |
| Missions | 154 |
| Stranger Missions | 26 |
| Story Chapters | 10 |
| Mission Givers | 74 |
| Legendary Animals | 31 |

## 🛠️ Tools & Technologies

- **Microsoft Power BI** — dashboard development and data visualization
- **Power Query** — data cleaning and transformation
- **DAX** — calculated measures and columns
- **DAX Studio** — model inspection and analysis
- **VertiPaq Analyzer** — storage and memory analysis of the semantic model
- **GitHub** — project documentation and version control

## 🧩 Data Model

The project uses four main tables:

- `characters`
- `animals`
- `gangs`
- `missions`

Relationships were created between gangs and characters, and between characters and missions.

DAX was used to create KPI measures and calculated columns for the report.

## ⚙️ Data Model Analysis

The semantic model was inspected using **DAX Studio and VertiPaq Analyzer**.

The analysis included:

- Table cardinality
- Data size and dictionary size
- Memory usage
- Relationship integrity checks

This provided additional insight into how Power BI stores and manages data.

## 📂 Data Source

The dataset was obtained from the public **OutlawDB GitHub repository**:

[OutlawDB — RDR2 Datasets](https://github.com/outlawdb/datasets/tree/main/data/rdr2)

Special thanks to the contributors who made the dataset publicly available.

## 🎨 Design & User Experience

The report uses a dark cinematic Western-inspired theme, with:

- Custom page title graphics
- Red, gold, and dark brown color palette
- Interactive page navigation
- Custom backgrounds
- Consistent visual styling across report pages

## 🎯 Project Goals

- Practice data preparation and transformation
- Develop DAX measures and calculated columns
- Build and understand data model relationships
- Explore Power BI storage using VertiPaq Analyzer
- Improve dashboard design and data storytelling
- Create a portfolio-ready interactive Power BI report



**Created as a personal data analytics portfolio project.**

*This is an unofficial fan-made analytical project and is not affiliated with or endorsed by Rockstar Games.*
