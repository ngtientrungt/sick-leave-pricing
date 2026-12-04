# Arrêts de travail maladie en France (2009–2024) : sinistralité et tarification d'une garantie IJ complémentaire

*Projet personnel – Nguyen Tien Trung, Master 1 Actuariat (ISFA – Université Claude Bernard Lyon 1 / NEU), septembre–novembre 2026*

*English version: [README.md](README.md)*

## 1. Objectif

Les arrêts maladie indemnisés par la Sécurité sociale ont fortement augmenté depuis 2019. Pour un organisme de
prévoyance, cette dérive pèse directement sur les garanties « incapacité temporaire » (indemnités journalières
complémentaires). Ce projet vise à :

1. décrire l'évolution de la sinistralité arrêt de travail à partir de données publiques ;
2. mesurer l'effet de l'âge, du sexe et du temps sur la **gravité** (durée) des arrêts à l'aide d'un **GLM** ;
3. construire une **loi de durée** des arrêts et en déduire le coût d'une **franchise** ;
4. **tarifer** une garantie IJ complémentaire simple et tester sa sensibilité.

## 2. Données

Open data de l'Assurance Maladie (CNAM, issues du SNDS), séries annuelles « Indemnités journalières maladie
(hors arrêts dérogatoires) » :

| Fichier | Dimensions | Période |
|---|---|---|
| selon l'âge – femmes / hommes | 9 tranches d'âge × année | 2009–2024 |
| selon la durée indemnisée – femmes / hommes | 8 tranches de durée × année (arrêts terminés) | 2012–2024 |
| selon le code NAF de l'employeur | 21 sections NAF × année | 2014–2024 |

Indicateurs : nombre d'arrêts, de jours indemnisés, de bénéficiaires, montants versés, durée moyenne.
Champ : régime général (salariés du privé et contractuels de la fonction publique), France entière.

**Points d'attention :**

- les 3 jours de carence ne sont pas comptés : une « durée » est un nombre de **jours indemnisés** ;
- 2020–2022 sont perturbées par la crise sanitaire, et 2024 est incomplète (Cpam de Loire-Atlantique et de Vendée) :
  ces années sont exclues de l'estimation du modèle ;
- les fichiers ne contiennent **pas les effectifs salariés** : la fréquence par âge ne peut pas être estimée
  directement (cf. limites).

Contrôle de cohérence : la durée moyenne recalculée à partir des tranches retrouve exactement la durée moyenne
publiée (écart nul).

## 3. Statistiques descriptives

Entre 2012 et 2023 (sexes confondus), le nombre de bénéficiaires d'au moins un arrêt augmente de **+28 %**, le
nombre de jours indemnisés de **+40 %** et les montants versés de **+63 %** (effet volume et effet salaire).
La hausse est déjà nette avant la crise sanitaire (+20 % de jours entre 2012 et 2019).

![Évolution](figures/fig1_evolution.png)

La durée par arrêt croît fortement avec l'âge : en 2023, environ 17 jours avant 25 ans contre 55 jours après 60 ans.

![Gravité par âge](figures/fig2_severity_by_age.png)

## 4. Modèle de gravité : GLM quasi-Poisson avec offset

On note $Y$ le nombre de jours indemnisés dans l'année d'une cellule (âge × sexe × année) et $E$ son nombre d'arrêts :

$$\log \mathbb{E}[Y] = \log E + \beta_0 + \beta_{\text{âge}} + \beta_{\text{sexe}} + \beta_{\text{tend}} \times (\text{année} - 2012)$$

L'offset $\log E$ transforme le modèle en un modèle de **durée moyenne par arrêt** : il modélise la gravité, pas la fréquence. Les données étant agrégées,
la variance excède largement la moyenne : on estime un paramètre de dispersion $\varphi$ (quasi-Poisson), qui corrige
les écarts-types. Estimation sur 2012–2019 et 2023 (162 cellules).

| Variable | exp(β) | IC 95 % |
|---|---|---|
| Âge < 25 ans (réf. 25–29) | 0,81 | [0,77 ; 0,84] |
| Âge 40–44 | 1,43 | [1,38 ; 1,47] |
| Âge 50–54 | 1,86 | [1,80 ; 1,91] |
| Âge 60 et + | 2,49 | [2,40 ; 2,58] |
| Homme (réf. femme) | 0,92 | [0,90 ; 0,93] |
| Tendance annuelle | 1,0056 | [1,0034 ; 1,0078] |

- À sexe et année donnés, un arrêt d'un salarié de 60 ans et plus dure **2,5 fois** plus longtemps qu'à 25–29 ans.
- Les arrêts des hommes sont en moyenne 8 % plus courts.
- À âge et sexe donnés, la durée moyenne ne progresse que de **+0,56 % par an** hors crise sanitaire (environ
  +6 % sur 2012–2023), alors que les jours indemnisés augmentent de 40 % : la hausse vient surtout du **nombre
  d'arrêts** (fréquence et effectifs) et du **vieillissement** de la population active, beaucoup moins de la
  durée par arrêt à âge égal.
- Ajustement : erreur relative moyenne de 4 %. Dispersion $\varphi \approx 28\,600$, ce qui confirme la nécessité du quasi-Poisson.

![Effets du GLM](figures/fig3_glm_effects.png)

## 5. Loi de durée et coût d'une franchise

À partir des arrêts terminés en 2023, on obtient la survie empirique $S(d) = \mathbb{P}(D > d)$ aux bornes des tranches.
Pour une franchise $f$ placée sur une borne, le nombre moyen de jours payés par arrêt est **exact** :

$$\mathbb{E}\big[(D - f)_+\big] = \sum_{k \,:\, \text{tranche } k \,>\, f} p_k \, (m_k - f)$$

où $p_k$ est la part des arrêts de la tranche $k$ et $m_k$ leur durée moyenne.

| Franchise f (jours) | P(D > f) | Jours payés / arrêt | Part du coût sans franchise |
|---|---|---|---|
| 0 | 100 % | 35,7 | 100 % |
| 7 | 49 % | 30,7 | 86 % |
| 30 | 20 % | 23,5 | 66 % |
| 90 | 8 % | 15,8 | 44 % |
| 180 | 4 % | 10,5 | 29 % |

Une franchise de 30 jours supprime 80 % des arrêts mais seulement 34 % du coût : la charge est concentrée sur les
arrêts longs. La loi est très stable entre 2019 et 2023 ; les femmes ont des arrêts un peu plus longs.

![Survie](figures/fig4_survival.png)

## 6. Tarification d'une garantie IJ complémentaire

**Hypothèses :** garantie collective de $B$ = **20 € par jour** indemnisé par la Sécurité sociale au-delà de la franchise $f$ ;
fréquence globale = arrêts terminés en 2023 (7,66 millions) / population couverte (≈ 21 millions selon la DREES)
≈ **0,365 arrêt par salarié et par an** ; prime pure, sans chargements ni actualisation.

$$\text{Prime pure par salarié} = \text{fréquence} \times B \times \mathbb{E}\big[(D - f)_+\big]$$

| Franchise | Prime pure 2023 (€/salarié/an) | Projection 2027 (tendance de durée) |
|---|---|---|
| 0 jour | 260 | 266 |
| 30 jours | 172 | 175 |
| 90 jours | 115 | 117 |
| 180 jours | 76 | 78 |

**Sensibilités (franchise 30 jours) :** fréquence +10 % → prime +10 % ; durées +10 % → prime **+12,6 %**
(+14,8 % avec une franchise de 90 jours). La franchise produit un **effet de levier** : une hausse des durées
renchérit davantage les garanties à franchise longue.

![Prime selon la franchise](figures/fig5_premium_by_waiting_period.png)

## 7. Comparaison sectorielle

Sans effectifs par secteur, on compare la gravité seulement. En 2023, les jours par arrêt vont de 28 (information
et communication) à 35 (santé humaine et action sociale, construction, immobilier).

![Secteurs](figures/fig6_sectors.png)

## 8. Limites et pistes

- **Exposition :** sans effectifs par âge et sexe, la fréquence n'est estimée que globalement. Étape suivante :
  ajouter les effectifs salariés (INSEE) et estimer un GLM Poisson de fréquence avec offset log(effectif), puis
  tarifer selon la pyramide des âges d'une entreprise.
- **Durées :** les arrêts sont reconstitués sur trois ans au plus ; la tranche « 732 jours et + » est donc tronquée.
  La loi est observée sur les arrêts terminés dans l'année, ce qui suppose un régime à peu près stationnaire.
- **Garantie simplifiée :** montant forfaitaire, pas de passage en invalidité, ni de provisionnement. Une
  extension naturelle serait une loi de maintien en incapacité (Kaplan-Meier) sur données individuelles.

## 9. Structure du dépôt

```
projet1/
├── projet1.ipynb      # notebook principal (code, résultats, graphiques)
├── README.md          # version anglaise
├── README_FR.md       # ce rapport (français)
├── requirements.txt   # packages Python
├── data/              # les 5 fichiers .xlsx de la CNAM
└── figures/           # graphiques produits par le notebook
```

## 10. Reproduire

```bash
pip install -r requirements.txt
```

Ouvrir ensuite `projet1.ipynb` et exécuter toutes les cellules. Le GLM est estimé par moindres carrés pondérés
itérés (IRLS) ; on obtient les mêmes résultats avec `statsmodels` :

```python
import numpy as np
import statsmodels.api as sm, statsmodels.formula.api as smf
train["trend"] = train.year - 2012
model = smf.glm("n_days ~ C(age, Treatment('25-29')) + sex + trend", data=train,
                offset=np.log(train.n_leaves), family=sm.families.Poisson()).fit(scale="X2")
```

ou en R avec `glm(..., family = quasipoisson)`.

*Sources : Assurance Maladie – open data « Indemnités journalières », séries annuelles 2009–2024 ; DREES, Études et Résultats n° 1321 (déc. 2024).*
