# Séance 1 — Ma première application

**Chloé Friguet · suite de la séance 1**

On crée une première application à partir des données **crimesUSA** (page « Les données
crimesUSA »). Pas d'interactivité pour le moment : on met en place le répertoire et les trois
fichiers, puis on affiche de premiers résultats.

## Le répertoire d'une application

> On crée un répertoire qui contient les fichiers de l'application, **et uniquement ceux-ci**. Le
> nom de l'application est celui du répertoire : pas d'accent, pas de symbole. Dans ce répertoire,
> les noms des fichiers de code sont **réservés** : on ne peut pas les changer.

| Élément | Rôle |
|:---|:---|
| `ui.R` (obligatoire) | la mise en page et l'apparence de l'application |
| `server.R` (obligatoire) | les instructions dont le programme a besoin pour construire l'application |
| `global.R` | le code exécuté **une seule fois** au lancement : packages, chargement et préparation des données, fonctions |
| `www/` | les images et les fichiers de style (css) |
| `data/` | les fichiers de données |

### Le fichier `ui.R`

```r
#### ------------------------------------
#### Fichier ui.R : interface utilisateur
#### ------------------------------------
shinyUI(fluidPage(

  titlePanel("Mon application shiny!"), # Titre

  sidebarLayout( # type d'organisation des panneaux de l'interface

    sidebarPanel( # panneau latéral : éléments de contrôle / gestion des paramètres
      h2("Barre latérale")
    ), # fin sidebar
    mainPanel( # panneau principal : résultats / sorties, générés via la partie "server"
      h2("Zone principale")
    ) # fin main

  ) # fin layout

)) # fin ui
```

- `fluidPage()` organise la page selon une grille (lignes, colonnes) qui occupe tout l'espace
  disponible.
- `sidebarPanel()` occupe un tiers de la largeur, sur un fond distinct : on y met en général les
  éléments de contrôle (*widgets*).
- `mainPanel()` occupe les deux tiers restants : les résultats et les graphiques.

### Le fichier `server.R`

```r
#### ------------------------------------
#### Fichier server.R : programme
#### ------------------------------------
shinyServer(function(input, output) {

  # ajouter ici les éléments calculés côté serveur

}) # fin server
```

Le serveur fournit leur contenu aux composants de l'interface : la fonction prend en argument les
objets `input` (les entrées) et `output` (les affichages).

### Le fichier `global.R`

```r
#### ----------------------------
#### CONTENU DU FICHIER global.R
#### ----------------------------

## PACKAGES UTILES
library(shiny)

## IMPORT et PREPARATION DES DONNEES
df = read.csv("mes_donnees.csv", header = TRUE, sep = ";")
df$var = as.factor(df$var)
```

## À faire

**1. Créer l'application** dans RStudio : *File > New File > Shiny Web Application*, option
**Multiple File**. Lancez-la avec le bouton `Run App`.

**2. Changer le titre** en « Bilan de la criminalité aux Etats-Unis en 2019 ». Relancez
l'application et vérifiez que la modification est prise en compte.

**3. Créer un sous-répertoire `data`** et y placer le fichier `crimesUSA.csv`.

**4. Créer le fichier `global.R`**, à la racine du répertoire de l'application, avec :

- le chargement des packages `shiny` et `tidyverse` ;
- le chargement du jeu de données `crimesUSA.csv` et sa préparation pour l'analyse (transformation
  en *facteurs* des variables concernées, repérage des valeurs manquantes).

> Vérifiez que l'import s'est bien passé par quelques contrôles **dans la console** : `summary()`,
> `str()`.

**5. Afficher de premiers résultats** dans le panneau principal, en modifiant `ui.R` et/ou
`server.R` :

- des sorties de type **texte** (voir `runExample("02_text")`) :
  - le résumé (`summary(df)`) et la structure (`str(df)`) du jeu de données ;
  - un extrait du jeu de données (`head(df, n = 5)`) ;
- une phrase, avec le résultat du calcul du taux moyen d'infractions ;
- une sortie de type **graphique** (voir `runExample("01_hello")`) :
  - la boîte de dispersion de la variable `T_INFRACTION` ;
  - personnalisée : étiquette de l'axe des *y*, couleur de la boîte, forme et couleur des points
    atypiques…

## Lancer une application

```r
# une application dont les fichiers sont dans le répertoire nomApp
runApp("chemin/nomApp")

# la même, en affichant aussi le code
runApp("chemin/nomApp", display.mode = "showcase")
```

Dans RStudio : bouton `Run App` (il apparaît dès qu'on enregistre `ui.R` ou `server.R`),
`Reload app` pour actualiser, et le bouton `Stop` de la console pour quitter.

## Bilan de la séance

<details>
<summary><b>Le répertoire de l'application (à ouvrir en fin de séance)</b></summary>

```
crimesUSA/              le nom de l'application, sans accent ni symbole
  global.R              exécuté une fois au lancement : packages, données
  ui.R                  l'interface : ce que l'on voit
  server.R              les calculs : ce que l'on affiche
  data/
    crimesUSA.csv
  www/                  images, css
```

</details>

