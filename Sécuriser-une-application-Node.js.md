## Meilleures pratiques en production : Sécurité  
***
### 1. Ne pas utiliser de versions obsolètes ou vulnérables d’Express  
Version 2.x et 3.x plus prises en charge => plus aucune correction de bug/failles/performance

### 2. Utiliser TLS  
TLS (Transport Layer Security) est une évolution de SSL (Secure Socket Layer). 
Utilisation de Nginx.  
Outils: Let's Encrypt: autorité de certification gratuite, automatisée et ouverte => délivre gratuitement un certificat TLS  

### 3. Utiliser Helmet  
Permet de protéger une application de certaines des vulnérabilités bien connues du Web en configurant de manière appropriée des en-têtes HTTP.  
Installation:  
```sh
$ npm install --save helmet
```  
Utilisation:  
```javascript
var helmet = require('helmet');
app.use(helmet());  
```  
### 4. Utilisez les cookies de manière sécurisée  
Il existe 2 modules remplaçant des fonctionnalités d'express:  
1.. express-session : stocke les données de session sur le serveur, et ne sauvegarde que l'ID de la session dans le cookie du client  
2.. cookie-session : stocke les données de session dans le cookie lui-même, sérialise la session entière sur le cookie. À utiliser uniquement avec des données de session peu nombreuses.  

### 5. Assurer la sécurisation des dépendances  
npm est un outil de gestion des dépendances. Mais les packages sont susceptibles de contenir des vulnérabilités critiques qui risquent d’affecter l'application entière.  
Depuis npm@6, `npm` vérifie automatiquement les paquets à l'installation, mais on peut utiliser npm audit pour analyser l'arbre des dépendances.  
```sh
$ npm audit
```  
Si vous voulez aller plus loin, il est possible d'utiliser Snyk.  
  
Snyk est un outils en ligne de commande qui offre aussi une intégration à Github et qui vérifie les différentes vulnérabilités de leur base de données sur les dépendances de votre applications. Pour installer la CLI :  
```sh
$ npm install -g snyk
$ cd your-app
```  
Pour tester votre application :  
```sh
$ snyk test
```  
Si vous préférez utiliser un assistant pour appliquer des mises à jour ou des patches pour régler les problèmes de vulnérabilité trouvés :  
```sh
$ snyk wizard
```  
### 6. Eviter d'utiliser la bibliothèque crypto de Node.js  

Pour une meilleure sécurité utiliser des modules dédiés qui permettent de hasher et saler des mots de passe comme bcrypt, bien meilleur et plus sécurisé.  

### 7. Limiter le nombre de requête de Login  

Va permettre de se protéger des attaques de type brute-force en empêchant un nombre de requête de login trop important.  

### 8. Ne pas lancer node.js en root  

Pour ne pas laisser l'attaquant maître de la machine sur laquelle tourne le serveur node si jamais il arrive à s'y introduire.  

### 9. Cacher le détail des erreurs au client  

Pour ne pas laisser visible des informations sensibles sur l'application, comme le chemin d'acces du serveur ou les modules utilisés etc...  

### 10. Modules NPM utiles  

Voici une liste de modules NPM permettant de mettre en place certaines fonctionnalitésa de sécurité.  
  
`csurf`  —  Implémente des tokens Anti-CSRF pour éviter la falsification de requête inter-site (cross site request forgery)  
`cors`  — Permet d'activer le partage de ressource de différentes origines (cross-origin resource sharing, CORS)  
`hpp`  —  Protection contre la pollution des paramètres HTTP  
`express-content-length-validator`  —  Permet de se protéger d'attaques DOS  
`rate-limiter`  —   Permet de se protéger d'attaques DOS   
`bunyan`  —  Outil de logging  
