**Voici différents diagrammes UML explicitants l'architecture du Framework de logging.**

# 1. Diagramme de classe

Voici le diagramme de classe du Framework de logging : 

![Diagramme de classe](https://github.com/Projets4A/Images/blob/master/Images/classDiagr.png)

_(Diagramme de classe généré avec l'outil ObjectAid)_

# 2. Diagrammes de séquences

## 2.1. Initialisation d'un Logger à l'aide d'un fichier de configuration

Voici le diagramme de séquences montrant les interactions entre les différents objets afin d'initialiser un Logger à l'aide d'un fichier de configuration nommé "logging.properties" : 

_(Ici la classe LoggerFactory n'apparaît pas pour simplifier la présentation)_

![Diagramme de séquences 1](https://github.com/Projets4A/Images/blob/master/Images/seqDiagr1.png)

## 2.2. Initialisation d'un Logger à travers le code

Voici le diagramme de séquences montrant les interactions entre les différents objets afin d'initialiser un Logger à travers le code : 

_(Ici la classe LoggerFactory n'apparaît pas pour simplifier la présentation)_

![Diagramme de séquences 2](https://github.com/Projets4A/Images/blob/master/Images/seqDiagr2.png)

## 2.3. Génération d'une trace

Voici le diagramme de séquences montrant les interactions entre les différents objets lorsque le développeur utilise les fonctions "debug()", "info()" et "error()" de la classe Logger : 

_(Ici la classe LoggerFactory n'apparaît pas pour simplifier la présentation)_

![Diagramme de séquences 3](https://github.com/Projets4A/Images/blob/master/Images/seqDiagr3.png)