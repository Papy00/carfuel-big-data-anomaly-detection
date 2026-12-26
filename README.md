# Carfuel – Détecter les dépenses de carburant inhabituelles

Projet de groupe réalisé dans le cadre du **Mastère Big Data & IA** à l’**ESGI Paris** (*Panorama du Big Data – Marché, métier, environnement*).

**Équipe :** Pape Gallo Diaw · Yolande Tchokoté · Yacine Ouasti · Damien Riera

> **Support complet :** la présentation de soutenance (17 slides) est disponible dans [`docs/carfuel_slides.pdf`](./docs/carfuel_slides.pdf).

## 1. Contexte & problématique métier
**Carfuel** (business unit du groupe Carrefour, ~1 500 stations-service, 5,6 Md€ de CA en 2023, ~50 employés dont ~10 en IT) propose des cartes carburant aux entreprises. Avec des flottes comptant plusieurs véhicules et des millions de transactions par an, le suivi manuel des dépenses et la détection rapide des abus, erreurs ou fraudes deviennent impossibles.

**Objectif :** concevoir un tableau de bord et un système d’alertes permettant aux gestionnaires de flotte de suivre le budget (par période, véhicule et carburant) et d’identifier les dépenses inhabituelles.

## 2. KPI cibles (1re année)
- **-5 % à -10 %** d’économies sur les dépenses anormales
- **< 15 %** de taux de faux positifs
- **-50 %** de gain de temps administratif
- **> 70 %** d’adoption et de rétention client

## 3. Données & défi des 5V
**15 sources mobilisées** :
- **Internes Carfuel / Carrefour (7)** : transactions carte, contrats clients, CRM, référentiel stations, historique des prix, facturation, logs applicatifs.
- **Clients (2)** : fichier de flotte, kilométrage déclaré.
- **Externes (6)** : télématique GPS (partenaires), open data prix des carburants, base ADEME, base SIRENE, calendrier, partenaires hors réseau.

Le défi principal porte sur la **variété** (structurées, semi-structurées, non structurées) et la **véracité** (doublons, kilométrage erroné, flotte non à jour).

## 4. Architecture cible (6 couches sur Microsoft Azure)
| Couche | Technologies retenues | Rôle |
| :--- | :--- | :--- |
| **Sources** | Transactions, flotte, CRM, open data | Contextualiser chaque dépense |
| **Ingestion** | Azure Event Hubs + Azure Data Factory | Temps réel (transactions) et batch (référentiels) |
| **Stockage** | Azure Data Lake Storage + Delta Lake | Données brutes multi-formats, qualité et historique |
| **Traitement** | Databricks (Spark) | Nettoyage, croisement et enrichissement à grande échelle |
| **IA / Analytics** | Isolation Forest + règles métier, MLflow | Score d’anomalie hybride et suivi des modèles |
| **Restitution** | Power BI + alertes automatiques | Pilotage budgétaire et investigation rapide |

## 5. Approche IA hybride
1. **Règles métier déterministes** : plafond dépassé, carburant incompatible, volume > réservoir, plein hors horaires.
2. **Machine Learning non supervisé (`Isolation Forest`)** : apprentissage du profil normal par véhicule sans nécessiter d’étiquettes historiques, avec décision finale toujours humaine (*aucune sanction automatique*).

## 6. Gouvernance, RGPD & risques
- **4 piliers de gouvernance** : pilotage mensuel, qualité & traçabilité des données/modèles, conformité **RGPD** (AIPD avant collecte GPS, minimisation au moment du plein, pseudonymisation des conducteurs, conservation limitée à 2 mois en principe), sécurité (RBAC, MFA, chiffrement, hébergement UE).
- **Stratégie Make vs Buy** : achat/partenariat des briques standard (Azure, Power BI, télématique Geotab/Webfleet) et développement interne du cœur différenciant (modèle de détection + règles métier).

## 7. Roadmap (12 mois, 5 étapes)
Recommandation **GO** démarrant par un **MVP** sur **3 à 5 clients pilotes** :
1. **Mois 1–2** : Cadrage & données (besoin, inventaire, AIPD)
2. **Mois 3–5** : MVP (socle Azure, règles + modèle v1, dashboard Power BI v1)
3. **Mois 6–8** : Industrialisation (temps réel, contrôles qualité, MLOps, sécurité)
4. **Mois 9–10** : Déploiement par vagues (grands comptes, formation, support)
5. **Mois 11–12+** : Mesure des 4 KPI & amélioration continue
```[cite: 68, 69, 70, 71, 72, 73, 74, 78, 80, 81, 83]
