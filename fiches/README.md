# Fiches de révision : Artificial Intelligence Algorithms (ESILV A4, S1, F. Aït Salaht)

Fiches en LaTeX, en français, avec les termes techniques en anglais comme dans le cours et à l'examen.
Examen final : 1 h 30, papier, sans document ni calculatrice, QCM + réponses courtes + questions sur un papier
(en 2026 : Yao et al., *Tree of Thoughts*, NeurIPS 2023). Programme : Lectures 1 à 8 et Labs 1 à 5.

- `preambule.tex` : préambule commun (environnements `definition`, `theoreme`, `proposition`, `propriete`, `algorithme`,
  `exemple`, `remarque`, `horscours`, encadrés `piege`, `liens`, `methode`, `alerte`, `examen`, bloc `pseudocode`).
- `cours/` : 6 fiches de cours, une par PDF de slides.
- `labs/` : 4 fiches de rappels sur les labs (idées et résultats, sans le code).
- `methodes/` : 2 fiches « dérouler à la main », au format des questions de l'annale.
- `papier/` : la fiche du papier à lire pour l'examen.
- `corriges/` : corrigé commenté de l'annale 2025 et corrigé du sujet blanc 2026.

Les énoncés sont dans `../exercices/` : l'annale 2025 (avec le corrigé officiel) et `EXAM_BLANC_2026.pdf`, un sujet
d'entraînement écrit pour la révision (ce n'est pas un sujet officiel).

## Compilation

```sh
cd fiches/cours && latexmk -pdf *.tex && latexmk -c   # idem dans labs/, methodes/, papier/, corriges/
```

Si deux compilations tournent dans le même dossier, lancer `latexmk -c <fiche>.tex` (avec le nom du fichier) : sans nom,
il efface les auxiliaires de toutes les fiches du dossier.

## Conventions

- **Numérotation** : un seul compteur par fiche, préfixé par la fiche. « C3.12 » désigne l'énoncé n°12 de la fiche C3
  (ici, la définition d'une heuristique admissible).
- **Hors cours** : tout ce qui n'est pas dans les slides est signalé « hors cours ».
- **Attention à la source** : quand une slide ou le corrigé officiel est incohérent, la fiche reproduit la source, donne
  la lecture retenue dans un encadré orange et laisse un commentaire `% À VÉRIFIER` dans le `.tex`.
- **À l'examen** : chaque fiche de cours a un encadré violet qui reprend les questions de l'annale 2025 sur le chapitre,
  avec la raison de chaque réponse.
- **Test du but** : dans tous les déroulés, le but est testé **quand le nœud sort de la frontier**, comme dans l'annale
  (voir « Points signalés »).

## Liste des fiches

| Fiche | Fichier | Pages | Contenu | Source |
|---|---|---|---|---|
| C1 | `cours/C1_agents_environnements.tex` | 4 | Agent, agent function, rationalité, performance measure, expected utility, PEAS, les cinq types d'agents, propriétés des environnements, quelle méthode pour quel problème | Lecture 1 |
| C2 | `cours/C2_recherche_non_informee.tex` | 8 | Search problem, représentation d'état et taille de l'espace d'états, search tree, tree search et graph search, critères, DFS, BFS, depth-limited, IDS, UCS, tableau comparatif, graphe fil rouge du cours | Lecture 2 |
| C3 | `cours/C3_recherche_informee.tex` | 8 | g, h, f, greedy best-first, A*, admissibilité, consistance, les deux théorèmes d'optimalité, « A* graph search gone wrong », relaxed problems, dominance, intervalles de h | Lecture 3 |
| C4 | `cours/C4_recherche_locale_GA.tex` | 8 | Local search, paysage (shoulder, flat local maximum), hill climbing et variantes, simulated annealing, genetic algorithms (vocabulaire, encodages, sélection, crossover, mutation, replacement), tableau comparatif | Lecture 4 |
| C5 | `cours/C5_CSP.tex` | 9 | CSP, constraint graph, backtracking, MRV, degree, LCV, forward checking, arc consistency, AC-3, min-conflicts, l'Apartment puzzle de l'annale refait en entier | Lecture 6 |
| C6 | `cours/C6_MDP_RL.tex` | 9 | MDP, policy, discount, V*, Q*, Bellman, value iteration, policy evaluation et policy iteration, model-based et model-free, Q-learning | Lecture 7-8 |
| LAB12 | `labs/LAB12_search_catacombs.tex` | 5 | Labyrinthe « Catacombs » : DFS, BFS, DLS, IDS, UCS, heuristiques, greedy, A*, réouverture, heuristique gonflée ; extensions du groupe (hors cours) | Labs 1-2 |
| LAB3 | `labs/LAB3_local_search_GA.tex` | 5 | TSP à 24 villes : swap et 2-opt, hill climbing avec restarts, simulated annealing, genetic algorithm ; Sudoku par recherche locale | Lab 3 |
| LAB4 | `labs/LAB4_CSP.tex` | 5 | Pacman en CSP : à la main, backtracking, filtering et heuristiques, OR-Tools CP-SAT ; Sudoku en CSP comparé au Lab 3 | Lab 4 |
| LAB5 | `labs/LAB5_MDP_RL.tex` | 5 | Frozen Lake : API Gymnasium, value iteration, policy iteration, Q-learning (ε-greedy, α), comparaison, lac 8×8 | Lab 5 |
| M1 | `methodes/M1_search_a_la_main.tex` | 10 | Formuler et compter les états, tableau de la frontier, « quels buts peuvent être renvoyés », admissible et consistante, intervalles de h, dominance, hill climbing sur une courbe, acceptation en simulated annealing, crossover et sélection à la main | Annale Q5, Q14, Q15, Q19, Q24 |
| M2 | `methodes/M2_csp_mdp_a_la_main.tex` | 9 | Constraint graph, backtracking, MRV, degree, LCV, forward checking, AC-3, min-conflicts, value iteration, policy evaluation, mise à jour Q-learning, raisonner sur γ et R | Annale Q29 à Q38 |
| P1 | `papier/P1_tree_of_thoughts.tex` | 6 | Tree of Thoughts : problème, baselines, les quatre composants, les trois tâches, résultats et ablations, limites, lien avec le cours, 12 questions d'entraînement en anglais | Yao et al., 2023 |
| P0 | `papier/P0_fiche_de_lecture_ToT.pdf` | 12 | Fiche de lecture longue du même papier, résultats sourcés un par un (PDF seul) | Yao et al., 2023 |

## Corrigés

| Corrigé | Pages | Contenu |
|---|---|---|
| `corriges/EXAM_2025_corrige_commente.tex` | 7 | Les 39 questions de l'annale : réponse, raison, pourquoi les autres choix sont faux, fiche à revoir |
| `corriges/EXAM_BLANC_2026_corrige.tex` | 15 | Corrigé du sujet blanc : grille de réponses, justification de chaque question, déroulés complets |

Les deux se lisent **après** avoir fait le sujet en 90 minutes sans document.

Vérifications : chaque déroulé (frontier, buts renvoyés, intervalles de h, forward checking, AC-3, min-conflicts, value
iteration, Q-learning) a été refait par un script indépendant qui énumère tous les départages d'égalité. Les fiches de lab
citent les chiffres des sorties des notebooks rendus, sans les relancer.

## Ordre de révision conseillé

1. **Annale 2025 en conditions réelles**, puis son corrigé commenté : on sait où sont les trous.
2. **C2 → C3 → M1** : search, 13 points sur 40 avec la formulation. Les déroulés de M1 se travaillent crayon en main.
3. **C5 → M2 (première moitié)** : CSP, 9 points, dont 6,5 sur un seul puzzle.
4. **C4** : local search et GA, 8 points, surtout du vocabulaire et deux dessins.
5. **C6 → M2 (seconde moitié)** : MDP et RL, 6 points.
6. **P1** : le papier, 4 points ; apprendre les faits et s'entraîner aux réponses courtes en anglais.
7. **C1 et les fiches de lab** en lecture rapide (aucune question dédiée en 2025, mais c'est au programme).
8. **Sujet blanc 2026 en conditions réelles** la veille, puis son corrigé.

Avant l'examen : relire tous les encadrés **« Pièges classiques »** et **« À l'examen »**.

## Points signalés dans les sources

Fichiers de slides : il n'y a pas de PDF « Lecture 5 ». Le PDF « Lecture 4 » (local search puis genetic algorithms,
76 slides) couvre vraisemblablement les séances 4 et 5.

**Annale 2025**
- Q14 : le corrigé teste le but quand le nœud sort de la frontier. Avec un test à la génération de l'enfant, DFS ne
  pourrait pas rendre G2 et UCS rendrait G3.
- Q13 : la réponse officielle est « admissible » ; le cours demande la consistance pour A* graph search (Lecture 3,
  slide 45).
- Q11 : « complet » y veut dire aussi « s'arrête et signale l'échec s'il n'y a pas de but », ce que la définition de la
  Lecture 2 (slide 38) ne dit pas.
- Q29 : le dessin officiel du constraint graph porte des flèches ; les arêtes ne sont pas orientées.
- Q32 : le corrigé officiel compte 1 conflit pour A = 1 ; il y en a 2. La réponse (A ← 2) ne change pas.

**Lecture 2**
- Slides 56 et 69 : les pseudo-codes DFS et BFS testent le but à la génération de l'enfant, alors que le schéma général
  (slide 36), Best-First-Search et UCS (slide 110), les déroulés (slides 54, 67) et la Lecture 3 (slide 26) le testent à la
  sortie de la frontier.
- Slides 75, 78 contre 98 : la limite de profondeur est décalée d'une unité entre le texte et le pseudo-code de
  depth-limited search.
- Slides 111 et 115 : deux écritures de la complexité de UCS, O(b^(C*/ε)) et O(b^(1+⌊C*/ε⌋)).
- Slide 67 : G entre deux fois dans la file de BFS ; slide 95 : compteurs « tested / expanded » incohérents pour IDS.
- Slide 57 contre 115 : DFS « complete in finite spaces if we prevent cycles » ou « No ».

**Lecture 3**
- Slide 56 : « A* is the best algorithm », « expands the fewest nodes », énoncés sans condition.
- Slide 52 : « misplaced tiles » obtenue en retirant une seule restriction du 8-puzzle (deux dans Russell et Norvig).
- Slides 16 et 25 : h(Fagaras) vaut 176 sur une figure et 178 dans la table ; les fiches prennent 178.
- Slide 44 : la preuve écrit f(p) < f(n) « by consistency » ; la consistance ne donne que ≤.
- Slides 14 et 54 contre 38 : l'algorithme OPEN/CLOSED rouvre un nœud de CLOSED retrouvé à meilleur coût, alors que le
  contre-exemple des slides 39-40 suppose un closed set jamais rouvert.

**Lecture 4**
- Slide 25 : le pseudo-code de simulated annealing est incohérent tel qu'imprimé (ΔE = VALUE(current) − VALUE(next),
  accepté si ΔE > 0, sinon avec probabilité e^(−ΔE/T), qui dépasse alors 1). La slide 24 (minimisation) fait foi.
- Slides 22, 27, 29 : le sens « mauvais coup » alterne entre maximisation et minimisation.
- Slide 63 : l'image « multi-point crossover » ne correspond pas aux enfants affichés ; les exemples en texte sont justes.
- Slide 58 : rank selection sans formule ; les fiches appliquent une roulette sur les rangs (rang / somme des rangs).
- Slide 34 : dates de Darwin erronées ; slide 18 : « espace énorme » cité à la fois comme avantage et comme inconvénient.

**Lecture 6**
- Slides 76 à 78 : sept cases des tableaux de conflits du 4-queens diffèrent du comptage ; les coups choisis restent
  justes.
- Slide 31 : le domaine de x7 sur le graphe ne correspond pas aux arbres dessinés.
- Slide 67 : le pseudo-code AC-3 remet tous les voisins dans la file, y compris X_j (inutile, sans effet sur le résultat).
- Slide 73 : min-conflicts tire la variable en conflit au hasard ; l'annale (Q32) fixe un départage alphabétique.

**Lecture 7-8**
- Deux écritures de Bellman : avec R(s, a, s') dans la somme (slides 43, 53, 59, 65, 77) et avec R(s) sorti (slides 48,
  51, 52, 54, 57, 60, 64). Elles coïncident quand la récompense ne dépend que de s.
- Slides 35-36 : U au lieu de V, pas de γ. Slides 60 et 62 : policy improvement écrite sans R ni γ.
- Slide 54 : le théorème de convergence ne donne pas d'hypothèse sur γ ; le « 0 < γ < 1 » vient de l'annale (Q37).
- Slide 53 contre 52 : le pseudo-code met V à jour en place, la formule est synchrone.
- ε-greedy n'est dans aucune slide : il vient de l'énoncé du Lab 5.
