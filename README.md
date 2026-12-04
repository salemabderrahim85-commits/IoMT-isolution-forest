# Détection d’anomalies dans les réseaux IoMT

## Comparaison de deux seuils avec Isolation Forest

Ce notebook étudie si le recalibrage du seuil d’un modèle Isolation Forest sur du trafic normal en activité réduit les fausses alertes, tout en maintenant la détection des attaques.

**Auteurs :** BENABOUD Roqia et ABDERRAHIM Salem  
**Jeu de données :** CICIoMT2024, partie Wi-Fi/MQTT  
**Évaluation :** essai exploratoire sur données réelles

## Objectif et approche

Le modèle Isolation Forest est entraîné une seule fois sur du trafic normal au repos. Deux seuils sont ensuite comparés sur exactement le même jeu de test :

- **Fixe (repos)** : seuil choisi sur un lot de réglage de trafic au repos.
- **Recalibré (activité)** : seuil choisi sur un lot de réglage de trafic normal en activité.

Le seuil correspond au quantile supérieur pour viser **2 % d’alertes sur le lot de réglage**. Ce taux cible concerne le réglage, pas le test. Une observation est signalée lorsque son score d’anomalie dépasse le seuil; un score plus élevé indique une observation plus atypique.

Le découpage est conçu pour séparer les captures avant l’évaluation. Les caractéristiques sont sélectionnées parmi une liste définie à l’avance et selon leur présence dans les captures d’entraînement. Les colonnes contenant des valeurs manquantes sont imputées par la médiane dans un pipeline avec Isolation Forest.

## Résultats rapportés

| Indicateur | Seuil fixe (repos) | Seuil recalibré (activité) |
| --- | ---: | ---: |
| Seuil | 0,61254 | 0,79050 |
| Fausses alertes au repos | 2,22 % | 0,04 % |
| Fausses alertes en activité | 21,82 % | 2,30 % |
| Rappel sur l’ARP spoofing | 63,47 % | 0,00 % |
| Observations d’attaque détectées | 1 107 / 1 744 | 0 / 1 744 |

Le recalibrage réduit les fausses alertes sur le trafic actif de **19,52 points de pourcentage**, mais le rappel sur l’attaque ARP spoofing baisse de **63,47 points**. Il ne satisfait donc pas l’objectif de réduction des fausses alertes sans forte perte de détection.

Les valeurs sont pondérées par le nombre de lignes retenues, et non par une moyenne où chaque capture aurait le même poids. Les résultats reposent sur une seule capture pour chacun des états repos, activité et attaque.

## Données attendues

Le notebook pointe par défaut vers le jeu de données Kaggle monté à cet emplacement :

```text
/kaggle/input/datasets/roqiaben/wifi-and-mqtt
```

Le manifeste créé par le notebook indique les trois fichiers utilisés dans l’essai rapporté :

```text
Idle.pcap.csv,idle,idle_1,
Active.pcap.csv,active,active_1,
ARP_Spoofing_test.pcap.csv,attack,arp_1,Spoofing
```

Les fichiers doivent contenir des colonnes correspondant aux variables candidates. Le notebook normalise les noms de colonnes avant de vérifier leur présence. Il faut au moins cinq variables candidates compatibles avec les captures d’entraînement et les captures évaluées.

## Dépendances

Le notebook utilise :

- Python
- NumPy
- pandas
- Matplotlib
- scikit-learn
- IPython
- ipywidgets (pour le test interactif d’une ligne)

Il ne précise pas de versions de paquets.

## Installation et exécution

1. Ouvrir ou importer le notebook dans un environnement Jupyter disposant des dépendances ci-dessus. Le chemin des données par défaut est celui d’un environnement Kaggle.
2. Rendre le jeu de données disponible à `/kaggle/input/datasets/roqiaben/wifi-and-mqtt`, ou modifier `DATA_DIR` dans la première cellule de code.
3. Vérifier que les fichiers indiqués dans le manifeste existent. Pour d’autres captures, modifier `MANIFEST_CSV` ou le manifeste construit dans la première cellule. Les colonnes du manifeste sont `file,state,capture,family`; les états attendus sont `idle`, `active` et `attack`. Les fichiers d’une même acquisition doivent partager le même identifiant `capture`; les captures d’attaque doivent avoir une `family` renseignée.
4. Exécuter les cellules dans l’ordre, du début à la fin.

Les réglages principaux sont définis au début du notebook :

- `SEED = 42` : graine aléatoire.
- `TAUX_CIBLE = 0.02` : taux cible d’alertes sur les lots de réglage.
- `N_CAL = 2000` : nombre maximal de lignes échantillonnées pour chaque réglage de seuil.
- `MAX_PAR_CAPTURE = 30_000` : plafond de lignes échantillonnées par capture après séparation.
- `EXPLORATOIRE_BLOCS = True` : autorise le partage d’une capture en blocs lorsqu’il manque des captures indépendantes.
- `MARGE_RAPPEL_PP = 2.0` : marge descriptive en points de pourcentage utilisée pour commenter la variation du rappel.

Le mode blocs exige un seul CSV ordonné pour la capture concernée. Il suppose que l’ordre des lignes conserve la chronologie; des blocs non chevauchants sont séparés par un intervalle de 5 %. Il s’agit d’un mode exploratoire, pas d’une évaluation sur des captures indépendantes. Pour une évaluation par captures indépendantes, désactiver ce mode et fournir suffisamment de captures : au moins trois captures de repos et deux captures d’activité. Les captures d’attaque sont réservées au test.

Le notebook contient aussi un mode de démonstration synthétique (`MODE_DEMO = True`), qui génère des CSV artificiels pour vérifier l’exécution. Ces données ne remplacent pas l’essai sur CICIoMT2024. Le mode est désactivé par défaut.

## Fichiers produits

Les résultats sont enregistrés dans `resultats_REELS_EXPLORATOIRES` lorsque les réglages par défaut sont utilisés, sous `/kaggle/working` si ce dossier existe, sinon dans le répertoire courant. Le notebook produit :

- `comparaison_seuils.csv` : métriques globales sur le test.
- `rappel_par_famille.csv` : rappel par famille d’attaque.
- `resultats_par_capture.csv` : métriques par capture.
- `partition_captures.csv` : affectation des captures ou blocs aux rôles.
- `parametres.csv` : paramètres de l’expérience et seuils obtenus.
- `comparaison_seuils.png` : graphique des fausses alertes et du rappel.
- `distribution_scores.png` : distributions des scores et seuils.

D’autres cellules affichent des matrices de confusion et proposent un petit contrôle interactif pour examiner la prédiction d’une ligne du jeu de test.

## Méthodologie et précautions

- Le modèle et l’imputation sont ajustés uniquement sur le lot d’entraînement au repos.
- Les seuils sont déterminés séparément sur des lots de réglage au repos et en activité, avec le même effectif et le même quantile.
- Les attaques sont réservées au test; les métriques sont calculées sur le même test pour les deux seuils.
- La séparation par capture vise à éviter que des lignes d’une même acquisition se retrouvent dans des rôles différents. Vérifier aussi les recoupements liés à l’appareil ou à la session avant de revendiquer une généralisation à de nouveaux appareils ou sessions.
- La marge de 2 points est une règle descriptive fixée par le notebook; elle ne constitue pas une preuve statistique de non-infériorité.

## Limites

L’expérience rapportée utilise une seule capture par état normal et une seule capture d’attaque. En mode exploratoire, les blocs proviennent de captures uniques et ne constituent pas des captures indépendantes. Les observations d’une même capture peuvent être dépendantes, les taux reflètent les lignes retenues et une seule famille d’attaque (ARP spoofing) est présentée. Ces résultats ne suffisent donc pas à généraliser la performance du modèle. Il faudrait répéter l’expérience sur plusieurs captures indépendantes, appareils ou sessions, ainsi que sur plusieurs familles d’attaques.
