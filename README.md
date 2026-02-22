# 🧬 eDNA Novel Taxa Detection System

**Fast, Scalable Environmental DNA Clustering & Novel Species Identification**

An AI-powered pipeline for detecting **novel microbial taxa** from environmental DNA (eDNA) sequences using:

* K-mer based feature extraction
* TF-IDF embeddings
* Cosine similarity
* DBSCAN clustering
* Automated novelty scoring

Designed for **hackathon-ready demos, research prototypes, and biodiversity analysis**.

---

## 🚀 Key Features

* ⚡ Fast CPU-based embedding (No GPU required)
* 🧠 K-mer + TF-IDF sequence vectorization
* 🔍 DBSCAN clustering with cosine distance
* 🧬 Automatic Novel Taxa Detection (Cluster = -1)
* 📊 Closest Known Species Matching
* 📈 JSON Report Generator
* 🖥 Streamlit Web App Interface

---

## 🧠 How the Pipeline Works

```text
DNA Sequences (CSV)
        ↓
K-mer Tokenization (k=6)
        ↓
TF-IDF Embedding
        ↓
Cosine Similarity Space
        ↓
DBSCAN Clustering
        ↓
Cluster -1 → Novel Taxa
        ↓
Closest Known Species Matching
        ↓
Structured JSON Report
```

---

## 🏗️ Core Components

### 1️⃣ Data Processing

File: 

* Loads CSV data
* Drops unnecessary columns
* Prepares sequence column

Required CSV format:

```csv
sequence,species
ATGCGT...,Escherichia coli
...
```

---

### 2️⃣ Feature Extraction (Fast Mode)

File: 

* Converts sequences into overlapping **6-mers**
* Applies TF-IDF vectorization
* Generates dense embeddings
* CPU-optimized (no DNABERT dependency)

This makes the pipeline fast enough for hackathons and real-time demos.

---

### 3️⃣ Clustering

File: 

* Algorithm: **DBSCAN**
* Metric: Cosine similarity
* `eps=0.3`
* `min_samples=5`

Cluster interpretation:

| Cluster ID | Meaning              |
| ---------- | -------------------- |
| >= 0       | Known grouped taxa   |
| -1         | Potential Novel Taxa |

---

### 4️⃣ Novel Taxa Detection Logic

File: 

For each sequence labeled as cluster -1:

* Computes cosine similarity to all known clusters
* Finds closest known species
* Calculates novelty confidence:

```text
Novelty Confidence = (1 - similarity) × 100
```

Outputs:

* Novel ID (e.g., NS025)
* Confidence %
* Similarity %
* Closest Known Species
* Sequence snippet

---

### 5️⃣ Full Pipeline Execution

File: 

Running the full model:

```bash
python json_generator.py
```

Generates:

```json
{
  "run_summary": {...},
  "novel_taxa_cards": [...],
  "known_clusters_summary": [...]
}
```

Example output:

* Total sequences: 1609
* Novel taxa detected: 46
* Execution time: ~54 seconds

---

### 6️⃣ CLI Demo Mode

File: 

Runs entire clustering pipeline in terminal:

```bash
python main.py
```

Displays:

* Total novel taxa
* Top novel species
* Confidence scores
* Closest species matches

---

### 7️⃣ Streamlit Web Application

File: 

Run the interactive UI:

```bash
streamlit run app.py
```

Features:

* CSV upload
* Live clustering
* Pie chart visualization
* Novel taxa cards
* Closest species matching
* Expandable sequence views

---

## 📦 Dependencies

File: 

Core libraries:

* numpy
* pandas
* scikit-learn
* matplotlib
* seaborn
* streamlit
* biopython
* torch (optional if extending)
* transformers (optional if extending)

---

## 📊 Example Results

From `pipeline_results.json` :

* Total sequences processed: **1609**
* Novel taxa detected: **46**
* Known taxa clustered: **1563**
* Average novelty confidence: ~80%

---

## ⚡ Why TF-IDF Instead of DNABERT?

✔ Faster
✔ CPU-compatible
✔ No GPU required
✔ Lightweight deployment
✔ Ideal for hackathons

DNABERT can be integrated later for research-grade precision.

---

## 🧬 Applications

* Environmental biodiversity studies
* Marine microbiome analysis
* Soil microbial ecosystem analysis
* Antimicrobial resistance tracking
* Hackathon bioinformatics demos
* Rapid pathogen anomaly detection

---

## 🏆 What This Project Demonstrates

* Applied Bioinformatics
* Sequence Feature Engineering
* Unsupervised Learning
* Clustering in High-Dimensional Space
* Novelty Detection
* Research-style JSON reporting
* Scalable, deployable ML pipelines

---

## 👨‍💻 Author

**Prateek Pathak**
AI/ML Engineer
