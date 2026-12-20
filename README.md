# Catastrophes naturelles, valeurs extrêmes et réassurance (R)

**Rapport en ligne : https://nr-bermelli.github.io/catnat-extremes-reassurance/**

Trois questions d'assurance non-vie face au climat, traitées en R sur des données publiques.

| Partie | Question | Méthode | Résultat clé |
|---|---|---|---|
| A. Arrêtés CatNat (France, 1983-2023) | Les catastrophes reconnues sont-elles plus fréquentes ? | GLM de Poisson puis binomial négatif avec exposition (offset), effet département, choix par AIC | Poisson rejeté (surdispersion de 217) ; reconnaissance des sécheresses **+4,1 % par an** (IC 95 % : 3,3 à 5,0) |
| B. Pluies extrêmes (4 stations, 1950-2024) | Quelle pluie journalière extrême attendre, et augmente-t-elle ? | GEV sur maxima annuels, niveaux de retour, GPD au-dessus d'un seuil, GEV non stationnaire et test du rapport de vraisemblance | Pluie centennale de **300 mm** dans le Gard (GEV et GPD concordantes) ; pas de hausse robuste station par station |
| C. Sinistres incendie (Copenhagen Re, 1980-1990) | Combien coûte la queue des sinistres ? | Excès moyens, estimateur de Hill, GPD contre lognormale, Monte-Carlo, VaR/TVaR 99,5 %, tranche XL 50 xs 20 | xi = 0,50 ; la lognormale sous-estime la VaR 99,5 % de **46 %** ; prime de tranche de 54 M DKK (GPD) contre 1 (lognormale) |

## Contenu du dépôt

- `R/01_catnat_frequence.qmd` : partie A (lecture, nettoyage, GLM)
- `R/02_pluies_extremes.qmd` : partie B (GEV, GPD, non-stationnarité)
- `R/03_incendie_reassurance.qmd` : partie C (queue, Monte-Carlo, réassurance)
- `reports/index.qmd` : rapport de synthèse, publié dans `docs/index.html`

## Reproduire

R 4.5, packages `tidyverse`, `extRemes`, `fitdistrplus`, `here`, `knitr`. Les données sont téléchargées automatiquement dans `data/raw/` (non suivi par git) au premier rendu :

- Arrêtés de catastrophe naturelle par commune (GASPAR), data.gouv.fr
- Code officiel géographique 2025, Insee
- Données climatologiques de base quotidiennes, Météo-France, data.gouv.fr
- Jeu `danishuni` du package fitdistrplus

## Limites

Un arrêté n'est pas un sinistre et les critères de reconnaissance évoluent ; les niveaux de retour à 100 ans sont extrapolés et doivent être lus avec leur intervalle de confiance ; les données danoises sont un cas d'école.

Nour Bermelli, décembre 2026
