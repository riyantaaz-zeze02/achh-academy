# Peta Ilmu Data

**Peta Ilmu Data** ("Data Science Map") is a single-file learning website that lays out a fast, practice-first path from complete beginner to **remote, AI-fluent data engineer**, and from there to running a small data business.

The interface and the learning content are in Indonesian. The code, comments and this README are in English.

- One file: `index.html` (HTML + CSS + vanilla JavaScript). No backend, no build step, no heavy libraries.
- All curriculum data lives in **one JSON object** (`CURRICULUM`) at the top of the script, so it is easy to edit.
- Progress is stored in the browser (`localStorage`), with JSON export and import.

---

**Live site:** https://riyantaaz-zeze02.github.io/achh-academy/ (works once GitHub Pages is turned on, see [Hosting](#hosting-on-github-pages)).

## Quick start

1. Download or clone this repository.
2. Open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari). Nothing to install.

Fonts load from Google Fonts. Offline, the page falls back to system fonts and still works.

## Hosting on GitHub Pages

The repository is ready for GitHub Pages: `index.html` sits at the root, and the empty `.nojekyll` file tells Pages to serve the files as they are.

1. Open the repository on GitHub → **Settings** → **Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose branch **`main`** and folder **`/ (root)`**, then click **Save**.
4. Wait 1–2 minutes and refresh. The address appears at the top of the Pages settings: `https://riyantaaz-zeze02.github.io/achh-academy/`.

Every push to `main` updates the site automatically.

**Private repository?** On the free GitHub plan, Pages only works for public repositories. Either make the repository public (Settings → General → Danger Zone → Change visibility), or use GitHub Pro (students can get it free through the GitHub Student Developer Pack). With either choice, the published site itself is public; with Pro the source code stays private.

---

## Planning

### Who it is for

| | |
|---|---|
| Learner | Data Science student, beginner, learns fast, prefers practice over theory |
| Time budget | 2 hours per day = **14 hours per week** (editable in the site) |
| Target | Remote AI-fluent data engineer, then an own data business |

### Learning principles (built into every module)

1. **Minimum path.** Anything not needed right now goes to an "Opsional / Nanti" (optional / later) list.
2. **Practice first.** Each module opens with *what you will build*, then only the concepts you need for it.
3. **One main source** per module, plus at most one backup.
4. Every module has **estimated hours**, a **mini project**, **3–5 quiz questions**, **"lulus jika" (pass if) criteria**, and **5 spaced-repetition cards**.
5. **Clear prerequisites.** Modules whose prerequisites are not done are shown dimmed, but can always be opened.

### Curriculum (order is fixed; all hours are estimates)

| Group | Modules | Hours | Role in the plan |
|---|---|---:|---|
| Fondasi (Foundations) | F1–F7 | 56 | Core, first |
| Data Analyst | A1–A3 | 20 | Optional branch |
| Data Engineer | DE0–DE8 | 108 | Core, main track (DataTalksClub DE Zoomcamp) |
| Machine Learning | ML1–ML5 | 70 | Core, runs lightly in parallel |
| AI Engineer / LLM | AI1–AI7 | 104 | Core, after Data Engineer |
| Karier & Bisnis Data (Career & data business) | K1–K5 | 33 | Parallel, 1–2 h/week on top |

**Fast path:** Fondasi → Data Engineer → AI Engineer, with Machine Learning in parallel.

```
core = 56 + 108 + 70 + 104 = 338 h  (≈ 340 h)
338 h ÷ 14 h/week ≈ 24.1 weeks ≈ 5.6 months  (≈ 6 months)
```

The site recalculates this live whenever the hours-per-week value changes.

### Milestones at 14 h/week (starting the week of 21 Dec 2026)

| Weeks | Milestone |
|---|---|
| 1–5 | Fondasi done: learning system, Python, pandas, SQL, Git, math & statistics, visualisation |
| 5–16 | Data Engineer: data modeling → Docker/IaC → orchestration → warehouse → dbt → AI data platform → batch → streaming → final project |
| 2–22 | Machine Learning in parallel (about 25% of weekly hours) |
| 16–25 | AI Engineer: LLM basics → API & prompting → transformers → RAG → agents → MCP → client project |
| 1–22 | Career track: GitHub portfolio, weekly LinkedIn post, freelance gigs, pricing, English for remote work |

The Data Engineer block starts in week 5, which is the week the **DE Zoomcamp 2027 cohort starts (18 Jan 2027)**. The course can also be followed self-paced at any time.

### Product roadmap for this website

- [x] **v1.0 (this release)**
  - Metro-map home page (each group is a coloured line, each module a station)
  - Group pages with a weekly Gantt timeline and module cards
  - Module panel: build goal, concepts, diagrams, sources, pass criteria, quiz, flashcards
  - 13 inline SVG concept diagrams with alt text
  - Automatic weekly schedule from hours per week
  - "Hari ini belajar apa?" (what to study today) button
  - Search and filters (group, level, duration, status)
  - Cheat sheets (Python, pandas, SQL, Git, terminal) and an English–Indonesian glossary
  - Spaced repetition (Leitner boxes: 1, 3, 7, 14, 30 days)
  - Progress rings, hours achieved, daily streak
  - JSON export and import
  - Light, dark and automatic theme; mobile-first
- [ ] **v1.1 (next)**
  - Automated link check (GitHub Action) that reports broken source links
  - Printable weekly plan
  - Personal notes per module
- [ ] **Later**
  - Offline use as a PWA
  - English UI toggle
  - More diagrams for the Machine Learning and Career groups

---

## Page structure

| Route | Page | What is on it |
|---|---|---|
| `#peta` | Peta (home) | Metro map, next module, hours calculation, progress rings |
| `#grup-f`, `#grup-a`, `#grup-de`, `#grup-ml`, `#grup-ai`, `#grup-k` | Group pages | Weekly Gantt timeline, module cards, optional / later list |
| `#modul` | Semua modul | Search and filters across all modules |
| `#jadwal` | Jadwal | Settings (hours/week, ML share, career hours, Data Analyst on/off), lane Gantt, week-by-week plan |
| `#konsep` | Diagram konsep | All 13 concept diagrams |
| `#cheatsheet` | Cheat sheet | Python, pandas, SQL, Git, terminal, with copy buttons |
| `#glosarium` | Glosarium | English–Indonesian glossary with search |
| `#ulang` | Kartu ulang | Spaced-repetition review of due cards |
| `#progres` | Progres | Rings, streak heatmap, finished modules, export / import / reset |

The **module detail** opens as a side panel from anywhere (map station, card, Gantt bar, prerequisite chip). It closes with Esc or the close button, and keeps keyboard focus inside while open.

---

## Editing the curriculum

Open `index.html` and find `const CURRICULUM = {` at the top of the `<script>`. Everything between its braces is **strict JSON**: use double quotes, no comments, and no trailing commas.

### Add a module

1. Copy an existing module object inside `"modules": [ ... ]`.
2. Give it a new, unique `id` (for example `DE9`) and set `group` to an existing group id.
3. Place it in the array where it belongs. Do not move existing modules: the order is the curriculum order.
4. Set `col` (its position on the map line) and `prereq` (ids of modules that must be done first).
5. Fill in the content fields below, save, and reload the page.

If something is wrong (an unknown prerequisite, a missing diagram id, a quiz answer out of range), the **Progres** page shows a "Cek data kurikulum" warning.

### Module fields

| Field | Type | Meaning |
|---|---|---|
| `id` | string | Unique code shown everywhere, e.g. `"F4"` |
| `group` | string | Group id: `F`, `A`, `DE`, `ML`, `AI` or `K` |
| `title` / `short` | string | Full title / short label for the map |
| `icon` | string | One emoji shown on cards |
| `hours` | number | Estimated hours |
| `level` | string | One of `meta.levels` (`Pemula`, `Menengah`, `Lanjut`) |
| `col` | number | Position along the group's map line (0 = first) |
| `prereq` | string[] | Module ids that should be done first |
| `outcome` | string | What you will build (shown first) |
| `concepts` | string[] | `"term — short explanation"` (the part before ` — ` is shown bold) |
| `diagrams` | string[] | Diagram ids from `DIAGRAMS` (see below) |
| `source` | object[] | Main source(s): `{ "name": "...", "url": "..." }`. Several items are read as steps (→) |
| `sourceMode` | string | Optional. `"choice"` shows the sources as alternatives ("atau" = or) |
| `backup` | object \| null | At most one backup source |
| `project` | string | Mini project |
| `projectLink` | object | Optional link for the project (e.g. a dataset) |
| `passIf` | string[] | "Lulus jika" (pass if) criteria, shown as checkboxes |
| `quiz` | object[] | 3–5 items: `{ "q": question, "o": [options], "a": index of the right option (0-based), "e": explanation }` |
| `cards` | object[] | 5 items: `{ "q": front, "a": back }` |
| `later` | string[] | Optional / later topics (not part of the minimum path) |

Text fields support `` `code` `` in backticks.

### Links: never guess a URL

If you are not sure of an exact URL, write only the name and flag it:

```json
{ "name": "Buku “The Data Warehouse Toolkit” (Kimball & Ross)", "url": null, "cek": true }
```

`"cek": true` shows a small **"cek tautan"** (check the link) badge next to the source. All links open in a new tab.

### Group fields (`"groups": [ ... ]`)

| Field | Meaning |
|---|---|
| `id`, `num`, `name`, `tag`, `icon`, `summary` | Identity and intro text |
| `color` / `colorDark` | The group's one colour, for the light and dark themes |
| `zone` / `lane` | Map placement: which band (index in `meta.zones`) and which line inside it |
| `source`, `links`, `note` | Main source for the group, extra links, a short note |
| `optional` | Group-level "Opsional / Nanti" links |

### Settings (`"meta"`)

| Field | Meaning |
|---|---|
| `hoursPerWeek` | Default study hours per week (14) |
| `mlShare` | Default share of weekly hours for the parallel ML lane (0.25) |
| `careerHoursPerWeek` | Default extra career hours per week (1.5) |
| `corePath`, `parallelGroup`, `optionalGroup`, `careerGroup` | How the scheduler treats each group |
| `levels` | Allowed `level` values |
| `zones` | Map bands: `title`, `dir` (`"ltr"` or `"rtl"`), `offset` (columns to indent) |
| `pathLinks` | Dotted fast-path connectors between bands, e.g. `["F7", "DE0"]` |

### Diagrams, cheat sheets, glossary

- **Diagrams** are in `const DIAGRAMS = { ... }` right after the curriculum. Each has a title (`t`), the module it belongs to (`m`), size (`w`, `h`), a short intro, **alt text** (`alt`) and SVG markup (`body`). Ids: `etl-elt`, `star`, `docker`, `dag`, `batch-stream`, `join`, `window`, `split`, `fit`, `gd`, `rag`, `agent`, `mcp`.
- **Cheat sheets:** `CURRICULUM.cheatsheets`, each `{ "id", "name", "items": [{ "c": code, "d": description }] }`.
- **Glossary:** `CURRICULUM.glossary`, each `{ "term", "def", "g": group id }`.

---

## Data and privacy

- Progress is saved only in this browser, under the `localStorage` key `petaIlmuData.v1`.
- Use **Progres → Ekspor** to download or copy a JSON backup, and **Impor** to restore it on another device.
- No accounts, no tracking, no server.

## Accessibility

- Every page works with the keyboard: Tab through map stations, Enter or Space to open, Esc to close panels.
- Visible focus rings, 44 px touch targets, large body text (18 px), readable contrast in light and dark themes.
- Every diagram has alt text. Colour is never the only signal: status also uses icons and text.
- Animations are turned off when the system asks for reduced motion.

## Link check status

The Data Engineering Zoomcamp folders were checked against the repository on 21 Dec 2026. The 2027 cohort reorganised the course: Docker/Terraform, BigQuery, Spark and Kafka now live under `cohorts/2026/` in the same repository, and the module links point there. Other links go to official home pages and documentation. Click-test them once, and use `"cek": true` for any link you are unsure about.
