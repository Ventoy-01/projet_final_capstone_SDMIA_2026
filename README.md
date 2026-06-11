# Système Intelligent de Détection d'Anomalies Transactionnelles (Unibank Haïti)

## 📌 Présentation du Projet
Ce projet de fin d'études (Projet Capstone) est développé dans le cadre du **Certificat en Sciences des Données, IA et Fondements Mathématiques**. Ce système analytique a pour objectif d'identifier en temps réel les fraudes transactionnelles au sein des services bancaires numériques de la **Unibank**, institution financière de référence en Haïti.

Face à la sophistication des cyberattaques et à l'absence de données historiques préalablement étiquetées comme "fraude", la solution implémente des modèles d'**apprentissage non supervisé** (Machine Learning). L'algorithme apprend de manière autonome à modéliser le comportement normal des utilisateurs afin d'isoler mathématiquement les déviations statistiques suspectes (montants inhabituels, anomalies horaires, fréquences critiques). 

L'intérêt pratique de la solution est de classifier ces risques et de simuler le déclenchement automatisé d'une **alerte instantanée par SMS** sur le numéro de téléphone du client concerné pour bloquer la fraude à la source.

---

## 👥 Constitution de l'Équipe & Matrice RACI
Conformément à la phase d'initialisation (**Semaine 01**), les rôles et responsabilités ont été distribués de manière rigoureuse pour couvrir l'ensemble des livrables :

* **Rôle 1 : Chef de Projet / Responsable Qualité & Rédaction**
    * *Missions :* Pilotage du calendrier d'avancement, indicateurs de progression, préparation des questions d'encadrement, garant de la cohérence du rapport final (Normes Letter US, Max 20 pages).
* **Rôle 2 : Data Engineer / Responsable Données**
    * *Missions :* Acquisition, ingestion et structuration du jeu de données (Proxy/Simulation), nettoyage, traitement des valeurs manquantes, ingénierie des variables (*Feature Engineering*), normalisation et ACP.
* **Rôle 3 : Data Scientist / Responsable Modélisation & IA**
    * *Missions :* Implémentation et entraînement des algorithmes non supervisés (*Isolation Forest*, *DBSCAN*), optimisation des hyperparamètres, gestion des taux de faux positifs.
* **Rôle 4 : Développeur BI / Responsable Visualisation & Démo**
    * *Missions :* Analyse Exploratoire des Données (EDA), création de la banque de graphiques de distribution, développement de l'interface de démonstration (Streamlit) pour la simulation d'alerte SMS.

### Matrice RACI (Semaines 01 à 04)
| Livrables & Tâches Principales | Chef de Projet | Data Engineer | Data Scientist | Développeur BI |
| :--- | :---: | :---: | :---: | :---: |
| **S01 : Analyse du Cadrage & RACI** | **A** | **R** | **R** | **R** |
| **S03 : Rédaction Section 4.1 (Problématique)** | **R** / **A** | **C** | **C** | **I** |
| **S03 : Rédaction Lettre Demande de Données** | **R** / **A** | **I** | **I** | **I** |
| **S04 : Pipeline d'Ingestion & Setup Environnement** | **I** | **R** / **A** | **C** | **I** |

*Légende : R = Responsible (Réalisateur), A = Accountable (Approbateur unique), C = Consulté, I = Informé.*

---

## 📅 Calendrier d'Avancement et Feuille de Route (CRISP-DM)

Le projet s'étale sur 10 semaines professionnelles, du **21 mai 2026 au 24 juillet 2026** :

* **S-01 (21 mai - 24 mai) | Initialisation & Cadrage Institutionnel**
    * *Tâches :* Lancement officiel, pré-analyse des sujets, constitution de l'équipe et répartition RACI.
    * *Livrables :* Charte de projet, structure Git activée.
* **S-02 (25 mai - 31 mai) | Consolidation Théorique**
    * *Tâches :* Revue académique des architectures non supervisées et des fondements mathématiques de l'ACP, Isolation Forest et DBSCAN.
    * *Livrables :* Fiches de synthèse bibliographique.
* **S-03 (1 Juin - 7 Juin) | Cadrage Stratégique & Planification**
    * *Tâches :* Finalisation de la compréhension métier Unibank, rédaction de la section *4.1 Problématique et contexte*, rédaction de la lettre de demande officielle de données.
    * *Livrables :* **Rapport Section 4.1 finalisée**, Lettre administrative prête.
* **S-04 (8 Juin - 14 Juin) | Acquisition des Données & Proxy**
    * *Tâches :* Transmission de la lettre à l'administration. Sélection et intégration du jeu de données d'émulation bancaire (*Dataset Indian Banking* ou *PaySim*) en attente de retour. Configuration de l'environnement virtuel.
    * *Livrables :* Pipeline d'ingestion initial, fichier `requirements.txt`.
* **S-05 (15 Juin - 21 Juin) | Analyse Exploratoire des Données (EDA)**
    * *Tâches :* Audit de qualité (valeurs manquantes, doublons), graphiques de distribution des charges transactionnelles, matrices de corrélations, analyse du déséquilibre empirique des classes d'anomalies.
    * *Livrables :* Notebook Python `01_eda_and_cleaning.ipynb`, banque d'images de distribution.
* **S-06 (22 Juin - 28 Juin) | Ingénierie des Variables (Feature Engineering)**
    * *Tâches :* Création des indicateurs métier (fréquence par unité de temps, ancienneté du compte, indicateur de plage horaire suspecte). Encodage des canaux d'accès et normalisation des variables continues (`StandardScaler`).
    * *Livrables :* Notebook Python `02_feature_engineering.ipynb`, Dataset pré-traité final.
* **S-07 (29 Juin - 05 Juillet) | Modélisation Globale & Réduction de Dimension**
    * *Tâches :* Implémentation de l'ACP (Analyse en Composantes Principales) pour étudier la variance expliquée. Établissement des lignes de base statistiques (*Z-Score*, *IQR*). Premier entraînement de l'algorithme *Isolation Forest*.
    * *Livrables :* Notebooks `03_baseline_and_pca.ipynb` et `04_isolation_forest.ipynb`, **Rapport Section 4.3 (Méthodologie)**.
* **S-08 (6 Juillet - 12 Juillet) | Modélisation Avancée & Prototypage**
    * *Tâches :* Implémentation du modèle basé sur la densité *DBSCAN*. Analyse comparative des performances (IF vs DBSCAN vs Baseline). Maquettage de l'interface de décision Streamlit.
    * *Livrables :* Notebook `05_dbscan_and_comparison.ipynb`, Prototype Streamlit de l'alerte SMS, **Rapport Sections 4.4 & 4.5**.
* **S-09 (13 Juillet - 19 Juillet) | Validation Métier & Consolidation Éditoriale**
    * *Tâches :* Calcul fin des scores (Silhouette, taux de faux positifs), analyse éthique de l'usage des données bancaires haïtiennes. Revue éditoriale stricte du manuscrit (Letter US, Times New Roman 12, max 20 pages).
    * *Livrables :* **Rapport final PDF unique**, Support PowerPoint, Capsule vidéo de démonstration.
* **S-10 (20 Juillet - 24 Juillet) | Soutenance & Clôture**
    * *Tâches :* Répétition générale (Exposé minuté de 15-20 min), préparation à la session Q&R de 10 min avec le jury, dépôt administratif final.
    * *Livrables :* Code source complet archivé, Dépôt officiel validé.

---

## 🛠️ Architecture Technique & Déploiement

### Pile Technologique
* **Langage :** Python 3.10+
* **Traitement & Analyse :** `pandas`, `numpy`, `scikit-learn`, `scipy`
* **Visualisation :** `matplotlib`, `seaborn`
* **Prototypage de l'Interface :** `streamlit` (Simulation d'alerte SMS)

### Installation de l'Environnement
Pour initialiser l'environnement virtuel de développement de manière standardisée :
```bash
# Clonage du dépôt projet
git clone https://github.com/Ventoy-01/projet_final_capstone_SDMIA_2026.git
cd projet-detection-anomalies

# Création et activation de l'environnement virtuel
python -m venv venv
source venv/bin/activate  # Sur Windows: venv\\Scripts\\activate

# Installation des dépendances requises
pip install -r requirements.txt