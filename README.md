# Refonte d'un tarif de responsabilité civile automobile

**Tarification actuarielle, validation temporelle et capital, sur un portefeuille réel de 354 000 contrats.**

Nazih Bouguerba, élève-ingénieur à l'ENSTA Paris · [LinkedIn](https://linkedin.com/in/nazih-bouguerba)

📓 [**Voir le notebook**](notebooks/tarification_rc_auto.ipynb)

| Portefeuille | Apprentissage | Test | Gain sur le tarif actuel |
|:---:|:---:|:---:|:---:|
| 354 068 contrats RC | 2022-2023 | 2024, ouvert une seule fois | Gini 0,126 → **0,149** |

---

## 1. L'intérêt du projet

Un assureur fixe son prix **avant** de connaître le coût du contrat. Un tarif mal ajusté surtaxe les bons risques, qui partent, et sous-tarifie les mauvais, qui restent : c'est l'**antisélection**.

La question traitée : **peut-on mieux répartir la prime entre les assurés, de façon explicable et applicable sans choc pour le portefeuille ?**

## 2. Les principes

**Mutualisation.** Par la loi des grands nombres, le coût moyen d'un grand nombre de risques se rapproche de son espérance :

```math
\frac{1}{n}\sum_{i=1}^{n} S_i \xrightarrow[n \to \infty]{} \mathbb{E}[S]
```

**Prime pure.** La charge $S = \sum_{k=1}^{N} X_k$ dépend du nombre de sinistres $N$ et de leur coût $X_k$. Sous indépendance :

```math
\mathbb{E}[S] = \mathbb{E}[N] \times \mathbb{E}[X]
```

**Rapport sinistres sur primes.** $S/P$ mesure la part de la prime consommée par les sinistres. Un écart de $S/P$ entre segments signale un tarif mal réparti.

## 3. La démarche

```mermaid
flowchart LR
A[Contrôle des données] --> B[Prétraitement]
B --> C[Fréquence]
C --> D[Coût]
D --> E[Tarif]
E --> F[Impact client]
F --> G[Capital]
G --> H[Test 2024]
H --> I[Audit]
```

## 4. Des données contrôlées avant d'être modélisées

- Contrôles bloquants et alertes tracés ligne par ligne, avec l'action retenue pour chacun.
- **Découverte d'audit** : la colonne `vehicle_age` mesure en réalité l'ancienneté du permis (identité vérifiée sur 99,9 % des lignes).
- Prétraitement appris sur 2022-2023 uniquement, puis réappliqué à 2024 sans lecture des résultats.
- Imputation choisie par comparaison hors échantillon : l'erreur sur la valeur du véhicule passe de 26,8 % à 8,0 %.

![Comparaison des méthodes d'imputation](images/P06_imputation.png)

## 5. Fréquence des sinistres

Un **GLM de Poisson** avec effets non linéaires (splines) et l'exposition $e_i$ en offset :

```math
N_i \sim \mathcal{P}(\lambda_i e_i), \qquad \ln \mathbb{E}[N_i] = \ln e_i + \beta_0 + \sum_j f_j(x_{ij})
```

La qualité est mesurée par la déviance de Poisson (plus elle est basse, mieux c'est) :

```math
D = 2\sum_i \left[ y_i \ln\frac{y_i}{\hat{\mu}_i} - (y_i - \hat{\mu}_i) \right]
```

En validation croisée groupée par assuré, ce GLM fait **mieux qu'un modèle de boosting**, tout en restant lisible facteur par facteur.

![Effets appris des variables continues](images/M03_effets_continus.png)

## 6. Coût d'un sinistre

Les sinistres matériels et corporels n'obéissent pas à la même logique. Le coût est donc décomposé :

```math
\mathbb{E}[X] = p_{\text{corp}} \times \mathbb{E}\left[\min(X_{\text{corp}}, c)\right] + \mathbb{E}\left[X_{\text{mat}}\right], \qquad c = 100\,000 \text{ euros}
```

Les montants au-delà du plafond sont mutualisés par une majoration commune.

![Structure du coût des sinistres](images/S01_cout_sinistres.png)

## 7. Un tarif explicable

Le prix d'un contrat se lit comme un prix de référence multiplié par un facteur par caractéristique. La décomposition est vérifiée par les **valeurs de Shapley**.

![Prévu, observé et décomposition de deux contrats](images/T01_tarif.png)

## 8. Résultats sur 2024

Le tarif proposé corrige le tarif actuel avec le modèle, en moyenne géométrique :

```math
P_{\text{proposé}} \propto P_{\text{actuel}}^{\,0{,}6} \times P_{\text{modèle}}^{\,0{,}4}
```

| Tarif | Gini de la charge |
|---|:---:|
| Tarif actuel | 0,126 |
| Modèle seul | 0,112 |
| **Tarif actuel corrigé** | **0,149** |
| Modèle enrichi (avec la prime actuelle) | 0,151 |

Le gain du tarif corrigé sur le tarif actuel est **confirmé en déviance** : entre +0,84 % et +1,72 % (intervalle bootstrap à 95 % par assuré). Les choix ont été figés, avec une empreinte numérique, avant la lecture des résultats 2024.

![Test final 2024](images/F01_test_final.png)

## 9. Appliquer sans brutaliser le portefeuille

La variation de prime est limitée à **±10 % par an**, et l'effet des départs de clients est simulé selon plusieurs sensibilités au prix.

![Impact sur le portefeuille](images/I01_impact.png)

## 10. Capital et réassurance

Dans l'esprit du critère de **Solvabilité II** (article 101 : valeur en risque à 99,5 % sur un an), le capital est estimé par :

```math
\text{Capital} = \mathrm{VaR}_{99{,}5\,\%}(S) - \mathbb{E}[S]
```

- Gros sinistres corporels ajustés par une **loi de Pareto généralisée** (théorie des valeurs extrêmes).
- Perte annuelle simulée par Monte-Carlo, recoupée par transformée de Fourier rapide (écart de 0,47 %).
- Capital estimé à **10,2 millions d'euros**, ramené à 4,1 millions avec une réassurance au-delà de 100 000 euros par sinistre (avant coût de la cession).

![Queue de distribution, perte simulée et capital](images/K01_capital.png)

## 11. Gouvernance

Chaque variable est documentée : justification métier, disponibilité au moment de tarifer, risque de discrimination indirecte et décision. Le modèle est audité par segment et dans le temps.

## Compétences mobilisées

`Actuariat non-vie` · `GLM` · `Machine learning` · `Validation statistique` · `Théorie des valeurs extrêmes` · `Simulation` · `Explicabilité` · `Gouvernance des modèles` · `Python`

## Reproduire

Exécuter le notebook sur Kaggle, cellules dans l'ordre (environ 20 minutes).

**Données** : portefeuille automobile espagnol 2022-2024, [Mendeley Data, DOI 10.17632/sw4jmdb2sm.1](https://doi.org/10.17632/sw4jmdb2sm.1), licence CC BY 4.0.
