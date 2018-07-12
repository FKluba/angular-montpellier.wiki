Karma: sert à faire tourner les tests unitaires (à l'aide de la librairie Jasmine)
Protractor: pareil pour les tests fonctionnels (avec simulation sur navigateur)
Angular.conf: fichier de configuration de l'appli angular (par défault, main.ts est le premier fichier lu par l'application)
Polyfill: fichier JS qui permet d'émuler un comportement qui n'existe pas sur un navigateur 

La plus petite app angular possible est composée d'un module et d'un component 
Bootstraping = démarrage

Penser à toujours regarder le decorator de la classe pour déterminer son role

Une variable public pourra être utilisée par toutes les classes html
Private uneiquement dans la classe
Protected uniquement dans l'héritage

Une directive est une classe avec un décorator directive qui pourra modifier le DOM de n'IMPORTE quel template de l'application
Un component est une directive avec du JS qui ne pourra modifier le DOM que d'UN seul template
Un guard permet d'executer une action spécifique selon une route (style authentification)
Un module est un ensemble de components et de fonctionnalités (modules découpables, indépendants, réutilisables..)
Une interface: contrat / modèle à suivre
Une directive, contrairement à un component, peut manipuler plusieurs DOM

Jusqu'à Angular 5, les applis (@injectable) devaient être déclarées dans le provider, soit dans l'app module si l'on veut l'utiliser partout, soit sur un module voire un seul components si l'on veut limiter son utilisation. Dans Angular 6, le singleton est déclaré avec l'attribut providedIn: 'root' (par exemple)

Lazy loading: charger un élément/module uniquement s'il est sollicité, l'import du module n'est plus nécessaire puisque c'est le router qui va le charger

Architecture:
-core sert pour les components singleton



![](https://angular.io/generated/images/guide/architecture/overview2.png)