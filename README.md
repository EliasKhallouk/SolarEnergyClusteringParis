# Projet d'Analyse de Production d'Énergie Photovoltaïque - Paris

**Auteurs** : Elias Khallouk - Wissam Shaaban  
**Institution** : EFREI - Python pour la DataScience  
**Année académique** : 2025/2026

---

## 📋 Description du Projet

Ce projet consiste à analyser un jeu de données réel de production photovoltaïque à Paris sur une année complète. L'objectif est d'identifier des régimes de production similaires à l'aide de techniques de clustering non supervisées.

La production d'énergie photovoltaïque dépend fortement des conditions environnementales telles que :
- L'irradiance solaire (directe et diffuse)
- La température ambiante
- La vitesse du vent
- Les paramètres techniques du système

---

## 🎯 Objectifs

### Phase 1 : Analyse Statistique Préliminaire ✅
- Exploration et compréhension du dataset
- Détection et traitement des valeurs aberrantes
- Analyse des patterns de production (journalier, mensuel, horaire)
- Visualisation des données
- Réponses aux questions clés :
  - Jour de production maximale
  - Jour de production minimale
  - Production journalière moyenne
  - Production mensuelle moyenne

### Phase 2 : Prétraitement et Normalisation (À venir)
- Nettoyage avancé des données
- Feature engineering
- Normalisation des variables

### Phase 3 : Clustering (À venir)
- Implémentation d'algorithmes de clustering from scratch
- Identification de régimes de production
- Validation et interprétation des clusters

---

## 📊 Dataset

**Source** : PVWatts (NREL)  
**Localisation** : Paris, France (48.85°N, 2.34°E)  
**Période** : 1 année complète (8760 heures)  
**Système** : 4 kW DC, modules standard, orientation Sud

### Variables du Dataset

| Variable | Description | Unité |
|----------|-------------|-------|
| Month | Mois | 1-12 |
| Day | Jour du mois | 1-31 |
| Hour | Heure de la journée | 0-23 |
| Beam Irradiance | Irradiance directe | W/m² |
| Diffuse Irradiance | Irradiance diffuse | W/m² |
| Ambient Temperature | Température ambiante | °C |
| Wind Speed | Vitesse du vent | m/s |
| Albedo | Coefficient de réflexion | - |
| Plane of Array Irradiance | Irradiance sur le panneau | W/m² |
| Cell Temperature | Température des cellules | °C |
| DC Array Output | Production DC | W |
| **AC System Output** | **Production AC (cible)** | **W** |

---

## 🛠️ Technologies Utilisées

- **Python 3.11**
- **pandas** : Manipulation de données
- **numpy** : Calculs numériques
- **matplotlib** : Visualisation
- **seaborn** : Visualisation statistique
- **Jupyter Notebook** : Environnement de développement

---

## 📂 Structure du Projet

```
SolarEnergyClusteringParis/
│
├── Data/
│   └── Paris_pvwatts_hourly.csv          # Dataset brut
│
├── analyse_preliminaire.ipynb            # Notebook d'analyse statistique
├── analyse_production_solaire_paris.png  # Visualisations de production
├── boxplots_valeurs_aberrantes.png       # Visualisations des outliers
└── README.md                             # Ce fichier
```

---

## 🚀 Utilisation

### Prérequis

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Exécution

1. Cloner le dépôt
2. Ouvrir le notebook : `jupyter notebook analyse_preliminaire.ipynb`
3. Exécuter toutes les cellules séquentiellement

---

## 📈 Résultats Clés (Phase 1)

### Production Maximale
- **Jour** : 150 (30 mai 2023)
- **Production** : 9.08 kWh

### Production Minimale
- **Jour** : 341 (7 décembre 2023)
- **Production** : 0.04 kWh
- **Ratio max/min** : 256x

### Production Moyenne
- **Journalière** : 3.53 kWh/jour
- **Annuelle** : 1,287 kWh/an

### Saisonnalité
- **Été (Juillet)** : 5.40 kWh/jour
- **Hiver (Décembre)** : 1.14 kWh/jour
- **Ratio été/hiver** : 4.72x

### Observations
- Forte variabilité saisonnière caractéristique de la latitude de Paris (48.85°N)
- Production maximale en été avec des journées longues et un angle solaire optimal
- Production minimale en hiver avec des journées courtes et un angle défavorable
- Patterns horaires clairs : production concentrée entre 8h et 18h avec pic à midi-13h

---

## 📊 Visualisations

Le notebook génère **10 graphiques professionnels** répartis en deux ensembles :

### Visualisations des Valeurs Aberrantes (Boxplots)
1. **Distribution globale avec outliers** : Boîte à moustaches montrant les 1,227 valeurs aberrantes
2. **Distribution mensuelle** : Boxplots par mois révélant la saisonnalité (hiver vs été)
3. **Distribution horaire** : Pattern de production journalier (8h-18h)
4. **Comparaison avant/après nettoyage** : Impact de la suppression des outliers

### Visualisations de l'Analyse de Production
5. **Production journalière totale sur l'année** : Tendance annuelle avec identification des jours extrêmes
6. **Production totale par mois** : Comparaison mensuelle en barres
7. **Production moyenne journalière par mois** : Évolution de la saisonnalité
8. **Distribution de la production horaire** : Histogramme des valeurs > 0
9. **Production moyenne par heure de la journée** : Pattern journalier
10. **Heatmap mois × heure** : Visualisation 2D des patterns spatio-temporels

---

## 🔍 Méthodologie

### Détection des Valeurs Aberrantes

Méthode **IQR (Interquartile Range)** :
- Q1 = 1er quartile (25%)
- Q3 = 3ème quartile (75%)
- IQR = Q3 - Q1
- Limites : [Q1 - 1.5×IQR, Q3 + 1.5×IQR]

**Résultat** : 14% des données identifiées comme aberrantes et exclues de l'analyse

### Traitement des Données
- Suppression des valeurs négatives (3 enregistrements)
- Exclusion des valeurs au-delà de la limite supérieure (1,227 enregistrements)
- Création de variables temporelles dérivées (Date, DayOfYear)
- Agrégations multiples (horaire, journalier, mensuel)

---

## 📝 Notes Pédagogiques

Ce notebook est conçu pour être :
- **Pédagogique** : Commentaires détaillés expliquant chaque étape
- **Professionnel** : Code structuré et bonnes pratiques
- **Reproductible** : Résultats vérifiables et traçables
- **Académique** : Niveau ingénieur avec rigueur scientifique

Chaque cellule contient :
- Commentaires en français expliquant le code
- Interprétations physiques et météorologiques des résultats
- Contextualisation des valeurs obtenues

---

## 📚 Références

- **PVWatts** : [NREL PVWatts Calculator](https://pvwatts.nrel.gov/)
- **Données climatiques** : Fichiers météo de référence pour Paris
- **Théorie photovoltaïque** : Influence de l'angle solaire, irradiance, température

---

## 📧 Contact

Pour toute question ou suggestion :
- Elias Khallouk
- Wissam Shaaban
- EFREI - Promotion 2025/2026

---

## 📄 Licence

Projet académique - EFREI 2025/2026