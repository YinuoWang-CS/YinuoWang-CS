<div align="center">

<img src="./assets/banner.svg" width="100%" alt="Wang Yinuo - Game Boy Pixel Banner"/>

<img src="https://readme-typing-svg.demolab.com?font=Press+Start+2P&size=13&duration=2800&pause=800&color=3b5dc9&center=true&vCenter=true&width=760&lines=Loading+player+data...;Teacher+%E2%86%92+CS+MSc+(CGPA+3.81)%3A+class+change+complete!;RAG+%26+MCP+Agents+%C2%B7+SQL+%26+Tableau+%C2%B7+Java+Backend;Rigorous+Evaluation+%C2%B7+Clean+Architecture+%C2%B7+Real+Decisions." alt="typing"/>

</div>

<img src="./assets/player.svg" width="100%" alt="PLAYER INFO"/>

```text
NAME   : Wang Yinuo (王艺诺 · Yenak)
CLASS  : AI / RAG Engineer  ·  Data & BI Analyst  ·  Java Backend
GUILD  : MSc Computer Science @ Universiti Putra Malaysia (2025.03–2027.02 · CGPA 3.81/4.00)
ORIGIN : BA in Teaching Chinese as a Second Language @ BLCU (2015.09–2019.07)
SKILL  : Cited RAG & MCP · SQL & Experimentation · PyTorch NLP · Spring Boot
LORE   : Ex-Sina Weibo Product Ops & Teacher → builds systems backed by statistical proof
STATUS : ▶ Open to 2027 Full-Time & Intern Roles (China / Malaysia / Global)
```

<img src="./assets/inventory.svg" width="100%" alt="INVENTORY"/>

**⚔️ Weapons (Core Languages)**

![Python](https://img.shields.io/badge/Python-3b5dc9?style=for-the-badge&logo=python&logoColor=ffffff)
![SQL](https://img.shields.io/badge/SQL-b13e53?style=for-the-badge&logo=postgresql&logoColor=ffffff)
![Java_21](https://img.shields.io/badge/Java_21-ef7d57?style=for-the-badge&logo=openjdk&logoColor=ffffff)

**🛡️ Gear (AI, Data & Engineering Stack)**

![LangChain](https://img.shields.io/badge/LangChain-257179?style=for-the-badge&logo=chainlink&logoColor=ffffff)
![Chroma_RAG](https://img.shields.io/badge/Chroma_&_RAG-5d275d?style=for-the-badge&logo=databricks&logoColor=ffffff)
![FastMCP](https://img.shields.io/badge/MCP_Server-b13e53?style=for-the-badge&logo=anthropic&logoColor=ffffff)
![PyTorch](https://img.shields.io/badge/PyTorch-ef7d57?style=for-the-badge&logo=pytorch&logoColor=ffffff)
![Hugging_Face](https://img.shields.io/badge/Hugging_Face-3b5dc9?style=for-the-badge&logo=huggingface&logoColor=ffffff)
![scikit-learn](https://img.shields.io/badge/scikit--learn-38b764?style=for-the-badge&logo=scikitlearn&logoColor=ffffff)
![pandas](https://img.shields.io/badge/pandas_&_SciPy-c8871a?style=for-the-badge&logo=pandas&logoColor=ffffff)
![Tableau](https://img.shields.io/badge/Tableau-7c3fa6?style=for-the-badge&logo=tableau&logoColor=ffffff)
![Excel](https://img.shields.io/badge/Excel-1f8a8a?style=for-the-badge&logo=googlesheets&logoColor=ffffff)
![Spring_Boot](https://img.shields.io/badge/Spring_Boot_3.5-3b5dc9?style=for-the-badge&logo=springboot&logoColor=ffffff)
![MySQL](https://img.shields.io/badge/MySQL_8-257179?style=for-the-badge&logo=mysql&logoColor=ffffff)
![Docker](https://img.shields.io/badge/Docker-5d275d?style=for-the-badge&logo=docker&logoColor=ffffff)
![Git](https://img.shields.io/badge/Git-b13e53?style=for-the-badge&logo=git&logoColor=ffffff)

<img src="./assets/quests.svg" width="100%" alt="QUEST LOG"/>

> 👾 **SELECT A CARTRIDGE** — Click any pixel block below to jump straight into the repository, or expand the **Architecture & Method Codex** underneath for full design trade-offs. 🔊 Want the 8-bit click sounds? Open the [portfolio site](https://yinuowang-cs.github.io/).

<p align="center">
  <a href="https://github.com/YinuoWang-CS/ran-spec-rag">
    <img src="./assets/card_rag.svg" width="49%" alt="Quest 01: 3GPP 5G Spec RAG Assistant"/>
  </a>
  <a href="https://github.com/YinuoWang-CS/procurement-spend-insights">
    <img src="./assets/card_procurement.svg" width="49%" alt="Quest 02: Procurement Spend & Text-to-SQL AI"/>
  </a>
</p>
<p align="center">
  <a href="https://github.com/YinuoWang-CS/molecular-property-prediction">
    <img src="./assets/card_mol.svg" width="49%" alt="Quest 03: Molecular Property Prediction (ECFP4 vs GNN)"/>
  </a>
  <a href="https://github.com/YinuoWang-CS/ab-test-cookie-cats">
    <img src="./assets/card_abtest.svg" width="49%" alt="Quest 04: Cookie Cats A/B Test on 90,188 Players"/>
  </a>
</p>
<p align="center">
  <a href="https://github.com/YinuoWang-CS/chinese-review-insights">
    <img src="./assets/card_reviews.svg" width="49%" alt="Quest 05: Chinese E-Commerce Review Insights"/>
  </a>
  <a href="https://github.com/YinuoWang-CS/mini-wallet">
    <img src="./assets/card_wallet.svg" width="49%" alt="Quest 06: Mini Wallet Spring Boot Backend"/>
  </a>
</p>
<p align="center">
  <a href="https://yinuowang-cs.github.io/#research">
    <img src="./assets/card_thesis.svg" width="99%" alt="Boss Fight: UPM MSc Thesis — Lightweight BERT + Sparsemax"/>
  </a>
</p>

### 🕹️ Architecture & Design Codex (Why Do This · Architecture · Why This Method)

<details>
<summary><b>📡 Quest 01 — RAN Spec Assistant: Cited RAG & MCP Server over 3GPP 5G Specs (Hit@4 75% → 100%, 45/45 Traps Refused)</b></summary>
<br/>

- **Why Do This:** Telecom engineers look up hundreds of pages of dense 3GPP standards (`TS 38.300`, `TS 38.401`) where hallucinated answers or wrong clause numbers break protocol compliance.
- **System Architecture:** `3GPP .docx Parser (Heading-hierarchy & 1-definition-per-chunk split)` → `Dual Index: Chroma (nomic-embed-text) + Custom-tokenized BM25` → `Reciprocal Rank Fusion (RRF) + BAAI/bge-reranker-base Cross-Encoder` → `Grounded Citation Prompt (qwen2.5)` + `FastMCP stdio Server for Claude Desktop`.
- **Why This Method:** Pure vector search misses exact acronyms (`gNB-DU`, `LDPC`, `RRC_INACTIVE`), while pure BM25 collapses on paraphrased questions (5–10% Hit@4). Hybrid RRF merges both without fragile score calibration, and cross-encoder re-ranking rescues single-retriever hits. Paired comparisons use **bootstrap 95% CIs and Holm-corrected exact McNemar tests** rather than noisy eyeball diffs.
- **Verified Outcomes:** On 20 spec-term questions, **Hit@4 rose from 75% (v1) to 100% (v3)** and **answer accuracy from 75% to 90%**; on the 160-question benchmark, **hybrid beat vector search significantly (84.4% vs. 77.5%, Holm *p* = 0.044)**; refused **45/45 (100%)** out-of-scope trap questions. → [**Repo**](https://github.com/YinuoWang-CS/ran-spec-rag)
</details>

<details>
<summary><b>📊 Quest 02 — Public Procurement Spend Analytics & Guardrailed Text-to-SQL Assistant ($5.38B Scoped, ~$105M Savings, AI Acc 66.7% → 88.9%)</b></summary>
<br/>

- **Why Do This:** Procurement teams drown in dirty PO lines and struggle to size off-contract leakage ("maverick spend") or let non-SQL buyers query data safely without hallucinated numbers.
- **System Architecture:** `344,504 Raw California POs` → `Python + Excel Dual Reconciliation (dedup, quality flags, 24,727→23,868 supplier normalization)` → `Scope Gate ($150.44B → $5.38B addressable goods)` → `12 SQLite CTE/Window Queries` → `Tableau Drill-Down Dashboard (KPI → Category → Dept → Supplier → PO)` + `Read-Only Single-SELECT Text-to-SQL Agent with Self-Correction`.
- **Why This Method:** First-pass naive totals produced a meaningless "2.2% contract adoption" because **74.2% (\$111B)** of valid spend was non-addressable Medi-Cal health plan contracts in one department. Scoping to addressable goods (`255,824` lines, **\$5.38B**) revealed actionable category levers. For the LLM SQL agent, injecting domain rules, real column values, and 1-step error-feedback retry under a read-only 30s connection eliminated destructive SQL and boosted reliability.
- **Verified Outcomes:** **39.9%** goods contract adoption, **\$1.64B** off-contract spend in categories with existing contracts, **~\$105M** price savings across 106 commodities; Text-to-SQL accuracy on 36 business questions climbed **66.7% → 86.1% → 88.9%** with **100% (8/8)** out-of-scope traps refused. → [**Repo**](https://github.com/YinuoWang-CS/procurement-spend-insights) · [**Live Tableau Dashboard**](https://public.tableau.com/views/procurement-spend-insights/Dashboard1)
</details>

<details>
<summary><b>🧪 Quest 03 — Molecular Property Prediction for Drug Safety: Fingerprints vs. GNNs (+0.248 Split Inflation Exposed, 6× Faster)</b></summary>
<br/>

- **Why Do This:** Drug-safety benchmarks often claim near-0.95 ROC-AUC using random train/test splits that leak near-identical chemical analogues across folds, giving false confidence before wet-lab screening.
- **System Architecture:** `MoleculeNet Raw SMILES (Tox21: 7,823 compounds × 12 assays; BBBP: 1,975 compounds)` → `RDKit Canonicalization & Deduplication` → `Zero-Leakage Bemis-Murcko Scaffold Split (80/10/10)` → `2,048-bit Morgan ECFP4 + 10 Physicochemical Descriptors (LR / RF / HistGB)` vs. `PyTorch Geometric 3-Layer GCN & GIN with Masked Pos-Weighted BCE Loss` → `Morgan Bit-to-Substructure Attribution`.
- **Why This Method:** Grouping by Bemis-Murcko ring scaffolds forces evaluation on unseen chemical series (0 shared scaffolds verified). On Tox21 (17% missing labels), **masked BCE loss** prevents teaching the model that *"untested (`NaN`) = safe (`0`)"*, and **PR-AUC** is tracked alongside ROC-AUC for rare-positive assays (down to 2.9%).
- **Verified Outcomes:** Exposed **+0.236 to +0.248 ROC-AUC inflation** under random splitting on BBBP (`0.953` random vs. `0.717` scaffold); under rigorous scaffold evaluation, **Random Forest fingerprints beat both GCN and GIN** on Tox21 (**0.781** vs. 0.756 / 0.747) and BBBP (**0.717** vs. 0.663 / 0.690) while training **6× faster** and mapping predictions directly to toxic substructures. → [**Repo**](https://github.com/YinuoWang-CS/molecular-property-prediction)
</details>

<details>
<summary><b>🎲 Quest 04 — Cookie Cats Progression Gate A/B Test on 90,188 Players (D7 Retention −0.82 pp, Holm p = 0.005 → Do Not Ship)</b></summary>
<br/>

- **Why Do This:** Moving a mobile game's first forced pause from level 30 to level 40 sounds player-friendly, but shipping on intuition or uncorrected p-values risks silent retention loss.
- **System Architecture:** `90,189 Raw Players (1 extreme 49,854-round logging outlier filtered → 90,188)` → `Guardrail Checks: Chi-Square Sample Ratio Mismatch (SRM) & MDE Power Calculation` → `Two-Proportion Z-Tests + 10,000-Sample Bootstrap CIs (D1/D7 Retention) + Mann-Whitney U (Skewed Game Rounds)` → `Holm Step-Down FWER Correction`.
- **Why This Method:** Checking SRM first caught an assignment imbalance (`49.6%` vs. `50.4%`, *p* = 0.009); game rounds follow a heavy right-skewed distribution where t-tests fail, requiring Mann-Whitney U + bootstrap; Holm correction controls family-wise false positives across 3 co-evaluated metrics with higher power than Bonferroni.
- **Verified Outcomes:** Moving the gate to level 40 **cut 7-day retention from 19.02% to 18.20% (−0.82 pp, 95% CI [−1.33, −0.31] pp, Holm-adjusted *p* = 0.005)** — ~820 lost weekly players per 100K installs. Recommendation: **Do not ship**. → [**Repo**](https://github.com/YinuoWang-CS/ab-test-cookie-cats)
</details>

<details>
<summary><b>🛍️ Quest 05 — Chinese E-Commerce Review Insights Pipeline (62,742 Reviews, 5-Table SQL Schema & Tableau Dashboard)</b></summary>
<br/>

- **Why Do This:** Star ratings hide *why* buyers churn; category managers need complaint drivers separated from dataset sampling artifacts.
- **System Architecture:** `62,774 Raw Reviews → 62,742 Clean (dedup, conflicting-label removal, noise flags)` → `Jieba Tokenization & 13-Theme Tagging` → `Normalized 5-Table Schema (SQLite 3 & MariaDB 10.11)` → `10 CTE & Window-Function SQL Queries` → `Tableau Public Dashboard`.
- **Why This Method:** Exploratory checks revealed 7 of 10 categories were artificially balanced 50/50 positive/negative, making raw negative rates meaningless. Measuring **within-category negative-minus-positive mention rate deltas (pp)** with SQL `ROW_NUMBER() OVER (PARTITION BY category_id ...)` isolated true complaint drivers.
- **Verified Outcomes:** Pinpointed tablet after-sales service complaints (**22.9% negative vs. 4.3% positive, +18.6 pp**), water-heater hidden installation fees (+29.0 pp price, +23.0 pp installation), and a real-time CS alert rule (**72%** of ultra-short reviews ≤10 chars are negative). → [**Repo**](https://github.com/YinuoWang-CS/chinese-review-insights) · [**Live Tableau Dashboard**](https://public.tableau.com/app/profile/wang.yinuo7564/viz/ChineseReviewInsights/Overview)
</details>

<details>
<summary><b>💰 Quest 06 — Mini Wallet Backend: Concurrency-Safe Double-Entry Ledger (Java 21 · Spring Boot 3.5 · MySQL 8 · Docker)</b></summary>
<br/>

- **Why Do This:** Naive `read-balance → subtract → save` wallet endpoints lose money under concurrent requests, deadlock on simultaneous `A→B` / `B→A` transfers, and double-charge on network retries.
- **System Architecture:** `Spring Security JWT + BCrypt Auth` → `10 REST Endpoints` → `@Transactional WalletService` (`Ordered SELECT ... FOR UPDATE` + `(user_id, idempotency_key)` Unique Constraint + `SYSTEM` Counterparty Double-Entry `DEBIT`/`CREDIT` Ledger) → `MySQL 8 + Flyway Migrations + Docker Compose`.
- **Why This Method:** `BigDecimal` / `DECIMAL(19,2)` prevents floating-point drift; locking accounts strictly in ascending `account_id` order breaks circular wait so bidirectional transfers cannot deadlock; double-entry bookkeeping enables deterministic `balance == SUM(CREDIT) − SUM(DEBIT)` reconciliation.
- **Verified Outcomes:** Passed full JUnit 5 + MockMvc test suite including an **8-thread × 100 concurrent bidirectional transfer stress test** with **0 deadlocks, 0 duplicate charges (409 on payload mismatch), and 0 cent balance drift**. → [**Repo**](https://github.com/YinuoWang-CS/mini-wallet)
</details>

<details>
<summary><b>⚔️ Boss Fight & Bonus Quests — MSc Thesis (9.1× Faster BERT+Sparsemax), SVR Evolutionary Tuning, CDC 445K Screening</b></summary>
<br/>

- **MSc Thesis (UPM):** Re-implemented Xiao & Luo (2024, *IEEE Access*) stacked `BERT + CTM + Bi-GRU + Attention` in PyTorch; discovered & fixed **11.7% train-test leakage** in official `SMP2020-EWECT` (`32,475` clean posts); showed across `7 configs × 3 seeds` all fine-tuned variants sit within **0.29 macro-F1 pts**. Proposed **`BERT + Sparsemax`** with non-inferior accuracy (**9.1× faster per batch, 17.9× per post**) and proved via erasure + 3-rater blind human study (Krippendorff's α) that 55–72% of top attention weights hit punctuation.
- **SVR Hyperparameter Tuning (Sole Developer, 30-Run Study):** Compared Differential Evolution, real-coded GA, and Random Search (512-eval budget, 5-fold CV) on UCI building heating load: cut test RMSE **2.15 → 0.47 kWh/m² ($R^2 = 0.998$)**; Holm-corrected Mann-Whitney U (*p* ≥ 0.14) showed metaheuristics did not beat **6× faster** Random Search.
- **[Heart Disease Risk Screening](https://github.com/YinuoWang-CS/Heart-Disease-Prediction) (Project Lead):** 445,132 CDC BRFSS records; hybrid feature selection (`40 → 16` features), `SMOTENC` + `SVM` (**0.85 AUC-ROC**), deployed via **Streamlit**.
- **Amazon India Review Mining (Sole Developer):** Unnested 8,927 clean reviews from 20,336 raw records, flagged a 25% negative outlier in Home Improvement, and trained a Random Forest rating predictor (**MAE 0.172**, +80% $R^2$ over linear baseline).
</details>

<img src="./assets/stats.svg" width="100%" alt="STATS"/>

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=YinuoWang-CS&show_icons=true&hide_border=false&bg_color=1a1c2c&title_color=ffcd75&text_color=f4f4f4&icon_color=ef7d57&border_color=3b5dc9&border_radius=0" alt="stats"/>
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=YinuoWang-CS&layout=compact&bg_color=1a1c2c&title_color=73eff7&text_color=f4f4f4&border_color=3b5dc9&border_radius=0" alt="top langs"/>

<img src="https://raw.githubusercontent.com/YinuoWang-CS/YinuoWang-CS/output/snake-gameboy.svg" width="100%" alt="snake eating contributions"/>

</div>

<img src="./assets/save.svg" width="100%" alt="SAVE POINT"/>

<div align="center">

[![Website](https://img.shields.io/badge/Portfolio_Website-3b5dc9?style=for-the-badge&logo=googlechrome&logoColor=ffffff)](https://yinuowang-cs.github.io/)
[![Tableau](https://img.shields.io/badge/Tableau_Public-ef7d57?style=for-the-badge&logo=tableau&logoColor=ffffff)](https://public.tableau.com/app/profile/wang.yinuo7564/vizzes)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-257179?style=for-the-badge&logo=linkedin&logoColor=ffffff)](https://www.linkedin.com/in/wangyenak/)
[![Email](https://img.shields.io/badge/Email-b13e53?style=for-the-badge&logo=gmail&logoColor=ffffff)](mailto:wangyenak@gmail.com)

<img src="./assets/gamesaved.svg" width="100%" alt="GAME SAVED. CONTINUE?"/>

</div>
