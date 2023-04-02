# 😀 Bienvenue dans le Wiki du projet listem3u !

## 👷 En construction 🚧 :
* actuellement = Initialisation sur github de la version V1.3.
* Les pushs déclenchent l'orchestrateur github actions, qui permet de vérifier la conformité de la qualité du code python (10/10) et de la résolution 5/5 des tests unitaires, avec pylint et pytest. 
* Une autodocumentation générée avec sphinx est poussée [sur github pages](https://bruschin.github.io/listem3u/).
* Les développements sont assurés dans une VM en ubuntu:22.04.2 avec Visual Studio Code et des plugins.

### TODOs
* créer un branche release/V1.4 qui aura pour but d'être mergée dans main, une fois finalisée, et avec pose d'un TAG V1.4
* créer une "issue" sur la branche release/V1.4, pour demander l'intégration d'une vérification sonarqube dans le pipeline github action.
cette Issue devra créer automatiquemet une nouvelle branche de développement et qui aura pour but d'être mergée dans release/V1.4 à l'aide de pull_request/push_request et au final être supprimée automatiquement.


