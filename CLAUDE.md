# Fiches de révision : Artificial Intelligence Algorithms (ESILV A4, S1, F. Aït Salaht)

Projet de fiches de révision en LaTeX, **en français**, construites à partir des documents du cours.
Le cours et l'examen sont en anglais : on garde **les termes techniques en anglais** (frontier, admissible,
forward checking, policy…) et on donne le terme français à la première occurrence quand il existe.

## Arborescence

```
lectures/        # slides du cours et papier à lire (sources, lecture seule)
exercices/       # annale et sujet blanc (énoncés, lecture seule pour l'annale)
fiches/
  preambule.tex  # préambule commun à toutes les fiches
  README.md      # index des fiches, conventions, points signalés
  cours/         # Cn_<theme>.tex : une fiche par chapitre du cours
  labs/          # LABn_<theme>.tex : une fiche de rappels par lab
  methodes/      # Mn_<theme>.tex : « dérouler tel algorithme à la main »
  papier/        # Pn_<theme>.tex : fiche du papier à lire pour l'examen
  corriges/      # corrigé commenté de l'annale et du sujet blanc
```

Ne jamais modifier `lectures/` ni l'annale. Les PDF compilés sont versionnés à côté des `.tex`.
Les notebooks de lab ne sont pas dans le dépôt (travail de groupe noté) : les fiches de lab en reprennent les idées,
pas le code.

## Règles générales

- **Fidélité aux sources.** Tout énoncé vient des slides. On cite la source en tête de fiche
  (« Source : Lecture 3, slides 21–45 »).
- **Hors cours.** Tout résultat standard absent des slides est signalé : environnement `horscours`,
  ou mention « hors cours » dans le texte. Ne jamais faire passer un résultat extérieur pour du cours.
- **Sources douteuses.** Si une slide ou la correction de l'annale paraît fausse ou incohérente : on la reproduit,
  on l'explique dans un encadré `alerte` (« Attention à la source »), on laisse un commentaire
  `% À VÉRIFIER : <raison>` dans le source, et on l'ajoute à la section « Points signalés dans les sources » du README.
  Vérifier sur le PDF avant d'affirmer qu'il y a une erreur. À l'examen, **la version du cours fait foi**.
- **Numérotation.** Un seul compteur par fiche, préfixé par l'identifiant de la fiche : « C3.5 » = énoncé n°5 de la
  fiche C3. Les autres fiches renvoient aux fiches de cours par ces numéros. Vérifier chaque renvoi dans le PDF compilé.
- **Orientation examen.** L'examen est un QCM avec quelques réponses courtes, sans document ni calculatrice.
  Chaque fiche de cours contient un encadré `examen` : ce que l'annale 2025 a demandé sur le chapitre (numéros de
  question) et les variantes probables.

## Préambule (`fiches/preambule.tex`)

Chaque fiche commence par :

```latex
\documentclass[11pt,a4paper]{article}
\input{../preambule.tex}
\begin{document}
\fiche{C3}{Titre français}{Titre anglais du cours}
```

Environnements disponibles (tous sur le même compteur) : `definition`, `theoreme`, `proposition`, `propriete`,
`algorithme`, `exemple`, `remarque`, `horscours` ; `idee` (idée de preuve, petit texte) ; encadrés `piege`
(« Pièges classiques »), `liens` (« Liens entre notions »), `methode`, `alerte` (« Attention à la source »),
`examen` (« À l'examen ») ; `pseudocode` (listings, maths entre `$…$`) ; pour les labs : `exo[titre]` et les amorces
`\outils`, `\meth`, `\indic`, `\rep`, `\retenir` ; pour les corrigés : `\question{n}{…}` et l'encadré `resultat`.

Macros : `\hstar`, `\Cstar`, `\Vstar`, `\Qstar`, `\pistar`, `\Vpi`, `\Qpi`, `\argmax`, `\argmin`, `\bigO`,
`\en{terme anglais}`. Graphes et paysages en TikZ (babel-french y est déjà neutralisé par le préambule).

## Fiches de cours (`cours/Cn_*.tex`)

- Une fiche par chapitre. Ligne de sources en italique, puis sections `\section*{1. ...}` suivant l'ordre du cours.
- Définitions et propriétés **avec toutes leurs hypothèses** (« optimal si les coûts sont identiques », « complet si
  b est fini »…) : c'est exactement ce que les questions Vrai/Faux testent.
- Un tableau comparatif par famille d'algorithmes (complétude, optimalité, temps, espace, structure de la frontier).
- En fin de fiche : encadré `examen`, encadré `piege`, encadré `liens`.

## Fiches de lab (`labs/LABn_*.tex`)

Ce sont des rappels, **pas le code du lab**. Un `exo[titre]` par partie du lab, contenant `\outils` (notions du
cours, avec numéros), `\meth` (ce qu'on a implémenté et pourquoi), `\retenir` (ce que l'expérience a montré),
et les questions de compréhension susceptibles de tomber à l'écrit.

## Fiches méthode (`methodes/Mn_*.tex`)

« Comment dérouler tel algorithme à la main », un exemple complet par méthode, au format des questions de l'annale.
Chaque exemple est vérifié par un script (dans un répertoire temporaire, jamais dans le dépôt).

## Corrigés (`corriges/*.tex`)

Même numérotation que l'énoncé ; rappeler la question avec `\question{n}{...}`, donner la réponse dans `resultat`,
puis la justification en phrases complètes avec le renvoi à la fiche de cours. Pour un QCM : dire aussi pourquoi
chaque mauvaise réponse est fausse.

## Workflow

1. Lire les slides concernées **avant** d'écrire (texte extrait, puis le PDF pour les figures).
2. Rédiger la fiche, compiler, corriger toutes les erreurs ; regarder les `Overfull \hbox` notables et les renvois `??`.
3. Refaire chaque déroulé d'algorithme indépendamment (script Python dans un répertoire temporaire).
4. Mettre à jour `fiches/README.md` (tableau des fiches, points signalés).

## Compilation

```sh
cd fiches/cours    && latexmk -pdf *.tex
cd ../labs         && latexmk -pdf *.tex
latexmk -c         # nettoie les auxiliaires, garde les PDF
```

Ne pas committer les fichiers auxiliaires (`.aux`, `.log`, `.fls`, `.fdb_latexmk`, `.out`, `.synctex.gz`).
