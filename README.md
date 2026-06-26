# Redrob Hackathon — Intelligent Candidate Discovery & Ranking System

**Track 1: Data & AI Challenge — INDIA.RUNS by Redrob AI × Hack2Skill**
**Participant:** Khushi | B.E. in AI & ML

---

## 🎯 Problem Statement
Rank the top 100 candidates from a pool of 100,000 for a Senior AI Engineer role at Redrob AI — going beyond keyword matching to understand true candidate fit.

---

## 🧠 Key Insight
The JD explicitly warns that the right answer is NOT finding candidates whose skills section contains the most AI keywords.

A candidate with "RAG" and "Pinecone" listed as skills who works as a Marketing Manager is NOT a fit. A candidate who built recommendation systems at a product company without those exact keywords MAY be a fit. This system is built around that insight.

---

## 🏗️ System Architecture

The pipeline has 5 stages:

**Stage 1 — Honeypot Detection**
Removes ~80 impossible profiles before scoring. Detects candidates claiming expert in 15+ skills simultaneously, advanced skills with 0 months duration, and 100% complete profiles with zero platform activity.

**Stage 2 — Hard Filters**
Removes clearly wrong candidates: wrong domain specialists (CV/robotics/speech), entire career at services companies (TCS/Infosys/Wipro etc.), and non-technical roles with insufficient ML skills.

**Stage 3 — Multi-Signal Scoring**

| Dimension | Weight | What it measures |
|-----------|--------|-----------------|
| Skills Match | 28% | Relevant skills × proficiency × duration |
| Career History | 25% | Production deployments, product companies |
| Experience Years | 15% | Peaks at 5-9 years per JD target |
| Behavioral Signals | 18% | Recency, response rate, notice period |
| Location | 8% | Pune/Noida/Hyd/Mumbai/Delhi preferred |
| Title Relevance | 6% | AI/ML titles boosted |

**Stage 4 — Services Company Penalty**
Proportional multiplier based on career time at services companies. All-services career gets 0.4x, mixed career gets 0.65-0.85x, product-only career gets 1.0x. Not a binary disqualifier.

**Stage 5 — Semantic Upgrade**
Uses sentence-transformers (all-MiniLM-L6-v2) to encode top 5000 candidates and compute cosine similarity against the JD text. Final score = 70% rule-based score + 30% semantic similarity. This catches hidden gem candidates who have the right experience but don't use exact JD keywords.

---

## 🪤 Honeypot Detection Strategy
The dataset contains ~80 honeypot candidates with impossible profiles. Our system detects them through profile consistency checks:
- Expert proficiency in more than 15 skills simultaneously
- Advanced or expert skills listed with 0 months of usage duration
- 100% profile completeness with zero views, zero connections, and 5+ years experience

Honeypots are excluded before scoring and never enter the ranking pipeline.

---

## 📊 Behavioral Signals Used

| Signal | Weight | Rationale |
|--------|--------|-----------|
| Last active date | 25% | Inactive 6+ months = effectively unavailable |
| Recruiter response rate | 20% | Low rate = hard to actually hire |
| Open to work flag | 15% | Direct availability signal |
| Interview completion rate | 10% | Reliability and commitment signal |
| Profile completeness | 10% | Platform engagement signal |
| GitHub activity score | 10% | JD values external validation and open source |
| Notice period | 10% | JD explicitly prefers sub-30 day notice |

---

## 🚀 How to Reproduce

**Step 1** — Open Untitled13.ipynb in Google Colab

**Step 2** — Run all cells in order:
- Cell 1: Downloads candidates.jsonl from Google Drive via gdown
- Cell 2: Loads all scoring functions and constants
- Cell 3: Scores all 100,000 candidates with multi-signal system
- Cell 4: Applies semantic upgrade using sentence-transformers
- Cell 5: Generates final submission CSV with reasoning
- Cell 6: Downloads team_khushi.csv

**Step 3** — Validate output:
Run validate_submission.py on the output CSV. Expected output: Submission is valid.

---

## ⚙️ Compute Constraints

| Constraint | Limit | Our System |
|------------|-------|------------|
| Runtime | 5 minutes | ~5 minutes total |
| Memory | 16 GB RAM | ~2 GB peak |
| Compute | CPU only | No GPU used |
| Network | Off during ranking | No external API calls |

---

## 🛠️ Tech Stack
- Python 3.12
- sentence-transformers with all-MiniLM-L6-v2 model
- gdown for dataset loading from Google Drive
- json, csv, datetime from standard library

---

## 📁 Repository Files

| File | Description |
|------|-------------|
| Untitled13.ipynb | Main ranking notebook — run this end to end |
| README.md | This documentation file |

---

## 💡 Key Design Decisions

**Why not pure keyword matching?**
The JD explicitly states this is the wrong approach and a trap built into the dataset. Our system scores career trajectory, production deployment history, and behavioral availability — not just skill keywords present in the profile.

**Why sentence-transformers?**
To catch hidden gem candidates who have the right experience but don't use the exact JD keywords. A candidate who built a search ranking system at a fintech startup should score high even without the word "BM25" in their profile.

**Why services company penalty instead of disqualifier?**
A binary disqualifier is too harsh. Someone who spent 2 of 8 years at TCS before moving to a product company is very different from someone with an entire career at Infosys. A proportional multiplier handles this more fairly and accurately.

**Why behavioral signals weighted at 18%?**
A perfect-on-paper candidate who hasn't logged in for 6 months and has a 5% recruiter response rate is, for hiring purposes, not actually available. The JD itself says to down-weight such candidates. Behavioral signals reflect real-world hiring reality, not just profile quality.

**Why 70/30 blend for semantic scoring?**
The rule-based system captures precise domain knowledge (exact skills, company types, experience ranges). The semantic model captures meaning and context. A 70/30 blend keeps the precision of rules while adding the nuance of semantic understanding.

---

## 📈 Results

Top 5 ranked candidates:
1. Lead AI Engineer @ Razorpay — 7 years, Information Retrieval + Learning to Rank + Elasticsearch
2. Senior ML Engineer @ Zomato — 7 years, Noida location, Deep Learning + Weaviate
3. Senior AI Engineer @ Apple — 6 years, FAISS + OpenSearch + Weaviate
4. Senior AI Engineer @ Netflix — 8 years, Learning to Rank + Weaviate + BM25
5. Senior Applied Scientist @ Meta — Fine-tuning LLMs + Qdrant + NLP
