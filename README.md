

# Catastrophes naturelles, valeurs extrêmes et réassurance (R)

Nour Bermelli, décembre 2026

Fréquence des arrêtés de catastrophe naturelle, pluies extrêmes et
tarification d’une tranche de réassurance, sur données publiques.

**Outils :** R, tidyverse, GLM (Poisson, binomiale négative), extRemes
(GEV, GPD), fitdistrplus, simulation Monte-Carlo, Quarto.

## En bref

Trois questions d’assurance non-vie face au climat, traitées sur des
données publiques :

- **Les catastrophes naturelles reconnues sont-elles plus fréquentes ?**
  Sur 260 601 arrêtés CatNat (1982-2025), un GLM binomial négatif avec
  exposition montre que la reconnaissance des **sécheresses progresse de
  4,1 % par an** (IC 95 % : 3,3 à 5,0), alors que les inondations
  reculent. Le modèle de Poisson est rejeté (dispersion de 217).
- **Quelle pluie extrême attendre, et augmente-t-elle ?** Sur 4 stations
  de 75 ans, la pluie journalière centennale atteint **300 mm dans le
  Gard** (GEV), confirmée par une GPD (301 mm). Le test du rapport de
  vraisemblance ne met pas en évidence de hausse robuste station par
  station.
- **Combien coûte la queue des sinistres ?** Sur les sinistres incendie
  danois, la queue suit une GPD d’indice **xi = 0,50**. Une lognormale
  **sous-estime la VaR à 99,5 % de près de 46 %** et donne une prime de
  tranche 50 xs 20 environ 56 fois trop faible.

## A. Fréquence des catastrophes naturelles en France

**Données.** Arrêtés de reconnaissance de l’état de catastrophe
naturelle par commune (base GASPAR, data.gouv.fr), regroupés par
département, année et famille de péril, avec en exposition le nombre de
communes (Code officiel géographique de l’Insee). France métropolitaine,
1983-2023. La sécheresse n’est retenue qu’à partir de 1988, avant quoi
elle n’était pas couverte.

<div id="fig-taux">

![](reports/figures/fig-taux-1.png)

Figure 1: Arrêtés de catastrophe naturelle pour 100 communes, par an et
par famille de péril.

</div>

**Modèle.** Le nombre d’arrêtés N d’un département, une année, pour une
famille, est modélisé par log E\[N\] = log(nombre de communes) + niveau
de la famille + pente annuelle de la famille (+ effet département). La
famille « Autres », surtout des tempêtes, est exclue des modèles : sa
chute est d’abord réglementaire (depuis 1990, le vent relève de la
garantie tempête des contrats et non plus du régime CatNat).

| Modèle                           |     AIC |
|:---------------------------------|--------:|
| Poisson                          | 777 649 |
| Poisson + département            | 739 350 |
| Binomiale négative               |  60 119 |
| Binomiale négative + département |  59 719 |

Choix du modèle : le plus petit AIC gagne.

La surdispersion est massive sous Poisson (statistique de Pearson de 217
au lieu de 1). La binomiale négative la prend en compte (theta = 0,15).
L’effet département améliore peu l’ajustement : la variabilité vient
surtout des **années de crise** (1999, 2003, 2018, 2022), qui touchent
tout le territoire en même temps.

<div id="fig-tendances">

![](reports/figures/fig-tendances-1.png)

Figure 2: Évolution annuelle du nombre d’arrêtés par commune (binomiale
négative avec effet département, IC à 95 %).

</div>

**Lecture.** La sécheresse est le seul péril dont la reconnaissance
augmente : 4,1 % par an, soit environ un quadruplement en 35 ans. Une
partie de cette hausse tient à l’assouplissement des critères de
reconnaissance : un arrêté mesure une décision administrative, pas
directement l’aléa. D’où la partie B, sur des mesures physiques.

## B. Pluies extrêmes : niveaux de retour et non-stationnarité

**Données.** Pluie quotidienne en 24 h (Météo-France, 1950-2024) pour la
station la plus longue de 4 départements contrastés. Seules les années
d’au moins 330 jours mesurés sont gardées.

<div id="fig-maxima">

![](reports/figures/fig-maxima-1.png)

Figure 3: Maxima annuels de pluie journalière, avec une droite de
tendance indicative.

</div>

**Loi GEV.** Les maxima annuels suivent une loi des valeurs extrêmes
généralisée. La forme xi est positive partout : les queues sont lourdes.

<div id="fig-niveaux">

![](reports/figures/fig-niveaux-1.png)

Figure 4: Niveaux de retour de la pluie journalière (GEV) avec
intervalles de confiance à 95 %.

</div>

| Station              | Forme xi | Pluie centennale (mm) \[IC 95 %\] |
|:---------------------|---------:|:----------------------------------|
| ANTIBES-GAROUPE      |     0.04 | 169 \[132 ; 206\]                 |
| GENERARGUES          |     0.18 | 300 \[210 ; 391\]                 |
| MONTPELLIER-AEROPORT |     0.11 | 223 \[158 ; 288\]                 |
| PARIS-MONTSOURIS     |     0.29 | 126 \[ 67 ; 185\]                 |

Pour la station du Gard, une approche par dépassements de seuil (GPD
au-dessus de 75 mm, soit 137 jours) donne une pluie centennale de 301 mm
\[220 ; 383\], très proche de la GEV : les deux méthodes concordent.

**Les extrêmes augmentent-ils ?** On laisse la position de la GEV varier
linéairement avec l’année, et on teste ce modèle contre la GEV
stationnaire (rapport de vraisemblance, khi-deux à 1 degré de liberté).

| Station | Tendance de la position (mm / décennie) | Statistique LR | p-value |
|:---|---:|---:|---:|
| ANTIBES-GAROUPE | 0.1 | 0.01 | 0.920 |
| GENERARGUES | 2.5 | 2.14 | 0.143 |
| MONTPELLIER-AEROPORT | -1.7 | 1.88 | 0.171 |
| PARIS-MONTSOURIS | 0.9 | 4.08 | 0.043 |

Seul Paris est significatif à 5 %, et de justesse ; aucune station ne
l’est après correction pour 4 tests (Bonferroni, seuil 1,25 %). Une
hausse de quelques millimètres par décennie reste trop faible face à la
variabilité interannuelle pour être détectée sur une seule station : il
faudrait une analyse régionale.

## C. Sinistres incendie : queue, réassurance et capital

**Données.** 2 167 sinistres incendie de Copenhagen Re (1980-1990,
millions de couronnes danoises corrigées de l’inflation), soit 197
sinistres par an. Médiane : 1,8 M DKK ; maximum : 263 M DKK.

**Queue.** Au-dessus de u = 10 M DKK (109 sinistres), une GPD donne xi =
0,50 \[0,23 ; 0,76\], la valeur de référence de McNeil (1996) : une
queue très lourde. Une lognormale ajustée sur l’ensemble des sinistres
l’ignore complètement.

<div id="fig-queue">

![](reports/figures/fig-queue-1.png)

Figure 5: Probabilité de dépasser un montant (échelles logarithmiques) :
observations, GPD et lognormale.

</div>

| Montant (M DKK) | Sinistres observés au-delà | Prévus (lognormale) | Prévus (GPD) |
|----------------:|---------------------------:|--------------------:|-------------:|
|              20 |                         36 |               2.224 |         36.9 |
|              50 |                          7 |               0.014 |          7.2 |
|             100 |                          3 |               0.000 |          1.9 |
|             150 |                          2 |               0.000 |          0.9 |
|             250 |                          1 |               0.000 |          0.3 |

**Charge annuelle et capital.** Simulation Monte-Carlo de 50 000 années
: nombre de sinistres de Poisson, coûts tirés parmi les sinistres
observés sous 10 M DKK et dans la GPD au-dessus. La tranche de
réassurance **50 xs 20** prend en charge, pour chaque sinistre, la part
comprise entre 20 et 70 M DKK.

| Modèle et charge | Moyenne | VaR 99,5 % | TVaR 99,5 % |
|:-----------------|--------:|-----------:|------------:|
| GPD, brut        |     664 |      1 299 |       1 867 |
| GPD, net         |     610 |      1 183 |       1 750 |
| Lognormale, brut |     560 |        697 |         716 |
| Lognormale, net  |     559 |        695 |         712 |

Charge annuelle en M DKK, avant (brut) et après (net) la tranche 50 xs
20.

| Méthode                 | Prime pure annuelle (M DKK) |
|:------------------------|----------------------------:|
| Burning cost historique |                        48.8 |
| Modèle GPD              |                        54.2 |
| Modèle lognormal        |                         1.0 |

Prime pure de la tranche 50 xs 20.

<div id="fig-brut-net">

![](reports/figures/fig-brut-net-1.png)

Figure 6: Charge annuelle brute et nette de la tranche (modèle GPD) ;
traits pointillés : VaR à 99,5 %.

</div>

**Lecture.** Avec la GPD, la VaR à 99,5 % de la charge brute vaut 1 299
M DKK, contre 697 avec la lognormale : un capital sous-estimé de près de
moitié. La prime pure de la tranche est de 54,2 M DKK par an avec la
GPD, proche du burning cost historique (48,8), contre 1,0 avec la
lognormale. La tranche réduit la VaR de 116 M DKK (8,9 %) : un effet
limité, car la VaR est surtout portée par les très gros sinistres
au-delà de 70 M DKK, qui restent à la charge de la cédante. Une tranche
plus haute protégerait mieux le capital.

## Limites

- **Arrêtés CatNat** : un arrêté reconnaît un état de catastrophe, il ne
  mesure ni l’aléa ni le coût ; les critères de reconnaissance évoluent,
  surtout pour la sécheresse ; les observations d’une même année sont
  corrélées, ce qui rend les intervalles de confiance probablement trop
  étroits.
- **Pluies extrêmes** : niveaux à 100 ans extrapolés depuis 75 ans de
  données, à lire avec leur intervalle ; intervalles par approximation
  normale (la vraisemblance profilée serait plus juste quand xi est
  élevé) ; pas de dégroupage des jours consécutifs pour la GPD ; 4
  stations ne suffisent pas pour une conclusion régionale.
- **Réassurance** : données anciennes sur 11 ans, utilisées comme cas
  d’école ; seuil u = 10 choisi selon la littérature ; tranche sans
  limite annuelle ni reconstitution ; fréquence et coûts supposés
  indépendants.

## Sources

- Arrêtés de catastrophe naturelle par commune (GASPAR), data.gouv.fr.
- Code officiel géographique 2025, Insee.
- Données climatologiques de base quotidiennes, Météo-France,
  data.gouv.fr.
- Jeu `danishuni`, package R fitdistrplus ; McNeil A. J. (1996), «
  Estimating the tails of loss severity distributions using extreme
  value theory », *ASTIN Bulletin*.

## Contenu du dépôt

- `R/01_catnat_frequence.qmd` : partie A (lecture, nettoyage, GLM de
  fréquence)
- `R/02_pluies_extremes.qmd` : partie B (GEV, GPD, non-stationnarité)
- `R/03_incendie_reassurance.qmd` : partie C (queue, Monte-Carlo,
  réassurance)
- `README.qmd` : source de cette page (rendue en `README.md`, figures
  dans `reports/figures/`)

## Reproduire

R 4.5 avec les packages `tidyverse`, `extRemes`, `fitdistrplus`, `here`
et `knitr`. Les données sont téléchargées automatiquement dans
`data/raw/` (non suivi par git) au premier rendu :
`quarto::quarto_render("README.qmd")`.
