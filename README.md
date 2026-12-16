# ⛽ Pipeline Data End-to-End : Prix des Carburants en France (Databricks & Unity Catalog)

Ce projet met en œuvre une architecture Data Engeneering moderne de bout en bout sur **Databricks (Free Edition / Serverless)** 
autour des données ouvertes en flux instantané du Ministère de l'Économie ([data.economie.gouv.fr](https://economie.gouv.fr))
et communautaires (OpenStreetMap).

L'objectif est de couvrir l'ensemble du cycle de vie de la donnée : 
ingestion automatisée, gouvernance avec Unity Catalog, architecture Médaillon (Bronze / Silver / Gold), optimisation Delta Lake (ZORDER BY), 
décodage binaire WKB, normalisation (stack), déduplication et jointure géospatiale Haversine à 150m (80.6% de matching), 
orchestration CI/CD (automatisation via GitHub Actions / exécution directe depuis la branche main via Lakeflow Jobs)
et restitution BI/IA.

---

## 🏗️ Architecture du Projet

```text
+-----------------------------------+       +-----------------------------------+

|      data.economie.gouv.fr        |       |          GitHub Actions           |
|  (API v2.1 - Export GeoParquet)   | ----> |  (Collecte 3x/jour : 06h05, 12h05,|
+-----------------------------------+       |   18h05 UTC -> data/*.parquet)    |
                                            +-----------------------------------+
                                                              |
                                                              v 
+---------------------------------------------------------------------------------------+

|                        DATABRICKS LAKEHOUSE (Serverless - H+15 min)                   |
|                                                                                       |
|  [Volume Unity Catalog]       [Couche BRONZE]       [Couche SILVER]     [Couche GOLD] |
|  raw_files/*.parquet   --->   carburants_raw  --->  carburants_clean -> kpi_dept &    |
|                               (Delta + Meta)        (WKB GPS, Unpivot,  top_stations  |
|                                                      Filtre Métropole)  (Z-Ordering)  |
+---------------------------------------------------------------------------------------+
                                                              |
                                                              v
                                            +-----------------------------------+

                                            |   Restitution : AI/BI Dashboard   |
                                            |   (Top 10 dynamique & KPIs)       |
                                            +-----------------------------------+
```

---

## 🛠️ Stack Technique & Compétences Mises en Œuvre

* **Plateforme Data :** Databricks (Serverless Compute, Lakeflow Jobs, AI/BI Dashboards).
* **Gouvernance & Stockage :** Unity Catalog (Catalogue dédié `projet_portfolio`, Schémas isolés `bronze`/`silver`/`gold`, Managed Volumes), format **Delta Lake**.
* **Ingénierie des Données :** PySpark (DataFrames, Window Functions, `stack` unpivot) & Spark SQL (décodage géospatial binaire `st_geomfromwkb`, `OPTIMIZE`, `ZORDER BY`).
* **Orchestration & CI/CD :**
  * **GitHub Actions :** Collecte automatisée 3 fois par jour (`06h05`, `12h05`, `18h05` UTC).
  * **Databricks Lakeflow Jobs :** Exécution orchestrée directe depuis le dépôt Git (`Git provider`, branche `main`) 10 minutes après chaque collecte (`H+15`).

---

## 📂 Structure du Dépôt

```text
├── .github/workflows/
│   └── fetch_carburants.yml                  # Collecte automatisée (3x/jour) depuis l'API officielle
├── data/
│   └── carburants_latest.parquet             # Dernier snapshot GeoParquet synchronisé
├── 01_ingestion_bronze/
│   └── 01_ingest_carburants_bronze.py        # Chargement vers Volume UC + table Delta Bronze avec métadonnées
├── 02_transformation_silver/
│   └── 02_clean_carburants_silver.py         # Déduplication, décodage GPS WKB, filtre France Métropolitaine & Unpivot
├── 03_aggregation_gold/
│   └── 03_build_carburants_gold.py           # Agrégations KPIs, Top stations, Z-Ordering & documentation UC
└── README.md
```

---

## 🔄 Détail des Couches (Architecture Médaillon)

### 1. Ingestion & Couche Bronze (`projet_portfolio.bronze.carburants_raw`)
* **Contournement réseau & Automatisation :** Utilisation d'un workflow GitHub Actions comme pont d'ingestion (Extract & Load) pour récupérer le flux GeoParquet officiel et l'exposer à Databricks Serverless.
* **Traçabilité :** Téléchargement horodaté dans un **Volume Unity Catalog** (`/Volumes/projet_portfolio/bronze/raw_files`) et chargement brut au format Delta avec métadonnées d'audit (`ingestion_timestamp`, `source_file`).

### 2. Couche Silver (`projet_portfolio.silver.carburants_clean`)
* **Déduplication :** Conservation de l'enregistrement le plus récent par identifiant de station (`ROW_NUMBER()`).
* **Périmètre Métropolitain :** Filtrage dynamique sur les codes postaux pour exclure les départements et collectivités d'Outre-mer (`97x`, `98x`).
* **Traitement Géospatial :** Décodage de la géométrie binaire `geom` (format WKB) via `st_geomfromwkb` pour extraire `latitude` et `longitude`.
* **Normalisation (Unpivot) & Data Quality :** Transformation des 6 colonnes de carburants (`Gazole`, `SP95`, `SP98`, `E10`, `E85`, `GPLc`) en lignes normalisées et filtrage des valeurs aberrantes (`0.5 € < prix < 5.0 €`).

### 3. Couche Gold (`projet_portfolio.gold.*`)
* **`kpi_prix_par_departement` :** Calcul du nombre de stations, prix moyen, minimum, maximum et amplitude tarifaire par département et type de carburant.
* **`top_stations_economiques` :** Classement des stations les plus compétitives par département (`DENSE_RANK()`).
* **Optimisation & Gouvernance :** Compaction physique des fichiers Delta (`OPTIMIZE ... ZORDER BY (carburant, departement)`) et ajout des descriptions métiers dans Unity Catalog.

---

## 📊 Restitution & Exploitation BI
* **Tableau de bord interactif AI/BI :**
  * Comparaison des prix moyens nationaux par type de carburant.
  * Classement dynamique des **10 stations les moins chères** avec filtres globaux interactifs par **carburant** et par **département**.
