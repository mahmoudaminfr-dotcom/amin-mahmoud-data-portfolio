# Matrice de Compétences Data Engineering et Benchmarks Vérifiables (Projets de Formation)

Ce document croise les domaines clés de l'ingénierie des données avec les preuves concrètes issues des **huit projets de formation** présentés dans le portfolio.

---

## 1. Couverture par Domaine de Compétence

| Domaine de Compétence | Technologies Mises en Oeuvre | Projets de Formation Associés | Valeur Technique Démontrée |
| :--- | :--- | :--- | :--- |
| **Collecte Multi-Sources & API** | Python REST, Open Agenda API v2.1, Airbyte, API Google Maps / BAN / OSRM | Puls-Events RAG, GreenAndCoop, Sport Data Solution | Automatisation des extractions paginées, gestion des quotas et mécanismes de repli sans coupure |
| **Streaming Temps Réel & CDC** | PostgreSQL WAL (`pgoutput`), Debezium 2.7, Redpanda, PySpark Structured Streaming | Sport Data Solution, InduTechData | Réactivité inférieure à la seconde sur les événements métiers sans surcharge des bases transactionnelles |
| **Modélisation SQL, NoSQL & Lakehouse** | PostgreSQL 16 (OLTP/OLAP), Delta Lake, MinIO S3, DuckDB, Polars, dbt, MongoDB | Sport Data Solution, BottleNeck, GreenAndCoop, NosCités, Healthcare Migration | Structuration en étoile et en couches Médaillon (Bronze/Silver/Gold) garantissant traçabilité et performances |
| **Orchestration & Contrats de Qualité** | Kestra, Soda Core, dbt test, pytest, Ruff, GitHub Actions | Sport Data Solution, BottleNeck, Puls-Events RAG, GreenAndCoop | Détection proactive des anomalies avant publication et blocage automatique en cas d'écart |
| **NLP, Recherche Vectorielle (RAG) & MLOps** | LangChain, Mistral (`mistral-embed` + génération), FAISS (disque local), BentoML, scikit-learn, Pydantic v2 | Puls-Events RAG, Seattle Energy API | Recommandations sémantiques évaluées, garde-fous factuels et exposition d'API prédictives typées |
| **Cloud, Résilience & Gouvernance RGPD** | AWS (VPC, RDS, ECS, S3, CloudWatch), GCP Cloud Run, Docker, RBAC, SHA-256 salé | Sport Data Solution, InduTechData, GreenAndCoop, NosCités, Seattle Energy API | Conformité européenne, haute disponibilité (*failover* / *sharding*) et maîtrise des coûts Cloud |

---

## 2. Synthèse des Benchmarks et Lien Direct vers les Preuves

| Projet de Formation | Volumétrie Traitée | Temps d'Exécution / Latence | Indicateurs de Qualité & Précision | Preuve Vérifiable |
| :--- | :--- | :--- | :--- | :--- |
| **Sport Data Solution** | `161` salariés, `1 723` activités, `4 096` lignes auditées | CDC Slack `< 1 s` ; recalcul Gold `~100 ms` | `22/22` contrats Soda Core, `36/36` tests `pytest`, budget `168 824,50 EUR` | [Notebook d'audit](https://github.com/mahmoudaminfr-dotcom/sport-data-solution-benefits-poc/blob/main/notebooks/sport_data_solution_audit_analytique.ipynb) · [Soda YAML](https://github.com/mahmoudaminfr-dotcom/sport-data-solution-benefits-poc/blob/main/config/soda/checks_pipeline.yml) |
| **Puls-Events RAG (POC)** | `1 000` événements Paris, `2 703` vecteurs (dim. `1024`) | Recherche FAISS disque local `0,42 ms` | Hit Rate @ 5 : `87,5 %` (`7/8`) ; cosinus `0,9235` ; hors-périmètre `100 %` (`3/3`) | [Benchmark CSV](https://github.com/mahmoudaminfr-dotcom/puls-events-rag/blob/main/data/evaluation/evaluation_summary.csv) · [CI pytest hors ligne](https://github.com/mahmoudaminfr-dotcom/puls-events-rag/actions/runs/43032463905) |
| **BottleNeck** | `825` réf. ERP + `1 428` lignes CMS -> `714` produits | Exécution mensuelle automatisée (`09h00`) | `5/5` portes *Fail-Fast* ; CA `70 568,60 EUR` ; Z-score prix (`30` vins repérés par leur prix / `684` courants) | [Capture logs Kestra](https://github.com/mahmoudaminfr-dotcom/bottleneck-kestra-data-pipeline/blob/main/screenshot/3_kestra_logs_tests102026.png) · [Workflow YAML](https://github.com/mahmoudaminfr-dotcom/bottleneck-kestra-data-pipeline/blob/main/Mahmoud_Amin_2_workflow_102026.yaml) |
| **InduTechData** | Flux continu JSON de tickets support | Streaming micro-batch sans perte | Export colonnaire Parquet & comptages temps réel par équipe | [Job PySpark](https://github.com/mahmoudaminfr-dotcom/indutechdata-hybrid-cloud-streaming/blob/main/spark_etl/spark_processor.py) · [Métriques AWS](https://github.com/mahmoudaminfr-dotcom/indutechdata-hybrid-cloud-streaming/blob/main/metrique%20AWS.xlsx) |
| **GreenAndCoop** | `4 950` relevés météo sur `6` stations (JSON + Excel) | Exécution conteneurisée `dbt` sur AWS RDS | `10/10` tests d'intégrité `dbt` sur le schéma en étoile | [Capture RDS](https://github.com/mahmoudaminfr-dotcom/greenandcoop-weather-elt-pipeline/blob/main/docs/screenshots/06_postgres_raw_tables_count.png) · [Tests schema.yml](https://github.com/mahmoudaminfr-dotcom/greenandcoop-weather-elt-pipeline/blob/main/dbt/greenandcoop_dbt/models/marts/schema.yml) |
| **NosCités** | `105 858` annonces géolocalisées | Basculement *failover* automatique (`rs0`) | `100 %` d'étanchéité physique entre shards `ZONE_PARIS` et `ZONE_LYON` | [Audit distribution](https://github.com/mahmoudaminfr-dotcom/noscites-mongodb-sharding-ha/blob/main/scripts/07_verify_distribution.js) · [Test failover](https://github.com/mahmoudaminfr-dotcom/noscites-mongodb-sharding-ha/blob/main/scripts/03_test_failover.ps1) |
| **Seattle Energy API** | Référentiel bâtiments non résidentiels Seattle | Inférence REST ASGI BentoML | `GradientBoostingRegressor` (`R² = 0,63`), bornes Pydantic v2, `5/5` tests `pytest` | [Capture API (secours)](../assets/images/seattle-api-secours.png) · [Suite test_api.py](https://github.com/mahmoudaminfr-dotcom/seattle-building-energy-prediction/blob/main/test_api.py) |
| **Healthcare Migration** | `54 966` dossiers médicaux uniques | Pipeline conteneurisé en 4 portes | Dédoublonnage complet, indexation, contrôle RBAC et validation `pytest` | [Tests test_migration.py](https://github.com/mahmoudaminfr-dotcom/healthcare-mongodb-etl-migration/blob/main/test_migration.py) · [Audit verify_migration.py](https://github.com/mahmoudaminfr-dotcom/healthcare-mongodb-etl-migration/blob/main/scripts/verify_migration.py) |
