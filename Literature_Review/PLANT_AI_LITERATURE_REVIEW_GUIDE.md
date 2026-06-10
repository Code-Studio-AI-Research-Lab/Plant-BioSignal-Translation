# 🌱 Onboarding Guide: Literature Review & Research Matrix for Plant Bio-Signal Translation

Welcome to the **Code Studio AI Research Lab**. This guide outlines the mandatory workflow, literature logging standards, and Git guidelines for all team members working on our project: **"Plant Neurobiology & Bio-Signal Translation: Building a Plant-to-Human Translation Model"**.

---

## 🔍 1. Where to Find Elite Research Papers
This is a highly cutting-edge, interdisciplinary field combining Plant Electrophysiology, Advanced Signal Processing, and Deep Learning (AI4Science). Do not rely on generic tech blogs; search exclusively on:
* **Google Scholar:** [scholar.google.com](https://scholar.google.com/) (Filter: *Since 2024/2025* to catch the latest transformer breakthroughs applied to biological time-series data).
* **Top AI & Signal Processing Venues:** **NeurIPS** (specifically *AI for Science* workshops), **ICASSP** (IEEE International Conference on Acoustics, Speech and Signal Processing), and **IEEE Transactions on Biomedical Engineering**.
* **High-Impact Plant Science Journals:** *Frontiers in Plant Science*, *Plant, Cell & Environment*, and *Journal of Experimental Botany* (to understand the biological ground-truth of electrical signals).

---

## 🛠️ 2. Advanced Search Queries & Operators
To filter out basic botany papers and focus strictly on machine learning-driven signal translation, use these specific **Boolean Operators** (`AND`, `OR`, `""`):
* **Core Translation Query:** `"Plant electrophysiology" AND "Deep learning" AND "Time-series"`
* **Waveform Classification Query:** `"Action potentials" AND "Plants" AND ("Classification" OR "Transformers")`
* **Biosensor & Stress Query:** `"Biosensors" AND "Plant communication" AND "Machine learning"`

---

## 📖 3. How to Read & Critically Evaluate a Paper
Plant signaling data is incredibly noisy and delicate. Follow the **Three-Pass Method** and focus heavily on these three aspects during your reading:
1.  **Sensor & Noise Management:** Plants generate ultra-low voltages (micro-volts $\mu\text{V}$ to milli-volts $\text{mV}$). Look closely at how the authors eliminated environmental electromagnetic noise or baseline wander. *This is our biggest engineering challenge.*
2.  **Ground-Truth Labeling:** How did the researchers prove that a specific electrical waveform signature actually corresponded to a specific stress (e.g., how did they label a "pest attack wave" vs a "drought wave")?
3.  **The Architecture Limitation (Our Gap):** Check if they used primitive models like basic LSTMs. *Our research gap is utilizing advanced Time-Series Transformers with Cross-Domain Adaptation to translate these continuous signals directly into human-readable sentences.*

---

## 📊 4. Maintaining the Central Research Matrix Table
Every paper you read must be documented immediately in `Literature_Review/Research_Matrix.md`. This table ensures our collective lab tracks technical gaps instantly and avoids duplication.

### The Matrix Format:
| Citation & Venue | Plant Species & Target Stress | Hardware / Sensor Setup | Machine Learning Model Used | Key Performance Metrics | Found Limitations & Gaps (Our Opportunity) | Reviewer Name |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| *e.g., Fromm et al., 2024 (ICASSP)* | Tomato Plants (Drought Stress) | Extracellular surface electrodes; 1kHz sampling. | 1D-ResNet for binary classification. | F1-Score: 0.82, Accuracy: 81.5% | Evaluated only under highly controlled lab conditions; the model fails completely under field noise and cannot generate natural language alerts. | Rahim |
| **[Your Entry]** | | | | | | Your Name |

### How to add your entry:
1. Open `Literature_Review/Research_Matrix.md` in your text/code editor.
2. Scroll to the bottom of the table and add a new row using pipe (`|`) boundaries.
3. Keep details highly technical, focus on the signal frequency/architecture, and write strictly in English.

---

## ✍️ 5. Writing the Literature Review Snippet (For LaTeX)
For every entry in the table, write a highly structured 4-sentence summary in your documentation:
1.  **Sentence 1 (The Focus):** State the venue, author, and core objective. *(e.g., "In NeurIPS AI4Science 2024, Al-Haj et al. explored deep learning frameworks to classify plant electrophysiological responses." )*
2.  **Sentence 2 (The Model Architecture):** Detail the signal capture and model mechanism. *(e.g., "They utilized a custom 1D-Convolutional network paired with Wavelet Transforms to process micro-voltage spikes from Arabidoposis leaves under thermal shock." )*
3.  **Sentence 3 (The Victory):** State the quantitative results. *(e.g., "Their pipeline achieved an F1-score of 0.89 in discriminating heat-induced action potentials from background drift." )*
4.  **Sentence 4 (The Core Flaw):** Highlight the limitation that our project will solve. *(e.g., "However, their method relies on expensive multi-channel laboratory equipment and lacks the generative capabilities needed to map these outputs into structured text notifications for edge-IoT devices." )*

---

## 📂 6. GitHub Directory Structure & Collaborative Git Rules
To avoid disastrous merge conflicts and keep our biological time-series datasets clean, adhere strictly to these rules:

### Folder Structure Inside Repository:
```text
Plant-BioSignal-Translation/
└── Literature_Review/
    ├── PDFs/                 # Store downloaded paper PDFs here
    │   └── Format: FirstAuthor_Year.pdf (e.g., Fromm_2024.pdf)
    ├── BibTeX/               # Raw BibTeX snippets for LaTeX citations
    │   └── citations.bib     # Open and append your BibTeX blocks here
    └── Research_Matrix.md    # The central markdown table file
