# Matrice de Compétences Data Engineering et Benchmarks de Référence

Ce document croise les domaines clés de l'ingénierie des données avec les preuves concrètes implémentées dans les dépôts du portfolio.

---

## 1. Couverture par Domaine de Compétence

| Domaine de Compétence | Technologies Mises en Oeuvre | Réalisations Associées | Valeur Métier Apportée |
| :--- | :--- | :--- | :--- |
| **Collecte Multi-Sources & API** | Python REST, Open Agenda API v2.1, Airbyte, API Google Maps / BAN / OSRM | Puls-Events RAG, GreenAndCoop, Sport Data Solution | Automatisation des extractions paginées, gestion des quotas et mécanismes de repli sans coupure |
| **Streaming Temps Réel & CDC** | PostgreSQL WAL (`pgoutput`), Debezium 2.7, Redpanda, PySpark Structured Streaming | Sport Data Solution, InduTechData | Réactivité inférieure à la seconde sur les événements métiers sans surcharge des bases transactionnelles |
| **Modélisation SQL, NoSQL & Lakehouse** | PostgreSQL 16 (OLTP/OLAP), Delta Lake, MinIO S3, DuckDB, Polars, dbt, MongoDB | Sport Data Solution, BottleNeck, GreenAndCoop, NosCités, Healthcare Migration | Structuration en étoile et en couches Médaillon (Bronze/Silver/Gold) garantissant traçabilité et performances |
| **Orchestration & Contrats de Qualité** | Kestra, Soda Core, dbt test, pytest, Ruff, GitHub Actions | Sport Data Solution, BottleNeck, Puls-Events RAG, GreenAndCoop | Détection proactive des anomalies avant publication et protection des tableaux de bord de direction |
| **NLP, Recherche Vectorielle (RAG) & MLOps** | LangChain, Mistral (`mistral-embed` + génération), FAISS, BentoML, scikit-learn, Pydantic v2 | Puls-Events RAG, Seattle Energy API | Recommandations sémantiques sourcées, garde-fous factuels et déploiement d'API prédictives typées |
| **Cloud, Résilience & Gouvernance RGPD** | AWS (VPC, RDS, ECS, S3, CloudWatch), GCP Cloud Run, Docker, RBAC, SHA-256 salé | Sport Data Solution, InduTechData, GreenAndCoop, NosCités, Seattle Energy API | Conformité réglementaire européenne, haute disponibilité (*failover* / *sharding*) et maîtrise des coûts Cloud |

---

## 2. Synthèse des Benchmarks et Volumétries Auditées

| Réalisation | Volumétrie Traitée | Temps d'Exécution / Latence | Indicateurs de Qualité & Précision |
| :--- | :--- | :--- | :--- |
| **Sport Data Solution** | `161` salariés, `1 723` activités, `4 096` lignes auditées | CDC Slack `< 1 s` ; recalcul Gold `~100 ms` | `22/22` contrats Soda Core, `36/36` tests `pytest`, `0` erreur Ruff |
| **Puls-Events RAG** | `1 000` événements Paris, `2 703` vecteurs (dim. `1024`) | Recherche FAISS `0,42 ms` ; ingestion `11,88 s` | Hit Rate @ 5 : `87,5 %` ; faits clés : `87,5 %` (`100 %` si Top-5) ; hors-scope : `100 %` |
| **BottleNeck** | `825` réf. ERP + `1 428` lignes CMS -> `714` produits | Exécution mensuelle automatisée (`09h00`) | `5/5` portes de tests *Fail-Fast* ; CA certifié : `70 568,60 EUR` (`30` premium / `684` courants) |
| **GreenAndCoop** | `4 950` relevés météo sur `6` stations (JSON + Excel) | Exécution conteneurisée `dbt` | `10/10` tests d'intégrité `dbt` sur le schéma en étoile |
| **NosCités** | `105 858` annonces géolocalisées | Basculement *failover* automatique | `100 %` d'étanchéité physique entre shards `ZONE_PARIS` et `ZONE_LYON` |
| **Healthcare Migration** | `54 966` dossiers médicaux uniques | Pipeline conteneurisé en 4 phases | Dédoublonnage complet, indexation et validation unitaire `pytest` |
