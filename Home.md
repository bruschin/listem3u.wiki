# 😀 Bienvenue dans le Wiki du projet listem3u !

## 👷 En construction 🚧 :
* actuellement = Développement de la version V1.8.
* Les pushs déclenchent l'orchestrateur github actions, ce qui permet de vérifier la conformité d'une "qualité" du code python (10/10) et de la résolution des tests unitaires des fonctions grâce à pylint et pytest. 
* Une autodocumentation générée avec sphinx et doxygen est poussée [sur github pages](https://bruschin.github.io/listem3u/).
* Les développements sont assurés dans une VM en ubuntu:22.04.2 avec Visual Studio Code et des extensions.
* Mise au point et tests de plusieurs versions du workflow github action.

## Fait:
* protection de la brance main. n'accepte que les merge et après validation.
* création d'une branche "releases" qui aura pour but d'être mergée dans "main" avec la pose d'un TAG de version à chaque fois. 
* création d'"issues" sur la branche releases, pour développer.
* ces Issues devront créer automatiquemet une nouvelle branche ayant pour but final d'être intégrées dans releases à l'aide de pull_request et d'être nsuite supprimées automatiquement.

## TODOs
* Tenter de scinder le fonctionnement du pipeline en 3 jobs plutôt quen steps séquentiels. 1 build 2 deploy 3 sonar
* Redéfinir le nom de la branche releases (= developpements ?). S'inspirer de git-flow.

