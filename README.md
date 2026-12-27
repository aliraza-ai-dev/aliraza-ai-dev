# Ali Raza

**AI/ML Engineer · Applied Machine Learning · NLP & Retrieval**

[Portfolio](https://alirazaml.me) · [LinkedIn](https://www.linkedin.com/in/aliraza-ai-dev/) · [alirazaaimlengineer@gmail.com](mailto:alirazaaimlengineer@gmail.com)

Based in Pakistan · Open to AI/ML engineering roles in Pakistan, Saudi Arabia and Qatar

I build machine learning systems that help teams decide which customers to contact, how much stock to order and where to find evidence in a contract. My background in Python backend development and SQL helps me turn experiments into APIs and interactive tools.

## Featured work

### [CiteLane](https://github.com/aliraza-ai-dev/ali-raza-portfolio/tree/main/contract-intelligence/CiteLane) · Contract research with local RAG

I built a retrieval pipeline over **2,788 excerpts from 432 contracts**. It sends up to three passages to a local language model and withholds the draft if any cited passage ID or quotation fails validation.

The expected topic appeared in the retrieved context in **85.21% of 2,292 benchmark trials**. This measures retrieval coverage. Generated answers still need human review.

[Explore the four contract intelligence projects](https://github.com/aliraza-ai-dev/ali-raza-portfolio/tree/main/contract-intelligence) · [Inspect the citation checks](https://github.com/aliraza-ai-dev/ali-raza-portfolio/blob/main/contract-intelligence/CiteLane/rag.py)

### [RetainIQ](https://github.com/aliraza-ai-dev/retainiq) · Telecom churn prediction

If a retention team can contact only 100 customers, who should it call? On 628 held-out accounts, my random forest ranked **75 of 98 customers who churned** in the top 100. A rule targeting the least frequent callers found 42.

[View the notebook](https://github.com/aliraza-ai-dev/retainiq/blob/main/RetainIQ.ipynb)

### [StockSense](https://github.com/aliraza-ai-dev/stocksense) · Retail forecasting and replenishment

I compared four forecasting methods across ten UK retail products. ARIMA had the lowest 30-day forecast error but tended to underestimate sales. Adding a 20% stock buffer reduced **simulated inventory mismatch cost by 28.45%** on held-out periods under the study’s cost assumptions.

### [FraudLens](https://github.com/aliraza-ai-dev/fraudlens) · Payment fraud detection

I tested transaction rankings against a daily limit of 20 manual reviews. Across ten test days of synthetic wallet payments, **XGBoost flagged 86 fraudulent transactions** compared with 33 for a rule that prioritized the largest payments.

## Technical toolkit

| Area | Tools and methods |
| --- | --- |
| Machine learning | Python, scikit-learn, XGBoost, classification, regression, clustering, time-series forecasting |
| NLP and retrieval | TF-IDF, BM25, latent semantic analysis, cosine similarity, RAG, Ollama |
| Data engineering | SQL, Oracle, MySQL, SQLite, pandas, NumPy, ETL pipelines |
| Software engineering | FastAPI, Flask, REST APIs, automated testing, Git, Docker basics |

## More projects

- [PumpWatch](https://github.com/aliraza-ai-dev/pumpwatch) — Investigating why a classifier with perfect ranking still missed 107 weak leaks under a different operating condition.
- [RepoPulse](https://github.com/aliraza-ai-dev/repopulse) — Estimating time to first external review from 3,688 public scikit-learn pull requests.
