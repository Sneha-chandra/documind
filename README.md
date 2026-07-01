# DocuMind — In-Browser AI Document Analyzer

An **AI-powered document intelligence tool** that runs entirely in the browser — no backend, no API calls, no data leaves your machine. Uses classic NLP algorithms (TF-IDF, TextRank, sentiment analysis) implemented in vanilla JavaScript.

## Live Demo

[Open DocuMind](https://sneha-chandra.github.io/documind) &nbsp;·&nbsp; [GitHub](https://github.com/Sneha-chandra/documind)

---

## System Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                    DocuMind — Browser NLP Pipeline               │
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                    Input Layer                          │   │
│   │                                                         │   │
│   │  Drag & Drop File   ←── FileReader API (text/*)        │   │
│   │  Paste Text Area    ←── Direct textarea input          │   │
│   │  Built-in Demos     ←── 3 preset documents             │   │
│   │    (Blockchain / AI Trends / Startup Pitch)            │   │
│   └────────────────────┬────────────────────────────────────┘   │
│                         │                                        │
│   ┌─────────────────────▼────────────────────────────────────┐  │
│   │               NLP Processing Pipeline                    │  │
│   │                                                          │  │
│   │  Step 1: Tokenize                                        │  │
│   │    sentences() → regex split on [.!?] boundaries        │  │
│   │    tokens()    → lowercase, strip punctuation           │  │
│   │                                                          │  │
│   │  Step 2: TF-IDF Keyword Extraction                      │  │
│   │    tfIdf(text, topN)                                     │  │
│   │      TF  = freq(word) / totalWords (per doc)            │  │
│   │      IDF = log(totalDocs / docsContainingWord)          │  │
│   │      Score = TF × IDF per term                          │  │
│   │      Return top N terms by score                        │  │
│   │                                                          │  │
│   │  Step 3: Sentence Extraction (TextRank-style)           │  │
│   │    extractSentences(text, n)                             │  │
│   │      Score each sentence by keyword overlap with doc    │  │
│   │      Select top N by score (preserving order)           │  │
│   │      → Extractive summary                               │  │
│   │                                                          │  │
│   │  Step 4: Topic Detection                                │  │
│   │    TOPIC_MAP{} ← keyword → topic label                  │  │
│   │    Match TF-IDF keywords against TOPIC_MAP              │  │
│   │    → Primary topic + confidence score                   │  │
│   │                                                          │  │
│   │  Step 5: Sentiment Analysis                             │  │
│   │    analyzeSentiment(text)                                │  │
│   │      POS_WORDS[] / NEG_WORDS[]  word lists              │  │
│   │      score = positiveMatches - negativeMatches          │  │
│   │      → Positive / Neutral / Negative + score           │  │
│   │                                                          │  │
│   │  Step 6: Document Q&A                                   │  │
│   │    answerQuestion(query, text)                           │  │
│   │      Extract TF-IDF keywords from query                 │  │
│   │      Score each sentence by query keyword overlap       │  │
│   │      Return highest-scoring sentence as answer          │  │
│   └────────────────────┬────────────────────────────────────┘  │
│                         │                                        │
│   ┌─────────────────────▼────────────────────────────────────┐  │
│   │                  Output Layer                            │  │
│   │                                                          │  │
│   │  Summary panel   → extractive summary paragraphs        │  │
│   │  Keywords panel  → ranked keyword pills with scores     │  │
│   │  Topic badge     → detected topic + confidence %        │  │
│   │  Sentiment bar   → visual positive/negative meter       │  │
│   │  Q&A interface   → query input → answer sentence        │  │
│   │  Export button   → download results as .txt             │  │
│   └────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

---

## Project File Structure

```
documind/
├── index.html          # Complete app — HTML, CSS, NLP engine, UI all in one file
└── README.md
```

---

## NLP Algorithms — Deep Dive

### TF-IDF (Term Frequency–Inverse Document Frequency)

Classic information retrieval algorithm for identifying the most important terms in a document:

```
TF(term, doc)  = count(term in doc) / totalTerms(doc)
IDF(term)      = log(1 + totalDocs / (1 + docsWithTerm))
Score(term)    = TF × IDF
```

**Why TF-IDF works:** Common words (the, is, and) appear in all documents → low IDF → low score. Domain-specific terms appear rarely → high IDF → high score when they occur.

**Implementation note:** With a single document, IDF reduces to a constant, so the effective ranking is by TF (term frequency). Multi-document mode uses true IDF across the document set.

---

### TextRank-Style Sentence Extraction

Inspired by the PageRank algorithm applied to sentences:

```
For each sentence S:
  keywords = tfIdf(fullDoc, topN=20)
  overlap  = |words(S) ∩ keywords|
  score(S) = overlap / log(len(S))   ← length normalization
```

Top N sentences by score are selected, then **reordered by original position** to maintain coherent flow. This is extractive summarization — no text is generated, only selected.

---

### Sentiment Analysis — Lexicon-Based

```
POS_WORDS = ["innovative", "excellent", "efficient", "breakthrough", ...]
NEG_WORDS = ["problem", "failure", "risk", "delay", "concern", ...]

raw_score  = count(pos matches) - count(neg matches)
normalized = raw_score / totalWords × 100

if normalized > 0.02  → Positive
if normalized < -0.02 → Negative
else                  → Neutral
```

---

### Document Q&A — Keyword-Overlap Retrieval

```
query_keywords = tfIdf(query)
best_sentence  = argmax over sentences S of:
                   |words(S) ∩ query_keywords| / len(S)
```

This is a simplified version of passage retrieval — identical in principle to BM25-based search, without the smoothing parameters.

---

## Technical Knowledge Implemented

### NLP / Information Retrieval
| Concept | Implementation |
|---|---|
| **Tokenization** | Regex-based sentence splitting, word boundary tokenization |
| **Stop word removal** | Common English words filtered before TF-IDF scoring |
| **TF-IDF** | Term weighting for keyword extraction |
| **Extractive summarization** | TextRank-style sentence scoring + position-preserving selection |
| **Sentiment lexicon** | Positive/negative word list matching |
| **Passage retrieval** | Query-document keyword overlap for Q&A |
| **Topic classification** | Rule-based keyword → topic label mapping |

### Browser APIs
| API | Use |
|---|---|
| **FileReader API** | `readAsText()` for drag-and-drop .txt, .md file loading |
| **Drag and Drop API** | `dragover` + `drop` events on textarea container |
| **Blob API** | `URL.createObjectURL(blob)` for .txt export download |
| **classList API** | Processing step animation (active/completed states) |

### JavaScript Patterns
| Pattern | Where Used |
|---|---|
| **Pipeline pattern** | Text → tokenize → score → rank → render (pure functions) |
| **Closure** | NLP functions are stateless, take text as parameter |
| **Regex** | Sentence boundary detection, punctuation stripping |
| **Array methods** | `filter()`, `reduce()`, `sort()`, `map()` throughout NLP pipeline |
| **Object.entries()** | TF dict iteration for IDF computation |

---

## Data Flow

```
Raw Text Input
      │
      ▼
sentences(text)   → ["Sentence 1.", "Sentence 2.", ...]
tokens(text)      → ["word1", "word2", ...]  (lowercase, no punct)
      │
      ├──→ tfIdf(text, 15)           → [{term, score}, ...] top keywords
      │
      ├──→ extractSentences(text, 3) → summary sentences
      │
      ├──→ TOPIC_MAP keyword match   → {topic: "Blockchain", confidence: 0.82}
      │
      ├──→ analyzeSentiment(text)    → {label: "Positive", score: 0.14}
      │
      └──→ (on Q&A query)
           answerQuestion(q, text)   → best matching sentence
```

---

## Built-in Demo Documents

| Demo | Topic | Demonstrates |
|---|---|---|
| Blockchain & Supply Chain | Technology | Technical keyword extraction |
| AI Trends 2025 | AI/ML | Multi-topic classification |
| Startup Pitch Deck | Business | Sentiment + persuasion detection |

---

## How to Run

```bash
open index.html
# No server required — works offline
```

---

## Skills Demonstrated

`NLP Algorithm Design` · `TF-IDF` · `TextRank / Extractive Summarization` · `Sentiment Analysis` · `Information Retrieval` · `Document Q&A` · `FileReader API` · `Drag and Drop API` · `Data Pipeline Design` · `Regex` · `Functional JavaScript` · `Vanilla JS (ES6+)` · `Zero-dependency Architecture`
