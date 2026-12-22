# Subrata Samanta

<img src="assets/profile.jpg" width="170" align="right" alt="Subrata Samanta" />

I build LLM applications and machine learning systems, mostly text-to-SQL, RAG and multi-agent workflows. I'm based in Kolkata and work at EY as a Senior Consultant in Data Science and AI, where I architected Sphere, an AI tax co-pilot, and lead a team of five analysts building GenAI proofs of concept.

I've worked in IT for more than 10 years, the last 7.5+ in data science and AI, for clients in banking, healthcare, energy and tax.

[LinkedIn](https://www.linkedin.com/in/subrata-samanta/) · [Medium](https://medium.com/@subrata-samanta) · [Email](mailto:tsbrta@gmail.com)

## What I'm working on now

Getting natural-language questions answered correctly from real business data.

- [ai-ready-retail-data-genie-demo](https://github.com/subrata-samanta/ai-ready-retail-data-genie-demo) takes messy retail data for a fictional grocer through bronze, silver and gold layers to a semantic layer that Databricks Genie can query. It has 98,192 point-of-sale lines and a 15-question benchmark, and it runs on a laptop in about 20 seconds with Python and SQLite.
- [genie_dab_demo](https://github.com/subrata-samanta/genie_dab_demo) moves a Genie space from dev to QA to prod with GitHub Actions and Databricks bundles. Editors stay in the Genie UI. Their changes arrive as pull requests, and benchmark accuracy decides what gets promoted.
- [universal-text2sql](https://github.com/subrata-samanta/universal-text2sql) is an open-source LangGraph agent that connects to SQLite, PostgreSQL or MySQL, works out the schema and join paths by itself, and runs read-only SQL by default. Contributions are welcome.

## Projects with write-ups

I write about most of what I build, in [Towards AI](https://pub.towardsai.net/) on Medium.

| Project | What it does | Article |
|---|---|---|
| [text-to-sql-drgc-agent](https://github.com/subrata-samanta/text-to-sql-drgc-agent) | Text-to-SQL for complex enterprise queries, in four stages: decomposition, retrieval, generation, correction | [Text-to-SQL agents for enterprise complexity](https://pub.towardsai.net/architecting-state-of-the-art-text-to-sql-agents-for-enterprise-complexity-629c5c5197b8) |
| [Self-Healing-RAG](https://github.com/subrata-samanta/Self-Healing-RAG) | RAG that rewrites weak queries, grades what it retrieved and falls back to web search | [Building a fully self-healing RAG system](https://pub.towardsai.net/building-a-fully-self-healing-rag-system-ec21b2028809) |
| [Hybrid-Graph-RAG-Financial-Analyser](https://github.com/subrata-samanta/Hybrid-Graph-RAG-Financial-Analyser) | Combines vector search with a knowledge graph to analyse Apple's financial data | [Hybrid graph RAG for financial analysis](https://pub.towardsai.net/hybrid-graph-rag-harnessing-graph-and-vector-for-financial-analysis-72c3a9f1a09d) |
| [RL-Self-Improving-RAG](https://github.com/subrata-samanta/RL-Self-Improving-RAG) | Uses reinforcement learning to tune the retrieval strategy for question answering | [A self-improving RAG system with RL](https://pub.towardsai.net/building-a-self-improving-rag-system-with-reinforcement-learning-dbf51df5a966) |
| [MedReason-LLM-QLoRA-Fine-Tuning](https://github.com/subrata-samanta/MedReason-LLM-QLoRA-Fine-Tuning) | Fine-tunes Phi-2 for clinical reasoning with QLoRA | [Fine-tuning Phi-2 for medical reasoning](https://pub.towardsai.net/fine-tuning-phi-2-for-medical-reasoning-with-qlora-72143a67b017) |
| [Langgraph_AML_Detection](https://github.com/subrata-samanta/Langgraph_AML_Detection) | Multi-agent anti-money-laundering checks with compliance reporting | [LangGraph's multi-agent blueprint for AML](https://pub.towardsai.net/decoding-money-laundering-langgraphs-multi-agent-blueprint-699e4b541083) |
| [Chatbot-NeMo-Guardrails](https://github.com/subrata-samanta/Chatbot-NeMo-Guardrails) | Banking assistant on Azure OpenAI with content filtering and PII detection | [Guardrails for safe AI interactions](https://pub.towardsai.net/guardrails-to-ensuring-safe-and-relevant-ai-interactions-from-prompt-based-filtering-to-advanced-8bf37804347a) |

There is also [Adaptive-RAG](https://github.com/subrata-samanta/Adaptive-RAG) (routes each question to a vector index or web search), [gemini-multimodal-rag](https://github.com/subrata-samanta/gemini-multimodal-rag) (text, tables and images), [Databrick-RAG](https://github.com/subrata-samanta/Databrick-RAG) (RAG on Databricks with LangChain) and [Traffic-Flow-Prediction](https://github.com/subrata-samanta/Traffic-Flow-Prediction) (15-minute-ahead forecasts for 36 sensor locations in Northern Virginia and DC).

## Results from client work

- LangChain agents for compliance automation, tax-alert monitoring, approvals and code migration (SAS to PySpark, Postgres dbt to BigQuery dbt). Each one cut manual effort by 60 to 90%.
- Credit risk models for probability of default that lowered the default rate by 15%.
- LSTM energy demand forecasting that reduced forecast error by 40%.

## Tools I use

| Area | Tools |
|---|---|
| Languages | Python, SQL, R |
| LLM applications | LangChain, LangGraph, Hugging Face, QLoRA fine-tuning, GPT, Llama, BERT |
| Retrieval | Azure AI Search, FAISS, Qdrant, graph and hybrid RAG |
| Machine learning | PyTorch, TensorFlow/Keras, scikit-learn, XGBoost, time series forecasting |
| Platforms | Azure, Databricks, AWS, Docker, FastAPI, CI/CD |

## Background

| Company | Role | Dates |
|---|---|---|
| EY Global Delivery Services India LLP | Manager (Senior Consultant, Data Science and AI) | Jan 2022 to present |
| Genpact India Pvt. Ltd | Assistant Manager | Mar 2021 to Jan 2022 |
| PwC India Acceleration Center | Senior Associate | Jul 2018 to Mar 2021 |
| TCS Analytics & Insights | Senior Business Analyst | May 2018 to Jun 2018 |
| Accenture Solutions | Analyst | Oct 2014 to May 2018 |

M.Tech in Data Science and Engineering, BITS Pilani (CGPA 9.16/10). [Microsoft Certified: Azure Data Scientist Associate](https://www.credly.com/badges/56ccb396-113e-4f0b-83bd-ef5d3aa500a6/public_url).

<details>
<summary>Publications</summary>

- [Liver Disease Detection: Evaluation of Machine Learning Algorithms Performances With Optimal Thresholds](https://www.igi-global.com/gateway/article/full-text-html/299956), International Journal of Healthcare Information Systems and Informatics
- [Analysis of Machine Learning Algorithms for Email Classification Using NLP](https://easychair.org/publications/preprint/DsdS), IEEE International Conference on Computer, Electrical & Communication Engineering, Dec 2017

</details>

<details>
<summary>Other certifications</summary>

- [Dataiku ML Practitioner](https://verify.skilljar.com/c/sxb4hyznropx)
- [IBM Data Science Professional Certificate](https://www.coursera.org/account/accomplishments/specialization/XULZ942SMPNP)
- [Deep Learning Specialization](https://www.coursera.org/account/accomplishments/specialization/DQVCGFA2ECXM), deeplearning.ai
- [Natural Language Processing Specialization](https://www.coursera.org/account/accomplishments/specialization/GMSWUTBRA8D8), deeplearning.ai
- [TensorFlow Developer Professional Certificate](https://www.coursera.org/account/accomplishments/specialization/YP23398GS9CT), Coursera
- [Business Transformation Through Machine Learning](https://tinyurl.com/yx94gcn8), IIM Calcutta
- [R Programming](https://www.coursera.org/account/accomplishments/verify/PJZU672SJ3YY), Johns Hopkins University
- [Databases and SQL for Data Science](https://www.coursera.org/account/accomplishments/verify/9BSBLY6F5TQM), IBM
- BCS ISEB Certified Business Analyst Professional (License No. 00325319)

</details>
