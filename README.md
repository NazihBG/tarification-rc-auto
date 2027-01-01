# Refonte d'un tarif de responsabilité civile automobile

**Mieux répartir la prime entre les assurés, de façon explicable, à partir d'un portefeuille réel de 354 000 contrats.**

Nazih Bouguerba, élève-ingénieur à l'ENSTA Paris · [LinkedIn](https://linkedin.com/in/nazih-bouguerba) · [Notebook](notebooks/tarification_rc_auto.ipynb)

## Synthèse

| Question | Réponse |
|---|---|
| Peut-on mieux répartir la prime ? | Oui : le Gini passe de 0,126 à **0,149** sur l'année 2024 |
| Faut-il remplacer le tarif actuel ? | Non, il vaut mieux le **corriger** |
| Comment l'appliquer ? | Avec une variation limitée à ±10 % par an |
| Chaque prix s'explique-t-il ? | Oui, par un facteur pour chaque caractéristique |

## 1. Le problème

Un assureur fixe son prix avant de connaître les sinistres. Si le prix ne suit pas le risque, les bons conducteurs paient trop et partent, et les mauvais paient trop peu et restent. C'est l'**antisélection**.

## 2. Le principe

La prime pure est le coût attendu d'un contrat. Elle se décompose en deux questions simples :

```math
\text{Prime pure} = \text{Fréquence des sinistres} \times \text{Coût moyen d'un sinistre}
```

Les séparer permet de comprendre **pourquoi** un profil coûte plus cher : il a plus d'accidents, ou des accidents plus coûteux.

### Les deux formules qui modélisent le projet

**Fréquence** : le nombre de sinistres du contrat $i$ suit une loi de Poisson, proportionnelle à sa durée d'exposition $e_i$.

```math
N_i \sim \text{Poisson}(\lambda_i\, e_i), \qquad \lambda_i = \exp\Big(\beta_0 + \sum_j f_j(x_{ij})\Big)
```

- $\lambda_i$ : fréquence annuelle de l'assuré ;
- $x_{ij}$ : sa caractéristique $j$ (âge, zone, etc.) ;
- $f_j$ : l'effet de cette caractéristique, une courbe pour une variable continue, un coefficient pour une catégorie.

L'exponentielle garantit une fréquence positive et transforme la somme en **produit de facteurs**.

**Coût moyen** : un sinistre est corporel avec une probabilité $p_i$.

```math
C_i = (1 - p_i)\, C_{\text{mat}} + p_i\, C_{\text{corp}}
```

La prime pure est alors $\lambda_i \times C_i$. La charge corporelle est plafonnée à 100 000 € par sinistre, puis l'excédent est réparti sur tous.

## 3. Les choix et leurs raisons

| Choix | Raison |
|---|---|
| Apprendre sur 2022-2023, tester sur 2024 | C'est la situation réelle : on tarife l'année suivante |
| Ouvrir 2024 une seule fois | Éviter d'ajuster le modèle sur le test |
| Garder un même assuré du même côté en validation | Ne pas évaluer le modèle sur un client déjà vu |
| Modèle linéaire généralisé (GLM) | Standard de la tarification, lisible facteur par facteur |
| Comparer avec un modèle de boosting | Vérifier qu'un modèle plus complexe n'apporte pas mieux |
| Fréquence et coût séparés | Plus précis qu'une prédiction directe de la charge |

## 4. La donnée

- Des contrôles de qualité sont appliqués avant toute modélisation.
- La colonne `vehicle_age` mesure en réalité l'**ancienneté du permis** : dans 99,9 % des lignes, elle correspond à l'âge du conducteur moins son âge à l'obtention du permis.
- Les règles de préparation sont apprises sur 2022-2023, puis appliquées à 2024.

## 5. La fréquence des sinistres

Un GLM de Poisson, adapté au comptage d'événements, tient compte de la durée d'exposition de chaque contrat.

![Relativités du modèle et intervalles de confiance](images/M04_relativites.png)

**Lecture du graphe.** Chaque point est un facteur multiplicatif par rapport à une catégorie de référence. La barre est son intervalle de confiance : si elle touche la ligne rouge (× 1), l'effet n'est pas établi.

Par exemple, deux sinistres ou plus l'année précédente donnent × 2,01 et un seul × 1,34, par rapport à un assuré sans historique connu.

![Effets des variables continues](images/M03_effets_continus.png)

**Lecture des courbes.** Au-dessus de 1, la fréquence augmente. La zone grisée est l'incertitude. L'effet de l'ancienneté du permis est net : la fréquence baisse avec l'expérience. Celui de l'âge est beaucoup plus incertain.

## 6. Le coût des sinistres

Les sinistres corporels sont rares (13 % des sinistres) mais pèsent **la moitié du coût**. Ils sont donc traités à part des dégâts matériels, avec un plafond de 100 000 € pour qu'un seul accident exceptionnel ne déforme pas le tarif d'un profil. L'excédent est réparti sur tous.

Seuls l'âge et la valeur du véhicule ont un effet assez fiable sur le coût. Les autres variables agissent uniquement par la fréquence.

## 7. Explicabilité

La prime d'un contrat part d'un **contrat de référence à 186 €** (valeurs médianes et catégories les plus fréquentes). Chaque différence avec ce contrat multiplie le prix par un facteur :

- × 1,58 signifie **+58 %** ;
- × 0,92 signifie **−8 %** ;
- × 1,00 signifie aucun changement.

![Prévu, observé et décomposition de deux contrats](images/T01_tarif.png)

À gauche, le coût observé progresse bien avec le coût prévu. Au centre et à droite, les deux exemples détaillés ci-dessous.

### Exemple A : contrat à faible risque, 132 €

| Caractéristique | Facteur | Prix après ce facteur |
|---|:---:|:---:|
| Contrat de référence | | 186 € |
| Âge : 39 ans | × 0,92 | 171 € |
| Ancienneté du permis : 20 ans | × 1,06 | 181 € |
| Véhicule de 34 764 € | × 0,94 | 171 € |
| Puissance / poids : 9,2 | × 0,96 | 164 € |
| Formule TPG (tiers et bris de glace) | × 0,94 | 154 € |
| Essence | × 0,91 | 140 € |
| Commune de type C | × 1,01 | 142 € |
| Aucun sinistre l'année précédente | × 0,93 | **132 €** |

Ce prix vient d'une **accumulation de petits avantages** : aucun facteur ne domine, mais presque tous vont dans le sens de la baisse. La seule hausse notable est l'ancienneté : 20 ans de permis, c'est moins d'expérience que le contrat de référence.

### Exemple B : contrat à risque élevé, 255 €

| Caractéristique | Facteur | Prix après ce facteur |
|---|:---:|:---:|
| Contrat de référence | | 186 € |
| Âge : 49 ans | × 1,02 | 190 € |
| Ancienneté du permis : 29 ans | × 0,96 | 182 € |
| Véhicule de 22 266 € | × 1,04 | 189 € |
| **Paiement trimestriel** | **× 1,58** | 299 € |
| Zone rurale | × 0,92 | 275 € |
| Aucun sinistre l'année précédente | × 0,93 | **255 €** |

Ce prix vient d'**un facteur dominant**, le paiement trimestriel. Sans lui, ce contrat serait à environ 162 €, sous la référence.

*Les facteurs et les prix intermédiaires sont arrondis.*

### Ce qui sépare A et B

B coûte environ **1,9 fois plus** que A, soit 123 € d'écart.

| Différence principale | Effet sur le rapport B / A |
|---|:---:|
| Paiement trimestriel contre annuel | × 1,58 |
| Âge | × 1,11 |
| Valeur du véhicule | × 1,11 |
| Gazole contre essence | × 1,10 |
| Zone rurale contre urbaine | × 0,92 |
| Ancienneté du permis | × 0,91 |

Trois enseignements :

1. **L'historique ne les distingue pas** : aucun des deux n'a eu de sinistre l'année précédente.
2. **Des effets se compensent** : la zone rurale et l'expérience de B réduisent l'écart.
3. **A est un profil favorable partout, B est pénalisé surtout par un critère.** Deux prix ne se justifient donc pas de la même façon.

**Point de vigilance.** Le paiement fractionné est fortement associé à la sinistralité, sans en être une cause. Il peut refléter la situation financière de l'assuré : son usage doit être validé avec l'assureur.

## 8. Le tarif proposé

Le tarif proposé combine le tarif actuel et le modèle, à 60 % et 40 % en moyenne géométrique, puis rééquilibre le niveau global :

```math
P_{\text{proposé}} \propto P_{\text{actuel}}^{\,0{,}6} \times P_{\text{modèle}}^{\,0{,}4}
```

Le tarif actuel contient une information que le modèle seul ne retrouve pas. Le corriger est donc plus efficace que le remplacer.

## 9. Les métriques d'évaluation

Un bon tarif doit **classer** les risques, être **précis** et viser le **bon niveau**. Une seule métrique ne suffit pas.

| Métrique | La question posée | Bon sens de variation |
|---|---|---|
| **Déviance de Poisson ou de charge** | Les prévisions sont-elles proches de la réalité ? | Plus basse |
| **Gini** | Les contrats sont-ils bien classés par niveau de risque ? | Plus haut |
| **Observé / prévu** | Le niveau global est-il juste ? | Proche de 1 |
| **Intervalle de confiance** | Le gain pourrait-il venir du hasard ? | Il ne doit pas contenir 0 |

La déviance de Poisson compare, contrat par contrat, le nombre de sinistres observé $y_i$ au nombre prévu $\mu_i$ :

```math
D = \frac{2}{\sum_i e_i}\sum_i \Big[ y_i \ln\frac{y_i}{\mu_i} - (y_i - \mu_i) \Big]
```

Elle vaut 0 pour une prévision parfaite. Elle convient aux comptages, contrairement à l'erreur quadratique, pensée pour des écarts symétriques.

Le **Gini** se lit sur la courbe de Lorenz : on range les contrats du moins risqué au plus risqué selon le modèle, puis on regarde comment les sinistres s'accumulent. Un classement au hasard donne 0.

> **Pourquoi les valeurs semblent faibles ?** Un accident reste en grande partie aléatoire. À l'échelle d'un contrat, même un bon tarif ne peut pas prédire qui aura un sinistre. On juge donc les **écarts entre modèles**, sur les mêmes données.

## 10. La qualité est-elle confirmée ?

### La fréquence, en validation croisée sur 2022-2023

| Modèle | Déviance | Gini | Observé / prévu |
|---|:---:|:---:|:---:|
| Fréquence moyenne pour tous | 0,7446 | 0,023 | 1,00 |
| GLM de base | 0,7348 | 0,133 | 1,00 |
| **GLM retenu** | **0,7337** | **0,138** | **1,00** |
| Boosting | 0,7346 | 0,133 | 1,00 |

Le GLM retenu fait mieux que la moyenne, que le GLM de base et que le boosting. Face au boosting, l'intervalle de confiance de l'écart de déviance est entièrement du côté du GLM.

![Déviance, calibration et courbe de Lorenz](images/M01_comparaison.png)

**Lecture.** À gauche, la déviance la plus basse est la meilleure. Au centre, les points proches de la diagonale montrent que les fréquences prévues correspondent aux fréquences observées. À droite, plus la courbe s'éloigne de la diagonale, mieux le modèle classe.

### Le test final sur 2024, jamais utilisé auparavant

Ici, la déviance porte sur la charge en euros (famille de Tweedie). Ses valeurs ne se comparent donc pas à celles de la fréquence.

| Tarif | Gini charge | Gini sinistres | Observé / prévu | Déviance |
|---|:---:|:---:|:---:|:---:|
| Prix unique | 0,000 | 0,000 | 1,04 | 87,56 |
| Tarif actuel | 0,126 | 0,089 | 1,15 | 87,76 |
| Modèle seul | 0,112 | 0,127 | 1,10 | 87,02 |
| **Tarif actuel corrigé** | **0,149** | **0,123** | **1,13** | **86,64** |

![Test final 2024](images/F01_test_final.png)

**Ce que ces résultats confirment :**

- **Le classement s'améliore** : le tarif corrigé a un meilleur Gini que le tarif actuel, sur la charge comme sur les sinistres.
- **La précision s'améliore** : la déviance baisse de 1,3 %, avec un intervalle à 95 % de 0,84 % à 1,72 %. Il ne contient pas 0.
- **La fréquence est bien prévue** : le modèle a un rapport observé / prévu de 1,03 sur le nombre de sinistres.

**Ce qui reste à ajuster :** le niveau en euros. La charge observée dépasse la prévision de 13 % pour le tarif corrigé. Le classement des assurés reste utile, mais le niveau des primes doit être recalé chaque année.

### L'intervalle de confiance en pratique

La méthode du **bootstrap** consiste à tirer de nombreuses fois les assurés au hasard, avec remise, puis à recalculer le gain à chaque tirage. On obtient la plage dans laquelle le gain varie. Si elle reste entièrement positive, le gain ne s'explique pas par le seul hasard de l'échantillon.

### Les contrôles de fiabilité

| Test | Principe | Résultat |
|---|---|---|
| Calibration par segment | Comparer prévu et observé par âge, zone, formule, etc. | 29 segments sur 32 cohérents |
| Stabilité dans le temps | Réapprendre les effets en 2022 puis en 2023 | 12 des 14 effets forts gardent leur sens |
| Données simulées | Créer des sinistres avec une règle connue, puis vérifier que la méthode la retrouve | Corrélation de 0,984 |
| Variable de bruit | Ajouter une variable aléatoire, qui ne doit rien apporter | Gain quasi nul |

## 11. L'application aux clients

Passer directement au nouveau tarif augmenterait 41 % des contrats de plus de 10 %. La variation est donc limitée à **±10 % par an** : en trois ans, 90 % des contrats sont proches de leur prix cible.

## 12. Le capital

Les primes couvrent une année moyenne. Le capital sert à absorber une mauvaise année, celle qui n'arrive qu'une fois sur 200, suivant le seuil de **Solvabilité II**. Il est estimé à **10,2 M€** sur ce risque. Une réassurance des sinistres au-delà de 100 000 € le ramènerait à 4,1 M€, en échange d'une partie de la prime.

## 13. Recommandations avant mise en production

1. Vérifier à quelle date le score bonus est calculé.
2. Revoir le niveau des primes chaque année : en 2024, le coût observé a dépassé la prévision.
3. Suivre les sinistres et les primes par segment chaque trimestre.

## Reproduire

Exécuter le notebook sur Kaggle, cellules dans l'ordre (environ 20 minutes).

**Données** : portefeuille automobile espagnol 2022-2024, [Mendeley Data, DOI 10.17632/sw4jmdb2sm.1](https://doi.org/10.17632/sw4jmdb2sm.1), licence CC BY 4.0.
