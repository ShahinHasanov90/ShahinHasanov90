<h1 align="center">Shahin Hasanov</h1>
<h3 align="center">AI Risk Systems Architect</h3>
<p align="center">Customs Intelligence Platforms &middot; Trade Fraud Detection &middot; BorderTech Systems</p>

<p align="center">
  <a href="mailto:apucalip@gmail.com"><img src="https://img.shields.io/badge/Email-apucalip%40gmail.com-red?style=flat-square&logo=gmail&logoColor=white" /></a>
  <a href="https://linkedin.com/in/shahin-hasanov"><img src="https://img.shields.io/badge/LinkedIn-shahin--hasanov-blue?style=flat-square&logo=linkedin&logoColor=white" /></a>
</p>

---

I architect production intelligence systems for customs and trade operations — risk scoring platforms, fraud detection engines, and multilingual NLP pipelines processing **100K+ declarations daily** with sub-100ms decisioning.

```
Trade Declarations ──► Ingestion Pipeline ──► Risk Scoring Engine ──► Fraud Intelligence
     100K+/day              ETL + Validation       12 threat vectors       ML + Rules + SHAP
                            HS code enrichment      real-time + batch      explainable decisions
                            entity resolution       composite scoring      alerting + audit trail
```

Specialized in **GovTech / FinTech / BorderTech** — building systems where false negatives cost governments billions and false positives waste inspection resources.

---

### Flagship Platform

| System | Role |
|--------|------|
| [sovereign-risk-platform](https://github.com/ShahinHasanov90/sovereign-risk-platform) | Streamlit app for customs risk-pattern analysis on declaration exports. 12 risk types, pattern matching, visual reports. |

### Intelligence Engines

| System | Language | Role |
|--------|----------|------|
| [trade-intelligence-graph](https://github.com/ShahinHasanov90/trade-intelligence-graph) | Python | Graph-based fraud ring detection. Community detection, centrality, risk propagation. GraphQL API. |
| [trade-fraud-intelligence](https://github.com/ShahinHasanov90/trade-fraud-intelligence) | Python | Ensemble fraud detection. Isolation Forest + XGBoost + SHAP explainability. |
| [streaming-risk-sentinel](https://github.com/ShahinHasanov90/streaming-risk-sentinel) | Python | Kafka-native streaming anomaly detection. Sliding windows, online ML. |
| [sanctions-screening-engine](https://github.com/ShahinHasanov90/sanctions-screening-engine) | Java | Sanctions list screening with fuzzy and phonetic matching. OFAC/EU/UN. |
| [hs-code-classifier](https://github.com/ShahinHasanov90/hs-code-classifier) | Python | ML-powered HS code classification. Hierarchical TF-IDF + LightGBM. |
| [customs-geo-intelligence](https://github.com/ShahinHasanov90/customs-geo-intelligence) | Python | Geospatial trade route analysis. Route risk scoring, sanctions zone checking, port congestion. Folium. |
| [trade-llm-assistant](https://github.com/ShahinHasanov90/trade-llm-assistant) | Python | RAG-based LLM assistant for brokers. Multi-provider, tool calls, citation-grounded answers. |
| [trade-record-linker](https://github.com/ShahinHasanov90/trade-record-linker) | Python | Record linkage for noisy customs data. Blocking, comparators, rule-based + ML classifiers. |

### Infrastructure & Services

| System | Language | Role |
|--------|----------|------|
| [trade-data-pipeline](https://github.com/ShahinHasanov90/trade-data-pipeline) | Python | ETL pipeline. Parallel extraction, validation, enrichment, PostgreSQL upsert. Reproducible benchmark script. |
| [customs-data-warehouse](https://github.com/ShahinHasanov90/customs-data-warehouse) | SQL/dbt | Star schema data warehouse with dbt transformations and analytical views. |
| [trade-flow-monitor](https://github.com/ShahinHasanov90/trade-flow-monitor) | Go | Data flow monitoring agent. Ingestion rate, freshness, schema drift, Prometheus. |
| [trade-protocol-buffer](https://github.com/ShahinHasanov90/trade-protocol-buffer) | Go/gRPC | Protocol Buffer schemas for standardized trade data exchange. |
| [cargo-tracking-api](https://github.com/ShahinHasanov90/cargo-tracking-api) | Rust | High-performance cargo tracking with milestone and customs clearance tracking. |
| [risk-operations-console](https://github.com/ShahinHasanov90/risk-operations-console) | Python/React | Analyst-facing operations console. Risk heatmaps, anomaly timelines. |
| [trade-event-bus](https://github.com/ShahinHasanov90/trade-event-bus) | Kotlin/Ktor | Event-driven trade message broker. Pub/sub, event replay, SSE streaming, webhook dispatch. |
| [trade-audit-logger](https://github.com/ShahinHasanov90/trade-audit-logger) | Go | Append-only audit log service with SHA-256 hash chaining. Tamper-evident, compliance-ready export. |
| [customs-config-server](https://github.com/ShahinHasanov90/customs-config-server) | Java/Spring | Centralized configuration server for customs microservices. Versioned configs, change audit trail. |
| [customs-notification-hub](https://github.com/ShahinHasanov90/customs-notification-hub) | C#/.NET | Multi-channel notification dispatcher (email/SMS/webhook). Retry with backoff, quiet hours, escalation chains. |
| [trade-metrics-api](https://github.com/ShahinHasanov90/trade-metrics-api) | Python/Flask | Read-heavy metrics API for customs trade KPIs. Pluggable sources, TTL LRU cache, Prometheus-ready. |
| [pipeline-health-monitor](https://github.com/ShahinHasanov90/pipeline-health-monitor) | Go | Data-quality watchdog for customs ETL. Freshness, row-count parity, null-rate, schema drift, Prometheus. |
| [tariff-schedule-scraper](https://github.com/ShahinHasanov90/tariff-schedule-scraper) | Python | Polite tariff-harvesting pipeline. HTML/PDF extraction, backoff, delta detection vs prior snapshot. |

### High-Performance Systems

| System | Language | Role |
|--------|----------|------|
| [high-perf-risk-scorer](https://github.com/ShahinHasanov90/high-perf-risk-scorer) | C | Single-threaded C risk scoring, ~640K declarations/sec end-to-end (measured, `make bench`). Welford online statistics. |
| [trade-data-parser](https://github.com/ShahinHasanov90/trade-data-parser) | C | CSV/fixed-width/EDIFACT parser. Memory-mapped I/O, ~500 MB/s single-threaded CSV parsing (measured, `make bench`). |
| [customs-declaration-codec](https://github.com/ShahinHasanov90/customs-declaration-codec) | C | Early-stage codec for WCO Data Model declarations: API, validation and integrity scaffolding; XML/JSON/binary formats planned. |
| [border-queue-optimizer](https://github.com/ShahinHasanov90/border-queue-optimizer) | C | Border crossing queue optimization. DES simulation, M/M/c models, Erlang-C. |
| [risk-scoring-benchmark](https://github.com/ShahinHasanov90/risk-scoring-benchmark) | Rust | Performance benchmarking framework for risk scoring engines. Throughput, latency percentiles, synthetic workloads. |
| [logistics-pathfinder](https://github.com/ShahinHasanov90/logistics-pathfinder) | F#/.NET | Multi-modal trade routing. Dijkstra, A*, and Yen's k-shortest-paths over port/border/hub networks. |
| [trade-fixture-generator](https://github.com/ShahinHasanov90/trade-fixture-generator) | Rust | Parallel synthetic customs declaration generator. Tunable fraud injection, Parquet output, rayon. |

### Statistical Analysis & Validation

| System | Language | Role |
|--------|----------|------|
| [trade-stats-engine](https://github.com/ShahinHasanov90/trade-stats-engine) | R | Time series decomposition, ARIMA forecasting, changepoint detection. |
| [customs-anomaly-viz](https://github.com/ShahinHasanov90/customs-anomaly-viz) | R/Shiny | Interactive anomaly visualization dashboard. Leaflet maps, plotly charts. |
| [risk-model-validator](https://github.com/ShahinHasanov90/risk-model-validator) | R | ML model validation. Backtesting, calibration, PSI stability, ROC/AUC. |
| [risk-report-generator](https://github.com/ShahinHasanov90/risk-report-generator) | R | Automated risk assessment report generator. R Markdown templates. |
| [customs-risk-notebooks](https://github.com/ShahinHasanov90/customs-risk-notebooks) | Jupyter | Six-notebook series on customs data analysis. EDA, concentration, undervaluation, anomalies, classifier. |

### Compliance & Microservices

| System | Language | Role |
|--------|----------|------|
| [customs-duty-calculator](https://github.com/ShahinHasanov90/customs-duty-calculator) | C#/.NET | Duty and tax calculation. Ad valorem, specific, compound, FTA rates. |
| [compliance-rule-engine](https://github.com/ShahinHasanov90/compliance-rule-engine) | C#/.NET | Tariff lookup and trade compliance. HS trie search, fuzzy matching, Redis. |
| [inspection-scheduler](https://github.com/ShahinHasanov90/inspection-scheduler) | TypeScript | Customs inspection scheduling. Risk-based priority, workload optimization. |
| [trade-document-ocr](https://github.com/ShahinHasanov90/trade-document-ocr) | Python | Trade document OCR and structured field extraction. Multi-language. |
| [trade-settlement-engine](https://github.com/ShahinHasanov90/trade-settlement-engine) | C#/.NET | Multi-currency duty settlement and FX reconciliation. Event-sourced payment/refund lifecycle. |
| [customs-broker-portal](https://github.com/ShahinHasanov90/customs-broker-portal) | C#/.NET | ASP.NET Core portal for licensed brokers. Declaration lifecycle, power-of-attorney gating, audit timeline. |
| [customs-valuation-engine](https://github.com/ShahinHasanov90/customs-valuation-engine) | TypeScript | WCO six-method customs valuation. Incoterm-aware adjustments, audit trail of method selection. |
| [customs-tender-marketplace](https://github.com/ShahinHasanov90/customs-tender-marketplace) | TypeScript/Next.js | B2B marketplace for broker tenders and bids. Lifecycle enforcement, shortlisting, award workflow. |
| [risk-analyst-workbench](https://github.com/ShahinHasanov90/risk-analyst-workbench) | React/FastAPI | Triage workbench for risk analysts. Filtered queues, action toolbar, case timeline. |
| [duty-dispute-tracker](https://github.com/ShahinHasanov90/duty-dispute-tracker) | Python/FastAPI | Case management for duty-assessment disputes. Lifecycle, evidence, decisions, export package. |

### Domain Toolkits

| System | Language | Role |
|--------|----------|------|
| [az-nlp-toolkit](https://github.com/ShahinHasanov90/az-nlp-toolkit) | Python | Azerbaijani NLP: tokenization, stemming, transliteration, trade NER. |
| [entity-resolution-engine](https://github.com/ShahinHasanov90/entity-resolution-engine) | Python | Cross-lingual entity resolution (AZ/RU/EN). Fuzzy + sentence-BERT. |
| [multi-lang-trade-translator](https://github.com/ShahinHasanov90/multi-lang-trade-translator) | Python | Trade document translation API with domain glossary. 120+ customs terms EN/AZ/RU. |
| [trade-data-profiler](https://github.com/ShahinHasanov90/trade-data-profiler) | Python | Data-quality profiler for trade datasets. Null/drift/HS-conformance/outlier reporting with HTML export. |
| [customs-api-testkit](https://github.com/ShahinHasanov90/customs-api-testkit) | Python | pytest plugin for customs APIs. Fixture factories, contract assertions, mock authority, traffic shapers. |

### Mobile & Interactive

| System | Language | Role |
|--------|----------|------|
| [broker-mobile-app](https://github.com/ShahinHasanov90/broker-mobile-app) | Kotlin | Android companion for licensed brokers. Compose + MVVM + Room. Offline outbox, approval workflow. |
| [inspector-field-app](https://github.com/ShahinHasanov90/inspector-field-app) | Kotlin | Android field app for customs inspectors. CameraX + ML Kit barcode scanner, offline-first sync. |
| [customs-training-simulator](https://github.com/ShahinHasanov90/customs-training-simulator) | C#/Unity | 3D training simulator for customs officers. Fraud-pattern scenarios, scoring rules, ScriptableObjects. |

---

### Stack

`Python` `R` `C` `Go` `Rust` `Java` `Kotlin` `C#/.NET` `F#` `TypeScript` `SQL`

`FastAPI` `Flask` `Actix-web` `Spring Boot` `Ktor` `ASP.NET Core` `Next.js` `Vite` `gRPC` `GraphQL` `React` `Shiny`

`Jetpack Compose` `Room` `Hilt` `CameraX` `Unity` `ScriptableObjects`

`PostgreSQL` `Oracle` `Redis` `Neo4j` `Kafka` `dbt` `Docker` `Prometheus` `Parquet`

`scikit-learn` `XGBoost` `LightGBM` `SHAP` `NetworkX` `sentence-transformers` `FAISS` `pdfplumber`
