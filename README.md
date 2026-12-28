# Ali Raza · AI/ML Engineer

I build Python applications for document search, fraud detection and demand forecasting. My work starts with a decision a team needs to make and a baseline the model has to beat.

**Open to AI/ML roles in Pakistan, Saudi Arabia and Qatar**  
[Portfolio](https://alirazaml.me) · [LinkedIn](https://www.linkedin.com/in/aliraza-ai-dev/) · [alirazaaimlengineer@gmail.com](mailto:alirazaaimlengineer@gmail.com)

`Python` `SQL` `scikit-learn` `XGBoost` `FastAPI` `NLP` `RAG`

**Project boards** · [Applied ML](https://github.com/users/aliraza-ai-dev/projects/2) · [Generative AI & NLP](https://github.com/users/aliraza-ai-dev/projects/3) · [Engineering roadmap](https://github.com/users/aliraza-ai-dev/projects/4)

<details>
<summary><strong>Browse repositories by category</strong></summary>

| Category | Repositories |
| --- | --- |
| Applied machine learning | [RetainIQ](https://github.com/aliraza-ai-dev/retainiq) · [StockSense](https://github.com/aliraza-ai-dev/stocksense) · [FraudLens](https://github.com/aliraza-ai-dev/fraudlens) · [PumpWatch](https://github.com/aliraza-ai-dev/pumpwatch) · [RepoPulse](https://github.com/aliraza-ai-dev/repopulse) · [BuildSense](https://github.com/aliraza-ai-dev/buildsense) |
| AI and retrieval | [Contract intelligence](https://github.com/aliraza-ai-dev/ali-raza-portfolio/tree/main/contract-intelligence) · [QueryGenie](https://github.com/aliraza-ai-dev/querygenie) · [InsightForge](https://github.com/aliraza-ai-dev/insightforge) · [AI Avatar](https://github.com/aliraza-ai-dev/ai-talking-avatar-generator) |
| ML operations and payments | [DriftGuard](https://github.com/aliraza-ai-dev/driftguard) · [ClearRoute](https://github.com/aliraza-ai-dev/clearroute-finops-engine) |
| Energy and logistics | [Well production](https://github.com/aliraza-ai-dev/well-production-opex-workbench) · [Grid load](https://github.com/aliraza-ai-dev/energy-grid-load-risk-workbench) · [Terminal operations](https://github.com/aliraza-ai-dev/terminal-throughput-demurrage-workbench) · [Freight](https://github.com/aliraza-ai-dev/global-logistics-delay-workbench) · [Inventory](https://github.com/aliraza-ai-dev/inventory-stockout-risk-workbench) |
| Business and healthcare analytics | [Credit risk](https://github.com/aliraza-ai-dev/credit-risk-stress-workbench) · [ICU capacity](https://github.com/aliraza-ai-dev/healthcare-icu-capacity-workbench) · [SaaS](https://github.com/aliraza-ai-dev/saas-revenue-churn-workbench) · [E-commerce](https://github.com/aliraza-ai-dev/ecommerce-fraud-returns-workbench) · [Customer LTV](https://github.com/aliraza-ai-dev/customer-ltv-churn-workbench) · [Data Analyzer](https://github.com/aliraza-ai-dev/digital-bhera-ai-data-analyzer) |
| Mobile applications | [Aura AI](https://github.com/aliraza-ai-dev/aura-ai) · [InsightBoard](https://github.com/aliraza-ai-dev/insightboard) · [Noor](https://github.com/aliraza-ai-dev/noor-app) · [FitGenius](https://github.com/aliraza-ai-dev/fitgenius) |

</details>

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
