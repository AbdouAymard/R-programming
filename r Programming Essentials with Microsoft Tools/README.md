# Analyse des données clients et fidélité en R

Ce projet met en pratique la manipulation, le filtrage et la segmentation de données avec R et `dplyr` à partir des fichiers d'un café.

## Ce qui a été réalisé

- **Import et vérification** : chargement de `customer_data.csv` et `loyalty_data.csv` et contrôle de la structure avec `str()`.
- **Analyse des clients** : filtrage des clients âgés de plus de 30 ans (`Above_30`), sélection des clientes ayant acheté `"Smoothies"` (`df_filtered`), puis extraction des colonnes `Age` et `Product` (`df_selected`).
- **Segmentation du programme de fidélité** : ajout de la colonne `Tier` dans `loyalty_data` avec `mutate()` et `case_when()` selon `LoyaltyPoints` (`Bronze` sous 200 points, `Silver` de 200 à 499 points, `Gold` à partir de 500 points).
- **Export des résultats** : sauvegarde des tableaux finaux sans numéros de lignes (`row.names = FALSE`).

## Fichiers du projet

- `cafe_analysis.R` : script principal contenant les quatre étapes de l'analyse.
- `customer_data.csv` : données sources des clients.
- `loyalty_data.csv` : données sources des points de fidélité.
- `revised_customer_data.csv` : export de `df_selected` (`Age` et `Product`).
- `revised_loyalty_data.csv` : export de `loyalty_data` enrichi avec la colonne `Tier`.

## Outils et fonctions utilisés

- **Langage** : R
- **Package** : `dplyr` (`filter()`, `select()`, `mutate()`, `case_when()`, opérateur `%>%`)
- **Fonctions de base** : `read.csv()`, `str()`, `write.csv()`

## Exécution

Lancer le script depuis le dossier contenant les fichiers CSV :

```bash
Rscript cafe_analysis.R
```
