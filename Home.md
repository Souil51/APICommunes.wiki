APICommunes
# Introduction
Cette API permet de lister les communes de France et leurs maires (actuels et précédents).
Les données sont issues de Wikipédia, ce sont les informations qu'on peut retrouver sur la page de chaque commune.

# API
## Régions
### Lister les régions
https://api.mcherrier.fr/api/elu/regions

### Région unique
https://api.mcherrier.fr/api/elu/regions/{codeRegion}

codeRegion : se récupère via la requête précédente

## Départements
### Lister les départements
https://api.mcherrier.fr/api/elu/departements

### Département unique
https://api.mcherrier.fr/api/elu/departements/{codeDepartement}

codeDepartement : se récupère via la requête précédente

### Département d'une région
https://api.mcherrier.fr/api/elu/departements/region/{codeRegion}

## Communes
### Lister les communes
https://api.mcherrier.fr/api/elu/communes

### Commune unique via le code insee
https://api.mcherrier.fr/api/elu/communes/{codeInsee}

### Communes d'un département
https://api.mcherrier.fr/api/elu/communes/departement/{codeDepartement}

### Communes d'une région
https://api.mcherrier.fr/api/elu/communes/region/{codeRegion}

## Maires
### Maires d'une commune
https://api.mcherrier.fr/api/elu/elus/{codeInsee}

### Maires d'un département
https://api.mcherrier.fr/api/elu/elus/departement/{codeDepartement}

### Maire d'une région
https://api.mcherrier.fr/api/elu/elus/region/{codeRegion}