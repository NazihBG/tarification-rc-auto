# Refonte d'un tarif de responsabilité civile automobile

**De la donnée brute à la décision : tarification, impact client, capital et gouvernance sur un portefeuille réel de 354 000 contrats.**

Nazih Bouguerba, élève-ingénieur à l'ENSTA Paris · [LinkedIn](https://linkedin.com/in/nazih-bouguerba) · [Notebook](notebooks/tarification_rc_auto.ipynb)

---

## Synthèse

| Question métier | Réponse apportée |
|---|---|
| Le tarif actuel peut-il être mieux réparti ? | Oui : Gini de la charge sur 2024 de 0,126 à **0,149** |
| Le gain est-il robuste ? | **Confirmé en déviance** sur une année jamais vue : de +0,84 % à +1,72 % (IC 95 %) |
| Faut-il remplacer le tarif ? | Non : le **corriger**, car il contient une information que le modèle seul ne retrouve pas |
| Comment le déployer ? | Variation plafonnée à ±10 % par an |
| Quel risque porter ? | Capital estimé à **10,2 M€**, ramené à 4,1 M€ avec réassurance dès 100 000 € (avant coût de la cession) |

## 1. Enjeu métier

Un assureur fixe son prix avant de connaître le coût du contrat. Si la prime ne suit pas le risque, les bons conducteurs sont surtaxés et partent, les mauvais sont sous-tarifés et restent : c'est l'**antisélection**. L'objectif est de mieux répartir la prime, de façon **explicable**, **vérifiable** et **sans choc** pour le portefeuille.

## 2. Cadre actuariel

La charge d'un contrat, $S = \sum_{k=1}^{N} X_k$, dépend du nombre de sinistres et de leur coût. Sous indépendance, la prime pure se décompose en :

```math
\mathbb{E}[S] = \mathbb{E}[N] \times \mathbb{E}[X]
```

La prime commerciale y ajoute frais, marge et coût du capital. Le suivi se fait par le rapport sinistres sur primes (S/P).

## 3. Démarche

```mermaid
flowchart LR
A[Qualité des données] --> B[Prétraitement]
B --> C[Fréquence et coût]
C --> D[Tarif]
D --> E[Impact client]
E --> F[Capital]
F --> G[Test 2024]
G --> H[Audit]
```

**Protocole de validation**

- Apprentissage sur 2022-2023, **test sur 2024 ouvert une seule fois**.
- Choix figés avec une empreinte numérique avant la lecture des résultats.
- Validation croisée groupée par assuré : un client n'est jamais à la fois dans l'apprentissage et dans l'évaluation.
- Gains jugés avec des intervalles de confiance bootstrap par assuré.

## 4. Qualité des données

- Contrôles bloquants et alertes, chacun avec son action et sa trace.
- **Découverte d'audit** : la colonne `vehicle_age` mesure en réalité l'ancienneté du permis (identité vérifiée sur 99,9 % des lignes). L'interpréter au pied de la lettre aurait faussé l'analyse.
- Prétraitement appris sur 2022-2023 uniquement, appliqué à 2024 sans lecture de ses résultats.
- Imputation choisie sur preuve : erreur sur la valeur du véhicule réduite de 26,8 % à 8,0 %.

![Comparaison des méthodes d'imputation](images/P06_imputation.png)

## 5. Fréquence des sinistres

GLM de Poisson à effets non linéaires (splines), avec l'exposition $e_i$ en offset :

```math
\ln \mathbb{E}[N_i] = \ln e_i + \beta_0 + \sum_j f_j(x_{ij})
```

En validation croisée, il obtient une **déviance inférieure à celle d'un modèle de boosting**, en restant lisible facteur par facteur.

| Profil | Fréquence relative |
|---|:---:|
| 2 sinistres ou plus l'année précédente | × 2,01 |
| Paiement trimestriel | × 1,58 |
| Score bonus défavorable | × 1,41 |
| Formule responsabilité civile seule | × 0,72 |

*Chaque effet est mesuré à caractéristiques égales par rapport à la modalité de référence. C'est une association, pas un lien de cause à effet.*

![Relativités du modèle et intervalles de confiance](images/M04_relativites.png)

![Effets des variables continues](images/M03_effets_continus.png)

## 6. Coût des sinistres

Les sinistres corporels représentent **13 % des sinistres mais la moitié de la charge**. Le coût est donc décomposé :

```math
\mathbb{E}[X] = p_{\text{corp}} \times \mathbb{E}\left[\min(X_{\text{corp}}, c)\right] + \mathbb{E}\left[X_{\text{mat}}\right], \qquad c = 100\,000 \text{ euros}
```

L'excédent au-delà du plafond est mutualisé par une majoration commune. Quand aucune variable n'explique de façon fiable un montant, une moyenne commune est retenue plutôt qu'un effet fragile.

![Structure du coût des sinistres](images/S01_cout_sinistres.png)

## 7. Explicabilité : comprendre et justifier chaque prime

### Pourquoi le modèle est explicable

- **Structure multiplicative.** Les modèles à lien logarithmique transforment la prime en un prix de référence multiplié par un facteur par caractéristique :

```math
\text{Prime pure} = \text{Prix de référence} \times \prod_{j} F_j
```

- **Un facteur par variable.** Chaque effet se lit séparément. Des interactions pénalisées ont été testées : elles n'apportaient aucun gain, elles ne sont donc pas ajoutées.
- **Des effets visibles.** Les variables continues sont représentées par des courbes avec leur marge d'incertitude.
- **Pas de boîte noire.** Le boosting sert de point de comparaison, pas de tarif.

### Comment lire un facteur

| Facteur | Interprétation |
|:---:|---|
| × 1,00 | Aucun écart avec la référence |
| × 1,58 | La caractéristique augmente le montant de 58 % |
| × 0,92 | La caractéristique le diminue de 8 % |

Trois règles de lecture :

1. Les facteurs **se multiplient**, ils ne s'additionnent pas.
2. Un effet se lit **à autres caractéristiques égales**. Il décrit une association, pas une cause.
3. Si l'intervalle de confiance contient 1, l'effet n'est **pas clairement établi**.

### Exemple : deux contrats, un même point de départ

![Prévu, observé et décomposition de deux contrats](images/T01_tarif.png)

*À gauche, la charge prévue est comparée à la charge observée par décile. Au centre et à droite, deux primes sont décomposées facteur par facteur.*

**Contrat à faible risque : de 186 € à 132 €**

```math
186 \times 0{,}92 \times 1{,}06 \times 0{,}94 \times 0{,}96 \times 0{,}94 \times 0{,}91 \times 1{,}01 \times 0{,}93 \approx 132
```

Le carburant essence (× 0,91), l'âge de 39 ans (× 0,92) et l'absence de sinistre l'année précédente (× 0,93) font baisser la prime. L'ancienneté de 20 ans (× 1,06) la relève légèrement.

**Contrat à risque élevé : de 186 € à 255 €**

Le paiement trimestriel (× 1,58) explique l'essentiel de la hausse. La zone rurale (× 0,92) et l'absence de sinistre (× 0,93) la compensent en partie.

### La vérification par les valeurs de Shapley

Quand on décompose un prix pas à pas, le résultat peut dépendre de l'ordre des variables. La valeur de Shapley répartit l'écart en moyennant la contribution de chaque variable sur les ordres possibles :

```math
\phi_j = \sum_{S \subseteq V \setminus \{j\}} \frac{|S|!\,(|V|-|S|-1)!}{|V|!} \left[ v(S \cup \{j\}) - v(S) \right]
```

L'écart maximal avec la décomposition présentée est de **0,001** : l'explication ne dépend pas de l'ordre choisi.

### Du modèle au tarif proposé

La décomposition ci-dessus explique la **prime pure du modèle**. Le tarif proposé reste lisible : il part du tarif actuel et le corrige dans le sens du modèle, avec un poids de 40 %. Par exemple, si le modèle est 20 % au-dessus du tarif actuel, la correction avant rééquilibrage et plafonnement est :

```math
1{,}20^{\,0{,}4} \approx 1{,}076 \quad \text{soit environ } +7{,}6\,\%
```

### Ce qu'on répond à un client

> « Votre prime dépend de caractéristiques identifiées. Voici celles qui la font monter, celles qui la font baisser, et de combien. »

## 8. Résultats sur 2024

Le tarif proposé combine le tarif actuel et le modèle par moyenne géométrique, puis rééquilibre le niveau global :

```math
P_{\text{proposé}} \propto P_{\text{actuel}}^{\,0{,}6} \times P_{\text{modèle}}^{\,0{,}4}
```

| Tarif | Gini de la charge | Lecture |
|---|:---:|---|
| Tarif actuel | 0,126 | Référence |
| Modèle seul | 0,112 | Ne suffit pas à remplacer l'existant |
| **Tarif actuel corrigé** | **0,149** | **Proposition retenue** |
| Modèle enrichi de la prime actuelle | 0,151 | Écart non significatif avec la proposition |

![Test final 2024](images/F01_test_final.png)

## 9. Impact client et déploiement

- À la cible, 41 % des contrats augmenteraient de plus de 10 % et 18 % baisseraient d'autant : un **lissage est indispensable**.
- Avec un plafond de ±10 % par an, 90 % des contrats sont à moins de 2 % de leur cible en trois ans.
- Les départs de clients sont simulés selon plusieurs sensibilités au prix.

![Impact sur le portefeuille](images/I01_impact.png)

## 10. Capital et réassurance

Dans l'esprit de **Solvabilité II** (article 101 : valeur en risque à 99,5 % sur un an) :

```math
\text{Capital} = \mathrm{VaR}_{99{,}5\,\%}(S) - \mathbb{E}[S]
```

Gros sinistres corporels modélisés par une **loi de Pareto généralisée**, perte annuelle simulée par Monte-Carlo et recoupée par transformée de Fourier rapide. Il s'agit d'un capital économique estimé sur ce risque, distinct du SCR réglementaire.

| Hypothèse | Capital |
|---|:---:|
| Central | 10,2 M€ |
| Fréquence +10 % | 10,5 M€ |
| Coûts +10 % | 11,1 M€ |
| Queue de distribution plus lourde | 12,9 M€ |

| Réassurance par sinistre au-delà de | Capital | Prime pure cédée |
|---|:---:|:---:|
| 1 000 000 € | 5,3 M€ | 0,6 M€ |
| 300 000 € | 4,5 M€ | 1,1 M€ |
| 100 000 € | 4,1 M€ | 1,8 M€ |

![Queue de distribution, perte simulée et capital](images/K01_capital.png)

## 11. Gouvernance et conformité

- Chaque variable est documentée : justification métier, disponibilité à la tarification, risque de discrimination indirecte, décision.
- Aucune variable de sexe, conformément à l'arrêt Test-Achats (CJUE, 2011).
- Audit par segment : 29 segments sur 32 sont cohérents avec les observations au seuil de 95 %.

## 12. Recommandations avant mise en production

1. Confirmer auprès de l'assureur la date de calcul du score bonus, pour exclure toute fuite d'information.
2. Recaler le niveau de prime chaque année : en 2024, la charge observée dépasse la prévision de 10 % pour le modèle seul (surtout par le coût moyen) et de 13 % pour le tarif proposé.
3. Suivre chaque trimestre le S/P par segment et la stabilité des facteurs.
4. Arbitrer la réassurance en comparant le capital libéré au coût réel de la cession.

## Compétences mobilisées

`Actuariat non-vie` · `GLM` · `Machine learning` · `Validation statistique` · `Valeurs extrêmes` · `Simulation` · `Explicabilité` · `Gouvernance des modèles` · `Python`

## Reproduire

Exécuter le notebook sur Kaggle, cellules dans l'ordre (environ 20 minutes).

**Données** : portefeuille automobile espagnol 2022-2024, [Mendeley Data, DOI 10.17632/sw4jmdb2sm.1](https://doi.org/10.17632/sw4jmdb2sm.1), licence CC BY 4.0.
