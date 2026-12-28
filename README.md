# Ali Raza · AI/ML Engineer

I build Python applications for document search, fraud detection and demand forecasting. My work starts with a decision a team needs to make and a baseline the model has to beat.

**Open to AI/ML roles in Pakistan, Saudi Arabia and Qatar**  
[Portfolio](https://alirazaml.me) · [LinkedIn](https://www.linkedin.com/in/aliraza-ai-dev/) · [alirazaaimlengineer@gmail.com](mailto:alirazaaimlengineer@gmail.com)

`Python` `SQL` `scikit-learn` `XGBoost` `FastAPI` `NLP` `RAG`

## Selected projects

| Project | Decision | Result |
| --- | --- | --- |
| [RetainIQ](https://github.com/aliraza-ai-dev/retainiq) | Which 100 telecom customers should the team contact? | A random forest identified **75 of 98 churners** in 628 held-out accounts. A low-usage rule found 42. |
| [FraudLens](https://github.com/aliraza-ai-dev/fraudlens) | Which 20 payments should analysts review each day? | XGBoost caught **86 frauds vs. 33** for the largest-payment rule over ten days of synthetic transactions. |
| [StockSense](https://github.com/aliraza-ai-dev/stocksense) | How much extra inventory should a retailer carry? | A 20% buffer reduced **simulated mismatch cost by 28.45%** on held-out periods across ten UK products. |
| [PumpWatch](https://github.com/aliraza-ai-dev/pumpwatch) | Does a leak detector work under different operating conditions? | Despite perfect ranking, the selected threshold **missed 107 weak leaks** on the test rig. |
| [RepoPulse](https://github.com/aliraza-ai-dev/repopulse) | How long might a pull request wait for its first external review? | Evaluated review-time predictions using opening metadata from **3,688 scikit-learn pull requests**. |

## [CiteLane](https://github.com/aliraza-ai-dev/ali-raza-portfolio/tree/main/contract-intelligence/CiteLane) · Contract research with local RAG

I built a pipeline that retrieves evidence from **2,788 excerpts across 432 contracts**. It withholds a draft if a citation points outside the retrieved passages or a quotation does not match the source.

```mermaid
flowchart LR
  A[Question + contract] --> B[Retrieve up to 3 passages]
  B --> C[Local LLM]
  C --> D{Quotes match?}
  D -->|Yes| E[Human review]
  D -->|No| F[Withhold draft]
```

The expected topic appeared in **85.21% of 2,292 retrieval trials**. Generated answer quality still needs independent evaluation.

[Explore the four NLP projects](https://github.com/aliraza-ai-dev/ali-raza-portfolio/tree/main/contract-intelligence) · [Review the citation checks](https://github.com/aliraza-ai-dev/ali-raza-portfolio/blob/main/contract-intelligence/CiteLane/rag.py)

## Dashboard previews

| [RetainIQ · Outreach prioritization](https://github.com/aliraza-ai-dev/retainiq) | [StockSense · Replenishment planning](https://github.com/aliraza-ai-dev/stocksense) |
| --- | --- |
| [![RetainIQ dashboard](https://raw.githubusercontent.com/aliraza-ai-dev/retainiq/main/preview.png)](https://github.com/aliraza-ai-dev/retainiq) | [![StockSense dashboard](https://raw.githubusercontent.com/aliraza-ai-dev/stocksense/main/preview.png)](https://github.com/aliraza-ai-dev/stocksense) |

<details>
<summary><strong>Technical toolkit</strong></summary>

| Area | Tools and methods |
| --- | --- |
| Machine learning | Python, scikit-learn, XGBoost, classification, regression, clustering, time-series forecasting |
| NLP and retrieval | TF-IDF, BM25, latent semantic analysis, cosine similarity, RAG, Ollama |
| Data engineering | SQL, Oracle, MySQL, SQLite, pandas, NumPy, ETL pipelines |
| Software engineering | FastAPI, Flask, REST APIs, automated testing, Git, Docker basics |

</details>
