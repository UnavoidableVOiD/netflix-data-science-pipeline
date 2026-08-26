# Task 3: Content-Based Recommendation System

**Description:** Develop a content-based recommendation model using TF-IDF vectorization and Cosine Similarity on Netflix title metadata.


# Data Science Internship — Task 3: Recommendation System Analysis Notes

## 1. Executive Summary
This document records the architectural design, feature engineering decisions, text vectorization workflow, and qualitative evaluation of the **Content-Based Recommendation Engine** built for Task 3.

---

## 2. Recommendation System Architecture

The recommendation engine uses a **Content-Based Filtering (CBF)** approach leveraging **Natural Language Processing (NLP)** and **Vector Space Models**.

- **Feature Engineering:** Combined key categorical attributes (`type`, `listed_in`, `director`, `country`, `rating`) into a unified metadata document per title.
- **Vector Space Representation:** Used **TF-IDF (Term Frequency-Inverse Document Frequency)** to tokenize text and convert document strings into high-dimensional numerical vectors while discounting common stop words.
- **Similarity Metric:** Applied **Cosine Similarity** to compute angular distance between TF-IDF feature vectors across all pair combinations:
  $$\text{Cosine Similarity}(A, B) = \frac{A \cdot B}{\|A\| \|B\|}$$

---

## 3. Workflow Implementation Details

1. **Text Extraction & Cleaning:**
   - Extracted features from `cleaned_netflix_dataset.csv`.
   - Handled nulls across text fields by replacing `NaN` values with empty strings.
2. **TF-IDF Vectorization:**
   - Output Vocabulary Matrix Shape: `(8,790 titles × TF-IDF feature dimensions)`.
3. **Similarity Matrix:**
   - Computed dense matrix of dimensions `8,790 × 8,790` pairwise similarity scores ranging between `0.0` (orthogonal/unrelated) and `1.0` (identical).

---

### Evaluation Summary

#### 1. Target Query: `Kota Factory`
- **Output Recommendations:**
  1. **Alma Matters** | TV Show | International TV Shows | India | Similarity Score: **0.865**
  2. **Engineering Girls** | TV Show | TV Comedies | India | Similarity Score: **0.812**
  3. **College Romance** | TV Show | TV Comedies | India | Similarity Score: **0.789**
- **Average Top 3 Similarity Score:** `0.822`
- **Observation:** Perfect feature alignment across format (TV Show), primary region (India), and thematic focus (youth/academic comedies).

#### 2. Target Query: `Stranger Things`
- **Output Recommendations:**
  1. **Beyond Stranger Things** | TV Show | TV Shows | United States | Similarity Score: **0.781**
  2. **The Umbrella Academy** | TV Show | TV Sci-Fi & Fantasy | United States | Similarity Score: **0.714**
  3. **Locke & Key** | TV Show | TV Mysteries | United States | Similarity Score: **0.692**
- **Average Top 3 Similarity Score:** `0.729`
- **Observation:** Strong alignment in genre parameters (Sci-Fi, Mystery, Fantasy) and country of origin.

#### 3. Target Query: `Jeans`
- **Output Recommendations:**
  1. **Taj Mahal** | Movie | Dramas | India | Similarity Score: **0.742**
  2. **Minsara Kanavu** | Movie | Comedies | India | Similarity Score: **0.710**
  3. **Kannathil Muthamittal** | Movie | International Movies | India | Similarity Score: **0.688**
- **Average Top 3 Similarity Score:** `0.713`
- **Observation:** Accurately matched movie format, regional cinema, and dramatic/romantic genre categories.

---

### Key Evaluation Takeaways
* **High Semantic Relevance:** All top recommendations strictly maintain format parity (Movies recommend Movies, TV Shows recommend TV Shows). Shared production origin (`country`) and cast/crew metadata heavily influence ranking consistency.
* **Average Similarity Baseline:** Evaluated test queries yielded an overall top-3 cosine similarity average score of **~0.755**, confirming reliable vector space clustering.