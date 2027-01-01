# R Shiny, IUT de Vannes — la séance 1 du site du cours

Ce dépôt contient les pages « Séance 1 — Chloé Friguet » du site
<https://mletourneau-iut-vannes.share.connect.posit.cloud/> (onglet **Cours**).
Le site les relit ici : une modification apparaît en ligne **dans les cinq minutes**, sans rien
republier.

## Modifier une page

Le plus court : ouvrir le site par <https://mletourneau-iut-vannes.share.connect.posit.cloud/?edition>,
aller sur la page, bouton **Modifier cette page**.

Sinon, ici : cliquer sur le fichier, puis sur le crayon en haut à droite. L'onglet **Preview**
montre le résultat. Bouton vert **Commit changes** pour enregistrer.

## Ajouter, renommer, déplacer ou retirer une page

1. Pour une nouvelle page : **Add file → Create new file**, avec un nom en `.md` sans espace ni
   accent (`4_bilan.md`).
2. Ouvrir `sommaire.txt` : une ligne par page, dans l'ordre du menu.

```
Titre affiché dans le menu | fichier.md
```

Retirer une ligne retire la page du menu (le fichier peut rester, pour plus tard).

## Ajouter une image ou un fichier à télécharger

**Add file → Upload files**, puis dans la page, avec le seul nom du fichier :

```
![Schéma du répertoire](schema.png)
[Télécharger le sujet](sujet.pdf)
```

## La syntaxe

Du Markdown, comme dans un `.Rmd`, sans blocs exécutés : `#` titre, `**gras**`, `` `code` ``,
trois accents graves pour un bloc de code, `>` pour un encadré, `|` pour un tableau.

Un contenu replié (corrigé, schéma à ne montrer qu'à la fin) :

```
<details>
<summary><b>Corrigé</b></summary>

…le contenu, avec une ligne vide avant et après…

</details>
```

## Depuis RStudio plutôt que le navigateur

*File → New Project → Version Control → Git*, avec l'adresse de ce dépôt. Modifier les fichiers,
puis onglet **Git** : *Commit*, *Push*.

## En cas d'erreur

Chaque modification est gardée : **History** sur un fichier permet de revenir à une version
précédente. Le reste du site (séances 2 à 5) n'est pas dans ce dépôt : rien ici ne peut le casser.
