# Senior Living Content Intelligence System

A lightweight NLP & Machine Learning pipeline for automated analysis of blog article collections stored as Markdown files.

Designed to surface topic clusters, strategic keywords, and key entity mentions from raw Markdown content — with minimal configuration and a single notebook run.

Instead of analyzing a single source, the pipeline **samples articles from every blog subfolder** to ensure maximum topic variety and cross-publisher insight.

---

## Purpose

Content teams produce hundreds of blog articles across multiple publishers. This notebook answers three core intelligence questions:

- **What topics are being covered?** — Unsupervised topic discovery via BERTopic
- **What keywords dominate each topic?** — Top n-gram extraction per cluster
- **Which brands, organizations, and locations are most mentioned?** — Named Entity Recognition (NER) across the full corpus

---

## How It Works

```
corpus/
├── source-blog-a/     → sample 3 random articles
├── source-blog-b/     → sample 3 random articles
├── source-blog-c/     → sample 3 random articles
├── ...                → sample 3 random articles
└── (N subfolders)
              ↓
  N × 3 articles — varied, multi-publisher dataset
              ↓
  BERTopic → topic clusters + keywords
  spaCy NER → named entities per article
              ↓
  6 interactive visualizations + summary table
```

---

## Tech Stack

| Component | Technology |
|---|---|
| Text Embedding | `sentence-transformers` — `all-MiniLM-L6-v2` |
| Topic Modeling | `BERTopic` with auto HDBSCAN clustering |
| NLP / NER | `spaCy` — `en_core_web_sm` |
| Visualization | `Plotly` (interactive charts) |
| Runtime | Google Colab (CPU sufficient, GPU optional) |
| Data Source | Google Drive |

---

## How to Use

### 1. Open in Google Colab

Upload or open `Senior_Living_NLP_ML.ipynb` in [Google Colab](https://colab.research.google.com/).

### 2. Configure (Cell 2)

Update `DRIVE_PATH` to point to your root corpus folder on Google Drive:

```python
DRIVE_PATH = '/content/drive/MyDrive/your-corpus-folder'
```

| Variable | Default | Description |
|---|---|---|
| `DRIVE_PATH` | *(set your path)* | Path to the root folder containing all blog subfolders |
| `FILES_PER_FOLDER` | `3` | Number of random articles to sample from each subfolder |
| `MIN_TOPIC_SIZE` | `5` | Min articles per topic cluster (lower = more granular) |
| `RANDOM_SEED` | `42` | Controls which articles are sampled (change to explore different samples) |

### 3. Run Cells in Order

| Cell | Purpose | Est. Runtime |
|---|---|---|
| **Cell 1** | Install dependencies & mount Google Drive | ~1–2 min *(once only)* |
| **Cell 2** | Load & sample corpus from all subfolders | ~5 sec |
| **Cell 3** | Compute embeddings + fit BERTopic | ~2–5 min |
| **Cell 4** | Named Entity Recognition (spaCy) | ~1–3 min |
| **Cell 5** | All visualizations & summary table | ~10–30 sec |

> **Tip:** Cells share the same runtime session. To tweak visualizations, re-run **Cell 5 only** without repeating the heavy processing in Cells 3–4.

---

## Outputs (Cell 5)

| # | Visualization | Description |
|---|---|---|
| 1 | 📍 **Document Map** | 2D scatter — every article as a colored dot, grouped by topic |
| 2 | 🫧 **Inter-Topic Distance Map** | Bubble chart showing topic relationships and relative size |
| 3 | 📈 **Topic Keywords Barchart** | Top keywords per discovered topic |
| 4 | 🍩 **Category Donut Chart** | Article distribution by category across all publishers |
| 5 | 🗺️ **Entity Treemap** | Top 20 mentioned entities — size represents frequency |
| 6 | 🏢 **Entity Bar Chart** | Top 10 entities as a horizontal bar chart |
| 7 | 📋 **Summary Table** | Per-article: title, publisher, topic keywords, top entities |

---

## Input Format

Markdown files with optional YAML frontmatter:

```markdown
---
title: Article Title
publisher: Publisher Name
category: Health
publish_date: 2024-01-15
---
Article body content goes here...
```

Files without frontmatter are also supported — the filename is used as the title and the folder name as the publisher.

---

## Expected Output Size

```
Example: 25 subfolders × 3 files = ~75 articles
```

Increase `FILES_PER_FOLDER` for larger datasets and richer topic discovery.

---

## Expected Runtime

| Articles | Estimated Duration |
|---|---|
| < 100 | ~3–5 minutes |
| 100–300 | ~7–12 minutes |
| 300–500 | ~12–20 minutes |

> Runtime is dominated by sentence embedding (Cell 3) and NER (Cell 4). GPU in Colab accelerates embedding significantly.

---

## License

MIT License

---

## Screenshots

### 📍 Article Cluster Map
*Every article plotted as a 2D point — colored by topic cluster*

![Article Cluster Map](img/article_cluster.png)

---

### 📈 Topic Keywords & Article Distribution

| Top Keywords per Topic | Article Distribution by Category |
|:---:|:---:|
| ![Top Keywords](img/top_keywords.png) | ![Article Distribution](img/article_distribution.png) |

---

### 🏢 Top Entities

| Barchart | Top Entities Summary |
|:---:|:---:|
| ![Barchart](img/barchart.png) | ![Top Entities](img/top_entities.png) |

---

### 📋 Summary Table
*Per-article breakdown: title, publisher, topic keywords, and top named entities*

![Summary Table](img/summary_table.png)
