# PROJET_D-ANALYSE_DES_DONNEES
# Analyse de la relation Diplôme–Revenu (Canada 2021) — Sprint 2

Ce projet explore l'impact du niveau de scolarité sur les revenus d'emploi au Canada en utilisant les données du recensement de 2021. L'étude analyse comment des facteurs socio-démographiques et professionnels influencent cette corrélation.

## 🎯 Question de Recherche
> **Comment le revenu des populations ayant un emploi a‑t‑il varié en fonction du diplôme obtenu, et dans quelle mesure ce lien était influencé par le sexe, la province et le parcours de carrière des individus au Canada en 2021 ?**

## 👥 Population étudiée
- Individus **ayant un emploi** (revenu d’emploi > 0).
- **Âge ≥ 15 ans**.

## 📊 Variables Utilisées
Le projet s'appuie sur les variables suivantes issues des données de Statistique Canada :
- **Cible :** `EmpIn` (Revenu d'emploi).
- **Éducation :** `HDGREE` (Plus haut diplôme obtenu).
- **Démographie :** `AGEGRP` (Âge), `Gender` (Sexe), `MarStH` (Statut matrimonial).
- **Identité :** `BFNMEMB`, `DPGRSUM`, `Citizen`, `IMMSTAT` (Immigration et diversité).
- **Emploi & Géo :** `JOBPERM` (Type d'emploi), `PR` (Province).

## 💡 Hypothèses
1. **H1 :** Le revenu moyen d'emploi augmente avec le niveau de diplôme obtenu.
2. **H2 :** À diplôme égal, des disparités de revenus subsistent selon le sexe et la province.
3. **H3 :** La stabilité de l'emploi (`JOBPERM`) agit comme un levier significatif sur le niveau de revenu.

## 🛠️ Méthodologie
Le notebook réalise les étapes suivantes :
1. **Nettoyage des données :** Traitement des valeurs manquantes et filtrage de la population active.
2. **Ingénierie des variables :** Création de variables logarithmiques (`ln_emp`) et de variables indicatrices (dummies).
3. **Analyse Statistique :** Estimation d'un modèle de régression linéaire (OLS) pour quantifier l'effet de chaque variable.
4. **Visualisation :** Tableaux récapitulateurs des coefficients et du $R^2$.

## 💻 Installation
1. Clonez ce dépôt :
   ```bash
   git clone [https://github.com/votre-nom-utilisateur/nom-du-repo.git](https://github.com/votre-nom-utilisateur/nom-du-repo.git)
