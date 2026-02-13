# 😀 Bienvenue dans le Wiki du projet listem3u !

## 👷 En construction 🚧 :
* actuellement = Développement de la version V2.0.0
* Les pushs déclenchent l'orchestrateur github actions, ce qui permet de vérifier la conformité d'une "qualité" du code python (10/10) et de la résolution des tests unitaires des fonctions grâce à pylint et pytest. 
* Une autodocumentation générée avec sphinx et doxygen est poussée [sur github pages](https://bruschin.github.io/listem3u/).
* Les développements sont assurés dans une VM en ubuntu:24.04.4 ou Windows 11, avec Visual Studio Code et des extensions.
* Mise au point et tests de plusieurs versions du workflow github action.

## Fait:
* protection de la brance main. n'accepte que les merge et après validation/review du code.
* création d'une branche "releases" qui aura pour but d'être mergée dans "main" avec la pose d'un TAG de version à chaque fois. 
* création d'"issues" sur la branche releases, pour développer chaque nouvelle release.
* ces Issues devront créer automatiquemet une nouvelle branche ayant pour but final d'être intégrées dans releases à l'aide de pull_request et d'être ensuite supprimées automatiquement.
* le fonctionnement du pipeline se fait au choix en 4 jobs plutôt qu'en 3 steps séquentiels. 1 build + création cache 2 deploy + récupération cache  3 sonar + récupération cache + 4 destruction du cache tampon créé.

Visual Studio Code : settings.json
{
    "git.autofetch": true,
    "editor.rulers": [
    {
       "column": 80,
       "color": "#ff00FF"
    }
    ],
    "git.confirmSync": false,
    "editor.tabSize": 2,
    "editor.stickyTabStops": true,
    "terminal.integrated.tabStopWidth": 2,
    "editor.autoIndent": "advanced",
    "editor.autoIndentOnPaste": true,
    "editor.indentSize": "tabSize"
}

## TODOs
* Tenter de scinder le fonctionnement du pipeline en 4 fichiers yaml.
* Redéfinir le nom de la branche releases (= developpements ?). S'inspirer de git-flow.
* Trouver une procédure pour intégrer une nouvelle release dans main en respectant les protections mises en place.

## V2.0.0 => note Warning Gateway sonarqube echec 

<img width="1139" height="202" alt="Capture d’écran 2026-02-13 103446" src="https://github.com/user-attachments/assets/8a6d429e-2009-4847-9cfb-4259fe624f28" />

