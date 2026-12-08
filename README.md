# Forages solaires COSO et accès à l'électricité : audit descriptif à partir de l'Open Data du Togo

> Étude de cas préparée pour l'intervention **Togo AI Lab, Lives Tech, Data & IA, rubrique Open Data**
> Vendredi 18 décembre 2026, 15 h GMT
> Thème : « Open Data : valorisation des données publiques au service de l'innovation et du développement territorial au Togo »

**Auteur :** SAKPANI Paguiyedou, étudiant en 2e année IA et Big Data, École Nationale Polytechnique de Lomé (ENP de Lomé)

---

## 1. En une phrase

À partir de données publiques officielles, ce projet construit un audit lisible du **projet COSO** (forages photovoltaïques dans le Nord du Togo) : où se trouvent les ouvrages, combien ils coûtent, combien de temps leur réalisation a pris, qui en bénéficie, et comment cette répartition se situe par rapport à l'**accès à l'électricité** des territoires concernés.

## 2. Problématique

> Où, à quel coût et avec quels délais le projet COSO a-t-il équipé les communautés du Nord-Togo en forages solaires, et comment cette répartition se situe-t-elle par rapport à l'accès à l'électricité des territoires ?

Questions de recherche :

1. Comment les ouvrages se répartissent-ils par préfecture et par type (eau de boisson, maraîchage, écoles, centres communautaires, marchés) ?
2. Quel est le coût par bénéficiaire, **à l'intérieur de chaque type d'ouvrage** ?
3. De combien la durée d'exécution dépasse-t-elle la durée prévue ?
4. Quelle part des bénéficiaires directs sont des femmes ?
5. Que montre la comparaison avec l'accès à l'électricité par préfecture (2018 à 2021) ?
6. Quelle est la qualité de ces données ouvertes, et que faut-il corriger pour qu'elles servent mieux ?

## 3. Pourquoi ce projet est utile

**Pour la transparence.** Le jeu de données COSO est publié depuis juin 2026 et n'a, à ma connaissance, aucune réutilisation sur le portail. Le rendre lisible (coûts, délais, répartition) est exactement ce que l'Open Data est censé permettre.

**Pour le diagnostic territorial.** Les indicateurs permettent de repérer des écarts à examiner. Par exemple, deux préfectures (Tandjoaré et Kpendjal) ont un accès à l'électricité d'environ 2 % qui n'a pas progressé entre 2018 et 2021. Ce sont des questions à poser aux décideurs, pas des verdicts.

**Pour la qualité des données publiques.** Le projet documente ce qui manque ou ne tient pas (coordonnées absentes, valeurs aberrantes, dates ambiguës). Ce retour est utile aux producteurs de données.

**Pour la méthode.** Il montre, du fichier brut au tableau de bord, comment passer d'une donnée publique à une information utilisable, en gardant un esprit critique.

> L'impact visé est un **impact d'usage de la donnée** : démontrer qu'avec des données publiques, on peut produire un audit rigoureux, en disant précisément ce qu'elles permettent et ce qu'elles ne permettent pas.

## 4. Sources de données

| Jeu de données | Portail | Producteur | Fichier |
|---|---|---|---|
| Projet COSO, infrastructures d'alimentation en eau potable et hydraulique (PCIAEPH-TG) | opendata.gouv.tg | Ministère du Développement à la Base, de l'Inclusion Financière, de la Jeunesse et de l'Emploi des Jeunes | CSV (218 lignes, 84 colonnes) et GeoJSON |
| Taux d'accès à l'électricité par préfecture (DTAE-TG) | opendata.gouv.tg | INSEED | CSV (format long) |

Liens :

- Fiche COSO : https://opendata.gouv.tg/datasets/projet-coso-infrastructures-dalimentation-en-eau-potable-et-hydraulique-au-togo
- CSV COSO : https://opendata.gouv.tg/api/1/datasets/r/937475e4-d7f2-4a05-bd26-1b34c86b42b1
- GeoJSON COSO : https://opendata.gouv.tg/api/1/datasets/r/3138b561-13c9-4ccb-899f-d3e296b1b729
- Fiche électricité : https://opendata.gouv.tg/datasets/donnees-ouvertes-sur-le-taux-dacces-a-lelectricite-par-prefecture-au-togo
- CSV électricité : https://opendata.gouv.tg/api/1/datasets/r/98ff26d8-d0d9-4a7e-b5e3-19d46d96d143

**Règle des 80 %** : 100 % des jeux de données utilisés à ce stade proviennent du portail opendata.gouv.tg. Toute source ajoutée sera listée dans `sources_donnees.md` avec la part restante.

Licences : COSO sous ODC-PDDL 1.0 ; électricité indiquée « Other (Open) » sur la fiche.

## 5. Ce que les données contiennent (après vérification)

Les colonnes ont été **vérifiées dans les fichiers téléchargés**, pas seulement lues sur les fiches.

**COSO (218 lignes avant nettoyage)** : type d'ouvrage et statut, coûts estimés et contractuels, une dizaine de dates (lancement, fin prévue, fin réelle, réceptions), population et bénéficiaires hommes/femmes, profondeur et débit du forage, hiérarchie territoriale (village, canton, commune, préfecture, région), latitude et longitude.

**Répartition par type :** 72 forages d'eau de boisson, 57 maraîchers, 55 en milieu scolaire, 24 centres communautaires, 9 en marchés, 1 salle de réunion.

**Électricité :** taux d'accès (%) de 2018 à 2021 et nombre d'abonnés BT de 2018 à 2020, au niveau national, régional et préfectoral.

## 6. Nettoyage : décisions méthodologiques

Chaque décision est tracée dans `journal_nettoyage.csv` et `journal_colonnes_supprimees.csv`.

| Problème constaté | Décision |
|---|---|
| Colonnes inapplicables au secteur eau ou vides à plus de 60 % (pistes, éclairage, latrines, marchés...) | Colonnes supprimées (33 sur 73 après nettoyage initial), liste conservée |
| Colonne `canton` vide à 92 % | Canton extrait depuis `hierarchy` |
| Coordonnées vides ou à (0, 0) : 86 lignes valides sur 218 | Drapeau `geo_valide`, aucune coordonnée inventée |
| Profondeurs et débits aberrants (jusqu'à 9239 m et 8500) | Drapeaux `profondeur_aberrante`, `debit_aberrant`, lignes conservées |
| Bénéficiaires supérieurs à la population | Drapeau `benef_incoherent` |
| Sous-projets découpés en plusieurs lignes (`joint_subproject_number`) | Regroupement pour les effectifs, environ 212 sous-projets distincts |
| `expected_end_date` calculée à partir du lancement (écart médian de 1 jour avec lancement + durée prévue) | Indicateur calculé et nommé **dépassement de la durée prévue**, pas retard contractuel |
| Noms de préfectures différents entre COSO et INSEED | Harmonisation (ex. Oti et Oti Sud fusionnées, Kpendjal et Kpendjal Ouest fusionnées, Tandjouaré orthographié Tandjoaré) |

Principe : **on signale, on ne supprime pas les lignes douteuses**. Chaque graphique annonce le nombre de lignes utilisées.

## 7. Ce que les données permettent après nettoyage

**Possible :**

- Répartition des ouvrages par préfecture et par type.
- Coût par bénéficiaire, calculé par type d'ouvrage, en médiane et quartiles.
- Distribution du dépassement de la durée prévue (environ 210 ouvrages calculables).
- Part des femmes parmi les bénéficiaires directs.
- Carte des ouvrages géolocalisés, annoncée comme partielle.
- Tableau de comparaison entre les 7 unités territoriales communes et l'accès à l'électricité.
- Tableau de bord interactif avec filtres par préfecture et par type.

**Constats préliminaires (à confirmer par l'EDA) :**

| Unité | Lignes COSO | Accès 2018 | Accès 2021 |
|---|---|---|---|
| Cinkassé | 72 | 37,9 % | 49,3 % |
| Oti + Oti Sud | 54 | 15,8 % | 23,7 % |
| Tône | 38 | 23,8 % | 33,4 % |
| Tandjoaré | 18 | 2,4 % | 2,3 % |
| Tchamba | 13 | 18,3 % | 34,4 % |
| Binah | 13 | 17,5 % | 20,6 % |
| Kpendjal + Kpendjal Ouest | 10 | 2,1 % | 1,9 % |

**Non possible, et dit comme tel :**

- Mesurer l'impact réel des forages (santé, revenus, qualité de l'eau) : le fichier décrit des ouvrages construits, pas leurs effets.
- Conclure que COSO « cible bien ou mal » : les villages choisissent leurs sous-projets et il n'y a que 7 unités territoriales communes.
- Faire des tests statistiques sur les préfectures (n = 7).
- Faire du Machine Learning solide : 218 lignes et un statut quasi constant (217 ouvrages sur 218 à 100 %). Un modèle exploratoire des dépassements de durée reste un bonus éventuel, jamais le cœur du projet.
- Dire qu'une préfecture est sous-équipée sans sa population, qui reste à intégrer.

## 8. Limites assumées

1. Seuls 39 % des ouvrages ont des coordonnées valides.
2. La date de fin prévue est liée au lancement : le dépassement ne capte pas les délais avant le lancement (passation de marché, signature).
3. Les coûts sont comparés uniquement à l'intérieur d'un même type (les forages scolaires incluent des bâtiments de classes).
4. 88 % des ouvrages sont dans la région des Savanes : l'étude est centrée sur le Nord.
5. Le fichier d'électricité mélange des niveaux (pays, régions, préfectures regroupées), certains taux dépassent 100 % (hors territoires étudiés) et la méthode de calcul n'est pas documentée.
6. Aucune population par préfecture à ce stade : les comptages d'ouvrages ne sont pas normalisés.

## 9. Structure du dépôt

```
.
├── README.md
├── data/
│   ├── raw/                    # fichiers téléchargés, jamais modifiés
│   └── processed/
│       ├── dataset_final.csv   # 218 lignes, 40 colonnes
│       └── journaux/           # journal_nettoyage.csv, journal_colonnes_supprimees.csv
├── notebooks/
│   ├── 01_nettoyage_fusion.ipynb
│   └── 02_eda.ipynb
├── dashboard/                  # application du tableau de bord
├── slides/                     # présentation (10 diapositives maximum)
└── sources_donnees.md          # liens vers les jeux utilisés
```

## 10. Livrables attendus

- [ ] Tableau de bord interactif, fourni avec les fichiers nécessaires en ZIP
- [ ] Présentation de 10 diapositives maximum
- [ ] Fichier récapitulatif des sources (`sources_donnees.md`)

## 11. Feuille de route (du 8 au 18 décembre 2026)

**Déjà fait**
- [x] Diagnostic des portails et choix du sujet
- [x] Validation des fichiers (dimensions, colonnes, manquants, doublons, coordonnées)
- [x] Nettoyage COSO et fusion avec l'électricité
- [x] Dataset final enregistré (218 lignes, 40 colonnes)

**À faire**
- [ ] Vérifier le GeoJSON COSO (nombre de géométries valides) et les limites des préfectures sur geodata.gouv.tg
- [ ] Ouvrir la fiche « Population par subdivision administrative » (DPSSA-TG) pour normaliser par habitant
- [ ] EDA : qualité, vue d'ensemble, coûts, délais, équité, croisement avec l'électricité
- [ ] Décider des indicateurs finaux et des seuils d'aberrance (histogrammes à l'appui)
- [ ] Construire le tableau de bord (filtres préfecture et type, carte partielle annoncée)
- [ ] Rédiger les recommandations prudentes
- [ ] Préparer les diapositives (message central, qualité des données, constats, limites)
- [ ] Rédiger `sources_donnees.md`
- [ ] Répétition de l'intervention et tests du tableau de bord

**Structure proposée pour les 10 diapositives**
1. Le problème et la question posée
2. Les données officielles utilisées (liens, règle des 80 %)
3. Qualité des données : ce qui a été trouvé et corrigé
4. Où sont les ouvrages (répartition et carte partielle)
5. Combien ils coûtent (par type)
6. Combien de temps (dépassement de la durée prévue)
7. Qui en bénéficie (équité)
8. Contraste avec l'accès à l'électricité
9. Limites et ce qu'on ne peut pas conclure
10. Recommandations prudentes pour les producteurs de données

## 12. Recommandations prévues (à valider après l'EDA)

- Renseigner systématiquement les coordonnées géographiques des ouvrages.
- Publier les dates contractuelles initiales, distinctes des dates révisées.
- Homogénéiser les unités et les contrôles de saisie (profondeur, débit, bénéficiaires).
- Documenter la méthode de calcul du taux d'accès à l'électricité et signaler les niveaux administratifs.
- Publier les données de résultat (fonctionnement, pannes, fréquentation) pour permettre de mesurer l'impact.

## 13. Reproduire le projet

```bash
pip install pandas numpy matplotlib geopandas plotly
# 1. Placer les fichiers téléchargés dans data/raw/
# 2. Exécuter notebooks/01_nettoyage_fusion.ipynb
# 3. Exécuter notebooks/02_eda.ipynb
```

## 14. Licence et crédits

Données : opendata.gouv.tg, selon les licences indiquées sur chaque fiche. Citer les producteurs : Ministère du Développement à la Base (COSO) et INSEED (électricité).
Code et analyses : SAKPANI Paguiyedou.
