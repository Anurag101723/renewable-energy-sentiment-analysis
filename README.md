# ⚡ Renewable Energy Sentiment Analysis — Germany 2024

> Correlating Germany's solar and wind energy production with Reddit public sentiment using NLP — uncovering how people *feel* about the Energiewende.

![Python](https://img.shields.io/badge/Python-3.12-blue?style=flat&logo=python&logoColor=white)
![VADER](https://img.shields.io/badge/VADER-Sentiment-purple?style=flat)
![PRAW](https://img.shields.io/badge/PRAW-Reddit_API-orange?style=flat)
![Status](https://img.shields.io/badge/Status-Complete-green?style=flat)

---

## 📌 Overview

Germany's **Energiewende** is one of the world's most ambitious energy transitions — targeting 80% renewable power by 2030. But technical progress alone doesn't tell the full story. **Public sentiment** — what people post on Reddit, discuss in forums — is the social fuel behind adoption.

This project combines **structured production data** (Bundesnetzagentur 2024) with **unstructured Reddit sentiment** to investigate the relationship between renewable energy output and public perception.

Built as part of the M.Sc. Big Data & Business Analytics program at **FOM University of Applied Sciences, Essen**.

---

## 🎯 Key Results

| Analysis | Finding |
|---|---|
| Solar vs Sentiment Correlation | **r = 0.58** (moderate positive) |
| Wind vs Sentiment Correlation | **r = 0.29** (weak positive) |
| Linear Regression R² | **0.94** |
| RF Sentiment Classification | **84% accuracy** |
| Sentiment Lag | Responds **2–3 days** after production milestones |

---

## 📊 Datasets

### 1. Energy Production Data
- **Source:** Bundesnetzagentur (German Federal Network Agency)
- **Period:** 2024 (daily resolution)
- **Features:** `solar_MWh`, `wind_onshore_MWh`, `wind_offshore_MWh`, `hydro_MWh`, `load_MWh`, `total_renewable_MWh`
- **File:** `BDAP_2024_ENERGY_GERMANY.xlsx`

### 2. Reddit Sentiment Data
- **Source:** Scraped via PRAW from energy-related subreddits
- **Keywords:** solar, wind, renewables, subsidies, Energiewende
- **Period:** 2024
- **Processed with:** VADER + TextBlob

---

## 🛠️ Tech Stack

- **Language:** Python 3.12
- **Sentiment Analysis:** VADER (primary), TextBlob (validation)
- **Reddit Scraping:** PRAW, PSAW
- **ML Models:** Linear Regression, Random Forest, Gradient Boosting
- **Data Processing:** Pandas, NumPy
- **Visualisation:** Matplotlib, Seaborn
- **Environment:** Jupyter Notebook

---

## 🔍 Methodology

```
Bundesnetzagentur Data          Reddit Posts (PRAW)
(Solar, Wind, Hydro MWh)        (keywords: solar, wind, Energiewende)
         ↓                                ↓
    Data Cleaning              Tokenisation + Stop Word Removal
    & Normalisation                        ↓
         ↓                      VADER Sentiment Scoring
         └──────────┬───────────────────┘
                    ↓
         Monthly Alignment & Merging
                    ↓
         Correlation Analysis (Pearson r)
                    ↓
         Lag Analysis (±1 to 7 days)
                    ↓
         Event-Based Sentiment Shifts
                    ↓
         ML Models (Regression + Classification)
```

---

## 🔑 Key Findings

- **Solar sentiment is strongly positive** — people celebrate rooftop PV, energy independence, record outputs
- **Wind sentiment is polarised** — enthusiasm for offshore records but opposition to siting, noise, landscape impact
- **Sentiment responds within 2–3 days** of major production milestones or policy announcements
- **July 2024** saw the highest sentiment spike — record solar output + new rooftop PV subsidy launched simultaneously
- **April 2024** dip — Lower Saxony wind farm protests dominated online discourse despite above-average wind output
- Administrative variables (insurance type equivalent: policy announcements) often outweigh raw production numbers in driving sentiment

---

## 📁 Repository Structure

```
renewable-energy-sentiment-analysis/
│
├── Big_data_analysis_project.ipynb        # Main analysis notebook
├── BDAP_2024_ENERGY_GERMANY.xlsx          # Energy production dataset
├── Big_data_analysis_project_ppt.pdf      # Project presentation
├── README.md                              # Project documentation
```

---

## 🚀 How to Run

1. Clone the repository
```bash
git clone https://github.com/Anurag101723/renewable-energy-sentiment-analysis.git
cd renewable-energy-sentiment-analysis
```

2. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn praw vaderSentiment textblob scikit-learn
```

3. Open the notebook
```bash
jupyter notebook Big_data_analysis_project.ipynb
```

> **Note:** To re-scrape Reddit data you will need your own PRAW API credentials. The pre-processed sentiment dataset is included in the repo.

---

## 👤 Author

**Anurag Rathore**  
M.Sc. Big Data & Business Analytics — FOM University of Applied Sciences  
📧 anuragakrathore@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/anurag1017) · [Portfolio](https://Anurag101723.github.io)
