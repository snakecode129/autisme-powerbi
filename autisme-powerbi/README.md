# Analyse décisionnelle de la prévalence de l’autisme (Power BI)

Comment la prévalence rapportée de l’autisme évolue-t-elle, où a-t-elle été étudiée et avec quelles méthodes ?
Projet réalisé à l’ESEN (filière Business Intelligence, 2026) à partir de 207 études publiées entre 1966 et 2022.

![Synthèse](images/1-synthese.png)

## Démarche

1. **Exploration** avec Python (pandas, matplotlib)
2. **Préparation** avec Power Query : typage, valeurs manquantes, harmonisation des pays
3. **Modélisation** en étoile : 1 table de faits, 3 dimensions (pays, âge, année)
4. **25 mesures DAX**, dont le GARSI
5. **4 pages** : Synthèse, Évolution, Géographie, Méthodes et qualité

![Modèle](images/5-modele.png)

## Principaux résultats

- 207 études, 42 pays, prévalence médiane rapportée de 6,20 pour 1 000.
- Médiane de 0,54 avant 2000 (29 études) contre 7,00 depuis 2000 (178 études).
- L’Europe et l’Amérique du Nord regroupent 71 % des études ; l’Afrique n’en compte que 3.
- Les adultes sont inclus dans 11,88 % des études dont l’âge est renseigné.

> **Limites.** La hausse reflète en partie l’évolution des critères diagnostiques et du dépistage. Elle ne prouve pas à elle seule une augmentation réelle de l’autisme. Les méthodes et les âges diffèrent d’une étude à l’autre.

## Indice GARSI

Le *Global Autism Research & Surveillance Index* est un indice défini dans ce projet (0 à 100, par pays). C’est la moyenne de quatre scores : recherche, démographie, méthodologie et temporalité. Il mesure la couverture de la recherche, pas la prévalence, et n’est pas un indice officiel.

## Aperçu

![Évolution](images/2-evolution.png)
![Géographie](images/3-geographie.png)
![Méthodes et qualité](images/4-methodes-qualite.png)

## Contenu du dépôt

| Dossier | Contenu |
| --- | --- |
| `data/` | Données des études et correspondance des pays |
| `notebooks/` | Exploration Python |
| `powerbi/` | Rapport `.pbix` et thème |
| `images/` | Captures d’écran |

## Utilisation

- Ouvrir `powerbi/projet_autisme_v2.pbix` avec Power BI Desktop. Pour actualiser les données, adapter le chemin des fichiers dans *Paramètres de la source de données*.
- Notebook : `pip install -r requirements.txt`, puis `jupyter notebook notebooks/exploration.ipynb`.

## Source des données

Centers for Disease Control and Prevention (CDC) : [tableau des données](https://www.cdc.gov/autism/data-research/data-table.html) et [data.cdc.gov](https://data.cdc.gov/d/9mw4-6adp).

## Auteures

Nesrine Gammoudi et Nesrine Benmahmoud. Enseignante : Dalila Amara.
