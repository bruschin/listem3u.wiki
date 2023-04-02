# 😀 Bienvenue dans le Wiki du projet listem3u !

## 👷 En construction 🚧 :
* actuellement = Initialisation sur github de la version V1.3.
* Les pushs déclenchent l'orchestrateur github actions, qui permet de vérifier la conformité de la qualité du code python (10/10) et de la résolution 5/5 des tests unitaires, avec pylint et pytest. 
* Une autodocumentation générée avec sphinx est poussée [sur github pages](https://bruschin.github.io/listem3u/).
* Les développements sont assurés dans une VM en ubuntu:22.04.2 avec Visual Studio Code et des plugins.

## Fait:
* création d'une branche release/V1.4 qui aura pour but d'être mergée dans main avec pose d'un TAG V1.4
* création d'une "issue" sur la branche release/V1.4, pour développer l'intégration d'une vérification sonarqube dans le pipeline github action. Cette Issue devra créer automatiquemet une nouvelle branche de développement et qui aura pour but d'être mergée dans release/V1.4 à l'aide de pull_request/push_request et au final être supprimée automatiquement.
* Vérification du fonctionnement du pipeline avec la nouvelle branche? adaptation yml + configuration environnement github-action pour donner droit d'utilisation à la nouvelle branche.

## TODOs
* Tenter de scinder le fonctionnement du pipeline en 2. 1 build 2 deploy

