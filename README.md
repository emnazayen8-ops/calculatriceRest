# TP 3 : Service REST Calculatrice (Jakarta EE / JAX-RS)

Service REST proposant l'addition, la soustraction, la multiplication et la division, avec des réponses en JSON.



## Structure du projet

```
calculatrice/
├── pom.xml
└── src/main/java/tn/fss/soa/
    ├── Calculatrice.java      # Logique métier
    ├── Operation.java         # Modèle renvoyé en JSON
    ├── CalculRest.java        # Ressource REST
    └── RestApplication.java   # Configuration JAX-RS (/api)
```

## Installation et déploiement

Prérequis : un JDK, Maven (ou celui intégré à IntelliJ) et Tomcat 10.1 ou plus.

1. Générer le fichier `.war` :
   ```bash
   mvn clean package
   ```
2. Copier `target/calculatrice.war` dans le dossier `webapps/` de Tomcat.
3. Démarrer Tomcat (sous Windows, depuis le dossier `bin`) :
   ```powershell
   .\startup.bat
   ```

## Déploiement sur Tomcat

### Démarrage du serveur
![Démarrage de Tomcat](captures/6.png)

### Déploiement de l'application
![Déploiement du war](captures/7.png)
## Architecture

```
Client (Postman / navigateur)
      │  requête HTTP GET          ▲  réponse JSON
      ▼                            │
Tomcat (conteneur de servlets)
      │
      ▼
Jersey (routage, paramètres, conversion JSON)
      │
      ▼
CalculRest  ──►  Calculatrice
      │
      ▼
Operation

```
## Tests Postman

### Addition
![Addition](captures/1.png)

### Soustraction
![Soustraction](captures/2.png)

### Multiplication
![Multiplication](captures/3.png)

### Division
![Division](captures/4.png)

### Division par zéro
![Division par zéro](captures/5.png)