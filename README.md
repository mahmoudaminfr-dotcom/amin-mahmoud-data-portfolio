# Amin Mahmoud - Portfolio Data Engineer

> **Interface Web Interactive (Schémas d'Architecture & Benchmarks) :** [https://mahmoudaminfr-dotcom.github.io/amin-mahmoud-data-portfolio/](https://mahmoudaminfr-dotcom.github.io/amin-mahmoud-data-portfolio/)

Ingénieur Data spécialisé dans la conception, l'automatisation et la mise en production de plateformes de données fiables, sobres et sécurisées : pipelines **Batch & Streaming CDC**, architectures **Lakehouse & Data Warehouse**, infrastructures **Cloud (AWS, GCP)**, gouvernance **RGPD / RBAC** et industrialisation de systèmes **NLP / RAG & MLOps**.

---

## Sommaire

1. [Compétences Techniques Clés](#1-compétences-techniques-clés)
2. [Vue Synoptique des Réalisations](#2-vue-synoptique-des-réalisations)
3. [Études de Cas Détaillées (8 Réalisations)](#3-études-de-cas-détaillées-8-réalisations)
4. [Principes d'Ingénierie et Gouvernance](#4-principes-dingénierie-et-gouvernance)

Matrice détaillée des compétences et benchmarks d'exécution : [`docs/matrice_competences.md`](docs/matrice_competences.md)

---

## 1. Compétences Techniques Clés

- **Langages & Moteurs de Traitement :** Python 3.12 (`uv`, `Ruff`, `pytest`, `Pydantic`), SQL avancé, Polars, DuckDB, PySpark (Structured Streaming), Pandas.
- **Bases de Données & Stockage Analytique :** PostgreSQL 16 (réplication logique WAL, RBAC, modélisation OLAP en étoile), MongoDB (Replica Sets, Failover, Zone Sharding), Delta Lake, MinIO / Amazon S3, FAISS, `pgvector`, `PostGIS`.
- **Ingestion, Streaming & Orchestration :** Debezium (CDC), Redpanda (protocole Kafka), Kestra, Airbyte, dbt Core.
- **Systèmes NLP, Recherche Sémantique (RAG) & MLOps :** LangChain, Mistral (`mistral-embed`, génération augmentée), BentoML, scikit-learn (`GridSearchCV`), évaluation quantitative de pertinence et garde-fous métier.
- **Cloud, Conteneurisation & Restitution BI :** AWS (VPC, ECS Fargate, RDS, S3, EventBridge, CloudWatch), Google Cloud Run, Docker & Docker Compose, GitHub Actions (CI/CD), Power BI (modélisation et DAX).

---

## 2. Vue Synoptique des Réalisations

| Réalisation | Domaine d'Ingénierie | Stack Principale | Résultats & Benchmarks Vérifiés | Dépôt Source |
| :--- | :--- | :--- | :--- | :--- |
| **Sport Data Solution** | Plateforme Hybride CDC & Lakehouse Médaillon | PostgreSQL 16, Debezium, Redpanda, Polars, DuckDB, Delta Lake, Kestra, Soda Core, Power BI | Latence CDC `< 1 s` ; recalcul Gold `~100 ms` (`161` salariés, `1 723` séances) ; `22/22` tests Soda Core ; `36/36` tests `pytest` | [Code source](https://github.com/mahmoudaminfr-dotcom/sport-data-solution-benefits-poc) |
| **Puls-Events RAG** | Recherche Sémantique & Assistant Événementiel | Python, Open Agenda API, LangChain, Mistral, FAISS, Streamlit, GitHub Actions | `1 000` événements (`2 703` segments) ; recherche FAISS `0,42 ms` ; Hit Rate @ 5 de `87,5 %` ; `100 %` refus hors périmètre | [Code source](https://github.com/mahmoudaminfr-dotcom/puls-events-rag) |
| **BottleNeck** | Orchestration, Réconciliation ERP/CMS & Anomalies | Kestra, DuckDB, Python, SQL, Docker Compose | `714` produits réconciliés (`70 568,60 EUR`) ; `5/5` portes de tests *Fail-Fast* ; Z-score (`30` vins premium / `684` courants) | [Code source](https://github.com/mahmoudaminfr-dotcom/bottleneck-kestra-data-pipeline) |
| **InduTechData** | Architecture Cloud Hybride AWS & Streaming | AWS, Redpanda, PySpark Structured Streaming, Python, Parquet, Docker | Architecture hybride On-Premise vers AWS + pipeline temps réel de tickets clients exportés en Parquet et CSV | [Code source](https://github.com/mahmoudaminfr-dotcom/indutechdata-hybrid-cloud-streaming) |
| **GreenAndCoop** | Pipeline ELT Météorologique & Modélisation Étoile | Airbyte, dbt Core, PostgreSQL / AWS RDS, AWS ECS, CloudWatch, Docker | Unification de `4 950` relevés (`6` stations) en 3 couches `dbt` ; `10/10` tests d'intégrité automatisés | [Code source](https://github.com/mahmoudaminfr-dotcom/greenandcoop-weather-elt-pipeline) |
| **NosCités** | Haute Disponibilité NoSQL & Sharding Géographique | MongoDB (Replica Set, Config Server, `mongos`, Zone Sharding), JS, PowerShell | Failover automatique validé sans perte sur Replica Set 3 noeuds ; confinement Paris/Lyon certifié sur `105 858` annonces | [Code source](https://github.com/mahmoudaminfr-dotcom/noscites-mongodb-sharding-ha) |
| **Seattle Energy API** | Industrialisation MLOps & Déploiement Serverless | Python, scikit-learn, BentoML, Pydantic v2, pytest, Docker, Google Cloud Run | Pipeline `GradientBoostingRegressor` optimisé (`log1p`/`expm1`), validation stricte Pydantic v2 et API REST serverless | [Code source](https://github.com/mahmoudaminfr-dotcom/seattle-building-energy-prediction) |
| **Healthcare Migration** | Pipeline ETL Conteneurisé & Sécurisation NoSQL | Python, MongoDB (RBAC, indexation), pytest, Docker Compose | Migration automatisée, typage, dédoublonnage et contrôle d'intégrité de `54 966` dossiers médicaux uniques | [Code source](https://github.com/mahmoudaminfr-dotcom/healthcare-mongodb-etl-migration) |

---

## 3. Études de Cas Détaillées (8 Réalisations)

### 3.1 Sport Data Solution - Plateforme Hybride Streaming CDC & Lakehouse Médaillon
- **Dépôt :** [sport-data-solution-benefits-poc](https://github.com/mahmoudaminfr-dotcom/sport-data-solution-benefits-poc)
- **Contexte et objectif métier :** Remplacer la gestion manuelle sur classeurs Excel des avantages salariés (prime de mobilité durable de 5 % et journées bien-être liées à la pratique sportive) par une plateforme automatisée à deux vitesses combinant notifications temps réel et pilotage financier certifié.
- **Architecture et outils :** Base PostgreSQL 16 cloisonnée en 4 schémas RBAC avec réplication logique (`pgoutput`), capture différentielle **Debezium 2.7** vers **Redpanda** et consommateur Python vers **Slack** ; Lakehouse **MinIO S3 + Delta Lake** sans JVM propulsé par **Polars** et **DuckDB** (Bronze, Silver, Gold), contrôle routier via API Google Maps (avec cache haché et repli gratuit BAN + OSRM), orchestration quotidienne **Kestra** (`06h00`), **22 contrats Soda Core** et restitution **Power BI**.
- **Résultats mesurés et benchmarks :** Notification Slack en **`< 1 seconde`** à chaque insertion d'activité sportive (avec filtre anti-spam sur le snapshot initial `op = 'r'`) ; recalcul analytique complet en **`~100 ms`** sur `161` collaborateurs et `1 723` séances (`67` éligibles mobilité pour un budget certifié de `168 824,50 EUR`, `49` bénéficiaires bien-être pour `245` jours, `1` anomalie d'adresse isolée à `0,00 EUR`) ; **`22/22` contrôles Soda Core** sur `4 096` lignes et **`36/36` tests `pytest`**.
- **Compétences démontrées et valeur ajoutée :** Conception d'une architecture découplée sans sur-dimensionnement JVM, pseudonymisation RGPD dès l'ingestion (SHA-256 salé), moindre privilège SQL (`sds_bi_reader`) et fiabilisation budgétaire directe pour les équipes RH et Finance.

### 3.2 Puls-Events - Moteur de Recherche Sémantique et Assistant Culturel RAG
- **Dépôt :** [puls-events-rag](https://github.com/mahmoudaminfr-dotcom/puls-events-rag)
- **Contexte et objectif métier :** Permettre aux utilisateurs d'une plateforme culturelle d'interroger en langage naturel un catalogue d'événements actualisés afin d'obtenir des recommandations fiables (dates, horaires locaux exacts, lieux et liens officiels) sans invention factuelle.
- **Architecture et outils :** Pipeline d'ingestion Python paginé sur l'API **Open Agenda v2.1**, nettoyage et conversion stricte des horaires UTC vers le fuseau `Europe/Paris`, découpage contextuel via **LangChain** (`chunk_size = 800`, `overlap = 120` avec injection d'en-têtes sur les segments secondaires), vectorisation **`mistral-embed`** (dimension `1024`), indexation vectorielle **FAISS (`IndexFlatL2`)**, génération contrôlée via l'API **Mistral**, interface **Streamlit** et pipeline CI **GitHub Actions** (`23` tests `pytest`).
- **Résultats mesurés et benchmarks :** Indexation de `1 000` événements récents en `2 703` segments vectoriels ; temps de recherche vectorielle pure en RAM de **`0,42 ms`** (réponse complète en `2 à 4 s`). Sur le référentiel d'évaluation automatisé de `11` scénarios : **Hit Rate @ 5 de `87,5 %`**, **exactitude des 5 faits clés (titre, date, heure locale, lieu, URL) de `87,5 %`** (`100 %` lorsque l'événement figure dans le Top-5), rappel mots-clés de **`91,7 %`**, similarité cosinus de **`0,9235`** et **`100 %` de blocage des requêtes hors périmètre** (`3/3`).
- **Compétences démontrées et valeur ajoutée :** Maîtrise de bout en bout d'une chaîne RAG évaluée quantitativement, gestion rigoureuse des fuseaux horaires métier et diagnostic précis des limites du POC (biais de représentativité des textes longs dans le Top-5, index local sans pré-filtrage géospatial) servant de socle à l'architecture MVP Cloud sur AWS (`ECS Fargate`, `RDS PostgreSQL pgvector HNSW + PostGIS`, mémoire conversationnelle et enrichissement web temps réel).

### 3.3 BottleNeck - Orchestration Automatisée, Réconciliation ERP/CMS et Détection d'Anomalies
- **Dépôt :** [bottleneck-kestra-data-pipeline](https://github.com/mahmoudaminfr-dotcom/bottleneck-kestra-data-pipeline)
- **Contexte et objectif métier :** Automatiser chaque mois le rapprochement entre un ERP de gestion des stocks et un CMS e-commerce pour certifier le chiffre d'affaires produit et isoler statistiquement les vins millésimes d'exception destinés au ciblage commercial.
- **Architecture et outils :** Orchestrateur **Kestra** planifié mensuellement (`09h00`), traitements SQL analytiques sous **DuckDB** et calculs statistiques **Python (`pandas`)** conteneurisés sous **Docker Compose**. Séparation stricte entre étapes séquentielles en espace de staging isolé (respect du *Single-Writer Lock* DuckDB) et exports finaux parallélisés en lecture seule (`read_only = True`), suivis d'une publication atomique via pointeur `LAST_VALID_LOT.txt`.
- **Résultats mesurés et benchmarks :** Validation de **`5/5` portes de contrôle qualité *Fail-Fast*** (arrêt immédiat et préservation du dernier lot sain en cas d'anomalie) ; réconciliation exacte de **`714` produits** à partir de `825` références ERP et `1 428` enregistrements CMS ; certification d'un chiffre d'affaires de **`70 568,60 EUR`** ; partitionnement Z-score ($z > 2$) identifiant **`30` vins premium** et **`684` vins courants** ; isolement documenté de `2` références ERP à prix négatifs et `2` fiches CMS sans clé `sku`.
- **Compétences démontrées et valeur ajoutée :** Conception de pipelines idempotents à publication atomique, intégration de tests bloquants à chaque transformation et traduction d'audits techniques en actions correctives métier.

### 3.4 InduTechData - Architecture Cloud Hybride AWS et Pipeline Streaming Temps Réel
- **Dépôt :** [indutechdata-hybrid-cloud-streaming](https://github.com/mahmoudaminfr-dotcom/indutechdata-hybrid-cloud-streaming)
- **Contexte et objectif métier :** Accompagner la modernisation d'un système d'information industriel vers une architecture Cloud hybride évolutive tout en démontrant le traitement en continu de tickets de support client.
- **Architecture et outils :** Modélisation d'infrastructure hybride **On-Premise vers AWS** (Data Lake S3, Redshift, EventBridge, Lambda, réplication CDC, chiffrement TLS en transit et analyse de coûts) ; implémentation conteneurisée sous **Docker Compose** associant un producteur événementiel **Python**, un broker **Redpanda** à volume persistant (topic `client_tickets`) et un moteur **PySpark Structured Streaming**.
- **Résultats mesurés et benchmarks :** Ingestion et qualification par priorité au fil de l'eau des flux JSON de tickets clients, persistance analytique structurée au format colonnaire **Parquet** et export continu des comptages par équipe de support en CSV sans perte d'événements.
- **Compétences démontrées et valeur ajoutée :** Double compétence d'architecture Cloud (arbitrages coûts, sécurité et interopérabilité) et d'ingénierie streaming distribuée avec PySpark et protocole Kafka.

### 3.5 GreenAndCoop - Pipeline ELT Météorologique Multi-Sources sous Airbyte, dbt et AWS
- **Dépôt :** [greenandcoop-weather-elt-pipeline](https://github.com/mahmoudaminfr-dotcom/greenandcoop-weather-elt-pipeline)
- **Contexte et objectif métier :** Fiabiliser et unifier des relevés météorologiques régionaux issus de réseaux hétérogènes afin d'alimenter les modèles prédictifs d'approvisionnement en électricité renouvelable (*Forecast 2.0*).
- **Architecture et outils :** Ingestion **Airbyte** (sources JSON *InfoClimat* et classeurs Excel *Weather Underground*) vers un schéma brut **PostgreSQL / Amazon RDS (`eu-west-3`)**, transformations modulaires **dbt Core** (`staging`, `intermediate`, `marts`), conteneurisation **Docker** et ciblage d'exécution **AWS ECS + CloudWatch**.
- **Résultats mesurés et benchmarks :** Normalisation des unités physiques, typage et dédoublonnage de **`4 950` relevés sur `6` stations** aboutissant à un schéma en étoile (`dim_weather_stations`, `fct_weather_readings`) accéléré par index B-tree composites et validé par **`10/10` tests automatisés `dbt`** (unicité, intégrité référentielle et non-nullité).
- **Compétences démontrées et valeur ajoutée :** Industrialisation du paradigme ELT moderne, traçabilité complète des transformations SQL avec `dbt` et mise à disposition de jeux de données certifiés pour la modélisation prédictive.

### 3.6 NosCités - Infrastructure MongoDB Haute Disponibilité et Sharding par Zones
- **Dépôt :** [noscites-mongodb-sharding-ha](https://github.com/mahmoudaminfr-dotcom/noscites-mongodb-sharding-ha)
- **Contexte et objectif métier :** Garantir la continuité de service d'une plateforme associative face aux pannes matérielles tout en imposant un cloisonnement géographique strict de l'hébergement des données entre antennes régionales (Paris et Lyon).
- **Architecture et outils :** Topologie **MongoDB** en deux volets automatisés par scripts JavaScript (`mongosh`), Python et PowerShell : Replica Set à 3 noeuds (`Primary`, `Secondary`, `Arbiter`) pour la tolérance aux pannes, et cluster shardé multi-zones (`Config Server`, routeur `mongos`, shards dédiés `ZONE_PARIS` et `ZONE_LYON`) gouverné par la clé composite `{ city: 1, _id: 1 }`.
- **Résultats mesurés et benchmarks :** Basculement automatique (*failover*) validé lors de l'arrêt forcé du noeud primaire avec élection transparente du secondaire et zéro perte de données ; ingestion et audit de distribution sur **`105 858` documents**, prouvant `100 %` d'étanchéité physique par zone géographique.
- **Compétences démontrées et valeur ajoutée :** Administration avancée de clusters NoSQL distribués, conception de clés de sharding équilibrant localité géographique et cardinalité, et automatisation des tests de résilience.

### 3.7 Seattle Building Energy - API MLOps de Prédiction Énergétique sur Cloud Serverless
- **Dépôt :** [seattle-building-energy-prediction](https://github.com/mahmoudaminfr-dotcom/seattle-building-energy-prediction)
- **Contexte et objectif métier :** Exposer en production un modèle d'estimation de la consommation énergétique annuelle météo-normalisée (*Site Energy Use WN*, en kBtu) des bâtiments non résidentiels de la ville de Seattle.
- **Architecture et outils :** Pipeline **scikit-learn** (`SimpleImputer`, `StandardScaler`, `OneHotEncoder`, `GradientBoostingRegressor` optimisé par `GridSearchCV` avec transformation logarithmique `log1p`/`expm1`), packaging API ASGI sous **BentoML 1.4+**, contrats d'entrée **Pydantic v2**, tests d'intégration **`pytest`**, image **Docker** et déploiement serverless sur **Google Cloud Run**.
- **Résultats mesurés et benchmarks :** Validation stricte à l'entrée des plages physiques et coordonnées géographiques (rejet immédiat des charges utiles invalides en `HTTP 4xx`), inférence rapide restituée en unité métier (kBtu) et mise à l'échelle automatique à zéro hors trafic sur Cloud Run.
- **Compétences démontrées et valeur ajoutée :** Industrialisation complète d'un modèle prédictif : sérialisation reproductible, typage défensif des API REST et maîtrise des coûts d'hébergement serverless.

### 3.8 Healthcare Database Migration - Pipeline ETL Conteneurisé vers MongoDB Sécurisé
- **Dépôt :** [healthcare-mongodb-etl-migration](https://github.com/mahmoudaminfr-dotcom/healthcare-mongodb-etl-migration)
- **Contexte et objectif métier :** Migrer de manière reproductible et sécurisée un référentiel de dossiers médicaux plats (CSV) vers une base orientée documents performante et protégée par contrôle d'accès.
- **Architecture et outils :** Chaîne d'exécution séquentielle 100 % conteneurisée sous **Docker Compose** reliant **Python** et **MongoDB** en 4 étapes conditionnelles : migration/nettoyage -> création d'index métiers -> audit post-chargement -> suite de tests **`pytest`**, avec séparation entre compte d'administration et rôle applicatif restreint.
- **Résultats mesurés et benchmarks :** Nettoyage, normalisation des types numériques/dates, élimination des doublons et chargement intégralement vérifié de **`54 966` documents médicaux uniques**, sans aucune intervention manuelle hors démarrage conteneurisé.
- **Compétences démontrées et valeur ajoutée :** Approche *Security by Design* (variables d'environnement isolées, moindre privilège NoSQL) et automatisation de bout en bout des migrations critiques.

---

## 4. Principes d'Ingénierie et Gouvernance

1. **Qualité des données par contrat (*Data Contracts & Fail-Fast*) :** Intégration systématique de contrôles bloquants (`Soda Core`, `dbt test`, assertions `DuckDB`, `pytest`) avant toute exposition aux équipes métiers ou décisionnelles.
2. **Sécurité et conformité RGPD natives :** Cloisonnement des données sensibles, pseudonymisation par hachage cryptographique salé, gestion externalisée des secrets et séparation stricte des rôles d'accès (RBAC SQL et NoSQL).
3. **Pragmatisme architectural et maîtrise FinOps :** Sélection d'outils proportionnés aux volumétries réelles (moteurs vectorisés sans JVM lorsque pertinent, mutualisation raisonnée des services managés Cloud, traitements incrémentaux limitant les appels externes facturés).
4. **Reproductibilité et lisibilité opérationnelle :** Environnements verrouillés (`uv`, `Docker`), code vérifié par analyse statique (`Ruff`) et documentation orientée exploitation.
