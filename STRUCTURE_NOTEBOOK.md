# Structure du Notebook - Analyse Photovoltaïque Paris

## ✅ Structure Actuelle (Conforme aux Consignes)

### 📋 INTRODUCTION
- Présentation du projet
- Description du dataset (8760 heures, Paris, 4kW DC)
- Caractéristiques techniques du système

---

### 📊 SECTION 1 : ANALYSE STATISTIQUE PRÉLIMINAIRE (Consigne 3)

**Objectif** : Analyser les données AVANT suppression, en ignorant les outliers statistiques

#### 1.1 Import des Bibliothèques
- pandas, numpy, matplotlib, seaborn, datetime

#### 1.2 Chargement et Exploration
- Chargement CSV (skiprows=31 pour ignorer métadonnées)
- 8760 observations, 12 colonnes
- Aperçu et statistiques descriptives

#### 1.3 Détection Valeurs Aberrantes **STATISTIQUES** (IQR)
- ✅ **Méthode IQR par mois** (contextualisée, saisonnalité)
- Identification outliers : ~2-3% des données
- Création `df_clean` (sans outliers IQR)
- **BUT** : Ignorer ces valeurs dans les analyses statistiques
- **4 Boxplots** : global, mensuel, horaire, avant/après

#### 1.4 Création Variables Temporelles
- Date (combinaison Month/Day/Hour)
- DayOfYear (1-365)

#### 1.5 Réponses aux 4 Questions ✅
1. Jour production maximale
2. Jour production minimale  
3. Production journalière moyenne
4. Production mensuelle moyenne (12 mois)

#### 1.6 Visualisations (6 graphiques)
- Production journalière annuelle
- Production mensuelle (barres)
- Production moyenne par mois (courbe)
- Distribution horaire (histogramme)
- Production par heure de la journée
- Heatmap (mois × heure)

#### 1.7 Synthèse et Interprétations
- Récapitulatif des 4 réponses
- Interprétations physiques et météorologiques

---

### 🧹 SECTION 2 : PRÉTRAITEMENT DES DONNÉES (Consigne 4)

**Objectif** : Préparer les données pour le clustering

#### 2.1 Suppression Périodes Nocturnes
- Conservation uniquement AC > 0
- ~4000-4500 observations conservées (~50%)
- Justification : pas d'information pour clustering

#### 2.2 Valeurs Aberrantes **PHYSIQUEMENT IMPOSSIBLES**
- ✅ **Différent de 1.3** : Ici ce sont des erreurs physiques, pas statistiques
- Irradiances négatives (violation lois physiques)
- Vitesse vent négative
- Températures incohérentes (< -30°C ou > 50°C)
- Production AC négative (double check)
- **BUT** : Supprimer les erreurs de mesure/capteurs
- Création `df_preprocessed`

---

### 🎯 SECTION 3 : SÉLECTION DES VARIABLES (Consigne 4.1)

#### 3.1 Variables Retenues (6)
1. Hour (heure de la journée)
2. Beam Irradiance (irradiance directe)
3. Diffuse Irradiance (irradiance diffuse)
4. Ambient Temperature (température)
5. Wind Speed (vitesse du vent)
6. AC System Output (production)

- Exclusion temporalité (Month, Day, DayOfYear)
- Création `df_clustering`

---

### 📏 SECTION 4 : STANDARDISATION Z-SCORE (Consigne 4.2)

#### 4.1 Implémentation Manuelle
- Fonction `standardize_zscore()` from scratch
- Calcul manuel de μ et σ
- Application : z_i = (x_i - μ) / σ
- **SANS bibliothèques externes** (pas de sklearn)

#### 4.2 Application
- Standardisation des 6 variables
- Vérification : μ ≈ 0, σ ≈ 1
- Création `df_standardized`

#### 4.3 Visualisation Comparative
- 6 graphiques avant/après standardisation
- Vérification de l'effet de la transformation

#### 4.4 Résumé Prétraitement
- État final du dataset
- ~4000-4500 observations
- 6 variables standardisées
- Prêt pour clustering

---

## 🔍 CLARIFICATION : Pas de Redondance !

### Différence entre Section 1.3 et Section 2.2

| Aspect | Section 1.3 (IQR) | Section 2.2 (Physique) |
|--------|-------------------|------------------------|
| **Type** | Outliers **statistiques** | Valeurs **physiquement impossibles** |
| **Méthode** | IQR (Q1 - 1.5×IQR, Q3 + 1.5×IQR) | Vérification contraintes physiques |
| **Exemples** | Production 3000W en été OK mais outlier statistique | Irradiance négative = IMPOSSIBLE |
| **Objectif** | Ignorer dans analyses pour éviter biais | Supprimer erreurs mesure/capteurs |
| **Contexte** | Dépend de la saison (contextualisé) | Indépendant du contexte |
| **Dataset créé** | `df_clean` | `df_preprocessed` |
| **Pourcentage** | ~2-3% des données | ~0.01-0.1% (très rare) |

### Flux des Données

```
df (8760 obs)
    ↓
    [Section 1.3] Suppression outliers IQR
    ↓
df_clean (~8600 obs)
    ↓
    [Section 2.1] Suppression périodes nocturnes (AC = 0)
    ↓
df_daytime (~4300 obs)
    ↓
    [Section 2.2] Suppression valeurs physiquement impossibles
    ↓
df_preprocessed (~4300 obs)
    ↓
    [Section 3] Sélection 6 variables
    ↓
df_clustering (4300 obs × 6 vars)
    ↓
    [Section 4] Standardisation z-score
    ↓
df_standardized (4300 obs × 6 vars, μ=0, σ=1)
    ↓
    [À venir] Clustering
```

---

## ✅ CONCLUSION

**Le notebook est bien organisé et suit exactement les consignes.**

Il n'y a **PAS de redondance** :
- Section 1.3 traite les outliers **statistiques** (IQR) pour l'analyse préliminaire
- Section 2.2 traite les valeurs **physiquement impossibles** pour le prétraitement

Les deux sont nécessaires et complémentaires !

**Prêt pour la suite** : Implémentation de l'algorithme de clustering.
