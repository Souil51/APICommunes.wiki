APICommunes
# Introduction
Cette API permet de lister les communes de France et leurs maires (actuels et précédents).
Les données sont issues de Wikipédia, ce sont les informations qu'on peut retrouver sur la page de chaque commune.

# Filtres
Pour ne pas retourner des milliers d'objets dans chaque requête, l'API fonctionne avec de la pagination, des filtres.

### Paramètre URL : pageSize (100 par défaut)
Définit la taille de chaque page retournée

### Paramètre URL : page
Définit quel page est retournée (1 par défaut)

### Paramètre URL : light (true par défaut)
Il est possible de récupérer des objets "lourds" :
 - Par défaut, seuls les identifiants des objets imbriqués sont retournés (par exemple un objet d'un maire contient uniquement le code INSEE de la commune)
 - Mais il est possible de récupérer toutes les données en passant "light=false" en paramètre de l'appel

## Filtres
Il est possible de filtrer les données en utilisant le paramètre d'URL filters
Exemple : 
https://api.mcherrier.fr/api/elu/regions?filters=nom%20like%20Alpes

/!\ Dans une URL il faut remplacer les espaces par les caractères `%20`

Permet de récupère les régions dont le nom contient "Alpes"

### Fonctionnement
Les filtres fonctionnent en instruction

Une instruction permet de filtrer sur chaque élément d'un objet (le code, le nom, le prénom, la date...)

Une instruction est composé comme cela : `CHAMPS OPERATEUR VALEUR`

### Champs filtrable
Région : 
* `code`
* `nom`

Département :
* `code`
* `nom`
* `coderegion`

Commune :
* `codeinsee`
* `codepostal`
* `nom`
* `nomcomplet`
* `article`
* `codedepartement`

Elu / Maire :
* `nom`
* `prenom`
* `sexe`
* `codeinsee`
* `typeelu`
* `datedebut `(format dd-MM-yyyy, ex: 31-12-2023)
* `datefin `(format dd-MM-yyyy, ex: 31-12-2023)
* `etiquette`
* `qualite`

### Opérateurs :
* `eq` : égalité
* `noteq` : inégalité
* `like` : contient
* `notlike` : ne contient pas
* `starts` : commence par
* `ends` : finit par
* `gt` : supérieur à
* `gte` : supérieur ou égal à
* `lt` : inférieur à
* `lte` : inférieur ou étal à

### Exemples :
* Nom d'un maire : `nom eq DUPONT`, `prenom like pierre`
* Date d'un élu : `datefin gt 01-01-2020`

# API
## Régions
### Lister les régions
https://api.mcherrier.fr/api/elu/regions

Paramètres URL : **page, pageSize, filters, light**

### Région unique
https://api.mcherrier.fr/api/elu/regions/{codeRegion}

`codeRegion `: se récupère via la requête précédente

Paramètres URL : **light**

## Départements
### Lister les départements
https://api.mcherrier.fr/api/elu/departements

Paramètres URL : **page, pageSize, filters, light**

### Département unique
https://api.mcherrier.fr/api/elu/departements/{codeDepartement}

`codeDepartement `: se récupère via la requête précédente

Paramètres URL : **light**

### Département d'une région
https://api.mcherrier.fr/api/elu/departements/region/{codeRegion}

Paramètres URL : **page, pageSize, filters, light**

## Communes
### Lister les communes
https://api.mcherrier.fr/api/elu/communes

Paramètres URL : **page, pageSize, filters, light**

### Commune unique via le code insee
https://api.mcherrier.fr/api/elu/communes/{codeInsee}

Paramètres URL : **light**

### Communes d'un département
https://api.mcherrier.fr/api/elu/communes/departement/{codeDepartement}

Paramètres URL : **page, pageSize, filters, light**

### Communes d'une région
https://api.mcherrier.fr/api/elu/communes/region/{codeRegion}

Paramètres URL : **page, pageSize, filters, light**

## Maires
### Maires d'une commune
https://api.mcherrier.fr/api/elu/elus/{codeInsee}

Paramètres URL : **page, pageSize, filters, light**

### Maires d'un département
https://api.mcherrier.fr/api/elu/elus/departement/{codeDepartement}

Paramètres URL : **page, pageSize, filters, light**

### Maire d'une région
https://api.mcherrier.fr/api/elu/elus/region/{codeRegion}

Paramètres URL : **page, pageSize, filters, light**