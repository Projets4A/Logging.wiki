# 1. Configuration de votre instance de Logger

**Le Framework de logging vous offre deux moyens de configurer votre instance de Logger :**
- **Soit directement à travers votre code source**
- **Soit à travers le fichier de configuration "logging.properties" que vous pouvez configurer selon vos besoins**

## 1.1. Configuration à travers votre code source

**1)** D'abord assurez-vous d'avoir, dans le fichier "**logging.properties**", la configuration comme ci-dessous

```java
[...]
 8. logger.priority = code
[...]
10. #logger.priority = conf
[...]
```

**2)** Maintenant, vous pouvez commencer à configurer votre instance de Logger et la tester comme sur l'exemple ci-après : 

_La taille que vous spécifiez dans le constructeur de la classe **RotatingFileHandler** doit être en **octets**._

```java
import fr.esiea.logging.FileHandler;
import fr.esiea.logging.Formatter;
import fr.esiea.logging.Level;
import fr.esiea.logging.Logger;
import fr.esiea.logging.LoggerFactory;
import fr.esiea.logging.RotatingFileHandler;
import fr.esiea.logging.StreamHandler;


public class Test {

	public static void main(String[] args) {
		//Instance du Logger
		Logger logger = LoggerFactory.getLogger(Test.class);
		//Configuration du logger à travers le code source
		logger.setLevel(Level.DEBUG);
		//logger.setFormatter(new Formatter());
		logger.setFormatter(new Formatter("%(acstime)% - %(loggerName)% - %(levelNum)% - %(levelName)% - %(message)%"));
		logger.addHandler(new StreamHandler());
		logger.addHandler(new FileHandler("C:\\Users\\admin\\Desktop\\LoggingTest\\logFile.log"));
		logger.addHandler(new RotatingFileHandler("C:\\Users\\admin\\Desktop\\LoggingTest\\logRotatingFile.log", 512));
		
		//Test du logger
		logger.debug("Test log ESIEA : DEBUG");
		logger.info("Test log ESIEA : INFO");
		logger.error("Test log ESIEA : ERROR");
	}

}
```

## 1.2. Configuration à travers le fichier de configuration "logging.properties"

**1)** D'abord assurez-vous d'avoir, dans le fichier "**logging.properties**", la configuration comme ci-dessous

```java
[...]
 8. #logger.priority = code
[...]
10. logger.priority = conf
[...]
```

**2)** Configurez dans ce fichier le niveau de la génération des messages du logger.

**ATTENTION** : Ici entre la ligne 13 et 14 vous ne devez avoir qu'une ligne décommentée, selon le niveau que vous souhaitez configurer pour votre logger.

```java
13. logger.level = DEBUG
14. #logger.level = INFO
15. #logger.level = ERROR
```

**3)** Configurez le formateur des messages du logger

Le formateur ci-dessous est un formateur par défaut qui utilise le pattern -> "DATE=%(acstime)% - [LOGGER_NAME=%(loggerName)% LEVEL_NUM=%(levelNum)% LEVEL_NAME=%(levelName)% MESSAGE= %(message)%]"

```java
logger.formatter = Formatter
```

Vous avez aussi la possibilité de configurer votre propre pattern comme ci-dessous

```java
logger.formatter = Formatter, DATE=%(acstime)% - [LOGGER_NAME=%(loggerName)% LEVEL_NAME=%(levelName)% MESSAGE= %(message)%]
```

_Regardez la partie "2. Personnaliser son formateur" pour avoir plus d'informations sur la conception de votre propre pattern._

**4)** Renseignez le nombre de cibles de votre logger comme ci-dessous (par exemple, ici, on va crée 3 cibles différentes)

```java
logger.handlers.count = 3
```

**5)** Configuration des cibles de sorties de votre logger (par exemple, ici, on va crée 3 cibles différentes)

**ATTENTION** : Nommez les cibles dans l'ordre croissant en partant de 1 (comme ci-dessous)

_La taille que vous spécifiez dans le constructeur de la classe **RotatingFileHandler** doit être en **octets**._

```java
logger.handler1 = StreamHandler
logger.handler2 = FileHandler, C:\\Users\\admin\\Desktop\\LoggingTest\\logFile.log
logger.handler3 = RotatingFileHandler, C:\\Users\\admin\\Desktop\\LoggingTest\\logRotatingFile.log, 512
```

**6)** Maintenant, vous pouvez commencer à initialiser votre instance de Logger et la tester comme sur l'exemple ci-après : 

```java
import fr.esiea.logging.Logger;
import fr.esiea.logging.LoggerFactory;


public class Test {

	public static void main(String[] args) {
		//Instance du Logger
		Logger logger = LoggerFactory.getLogger(Test.class);
		
		//Test du logger
		logger.debug("Test log ESIEA : DEBUG");
		logger.info("Test log ESIEA : INFO");
		logger.error("Test log ESIEA : ERROR");
	}

}
```

# 2. Personnaliser son formateur

**La classe Formatter possède deux constructeurs :**
- **Un constructeur par défaut avec lequel vous ne pouvez pas configurer le pattern (un pattern par défaut est utilisé)**
- **Un constructeur avec lequel vous pouvez lui donné en paramètre un pattern personnalisé**

Voici les attributs qui peuvent être utilisés dans votre pattern : 

```java
-------------------------------------------------------------------------------------------------------------
| Attribute name | Format         | Description                                                             |
-------------------------------------------------------------------------------------------------------------
| acstime        | %(acstime)%    | Date à laquelle le log est crée. Cette date peut être lue par un humain.|
| loggerName     | %(loggerName)% | Nom du logger. Permet d identifier le logger.                           |
| levelNum       | %(levelNum)%   | Numéro du niveau de log du message.                                     |
| levelName      | %(levelName)%  | Nom du niveau de log du message.                                        |
| message        | %(message)%    | Le message de log.                                                      |
-------------------------------------------------------------------------------------------------------------
```

Voici plusieurs exemples de patterns pour configurer votre formateur aussi bien à travers votre code source, qu'à travers votre fichier de configuration : 

```java
Ex 1. "DATE=%(acstime)% - [LOGGER_NAME=%(loggerName)% LEVEL_NUM=%(levelNum)% LEVEL_NAME=%(levelName)% MESSAGE= %(message)%]"

Ex 2. "[LOGGER_NAME=%(loggerName)% LEVEL_NUM=%(levelNum)% LEVEL_NAME=%(levelName)% MESSAGE= %(message)%]"

Ex 3. "%(acstime)% - %(loggerName)% - %(levelName)% - %(message)%"
```