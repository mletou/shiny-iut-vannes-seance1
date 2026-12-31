# Les données crimesUSA

**La criminalité aux États-Unis, en 2019**

<a href="seance1/crimesUSA.csv" download class="btn btn-primary btn-sm">Télécharger crimesUSA.csv</a>
<a href="seance1/crimesUSA_dictionnaireDesDonnees.pdf" target="_blank" class="btn btn-outline-primary btn-sm">Dictionnaire des données (PDF)</a>

Les données sont mises à disposition publiquement par le ministère de la Justice et le *Federal
Bureau of Investigation* : taux de criminalité (pour 100 000 habitants) et totaux pour chacun des
50 États, entre 1960 et 2019. On considère ici l'année **2019**.

Les rapports de criminalité distinguent deux grandes catégories : les crimes **contre les biens**
(cambriolages, larcins et délits automobiles) et les crimes **violents** (agressions, meurtres,
viols et vols qualifiés).

Source : <https://corgis-edu.github.io/corgis/csv/state_crime/>. Des données complémentaires
socio-démographiques, économiques et géographiques sont jointes pour aider à l'interprétation.

## Le fichier

Une ligne par État, 32 colonnes. Séparateur `;`, décimale `,`.

| Colonnes | Contenu |
|---|---|
| `ETAT`, `ETAT_abr`, `ANNEE` | l'État, son abréviation postale, l'année |
| `T_INFRACTION`, `T_CAMBRIOLAGE`, `T_VOL`, `T_VOL_AUTO` | taux pour 100 000 habitants : crimes contre les biens |
| `T_CRIME_VIOLENT`, `T_MENACE`, `T_MEURTRE`, `T_VIOL`, `T_AGRESSION_PHYSIQUE` | taux pour 100 000 habitants : crimes violents |
| `TOTAL_…` | les mêmes, en nombre de faits |
| `POPULATION_2019`, `SURFACE_KM2`, `PIB_2019` | population, surface, PIB |
| `TAUX_PAUVRETE`, `TAUX_COLLEGE_GRAD`, `TAUX_URBANISATION` | indicateurs socio-économiques |
| `TAUX_PARTICIPATION_2016`, `PEINE_DE_MORT`, `POSITION_GEO`, `PERIPHERIE`, `CLIMAT` | variables qualitatives |

La définition précise de chaque variable est dans le dictionnaire des données.

## L'importer

```r
df = read.table("data/crimesUSA.csv", sep = ";", dec = ",", header = TRUE)
```

Le chemin est **relatif** au répertoire de l'application : c'est ce qui permettra de la déplacer,
puis de la mettre en ligne, sans rien changer.
