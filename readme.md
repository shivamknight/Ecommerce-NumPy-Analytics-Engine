# 📊 E-Commerce Retail & Fraud Analytics Engine (NumPy Native)

A high-performance, production-grade retail analytics and fraud detection engine built completely from scratch using native **NumPy vectorization**. This project demonstrates advanced data engineering practices by processing massive customer transaction logs with zero Python loops, ensuring C-level execution speed.

## 🚀 Key Engineering Paradigms Used
* **Zero-Loop Architecture:** Eliminated Python iterative bottlenecks entirely via native array vectorization.
* **Dynamic Masking & Fancy Indexing:** Leveraged multi-conditional logical masks and 1D tuple parsing for non-copy risk audits.
* **Memory Management Optimization:** Forced explicit hard memory isolation paths (`.copy()`) to prevent state corruption in transactional pipelines.

## 🛠️ Data Pipeline Architecture
* **Phase 1:** Metadata Verification & Data Integrity Audit.
* **Phase 2:** Vectorized Feature Engineering (`Total_Revenue` creation & `np.hstack`).
* **Phase 3:** High-Performance Data Filtering (Boolean Masking & `np.where`).
* **Phase 4:** Axis-Based Strategic Analytics (`axis=0` and `axis=1` evaluations).
* **Phase 5:** Production Sorting & Ranking using `np.argsort()` and reverse slicing `[::-1]`.

