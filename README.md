<h1 align="center">Shahin Hasanov</h1>
<p align="center">Senior Data Engineer · entity resolution (AZ / RU / EN) · AML &amp; risk ML · open benchmarks</p>

<p align="center">
  <a href="mailto:apucalip@gmail.com"><img src="https://img.shields.io/badge/Email-apucalip%40gmail.com-red?style=flat-square&logo=gmail&logoColor=white" /></a>
  <a href="https://linkedin.com/in/shahin-hasanov"><img src="https://img.shields.io/badge/LinkedIn-shahin--hasanov-blue?style=flat-square&logo=linkedin&logoColor=white" /></a>
</p>

I build data pipelines and risk-scoring models, and I care about measurement you can rerun:
every number on this page links to the code that produces it.

### Work

**AzNameMatch: cross-script name-matching benchmark** · [repo](https://github.com/ShahinHasanov90/aznamematch)
Open, seeded benchmark for Azerbaijani (Latin) ↔ Russian (Cyrillic) ↔ English name matching
in AML / sanctions screening. On 1,592 entity-disjoint test pairs:
- RegressionV1 baseline: F1 0.860, ROC-AUC 0.928
- AZ-RU phonetic normalization lifts phonetic matching from ROC-AUC 0.362 to 0.612
- Adversarial homoglyph slice (150 pairs): normalized phonetic recall 1.00 at the 0.5 threshold

All figures regenerate with `scripts/reproduce.sh`; see the
[technical report](https://github.com/ShahinHasanov90/aznamematch/blob/main/docs/REPORT.md).

**Entity-resolution engine** · [repo](https://github.com/ShahinHasanov90/entity-resolution-engine)
Two-stage counterparty matching across AZ / RU / EN: rapidfuzz candidate retrieval, then
sentence-BERT re-ranking.

**Azerbaijani NLP toolkit** · [repo](https://github.com/ShahinHasanov90/az-nlp-toolkit)
Latin ↔ Cyrillic transliteration, tokenization, stemming and entity extraction for Azerbaijani text.

### Stack

`Python` `SQL` · `Oracle` `PostgreSQL` `pgvector` · `FastAPI` `Docker` `Redis` `Celery` · `Neo4j` ·
`XGBoost` `LightGBM` `PyTorch` `sentence-transformers` `rapidfuzz`
