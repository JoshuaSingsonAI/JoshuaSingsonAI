# Hi there, I'm Joshua Jade Singson 👋
### Technical Operations Specialist | BS in Computer Science (PUP Manila)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/joshuasingsonai)
[![Portfolio](https://img.shields.io/badge/Notion_Portfolio-000000?style=for-the-badge&logo=notion&logoColor=white)](https://notion.so/joshuasingson-ops)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:JJSingson@gmail.com)

---

### 💼 What I Do
I bridge the gap between **software systems, data integrity, and front-line business operations**:
- 🐍 **Data & Automation:** Building Python & RegEx ETL scripts to validate, clean, and normalize multi-thousand SKU product catalogs (cutting manual auditing time by 50%+).
- 🧠 **Machine Learning & NLP:** Author of **BicolaNER**, a low-resource Named Entity Recognition pipeline for Central Bikol utilizing HuggingFace transformers, Prodigy annotation, and Flask.
- ⚙️ **Systems & CRM Ops:** Orchestrating workflows across GoHighLevel, HubSpot, Zendesk, Asana, and Make.com.
- 🤝 **Client Operations:** Sales-trained retention specialist with an **85% save rate** on at-risk accounts and **95% CSAT** across 9 U.S. partner brands.

---

### 🛠️ Languages & Tech Stack
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Flask](https://img.shields.io/badge/flask-%23000.svg?style=for-the-badge&logo=flask&logoColor=white)
![HuggingFace](https://img.shields.io/badge/%F0%9F%A4%97-Hugging%20Face-orange?style=for-the-badge)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)
![Markdown](https://img.shields.io/badge/markdown-%23000000.svg?style=for-the-badge&logo=markdown&logoColor=white)

---

### 📌 Featured Projects
| Project | Description | Stack | License | Release |
| :--- | :--- | :--- | :--- | :--- |
| **[bicola-ner](https://github.com/JoshuaSingsonAI/bicola-ner)** | Named Entity Recognition dataset, annotation guidelines, and transfer-learning pipelines for Central Bikol. | Python, spaCy, calamanCy, HuggingFace | [MIT](https://github.com/JoshuaSingsonAI/bicola-ner/blob/main/LICENSE) | [`v1.0.0`](https://github.com/JoshuaSingsonAI/bicola-ner/releases/tag/v1.0.0) |
| **[scrapeforge](https://github.com/JoshuaSingsonAI/scrapeforge)** | E-commerce scraper with a visual Chrome Extension selector, Streamlit UI, and local Ollama AI enrichment. | Python, Scrapling, Typer, Streamlit, Ollama | [MIT](https://github.com/JoshuaSingsonAI/scrapeforge/blob/main/LICENSE) | [`v1.0.0`](https://github.com/JoshuaSingsonAI/scrapeforge/releases/tag/v1.0.0) |
| **[pdf-diagram-extractor](https://github.com/JoshuaSingsonAI/pdf-diagram-extractor)** | CLI pipeline that downloads PDFs from a CSV, extracts embedded diagrams via Poppler, and upscales to 1440p PNGs. | Python, Poppler, ImageMagick | [MIT](https://github.com/JoshuaSingsonAI/pdf-diagram-extractor/blob/main/LICENSE) | [`v1.0.0`](https://github.com/JoshuaSingsonAI/pdf-diagram-extractor/releases/tag/v1.0.0) |
| **[ecommerce-catalog-validator](https://github.com/JoshuaSingsonAI/ecommerce-catalog-validator)** | Automated Python ETL script that ingests, normalizes, and validates multi-vendor product catalogs with error reporting. | Python, RegEx, CSV/ETL | [MIT](https://github.com/JoshuaSingsonAI/ecommerce-catalog-validator/blob/main/LICENSE) | [Releases](https://github.com/JoshuaSingsonAI/ecommerce-catalog-validator/releases) |

---

### 🔬 Research Highlight: Central Bikol NLP
**[BicolaNER (`bicola-ner`)](https://github.com/JoshuaSingsonAI/bicola-ner)** is my BS Computer Science thesis project advancing Named Entity Recognition (NER) for **Central Bikol**, a low-resource Austronesian language spoken in the Bicol Region of the Philippines.

- **Cross-Lingual Transfer Learning:** Adapts **spaCy (v3.x)** and **calamanCy** (pre-trained Tagalog vector/transformer pipelines) with custom Central Bikol tokenization rules to overcome low-resource data scarcity.
- **Annotated Corpus (`nerCombined.jsonl`):** 221 sentences (6,185 tokens) and **372 entity spans** across **`ORG`** (135), **`PER`** (134), and **`LOC`** (103) in Prodigy/spaCy-compatible JSONL format.
- **Reproducible Tooling:** Includes a [HuggingFace `datasets` loader](https://github.com/JoshuaSingsonAI/bicola-ner/blob/main/loaders/hf_dataset.py), [dataset statistics CLI](https://github.com/JoshuaSingsonAI/bicola-ner/blob/main/scripts/dataset_stats.py), [`calamanCy.ipynb`](https://github.com/JoshuaSingsonAI/bicola-ner/blob/main/calamanCy.ipynb) training notebook, and [annotation guidelines](https://github.com/JoshuaSingsonAI/bicola-ner/tree/main/Guide).

---

### 🔄 CI Status
[![bicola-ner CI](https://img.shields.io/github/actions/workflow/status/JoshuaSingsonAI/bicola-ner/validate-dataset.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=bicola-ner)](https://github.com/JoshuaSingsonAI/bicola-ner/actions/workflows/validate-dataset.yml)
[![scrapeforge CI](https://img.shields.io/github/actions/workflow/status/JoshuaSingsonAI/scrapeforge/ci.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=scrapeforge)](https://github.com/JoshuaSingsonAI/scrapeforge/actions/workflows/ci.yml)
[![pdf-diagram-extractor CI](https://img.shields.io/github/actions/workflow/status/JoshuaSingsonAI/pdf-diagram-extractor/ci.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=pdf-diagram-extractor)](https://github.com/JoshuaSingsonAI/pdf-diagram-extractor/actions)
[![ecommerce-catalog-validator CI](https://img.shields.io/github/actions/workflow/status/JoshuaSingsonAI/ecommerce-catalog-validator/ci.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=ecommerce-catalog-validator)](https://github.com/JoshuaSingsonAI/ecommerce-catalog-validator/actions)

