# Analyse des ventes AutoPièces Maroc 2025

Projet guidé d'analyse de données : les commandes 2025 d'une boutique en ligne (fictive) de pièces auto, du nettoyage au tableau de bord.

> **Statut : en cours.** Le notebook est la version énoncé, les missions restent à compléter.

## Dataset
Données synthétiques générées par le notebook (Mission 0, `seed` fixe) : 3 000 commandes et 40 doublons, 9 colonnes, volontairement « sales » (villes mal écrites, valeurs manquantes). Le fichier `commandes_2025.csv` est créé à l'exécution.

## Questions
- Quelles villes rapportent le plus ?
- Quels produits et catégories se vendent le mieux ?
- Comment évoluent les ventes au fil de l'année ?
- Qui sont les clients, et sont-ils satisfaits ?
- Que rapporterait une promo sur les batteries en hiver ?

## Démarche
1. Catalogue de produits en Python pur
2. Chargement et exploration des commandes
3. Nettoyage (doublons, villes, valeurs manquantes)
4. Réponses aux questions business (`groupby`, masques)
5. Calculs matriciels avec NumPy
6. Évolution dans le temps (`resample`)
7. Tableau de bord de 6 graphiques (`tableau_de_bord.png`)
8. Rapport final (`rapport_2025.txt`)

## Stack
Python, Pandas, NumPy, Matplotlib
