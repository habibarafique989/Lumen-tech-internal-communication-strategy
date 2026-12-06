# Lumen Tech: Internal Communication Strategy

**A communication system, content calendar and Power BI KPI dashboard for a global marketing community of 300 people**

![Project type](https://img.shields.io/badge/Project-Marketing%20Operations-F5A700) ![Tools](https://img.shields.io/badge/Tools-Power%20BI%20%7C%20Excel%20%7C%20PowerPoint%20%7C%20Microsoft%20365-202124) ![Data](https://img.shields.io/badge/Data-Sample%20data-5F6368)

> **Note:** Lumen Tech is a fictional company and all figures are sample data. I created this self-initiated project to show how I approach internal communication, platform governance and performance measurement in a global marketing organisation.

---

## Table of contents

- [Project overview](#project-overview)
- [The challenge](#the-challenge)
- [Objectives](#objectives)
- [Tools and technologies](#tools-and-technologies)
- [Implementation](#implementation)
- [Key features](#key-features)
- [Insights](#insights)
- [Challenges and how I solved them](#challenges-and-how-i-solved-them)
- [Outcomes](#outcomes)
- [Repository structure](#repository-structure)
- [About me](#about-me)

---

## Project overview

Lumen Tech is a fictional consumer electronics company headquartered in Munich, with around **300 marketers in 20 countries** across Europe, Asia and the Americas. Its global marketing community works entirely in Microsoft 365, but information is scattered and nobody measures whether internal communication reaches the people it is meant for.

I took on the role of a Communications & Platforms intern in the Global Marketing team. I analysed the situation, designed a channel framework and governance rules, built a publication workflow and a one-month content calendar, and developed a KPI dashboard in Power BI. I brought everything together in a 10-slide management presentation for the Head of Global Marketing.

| | |
| --- | --- |
| **Company** | Lumen Tech (fictional), consumer electronics |
| **Audience** | ~300 marketers: local markets, regional managers, HQ global team, leadership |
| **Platform** | Microsoft 365: SharePoint, Teams, Outlook, Power BI |
| **My role** | Communications & Platforms (scenario role) |
| **Deliverables** | Strategy deck, content calendar (Excel), KPI dashboard (Power BI), Excel backup dashboard |

---

## The challenge

When I analysed Lumen Tech's internal communication, I identified five core problems:

- **Scattered information:** updates, templates and brand guidelines were spread across emails, several SharePoint sites and many Teams channels.
- **Outdated templates:** local marketers often used old versions, which led to off-brand materials.
- **Repeated questions:** the global team answered the same questions again and again, because nobody knew where to look.
- **No shared plan:** important news got lost among less important posts.
- **No measurement:** there was no data on whether communication reached its audience.

---

## Objectives

I set five measurable goals for the first six months after launch:

| # | Goal | Target |
| --- | --- | --- |
| 1 | One home for everything | A central SharePoint hub with all current templates and guidelines |
| 2 | Reach | 60% of the community visits the hub at least once a month |
| 3 | Engagement | Monthly newsletter open rate of 45% or more |
| 4 | Fewer repeated questions | 30% fewer repeated questions to the global team |
| 5 | Up-to-date content | Every page has a named owner and a review date (100%) |

The project worked within realistic constraints: Microsoft 365 only, no additional budget, teams in many time zones, and many readers who are not native English speakers.

---

## Tools and technologies

| Tool | How I used it |
| --- | --- |
| **Power BI Desktop** | Data import, DAX measure, KPI cards, line and column charts, target lines, custom report background |
| **Microsoft Excel** | Content calendar with data validation, conditional formatting and COUNTIF summaries; KPI data model; backup dashboard with IF-based status logic and charts |
| **Microsoft PowerPoint** | 10-slide management presentation with a custom theme, consistent layouts and speaker notes |
| **SharePoint & Teams** (concept) | Channel framework, governance rules and analytics sources for real data |
| **Microsoft Copilot** (concept) | Positioned in the workflow as drafting support, with human review before publishing |

**Skills demonstrated:** internal communication strategy · content governance · workflow design · editorial planning · KPI definition · data visualisation · DAX · stakeholder presentation

---

## Implementation

### 1. Analysis and project brief

I started by defining the company, the audience and the problem. I segmented the community into four groups, each with different needs:

| Audience group | Size | What they need |
| --- | --- | --- |
| Local market marketers | ~250 | Templates, guidelines, campaign toolkits, quick answers |
| Regional managers | 4 | Overview of global plans and materials to share with their markets |
| Global marketing team (HQ) | ~45 | A reliable way to reach all markets and see whether messages land |
| Leadership | ~5 | Short status updates and KPIs |

### 2. Channel framework and governance

I gave every channel **one clear job, one owner and a fixed rhythm**, so marketers always know where to look:

| Channel | Job | Owner | Frequency |
| --- | --- | --- | --- |
| SharePoint news | Official news and project updates | Comms team | 1–2 posts per week |
| SharePoint resource hub | Templates, brand guidelines, toolkits | Platform owner | Reviewed monthly |
| Teams channels | Quick updates, questions, discussion | Channel moderators | Daily, as needed |
| Monthly newsletter | Top 5 highlights, linking back to SharePoint | Comms team | Monthly |
| Management deck | Status, KPIs, decisions needed | Global marketing lead | Monthly |
| Webinars (Teams) | Training and best-practice sharing | Enablement lead | Quarterly |

I then defined five governance rules to keep content current:

1. **One message, one home.** Every message lives on one main channel; other channels only link to it.
2. **Every page has an owner and a review date.** Nothing is published without them.
3. **Brand templates only.** All pages, newsletters and decks use the official templates.
4. **Plain English.** Short sentences for an international audience.
5. **Quarterly clean-up.** Outdated pages are updated or archived every three months.

### 3. Publication workflow

I designed a six-step workflow so nothing is published unchecked and nothing gets lost:

```
Request → Plan → Draft → Review & approve → Publish → Measure
 Day 0    ≤2 days  1–2 days    1–2 days       Planned date   After 2 weeks
```

- A short **request form** collects topic, audience, key message and deadline in one go.
- The **review step** is the quality gate: a subject expert checks facts, the comms team checks tone and brand, and the content owner signs off.
- **Urgent news** has a fast track: draft to quick approval on the same day.
- **AI support** (Copilot) is limited to first drafts and summaries; a person always reviews before publishing.

### 4. Content calendar

I built a one-month editorial plan in Excel for the hub launch: **13 posts across 4 weeks**, each week with its own focus.

| Week | Focus | Purpose |
| --- | --- | --- |
| 1 | Launch | Introduce the new SharePoint hub and the H2 templates |
| 2 | Campaign | Kick off the Q3 campaign and update leadership |
| 3 | People | Build community with a team profile and a needs poll |
| 4 | Learning | Share a success story, run a webinar, send the newsletter |

<details>
<summary><b>Full content calendar (13 posts)</b></summary>

| Week | Date | Channel | Content title | Type | Audience | Owner | Status | KPI |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Mon 3 Aug | SharePoint news | Welcome to the new Global Marketing Hub | Launch article | All marketers | Comms team | Published | Page views |
| 1 | Tue 4 Aug | Teams | The hub is live: where to find templates | Teaser post | All marketers | Channel moderators | Published | Reactions and replies |
| 1 | Thu 6 Aug | SharePoint resource hub | H2 brand templates uploaded | Resource update | All marketers | Platform owner | Published | Downloads |
| 2 | Mon 10 Aug | SharePoint news | Q3 global campaign kick-off: Lumen Home | Project update | All marketers | Comms team | Scheduled | Page views |
| 2 | Tue 11 Aug | Teams | Q&A thread with the campaign team | Discussion | Regional teams | Channel moderators | Scheduled | Questions answered |
| 2 | Thu 13 Aug | Management deck | August status: hub launch and Q3 plan | Presentation | Leadership | Global marketing lead | In review | Decisions taken |
| 3 | Mon 17 Aug | SharePoint news | Meet the team: Lumen Tech Brazil | Team profile | All marketers | Comms team | In draft | Page views |
| 3 | Wed 19 Aug | Teams | Poll: which template do you need most? | Poll | All marketers | Channel moderators | Planned | Poll votes |
| 3 | Thu 20 Aug | SharePoint resource hub | How-to guide: the new social media template | How-to guide | Local marketers | Platform owner | Planned | Downloads |
| 4 | Mon 24 Aug | SharePoint news | Success story: Spain campaign results | Success story | All marketers | Comms team | Planned | Page views |
| 4 | Tue 25 Aug | Webinar (Teams) | Webinar: brand basics for local teams | Training | Local marketers | Enablement lead | Planned | Attendance |
| 4 | Wed 26 Aug | Teams | Webinar recap and recording | Recap post | All marketers | Channel moderators | Planned | Recording views |
| 4 | Fri 28 Aug | Newsletter | August highlights: top 5 stories | Newsletter | All marketers | Comms team | Planned | Open rate and clicks |

</details>

In the workbook I implemented:

- a **Status dropdown** (Planned → In draft → In review → Scheduled → Published) using data validation;
- **conditional formatting** that colours each row by status;
- a **Summary sheet** with `COUNTIF` formulas that count posts per channel and per status and update automatically.

### 5. KPI dashboard in Power BI

I defined four KPIs, each tied to one of the original problems, and built a one-page dashboard in Power BI Desktop.

| KPI | What it measures | Calculation |
| --- | --- | --- |
| Hub reach | Are people using the hub? | Unique hub visitors ÷ 300 marketers |
| Newsletter open rate | Do people read the newsletter? | Opened ÷ sent |
| Repeated questions | Can people find answers themselves? | Questions per month vs. pre-launch baseline (120) |
| Pages with owner | Is content kept up to date? | Pages with owner and review date ÷ all pages |

**How I built it:**

1. Structured the sample data in Excel as two clean tables (`KPI_Data` and `Targets`) and loaded them with *Get data → Excel workbook*.
2. Converted the month column to the Date data type and removed the automatic date hierarchy so the axis shows months only.
3. Wrote a DAX measure so the percentage is always calculated correctly for any filtered month:
   ```DAX
   Hub reach = DIVIDE(SUM(KPI_Data[Hub visitors]), SUM(KPI_Data[Marketers]))
   ```
4. Built four KPI cards with visual-level filters for the latest month and custom labels showing each target.
5. Built two line charts with markers and data labels, and added target lines (60% and 45%) as constant lines from the Analytics pane.
6. Built a column chart for repeated questions, filtering out the pre-launch baseline month.
7. Designed a custom dark grey and amber background image with the LT logo, and made all visuals transparent so the design shows through.

**Data sources in a real setting:** SharePoint site usage (unique viewers, visits, time spent; exportable to Excel for 90 days) and page analytics for news posts; newsletter metrics from Outlook or the newsletter tool. Download data sits in the Microsoft Purview audit log and would require an admin export.

### 6. Management presentation

I presented the strategy in a **10-slide deck** designed to match the Power BI report (dark grey and amber, Cambria typeface), so the whole project reads as one piece. Each slide carries one message, and speaker notes support the delivery.

| Slide | Title |
| --- | --- |
| 1 | Lumen Tech: Internal Communication Strategy |
| 2 | 300 marketers can't find what they need |
| 3 | 4 audience groups, 5 goals for the next 6 months |
| 4 | Each channel has one job |
| 5 | 5 simple rules keep content current |
| 6 | Every piece of content follows the same 6 steps |
| 7 | August plan: 13 posts across three channels (with a direct link to the Excel calendar) |
| 8 | 4 months in: 1 goal reached, 3 on track (Power BI dashboard) |
| 9 | 3 next steps to reach every goal |
| 10 | Thank you. Questions? |

---

## Key features

- 🧭 **Channel framework:** six channels, each with one job, one owner and a fixed rhythm
- 📏 **Governance model:** five rules that prevent duplicate and outdated content
- 🔄 **Six-step publication workflow:** with a review gate and a same-day fast track for urgent news
- 📅 **Interactive content calendar:** status dropdowns, colour coding and self-updating summaries
- 📊 **Power BI KPI dashboard:** DAX measure, target lines, trend charts and a custom-branded design
- 🎯 **Data-driven recommendations:** every next step is linked to a KPI that has not yet reached its target
- 🖥️ **Consistent visual identity:** one design system across the deck, dashboard and calendar

---

## Insights

Using the sample data for the first four months after launch, I analysed the KPI trends:

| KPI | Aug | Sep | Oct | Nov | Target | Status |
| --- | --- | --- | --- | --- | --- | --- |
| Hub reach | 32% | 44% | 52% | **58%** | 60% | On track |
| Newsletter open rate | 38% | 41% | 44% | **46%** | 45% | ✅ Achieved |
| Repeated questions vs. baseline | −7% | −16% | −23% | **−28%** | −30% | On track |
| Pages with owner | 40% | 65% | 85% | **95%** | 100% | On track |

**What the data shows:**

- **The newsletter works.** It is the first goal reached, which shows that bringing highlights into people's inboxes is an effective way to reach busy marketers.
- **Hub reach grows steadily but more slowly.** People are not yet visiting the hub on their own; they need more triggers that link them to it.
- **Self-service is improving.** Repeated questions fell by 28%, close to the 30% goal, which suggests marketers increasingly find answers themselves.
- **Ownership is almost complete.** The last 5% of pages are usually the hardest, so they need a dedicated clean-up.

**Recommendations I derived from these insights:**

| Next step | Actions | KPI it moves |
| --- | --- | --- |
| Push hub reach past 60% | Every Teams post links to the hub; one success story per region each month; hub link in the comms team's email signature | Hub reach |
| Close the last 5% of pages | Assign an owner to every remaining page; run the first quarterly clean-up; archive pages nobody needs | Pages with owner |
| Ask what marketers need | Run a short survey; feed the top 3 requests into the next plan; share "You asked, we did" in the newsletter | Repeated questions |

---

## Challenges and how I solved them

| Challenge | Solution |
| --- | --- |
| **Turning a vague problem into something measurable** | I linked each problem to one KPI and a clear calculation, so every goal can be tracked from data that Microsoft 365 already provides. |
| **Percentages calculated incorrectly across months** | A simple card showed an average across all months. I created a DAX measure with `DIVIDE` and applied a visual-level filter to show the latest month correctly. |
| **Dates treated as numbers in Power BI** | I changed the column to the Date data type and removed the automatic Year/Quarter/Day hierarchy to get a clean monthly axis. |
| **Baseline month distorting the chart** | I filtered the pre-launch month out of the repeated-questions chart and used it only as the comparison baseline. |
| **Visuals hiding the custom background** | Turning the background off defaulted to white; I kept it on with 100% transparency so the branded design showed through. |
| **Keeping messages from being duplicated across channels** | The "one message, one home" rule makes SharePoint the single source of truth, with Teams and the newsletter linking to it. |
| **Readability for an international audience** | I applied plain-English rules and a consistent structure across all channels. |

---

## Outcomes

- ✅ Developed a complete internal communication strategy for a 300-person global marketing community
- ✅ Designed a governance model and a publication workflow that can be applied in any Microsoft 365 organisation
- ✅ Built a functional Excel content calendar with automated status tracking
- ✅ Developed a branded Power BI KPI dashboard with a DAX measure and target tracking
- ✅ Analysed KPI trends and turned them into three concrete, KPI-linked recommendations
- ✅ Delivered a 10-slide management presentation with a consistent visual identity

**What I learned:** good internal communication is less about producing more content and more about structure: clear channels, clear ownership and clear measurement. Building the dashboard also showed me how important clean data preparation is; most of the effort sat in structuring the data correctly before any visual looked right.

---

## Repository structure

```
lumen-tech-internal-comms/
├── README.md
├── Lumen_Tech_Strategy.pptx               # 10-slide management presentation
├── Lumen_Tech_Strategy.pdf                # PDF version of the deck
├── Lumen_Tech_Content_Calendar.xlsx       # One-month content calendar with status tracking
├── Lumen_Tech_KPI_Dashboard.pbix          # Power BI dashboard
├── Lumen_Tech_KPI_Data_for_PowerBI.xlsx   # Data model for Power BI
├── Lumen_Tech_KPI_Dashboard.xlsx          # Excel backup dashboard
└── images/
    ├── powerbi_dashboard.png
    └── PowerBI_Background_Grey_Amber.png
```

### Dashboard preview

![Lumen Tech KPI dashboard in Power BI](images/powerbi_dashboard.png)

---

## About me

**Habiba Rafiq**: Master's student in International Management at Hochschule Fulda, focusing on marketing and communications.

🌐 [habibarafiq.site](https://habibarafiq.site)

---

<sub>Lumen Tech is a fictional company created for this portfolio project. All names, figures and results are sample data.</sub>
