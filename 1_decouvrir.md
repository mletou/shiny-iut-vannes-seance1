# Séance 1 — Découvrir Shiny

**Chloé Friguet · 1 h 30 sur machine**

[`shiny`](https://cran.r-project.org/web/packages/shiny/index.html) est un package R qui permet de
créer simplement des **applications web interactives** : l'utilisateur agit sur les données et sur
leur analyse, et R recalcule. Une application peut tourner en local, sur votre poste, ou être
déployée sur un serveur et consultée comme une page web.

> Dans cette première séance, on travaille en local : on observe des applications existantes, puis
> on crée la sienne.

## Installer et charger le package

```r
# installation du package et de ses dépendances : à faire UNE seule fois
install.packages("shiny", dependencies = TRUE)

# chargement : à faire à chaque session
library(shiny)
```

## Les exemples fournis avec le package

Le package `shiny` contient plusieurs applications qui illustrent ses principales fonctionnalités.
On lance un exemple en donnant son nom à `runExample()` :

```r
runExample("01_hello",                # nom de l'exemple
           display.mode = "showcase") # affiche aussi le code
```

| Exemple | Fonctionnalité à observer |
|:---:|---|
| `01_hello` | Modification d'un graphique à l'aide d'un curseur |
| `02_text` | Affichage de résultats sous forme de texte |
| `03_reactivity` | Mise à jour de résultats dépendant de plusieurs paramètres |
| `04_mpg` | Exploration interactive de données |
| `05_sliders` | Différents types de curseurs |
| `06_tabsets` | Organisation de l'interface avec des onglets |
| `07_widgets` | Différents composants permettant la saisie de paramètres |

## 1. Observer l'application, avant de regarder le code

Pour chaque exemple, manipulez l'application et répondez :

- Quel est l'objectif de l'application ? Que permet-elle de faire ?
- Quels sont les éléments affichés dans l'interface (textes, graphiques, tableaux…) ?
- Sur quels éléments l'utilisateur peut-il agir ? Quels types de composants interactifs
  (*widgets*) sont proposés ?
- Que se passe-t-il lorsqu'on modifie un paramètre ? Quels éléments sont actualisés, lesquels
  restent inchangés ? Faut-il un bouton pour déclencher la mise à jour ?
- Peut-on identifier les **entrées** (*inputs*) et les **sorties** (*outputs*) de l'application ?

## 2. Explorer le code

Le mode *showcase* affiche le code à côté de l'application.

- Comment le code de l'application est-il organisé ?
- Comment retrouve-t-on dans le code les composants interactifs observés dans l'application ?
- Quelles fonctions permettent de créer ces composants ?
- Comment récupère-t-on dans le serveur la valeur choisie par l'utilisateur ?
- Comment définit-on un résultat à afficher ?
- Comment fait-on le lien entre un résultat calculé dans le serveur et son emplacement dans
  l'interface ?

> À repérer dans le code : `input$…`, `output$…`, `plotOutput()`, `renderPlot()`.

## Pour aller voir plus loin

- La galerie d'applications Shiny : <https://shiny.posit.co/r/gallery/>
- Un exemple en ligne sur les données de la séance :
  <https://chloefriguet-2027-crimesusa.share.connect.posit.cloud/>
