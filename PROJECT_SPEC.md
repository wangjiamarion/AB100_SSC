# Project Specification: SSC Seismic Gap Analysis System

**Version**: 1.0
**Date**: 2025-10-23
**Project**: NLP-Assisted Policy Coverage & Maturity Assessment
**Client**: California Seismic Safety Commission (SSC)

---

## 1. Executive Summary

### 1.1 Purpose
Build an automated system to analyze reports from 9 California state agencies (A–I) and identify gaps in seismic safety programs, enabling the SSC to produce evidence-based annual reports to the Governor and Legislature.

### 1.2 Scope
**MVP Pilot**: Process 3–5 agency reports (starting with Caltrans) to validate the approach and produce:
- Structured evidence cards (JSON/CSV)
- Coverage heatmap (agencies × activities)
- Gap analysis report with citations
- Topic clustering analysis

### 1.3 Key Requirements
- **100% open-source stack** (no licensing costs)
- **Offline-capable** (can run on laptop, no cloud dependencies)
- **Auditable** (every output must link to source PDF page/sentence)
- **Repeatable** (deterministic results, version-controlled configs)
- **Scalable** (pilot → 9 agencies → ongoing quarterly updates)

### 1.4 Success Criteria
- Successfully extract KPIs from sample PDFs with >85% accuracy (human-validated)
- Generate coverage matrix showing agency-activity gaps
- Produce report with clickable citations to source PDFs
- Complete pilot processing in <2 hours runtime on standard laptop

---

## 2. System Architecture

### 2.1 Component Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                     Input Layer                                  │
│  Raw PDFs from agencies (A-I)                                    │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│              10_parse_pdf.py                                     │
│  Extract text, tables, metadata → interim_text/*.jsonl          │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│         20_preprocess_sections.py                                │
│  Split into paragraphs, detect headings → processed/*.jsonl     │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│          30_extract_info.py                                      │
│  NER, KPI extraction (numbers, $, dates, agencies)              │
│  → paragraph_features.parquet                                   │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│         40_taxonomy_tagging.py                                   │
│  Classify paragraphs to taxonomy → tagged.parquet               │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│           50_gap_scoring.py                                      │
│  Aggregate to evidence cards, compute maturity scores           │
│  → evidence_cards.csv, coverage_matrix.csv, maturity_matrix.csv │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│         60_analysis_topics.py                                    │
│  Topic clustering (NMF) → topics.csv                            │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│           70_visualize.py                                        │
│  Generate heatmaps, bar charts, network graphs → figures/*.png  │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│          80_build_report.py                                      │
│  Generate Markdown summary with citations → pilot_summary.md    │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Output Layer                                  │
│  CSV files, PNG charts, Markdown report (ready for SSC)         │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 Data Flow

```
PDFs → Text (JSONL) → Paragraphs (JSONL) → Features (Parquet)
→ Tagged (Parquet) → Evidence Cards (CSV) → Report (MD + PNG)
```

### 2.3 Technology Stack

| Component | Technology | Version | License |
|-----------|-----------|---------|---------|
| PDF parsing | pdfplumber | 0.11+ | MIT |
| PDF reading | pypdf | 3.17+ | BSD |
| OCR (optional) | pytesseract + Tesseract | 0.3+ / 5.0+ | Apache / Apache |
| Table extraction | camelot-py | 0.11+ | MIT |
| Data wrangling | pandas | 2.0+ | BSD |
| Numerical | numpy | 1.24+ | BSD |
| Regex | regex | 2023+ | Apache |
| Date parsing | dateparser | 1.1+ | BSD |
| Unit extraction | quantulum3 | 0.8+ | MIT |
| NER | spaCy | 3.7+ | MIT |
| Embeddings | sentence-transformers | 2.2+ | Apache |
| ML/clustering | scikit-learn | 1.3+ | BSD |
| Graphs | networkx | 3.1+ | BSD |
| Plotting | matplotlib | 3.7+ | PSF |
| LLM (optional) | transformers | 4.35+ | Apache |

---

## 3. Data Models & Schemas

### 3.1 Configuration Schema

**File**: `config/taxonomy.json`

```json
{
  "domains": ["Mitigation", "Preparedness", "Response", "Recovery"],
  "sectors": [
    "Transportation",
    "Hospitals",
    "Dams",
    "Water/Energy",
    "Universities",
    "Insurance"
  ],
  "hazards": [
    "ground_shaking",
    "fault_rupture",
    "liquefaction",
    "landslide",
    "tsunamis",
    "fire_following",
    "lifeline_disruption"
  ],
  "activity_types": [
    "Risk assessment",
    "Standards/codes",
    "Retrofit programs",
    "Monitoring/EEW",
    "Funding & incentives",
    "Training",
    "Data/publications",
    "Coordination"
  ],
  "agencies": [
    {"code": "CGS", "name": "California Geological Survey"},
    {"code": "CEA", "name": "California Earthquake Authority"},
    {"code": "HCAI", "name": "Office of Statewide Health Planning and Development"},
    {"code": "Caltrans", "name": "Department of Transportation"},
    {"code": "DSOD", "name": "Division of Safety of Dams"},
    {"code": "CPUC", "name": "Public Utilities Commission"},
    {"code": "CEC", "name": "California Energy Commission"},
    {"code": "UC", "name": "University of California"},
    {"code": "CSU", "name": "California State University"}
  ]
}
```

**File**: `config/gap_rules.json`

```json
{
  "maturity_scoring": {
    "0": "No evidence found",
    "1": "Intent only (mentions activity, no KPIs/metrics)",
    "2": "Program defined with at least one KPI or funding amount",
    "3": "Program with KPIs and time-bound target"
  },
  "gap_thresholds": {
    "coverage_gap": "score == 0",
    "maturity_gap": "score <= 1 OR (no_kpi AND no_funding) OR last_update_months > 24",
    "coordination_gap": "has_dependencies AND partner_count == 0",
    "outcome_gap": "has_kpi_mention AND (kpi_value_missing OR kpi_target_missing)"
  }
}
```

### 3.2 Intermediate Data Schemas

#### 3.2.1 Extracted Text (interim_text/*.jsonl)

**Format**: JSONL (one JSON object per line)

```json
{
  "source": "AB100_Caltrans_2024-07-31.pdf",
  "page": 5,
  "text": "Caltrans has invested over $12.2 billion in seismic retrofits..."
}
```

**Fields**:
- `source` (string): Filename of source PDF
- `page` (integer): Page number (1-indexed)
- `text` (string): Extracted text content

#### 3.2.2 Preprocessed Paragraphs (processed/*_paragraphs.jsonl)

```json
{
  "source": "AB100_Caltrans_2024-07-31.pdf",
  "page": 5,
  "section": "State Highway System Seismic Retrofits",
  "paragraph": "Caltrans has invested over $12.2 billion in seismic retrofits..."
}
```

**Fields**:
- `source` (string): Filename of source PDF
- `page` (integer): Page number
- `section` (string): Detected section heading
- `paragraph` (string): Individual paragraph text

#### 3.2.3 Extracted Features (paragraph_features.parquet)

```json
{
  "source": "AB100_Caltrans_2024-07-31.pdf",
  "page": 5,
  "section": "State Highway System Seismic Retrofits",
  "paragraph": "Caltrans has invested over $12.2 billion...",
  "money": [["12.2", "billion"]],
  "percent": ["70"],
  "of_total": [["2279", "13214"]],
  "targets_year": [2028],
  "as_of": ["2024-07-31"],
  "agencies_found": ["Caltrans", "USGS", "CGS"]
}
```

**Fields**:
- All fields from preprocessed paragraphs, plus:
- `money` (array of [amount, unit] tuples): Dollar amounts found
- `percent` (array of strings): Percentage values
- `of_total` (array of [numerator, denominator] tuples): "X of Y" patterns
- `targets_year` (array of integers): Years mentioned in targets
- `as_of` (array of ISO date strings): Dates found
- `agencies_found` (array of strings): Agency names/codes detected

#### 3.2.4 Tagged Paragraphs (tagged.parquet)

Same as paragraph_features.parquet, plus:

```json
{
  "activity_tag": "Retrofit programs",
  "activity_conf": 0.87,
  "domain_tag": "Mitigation",
  "sector_tag": "Transportation"
}
```

**Fields**:
- `activity_tag` (string): Classified activity type
- `activity_conf` (float 0-1): Confidence score
- `domain_tag` (string): Classified domain
- `sector_tag` (string): Classified sector

### 3.3 Output Data Schemas

#### 3.3.1 Evidence Cards (evidence_cards.csv)

**Format**: CSV with headers

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| source_id | string | Unique document identifier | AB100_Caltrans_2024-07-31 |
| agency | string | Agency code or name | Caltrans |
| program_name | string | Extracted program name | State Highway System Seismic Retrofits |
| domain | string | Policy domain | Mitigation |
| sector | string | Sector category | Transportation |
| hazards | JSON array | Relevant hazards | ["ground_shaking","fault_rupture"] |
| activity_types | JSON array | Activity classifications | ["Retrofit programs","Standards/codes"] |
| statutes_refs | JSON array | Legal references found | ["Gov Code 8589.75"] |
| kpis | JSON array | Key performance indicators | [{"name":"...","value":...}] |
| funding | JSON object | Funding information | {"source":"...","amount":"..."} |
| partners | JSON array | Partner agencies | ["USGS","CGS","PEER"] |
| update_cadence | string | Update frequency | Annual |
| last_update_found | ISO date | Most recent update date | 2024-07-31 |
| evidence_quotes | JSON array | Supporting quotes | ["Quote 1","Quote 2"] |
| confidence | float | Confidence score 0-1 | 0.86 |

**KPI Schema** (within kpis field):
```json
{
  "name": "State bridges retrofitted/replaced",
  "value": 2279,
  "denominator": 13214,
  "unit": "count",
  "as_of": "2024-07-31",
  "target": 9000,
  "target_year": 2028,
  "page": 5
}
```

#### 3.3.2 Coverage Matrix (coverage_matrix.csv)

**Format**: CSV, rows = sources, columns = activity types, values = 0 or 1

```csv
source,Risk assessment,Standards/codes,Retrofit programs,Monitoring/EEW,...
AB100_Caltrans_2024-07-31,1,1,1,0,...
DSOD_Report_2024,1,1,0,1,...
```

#### 3.3.3 Maturity Matrix (maturity_matrix.csv)

**Format**: CSV, rows = sources, columns = activity types, values = 0–3

```csv
source,Risk assessment,Standards/codes,Retrofit programs,Monitoring/EEW,...
AB100_Caltrans_2024-07-31,2,3,3,0,...
DSOD_Report_2024,3,2,1,2,...
```

#### 3.3.4 Topics (topics.csv)

```csv
topic,top_terms,doc_count
0,"retrofit bridge seismic vulnerable design criteria",45
1,"earthquake early warning EEW sensor network",32
2,"funding SHOPP allocation budget federal state",28
```

**Fields**:
- `topic` (integer): Topic ID (0-indexed)
- `top_terms` (string): Space-separated top terms
- `doc_count` (integer): Number of paragraphs assigned to topic

---

## 4. Component Specifications

### 4.1 Module: 10_parse_pdf.py

**Purpose**: Extract text and metadata from PDF files

**Inputs**:
- Directory: `data/raw_pdfs/*.pdf`

**Outputs**:
- Directory: `data/interim_text/*.jsonl`
- One JSONL file per input PDF

**Algorithm**:
1. Iterate through all PDFs in `raw_pdfs/`
2. For each PDF:
   - Open with pdfplumber
   - For each page:
     - Extract text using `page.extract_text()`
     - If text is empty, flag for OCR (optional)
   - Write records to JSONL (one line per page)

**Error Handling**:
- Skip corrupted PDFs, log error
- Handle password-protected PDFs (log and skip)
- If pdfplumber fails, fall back to pypdf

**Configuration**:
- None required (hardcoded paths)

**Testing**:
- Unit test: Parse sample 3-page PDF, verify 3 records output
- Integration test: Process Caltrans PDF, verify page count matches

**Performance**:
- Target: Process 100-page PDF in <30 seconds

**Code Template**:
```python
import pdfplumber
import json
import pathlib
from typing import List, Dict

RAW = pathlib.Path("data/raw_pdfs")
OUT = pathlib.Path("data/interim_text")
OUT.mkdir(parents=True, exist_ok=True)

def extract_text(pdf_path: pathlib.Path) -> List[Dict]:
    """Extract text from PDF page by page.

    Args:
        pdf_path: Path to PDF file

    Returns:
        List of dicts with keys: source, page, text
    """
    records = []
    with pdfplumber.open(pdf_path) as pdf:
        for i, page in enumerate(pdf.pages, start=1):
            text = page.extract_text() or ""
            records.append({
                "source": pdf_path.name,
                "page": i,
                "text": text.strip()
            })
    return records

def main():
    for pdf in RAW.glob("*.pdf"):
        print(f"Processing {pdf.name}...")
        try:
            recs = extract_text(pdf)
            out = OUT / f"{pdf.stem}.jsonl"
            with out.open("w", encoding="utf-8") as f:
                for r in recs:
                    f.write(json.dumps(r, ensure_ascii=False) + "\n")
            print(f"  ✓ Extracted {len(recs)} pages")
        except Exception as e:
            print(f"  ✗ Error: {e}")

if __name__ == "__main__":
    main()
```

---

### 4.2 Module: 20_preprocess_sections.py

**Purpose**: Split text into paragraphs and detect section headings

**Inputs**:
- Directory: `data/interim_text/*.jsonl`

**Outputs**:
- Directory: `data/processed/*_paragraphs.jsonl`

**Algorithm**:
1. Load each JSONL file
2. For each page:
   - Split text by newlines
   - Detect headings using regex pattern (configurable)
   - Track current section heading
   - Emit one record per non-empty paragraph
3. Write to output JSONL

**Heading Detection Pattern** (configurable):
```python
# Matches lines that are:
# - Start with optional number (e.g., "1. ")
# - All caps or Title Case
# - 3-100 characters
# - No punctuation at end except :
HEADING = re.compile(r"^(?:\d+\.?\s+)?[A-Z][A-Za-z0-9 /&\-\(\):]{2,99}$")
```

**Error Handling**:
- Handle empty files gracefully
- Log if no headings detected in document

**Testing**:
- Unit test: Input with 2 headings → verify section assignments
- Integration test: Process Caltrans JSONL → verify reasonable section count

**Performance**:
- Target: <5 seconds per document

---

### 4.3 Module: 30_extract_info.py

**Purpose**: Extract entities and metrics using regex and NLP

**Inputs**:
- Directory: `data/processed/*_paragraphs.jsonl`
- Config: `config/taxonomy.json` (for agency names)

**Outputs**:
- File: `outputs/analytics/paragraph_features.parquet`

**Extraction Patterns**:

```python
# Money: $12.2B, $1.4 million, $500k
MONEY = re.compile(r"\$\s?([\d,]+(?:\.\d+)?)\s?(billion|million|thousand|bn|m|k)?", re.I)

# Percentages: 70%, 82.5%
PERCENT = re.compile(r"(\d+(?:\.\d+)?)\s?%", re.I)

# Fractions: "2,279 of 13,214" or "1205 of 13400"
OF_TOTAL = re.compile(r"(\d{1,3}(?:,\d{3})+|\d+)\s+of\s+(\d{1,3}(?:,\d{3})+|\d+)", re.I)

# Target years: "by 2028", "by 2030"
BY_YEAR = re.compile(r"by\s+(20\d{2})", re.I)

# Date references: "as of July 31, 2024", "dated March 15, 2025"
AS_OF = re.compile(r"(as of|dated)\s+([A-Za-z0-9 ,\-]+)", re.I)
```

**Agency Detection**:
- Load agency list from taxonomy.json
- Simple substring match (case-insensitive)
- Return list of detected agency codes

**Error Handling**:
- Continue on regex failures
- Use empty lists for missing extractions

**Testing**:
- Unit test: "Invested $12.2 billion" → money = [["12.2", "billion"]]
- Unit test: "2,279 of 13,214 bridges" → of_total = [["2279", "13214"]]
- Integration test: Process sample paragraphs → verify >50% have some extraction

---

### 4.4 Module: 40_taxonomy_tagging.py

**Purpose**: Classify paragraphs to taxonomy categories

**Inputs**:
- File: `outputs/analytics/paragraph_features.parquet`
- Config: `config/taxonomy.json`
- Config: `config/activity_prototypes.json` (keyword/phrase exemplars)

**Outputs**:
- File: `outputs/analytics/tagged.parquet`

**Approach 1: Keyword-Based (Fast, No ML)**

```python
ACTIVITY_KEYWORDS = {
    "Retrofit programs": ["retrofit", "replacement", "SHOPP", "seismic upgrade"],
    "Standards/codes": ["criteria", "SDC", "code", "standard", "performance-based"],
    "Risk assessment": ["vulnerability", "screening", "assessment", "prioritization"],
    "Monitoring/EEW": ["early warning", "EEW", "sensor", "monitoring", "ShakeAlert"],
    ...
}

def classify_activity_keywords(paragraph: str) -> Tuple[str, float]:
    """Classify using keyword matching."""
    scores = {}
    paragraph_lower = paragraph.lower()

    for activity, keywords in ACTIVITY_KEYWORDS.items():
        score = sum(1 for kw in keywords if kw.lower() in paragraph_lower)
        if score > 0:
            scores[activity] = score

    if not scores:
        return "Unknown", 0.0

    best_activity = max(scores, key=scores.get)
    confidence = min(scores[best_activity] / 3.0, 1.0)  # Normalize
    return best_activity, confidence
```

**Approach 2: Embedding-Based (Better Accuracy)**

```python
from sentence_transformers import SentenceTransformer, util

MODEL = SentenceTransformer("all-MiniLM-L6-v2")

# Load prototypes from config
PROTOTYPES = {
    "Retrofit programs": ["bridge seismic retrofit", "seismic replacement program"],
    "Standards/codes": ["seismic design criteria", "performance-based design"],
    ...
}

def classify_activity_embeddings(paragraph: str) -> Tuple[str, float]:
    """Classify using semantic similarity."""
    para_emb = MODEL.encode([paragraph], normalize_embeddings=True)

    scores = {}
    for activity, examples in PROTOTYPES.items():
        example_embs = MODEL.encode(examples, normalize_embeddings=True)
        similarity = util.cos_sim(para_emb, example_embs).max().item()
        scores[activity] = similarity

    best_activity = max(scores, key=scores.get)
    confidence = scores[best_activity]
    return best_activity, confidence
```

**Configuration** (`config/activity_prototypes.json`):

```json
{
  "Retrofit programs": [
    "bridge seismic retrofit program",
    "seismic replacement and upgrade",
    "structural retrofitting for earthquakes"
  ],
  "Standards/codes": [
    "seismic design criteria",
    "performance-based seismic standards",
    "building codes for earthquake safety"
  ],
  ...
}
```

**Error Handling**:
- Default to "Unknown" category if no match
- Log paragraphs with confidence < 0.3 for review

**Testing**:
- Unit test: "Bridge retrofit" → "Retrofit programs", conf > 0.5
- Integration test: Tag sample dataset → verify distribution across categories

**Performance**:
- Target: Process 10,000 paragraphs in <5 minutes (embeddings may require ~30 min first run)

---

### 4.5 Module: 50_gap_scoring.py

**Purpose**: Aggregate to evidence cards and compute gap scores

**Inputs**:
- File: `outputs/analytics/tagged.parquet`
- Config: `config/gap_rules.json`

**Outputs**:
- File: `outputs/analytics/evidence_cards.csv`
- File: `outputs/analytics/coverage_matrix.csv`
- File: `outputs/analytics/maturity_matrix.csv`
- File: `outputs/analytics/gaps.csv`

**Maturity Scoring Algorithm**:

```python
def compute_maturity(group_df: pd.DataFrame) -> int:
    """Compute maturity score (0-3) for a source-activity group.

    Args:
        group_df: Filtered dataframe for one source + one activity

    Returns:
        Integer 0-3
    """
    if group_df.empty:
        return 0

    # Check for KPIs (money, percent, or of_total mentions)
    has_kpi = (
        group_df["money"].apply(len).sum() > 0 or
        group_df["percent"].apply(len).sum() > 0 or
        group_df["of_total"].apply(len).sum() > 0
    )

    # Check for targets (future year mentions)
    has_target = group_df["targets_year"].apply(len).sum() > 0

    if has_kpi and has_target:
        return 3
    elif has_kpi:
        return 2
    else:
        return 1
```

**Coverage Computation**:
```python
# Simple: 1 if any paragraph exists for source-activity, else 0
coverage = tagged.groupby(["source", "activity_tag"]).size()
coverage = coverage.unstack(fill_value=0).clip(upper=1)
```

**Gap Detection**:

```python
def detect_gaps(evidence_cards: pd.DataFrame, maturity_matrix: pd.DataFrame) -> pd.DataFrame:
    """Detect gaps based on rules."""
    gaps = []

    for idx, card in evidence_cards.iterrows():
        # Coverage gap
        if card["maturity_score"] == 0:
            gaps.append({
                "source": card["source_id"],
                "gap_type": "coverage",
                "activity": card["activity_types"],
                "description": "No evidence found"
            })

        # Maturity gap
        if card["maturity_score"] <= 1:
            gaps.append({
                "source": card["source_id"],
                "gap_type": "maturity",
                "activity": card["activity_types"],
                "description": "Intent only, no KPIs"
            })

        # Outcome gap (has KPI mention but values missing)
        if len(card["kpis"]) > 0:
            for kpi in card["kpis"]:
                if "value" not in kpi or kpi["value"] is None:
                    gaps.append({
                        "source": card["source_id"],
                        "gap_type": "outcome",
                        "activity": card["activity_types"],
                        "description": f"KPI '{kpi['name']}' has no value"
                    })

    return pd.DataFrame(gaps)
```

**Testing**:
- Unit test: Mock data with KPI + target → maturity = 3
- Unit test: Mock data with no KPIs → maturity = 1
- Integration test: Compute gaps for sample dataset → verify expected gap count

---

### 4.6 Module: 60_analysis_topics.py

**Purpose**: Discover common themes using topic modeling

**Inputs**:
- File: `outputs/analytics/tagged.parquet`

**Outputs**:
- File: `outputs/analytics/topics.csv`

**Algorithm**: Non-negative Matrix Factorization (NMF)

```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.decomposition import NMF

# Hyperparameters (configurable)
N_TOPICS = 6
MAX_DF = 0.95  # Ignore terms in >95% of docs
MIN_DF = 3     # Ignore terms in <3 docs
NGRAM_RANGE = (1, 2)  # Unigrams and bigrams

def extract_topics(paragraphs: List[str], n_topics: int = 6) -> pd.DataFrame:
    """Extract topics using NMF."""

    # TF-IDF vectorization
    tfidf = TfidfVectorizer(
        max_df=MAX_DF,
        min_df=MIN_DF,
        ngram_range=NGRAM_RANGE,
        stop_words='english'
    )
    X = tfidf.fit_transform(paragraphs)

    # NMF decomposition
    nmf = NMF(
        n_components=n_topics,
        random_state=42,
        init='nndsvd',
        max_iter=400
    )
    W = nmf.fit_transform(X)
    H = nmf.components_

    # Extract top terms per topic
    terms = tfidf.get_feature_names_out()
    topics = []
    for k, comp in enumerate(H):
        top_idx = comp.argsort()[-12:][::-1]
        top_terms = [terms[i] for i in top_idx]
        topics.append({
            "topic": k,
            "top_terms": " ".join(top_terms),
            "doc_count": (W[:, k] > 0.1).sum()
        })

    return pd.DataFrame(topics)
```

**Configuration** (optional: `config/topic_model.json`):
```json
{
  "n_topics": 6,
  "max_df": 0.95,
  "min_df": 3,
  "ngram_range": [1, 2]
}
```

**Testing**:
- Unit test: Sample 100 paragraphs → verify 6 topics extracted
- Integration test: Check that top terms make semantic sense

---

### 4.7 Module: 70_visualize.py

**Purpose**: Generate charts and graphs

**Inputs**:
- File: `outputs/analytics/maturity_matrix.csv`
- File: `outputs/analytics/coverage_matrix.csv`
- File: `outputs/analytics/tagged.parquet`

**Outputs**:
- File: `outputs/figures/maturity_heatmap.png`
- File: `outputs/figures/coverage_bars.png`
- File: `outputs/figures/coordination_graph.png`

**Visualizations**:

1. **Maturity Heatmap**
```python
import pandas as pd
import matplotlib.pyplot as plt

def plot_maturity_heatmap(matrix_path: str, output_path: str):
    """Plot maturity heatmap."""
    mat = pd.read_csv(matrix_path, index_col=0)

    fig, ax = plt.subplots(figsize=(12, 6))
    im = ax.imshow(mat.values, aspect='auto', cmap='YlOrRd', vmin=0, vmax=3)

    # Set ticks
    ax.set_xticks(range(mat.shape[1]))
    ax.set_xticklabels(mat.columns, rotation=45, ha='right')
    ax.set_yticks(range(mat.shape[0]))
    ax.set_yticklabels(mat.index)

    # Colorbar
    cbar = plt.colorbar(im, ax=ax)
    cbar.set_label('Maturity (0-3)', rotation=270, labelpad=20)

    # Title
    ax.set_title('Seismic Program Maturity by Agency & Activity')
    ax.set_xlabel('Activity Type')
    ax.set_ylabel('Agency Report')

    plt.tight_layout()
    plt.savefig(output_path, dpi=200)
    plt.close()
```

2. **Coverage Bar Chart**
```python
def plot_coverage_bars(matrix_path: str, output_path: str):
    """Plot coverage breadth by source."""
    cov = pd.read_csv(matrix_path, index_col=0)
    cov_sum = cov.sum(axis=1).sort_values(ascending=False)

    fig, ax = plt.subplots(figsize=(8, 5))
    cov_sum.plot(kind='bar', ax=ax, color='steelblue')

    ax.set_ylabel('# Activities Covered')
    ax.set_title('Coverage Breadth by Agency Report')
    ax.set_xlabel('Source Document')

    plt.xticks(rotation=45, ha='right')
    plt.tight_layout()
    plt.savefig(output_path, dpi=200)
    plt.close()
```

3. **Coordination Network**
```python
import networkx as nx

def plot_coordination_graph(tagged_path: str, output_path: str):
    """Plot agency co-mention network."""
    tagged = pd.read_parquet(tagged_path)

    # Extract co-occurring agencies
    pairs = []
    for _, row in tagged.iterrows():
        ags = row.get("agencies_found", [])
        if not isinstance(ags, list):
            continue
        for i in range(len(ags)):
            for j in range(i + 1, len(ags)):
                pairs.append(tuple(sorted([ags[i], ags[j]])))

    # Build graph
    G = nx.Graph()
    for u, v in pairs:
        if G.has_edge(u, v):
            G[u][v]['weight'] += 1
        else:
            G.add_edge(u, v, weight=1)

    # Draw
    fig, ax = plt.subplots(figsize=(8, 8))
    pos = nx.spring_layout(G, seed=42, k=0.5)

    nx.draw_networkx_nodes(G, pos, node_color='lightblue', node_size=800, ax=ax)
    nx.draw_networkx_labels(G, pos, font_size=10, ax=ax)

    edges = G.edges()
    weights = [G[u][v]['weight'] for u, v in edges]
    nx.draw_networkx_edges(G, pos, width=[w*0.5 for w in weights], alpha=0.6, ax=ax)

    ax.set_title('Agency Coordination Network (Co-mentions)')
    ax.axis('off')

    plt.tight_layout()
    plt.savefig(output_path, dpi=200)
    plt.close()
```

**Testing**:
- Visual inspection: Generate plots for sample data
- Automated: Check that PNG files are created and non-zero size

---

### 4.8 Module: 80_build_report.py

**Purpose**: Generate Markdown summary report

**Inputs**:
- File: `outputs/analytics/maturity_matrix.csv`
- File: `outputs/analytics/coverage_matrix.csv`
- File: `outputs/analytics/topics.csv`
- File: `outputs/analytics/gaps.csv`
- File: `outputs/analytics/evidence_cards.csv`

**Outputs**:
- File: `outputs/report/pilot_summary.md`

**Report Structure**:

```markdown
# Seismic Program Gap Analysis — Pilot Results

**Date**: [auto-generated]
**Documents Analyzed**: [count]
**Activities Assessed**: [count]

## Executive Summary

[2-3 sentence summary of key findings]

## Coverage Overview

- **Total activities covered**: X/Y (Z%)
- **Average maturity score**: 2.1/3.0

### Coverage by Agency

| Agency | Activities Covered | Avg Maturity |
|--------|-------------------|--------------|
| Caltrans | 6/8 | 2.5 |
| ... | ... | ... |

## Top Gaps Identified

### Coverage Gaps (No Evidence Found)
1. **[Agency] - [Activity]**: No program identified for [specific activity]
2. ...

### Maturity Gaps (Intent Only, No KPIs)
1. **[Agency] - [Activity]**: Program mentioned but lacks measurable KPIs
2. ...

### Outcome Gaps (Missing Metrics)
1. **[Agency] - [Activity]**: KPI "[name]" lacks target value
2. ...

## Common Themes

Based on topic clustering, the following themes emerged:

1. **Retrofit Backlog**: Mentions of bridge/building retrofit programs, funding needs
   - Top terms: retrofit, seismic, bridge, vulnerable, SHOPP
   - Documents: 45 paragraphs

2. **Early Warning Systems**: EEW adoption, sensor networks, ShakeAlert
   - Top terms: early warning, EEW, sensor, ShakeAlert, detection
   - Documents: 32 paragraphs

...

## Agency Highlights

### Caltrans (Transportation)

**Strengths**:
- Strong retrofit program ($12.2B invested, 2,279/13,214 bridges)
- Clear 2028 target (reduce vulnerable bridges by 70%)
- Well-defined standards (SDC v2.0)

**Gaps**:
- System-level outcome KPIs missing (time-to-reopen)
- Limited cross-agency coordination KPIs with utilities/energy

**Evidence**:
- "Caltrans has invested over $12.2 billion..." ([source], page 5)
- "approximately 620 additional bridges... reduce by 70 percent by 2028" ([source], page 7)

---

## Recommendations

1. Establish standardized outcome KPIs across agencies (accessibility, resilience)
2. Implement quarterly update cadence for all programs
3. Formalize cross-agency coordination with measurable milestones
4. ...

## Appendix: Data Sources

- AB100_Caltrans_2024-07-31.pdf — Caltrans Report on Seismic Safety of California Bridges
- ...

```

**Template Engine** (simple):

```python
def build_report(
    maturity_csv: str,
    coverage_csv: str,
    topics_csv: str,
    gaps_csv: str,
    evidence_csv: str,
    output_md: str
):
    """Generate Markdown report."""
    import datetime

    mat = pd.read_csv(maturity_csv, index_col=0)
    cov = pd.read_csv(coverage_csv, index_col=0)
    topics = pd.read_csv(topics_csv)
    gaps = pd.read_csv(gaps_csv)
    evidence = pd.read_csv(evidence_csv)

    lines = [
        "# Seismic Program Gap Analysis — Pilot Results",
        "",
        f"**Date**: {datetime.date.today().isoformat()}",
        f"**Documents Analyzed**: {mat.shape[0]}",
        f"**Activities Assessed**: {mat.shape[1]}",
        "",
        "## Executive Summary",
        "",
        f"This pilot analyzed {mat.shape[0]} agency reports across {mat.shape[1]} seismic safety activities.",
        f"Average maturity score: {mat.values.mean():.2f}/3.0",
        "",
        "## Coverage Overview",
        ""
    ]

    # Coverage table
    lines.append("| Agency | Activities Covered | Avg Maturity |")
    lines.append("|--------|-------------------|--------------|")
    for src in mat.index:
        covered = (mat.loc[src] > 0).sum()
        avg_mat = mat.loc[src].mean()
        lines.append(f"| {src} | {covered}/{mat.shape[1]} | {avg_mat:.1f} |")

    lines.append("")
    lines.append("## Top Gaps Identified")
    lines.append("")

    # Gaps by type
    for gap_type in ["coverage", "maturity", "outcome"]:
        gap_subset = gaps[gaps["gap_type"] == gap_type].head(5)
        lines.append(f"### {gap_type.title()} Gaps")
        for idx, row in gap_subset.iterrows():
            lines.append(f"{idx+1}. **{row['source']} - {row['activity']}**: {row['description']}")
        lines.append("")

    # Topics
    lines.append("## Common Themes")
    lines.append("")
    for _, topic in topics.iterrows():
        lines.append(f"{topic['topic']+1}. **Topic {topic['topic']}**")
        lines.append(f"   - Top terms: {topic['top_terms']}")
        lines.append(f"   - Documents: {topic['doc_count']} paragraphs")
        lines.append("")

    # Write
    with open(output_md, "w", encoding="utf-8") as f:
        f.write("\n".join(lines))
```

**Testing**:
- Generate report with sample data
- Verify all sections present
- Check markdown syntax validity

---

## 5. Configuration Files

### 5.1 Directory Structure

```
config/
  taxonomy.json          # Domain, sector, hazard, activity definitions
  gap_rules.json         # Gap detection thresholds
  activity_prototypes.json  # Exemplar phrases for classification
  topic_model.json       # Topic modeling hyperparameters (optional)
```

### 5.2 Example Configurations

See Section 3.1 for `taxonomy.json` and `gap_rules.json`.

**activity_prototypes.json**:

```json
{
  "Risk assessment": [
    "seismic vulnerability screening",
    "earthquake risk assessment",
    "hazard evaluation and prioritization",
    "seismic risk analysis"
  ],
  "Standards/codes": [
    "seismic design criteria",
    "performance-based seismic standards",
    "building codes for earthquake safety",
    "structural design standards"
  ],
  "Retrofit programs": [
    "bridge seismic retrofit program",
    "building seismic upgrade initiative",
    "structural retrofitting for earthquakes",
    "seismic replacement program"
  ],
  "Monitoring/EEW": [
    "earthquake early warning system",
    "seismic monitoring network",
    "ShakeAlert implementation",
    "sensor deployment for EEW"
  ],
  "Funding & incentives": [
    "seismic safety funding allocation",
    "earthquake mitigation grants",
    "retrofit financial incentives",
    "budget for seismic programs"
  ],
  "Training": [
    "earthquake preparedness training",
    "seismic safety education programs",
    "professional development in seismic design",
    "public earthquake drills"
  ],
  "Data/publications": [
    "seismic hazard maps publication",
    "earthquake data collection and reporting",
    "research findings on seismic risk",
    "annual seismic safety report"
  ],
  "Coordination": [
    "inter-agency earthquake preparedness",
    "cross-sector seismic safety collaboration",
    "partnership for earthquake resilience",
    "coordination with federal earthquake programs"
  ]
}
```

---

## 6. Testing Requirements

### 6.1 Unit Tests

**File**: `tests/test_extraction.py`

```python
import pytest
from src.extract_info import extract_money, extract_percent, extract_of_total

def test_extract_money():
    text = "Invested $12.2 billion in retrofits"
    result = extract_money(text)
    assert result == [("12.2", "billion")]

def test_extract_percent():
    text = "Reduce by 70% by 2028"
    result = extract_percent(text)
    assert "70" in result

def test_extract_of_total():
    text = "2,279 of 13,214 bridges"
    result = extract_of_total(text)
    assert result == [("2279", "13214")]
```

**Coverage Target**: >80% line coverage for extraction functions

### 6.2 Integration Tests

**File**: `tests/test_pipeline.py`

```python
import pytest
import pathlib
from src import parse_pdf, preprocess_sections, extract_info

def test_full_pipeline_caltrans():
    """Test full pipeline on Caltrans sample."""
    # Parse
    pdf_path = pathlib.Path("tests/fixtures/sample_caltrans_3pages.pdf")
    interim = parse_pdf.extract_text(pdf_path)
    assert len(interim) == 3

    # Preprocess
    # ... continue through pipeline

    # Verify outputs
    evidence_cards = pd.read_csv("outputs/analytics/evidence_cards.csv")
    assert len(evidence_cards) > 0
```

### 6.3 Acceptance Tests

**Criteria**:
1. Process 3-page sample PDF → produce all expected outputs (8 files)
2. Maturity scores: manual review of 10 random evidence cards shows >85% accuracy
3. Gap detection: identifies at least 3 known gaps in sample data
4. Runtime: Complete pilot (5 PDFs) in <2 hours on standard laptop

---

## 7. Deployment Guide

### 7.1 System Requirements

**Minimum**:
- OS: macOS, Linux, or Windows 10+
- Python: 3.9+
- RAM: 8 GB
- Disk: 5 GB free
- CPU: 4 cores (2.0 GHz+)

**Recommended**:
- RAM: 16 GB
- Disk: 20 GB free
- CPU: 8 cores

### 7.2 Installation Steps

```bash
# 1. Clone repository (or unzip delivery package)
cd seismic_pilot/

# 2. Create virtual environment
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# 3. Install dependencies
pip install --upgrade pip
pip install -r requirements.txt

# 4. Download spaCy language model
python -m spacy download en_core_web_sm

# 5. (Optional) Download sentence-transformers model (auto-downloads on first run)
python -c "from sentence_transformers import SentenceTransformer; SentenceTransformer('all-MiniLM-L6-v2')"

# 6. Verify installation
python -c "import pdfplumber, pandas, spacy; print('✓ All dependencies OK')"
```

### 7.3 Running the Pipeline

```bash
# Place PDFs in data/raw_pdfs/

# Option 1: Run all steps sequentially
bash run_pipeline.sh

# Option 2: Run step-by-step
python src/10_parse_pdf.py
python src/20_preprocess_sections.py
python src/30_extract_info.py
python src/40_taxonomy_tagging.py
python src/50_gap_scoring.py
python src/60_analysis_topics.py
python src/70_visualize.py
python src/80_build_report.py

# Check outputs
ls outputs/analytics/
ls outputs/figures/
cat outputs/report/pilot_summary.md
```

**run_pipeline.sh**:

```bash
#!/bin/bash
set -e  # Exit on error

echo "=== SSC Seismic Gap Analysis Pipeline ==="
echo ""

echo "[1/8] Parsing PDFs..."
python src/10_parse_pdf.py

echo "[2/8] Preprocessing sections..."
python src/20_preprocess_sections.py

echo "[3/8] Extracting information..."
python src/30_extract_info.py

echo "[4/8] Tagging taxonomy..."
python src/40_taxonomy_tagging.py

echo "[5/8] Scoring gaps..."
python src/50_gap_scoring.py

echo "[6/8] Analyzing topics..."
python src/60_analysis_topics.py

echo "[7/8] Generating visualizations..."
python src/70_visualize.py

echo "[8/8] Building report..."
python src/80_build_report.py

echo ""
echo "✓ Pipeline complete!"
echo "  - Analytics: outputs/analytics/"
echo "  - Figures: outputs/figures/"
echo "  - Report: outputs/report/pilot_summary.md"
```

### 7.4 Troubleshooting

**Issue**: pdfplumber fails to extract text

**Solution**: PDF may be scanned images. Run OCR:
```bash
# Install Tesseract OCR (macOS)
brew install tesseract

# Re-run with OCR flag
python src/10_parse_pdf.py --ocr
```

**Issue**: Out of memory during topic modeling

**Solution**: Reduce corpus size or increase swap
```bash
# Process fewer paragraphs (edit 60_analysis_topics.py)
# Or increase system memory
```

**Issue**: sentence-transformers model download fails

**Solution**: Download manually:
```bash
wget https://public.ukp.informatik.tu-darmstadt.de/reimers/sentence-transformers/v0.2/all-MiniLM-L6-v2.zip
unzip all-MiniLM-L6-v2.zip -d models/
# Update config to point to local path
```

---

## 8. Performance Requirements

### 8.1 Runtime Targets

| Stage | Input Size | Target Time |
|-------|-----------|-------------|
| PDF Parsing | 100-page PDF | <30 sec |
| Preprocessing | 100-page document | <5 sec |
| Info Extraction | 1,000 paragraphs | <10 sec |
| Taxonomy Tagging | 1,000 paragraphs | <5 min (embeddings) |
| Gap Scoring | Full dataset | <30 sec |
| Topic Modeling | 5,000 paragraphs | <2 min |
| Visualization | All charts | <30 sec |
| Report Generation | — | <5 sec |
| **Full Pipeline** | **5 PDFs (~500 pages)** | **<2 hours** |

### 8.2 Memory Constraints

- Peak memory: <4 GB for pilot (5 documents)
- Scalable to 50 documents within 16 GB RAM

### 8.3 Accuracy Targets

- **KPI Extraction**: >85% recall (manually validated sample)
- **Taxonomy Classification**: >80% accuracy (human review)
- **Gap Detection**: >90% precision (flagged gaps are true gaps)

---

## 9. Maintenance & Updates

### 9.1 Adding New Agencies

1. Update `config/taxonomy.json` with new agency entry
2. Add agency-specific keywords to `config/activity_prototypes.json` if needed
3. Re-run pipeline

### 9.2 Refining Taxonomy

1. Edit `config/taxonomy.json`
2. Update `config/activity_prototypes.json` with new/revised exemplars
3. Re-run from step 40 (tagging) onward

### 9.3 Updating Gap Rules

1. Edit `config/gap_rules.json`
2. Re-run step 50 (gap scoring)

### 9.4 Version Control

```bash
# Track changes to configuration
git add config/
git commit -m "Updated taxonomy for 2025 cycle"

# Tag releases
git tag -a v1.0-pilot -m "Pilot release"
```

---

## 10. Deliverables Checklist

### 10.1 MVP Pilot Deliverables

- [ ] Working codebase (all 8 Python modules)
- [ ] Configuration files (taxonomy, gap rules, prototypes)
- [ ] requirements.txt with pinned versions
- [ ] Sample data (3-5 PDFs processed)
- [ ] Output files:
  - [ ] evidence_cards.csv
  - [ ] coverage_matrix.csv
  - [ ] maturity_matrix.csv
  - [ ] gaps.csv
  - [ ] topics.csv
  - [ ] maturity_heatmap.png
  - [ ] coverage_bars.png
  - [ ] coordination_graph.png
  - [ ] pilot_summary.md
- [ ] README.md (setup and usage instructions)
- [ ] Test suite (unit + integration tests)
- [ ] This specification document

### 10.2 Documentation

- [ ] Code comments in all modules (docstrings)
- [ ] Configuration guide (how to edit taxonomy/rules)
- [ ] Troubleshooting guide
- [ ] Example walkthrough (Caltrans case study)

---

## 11. Risks & Mitigations

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|------------|
| Poor-quality scanned PDFs | High | Medium | Add OCR fallback (pytesseract) |
| Inconsistent report formats | Medium | High | Human-in-the-loop review UI for edge cases |
| Low classification accuracy | High | Medium | Start with keyword-based, add embeddings if needed |
| Runtime exceeds 2 hours | Medium | Low | Optimize by caching embeddings, parallel processing |
| Missing KPIs in reports | Medium | Medium | Flag for manual review, contact agencies |
| Taxonomy evolution | Low | High | Version-control configs, document changes |

---

## 12. Future Enhancements (Out of Scope for Pilot)

- Web-based reviewer UI (Streamlit/Flask)
- Automated OCR pipeline for scanned PDFs
- Advanced LLM-based extraction (GPT-4, Claude) for complex KPIs
- Database backend (Postgres + pgvector) for semantic search
- Quarterly automated refresh pipeline (Airflow/Prefect)
- Interactive dashboards (Metabase/Superset)
- Year-over-year change detection with visual diffs
- Export to other formats (Word, PDF, JSON API)

---

## 13. Contact & Support

**Project Lead**: [Name]
**Technical Contact**: [Email]
**Repository**: [GitHub URL or internal repo]
**Issue Tracking**: [URL]

---

## Appendix A: Sample Input/Output

### A.1 Sample PDF Filename

```
AB100_Caltrans_2024-07-31.pdf
```

### A.2 Sample Evidence Card (JSON)

```json
{
  "source_id": "AB100_Caltrans_2024-07-31",
  "agency": "Caltrans",
  "program_name": "State Highway System Seismic Retrofits",
  "domain": "Mitigation",
  "sector": "Transportation",
  "hazards": ["ground_shaking", "fault_rupture", "liquefaction"],
  "activity_types": ["Retrofit programs", "Standards/codes", "Risk screening"],
  "statutes_refs": ["Gov Code 8589.75"],
  "kpis": [
    {
      "name": "State bridges retrofitted/replaced",
      "value": 2279,
      "denominator": 13214,
      "unit": "count",
      "as_of": "2024-07-31",
      "page": 5
    },
    {
      "name": "Vulnerable bridges identified",
      "value": 620,
      "unit": "count",
      "as_of": "2024-07-31",
      "target": 186,
      "target_year": 2028,
      "page": 7
    }
  ],
  "funding": {
    "source": "SHOPP, State Highway Account, Federal",
    "amount": "$12.2B (state), $1.4B+ (local)",
    "period": "1989-2024"
  },
  "partners": ["USGS", "CGS", "PEER", "Local Agencies"],
  "update_cadence": "Annual",
  "last_update_found": "2024-07-31",
  "evidence_quotes": [
    "Caltrans has invested over $12.2 billion in seismic retrofits and replacements for state highway bridges (page 5)",
    "approximately 620 additional bridges on the State Highway System were identified as seismically vulnerable... goal of reducing this number by 70 percent by 2028 (page 7)"
  ],
  "confidence": 0.91
}
```

### A.3 Sample Gap Record (CSV row)

```csv
source,gap_type,activity,description
AB100_Caltrans_2024-07-31,outcome,Retrofit programs,"KPI 'Network accessibility post-EQ' has no value"
AB100_Caltrans_2024-07-31,coordination,Monitoring/EEW,"Activity lists EEW integration but no partner agency KPIs with CPUC/CEC"
```

---

## Appendix B: Glossary

- **Coverage**: Whether an agency report mentions a given activity at all (binary: 0 or 1)
- **Maturity**: Depth of program definition (0 = none, 1 = intent, 2 = KPIs, 3 = KPIs + targets)
- **Evidence Card**: Structured record of a program with extracted facts and citations
- **Gap**: Identified deficiency in coverage, maturity, coordination, outcomes, or alignment
- **KPI**: Key Performance Indicator (measurable metric)
- **NER**: Named Entity Recognition
- **NMF**: Non-negative Matrix Factorization (topic modeling algorithm)
- **Taxonomy**: Hierarchical classification scheme (domains × sectors × hazards × activities)
- **TF-IDF**: Term Frequency–Inverse Document Frequency (text vectorization method)

---

**End of Specification**
