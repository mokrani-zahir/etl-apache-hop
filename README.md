# Projet MSPR - EPSI : Big Data et Machine Learning

Ce projet porte sur la partie **ETL (Extract, Transform, Load)** de notre soutenance. L'objectif est d'extraire, de transformer et de charger des données dans un Data Warehouse simplifié.

## Documentation détaillée

Vous trouverez dans le fichier `rapport_ETL.docx` l'ensemble des transformations effectuées ainsi que les détails techniques de la modélisation.

## Prérequis

- **Connexion Internet :** Le processus ETL se connecte à des API externes. Assurez-vous de disposer d'un accès Internet sans restrictions de sécurité (pare-feu ou antivirus bloquant les sites `insee.fr` et `data.gouv.fr`).
- **Base de données :** PostgreSQL avec le schéma correspondant.
- **Apache Hop :** Installation locale configurée avec le projet.

## Exécution des pipelines

Pour lancer l'ensemble du processus, vous devez exécuter le workflow orchestrateur (`orchestrateur.hwf`).

### Sur Windows

Utilisez la commande suivante dans votre terminal :

```bash
hop-run.bat -j big-data -r local -f "${PROJECT_HOME}/orchestrateur.hwf"
```
### Sur Linux

Utilisez la commande suivante dans votre terminal :

```bash
hop-run.sh -j big-data -r local -f ${PROJECT_HOME}/orchestrateur.hwf
```

Pour plus de détails, consultez la documentation officielle d’Apache Hop :  
[Documentation Apache Hop](https://hop.apache.org/manual/latest/hop-run/index.html)
