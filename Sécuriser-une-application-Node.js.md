### Meilleures pratiques en production : Sécurité  
***
* Ne pas utiliser de versions obsolètes ou vulnérables d’Express  
Version 2.x et 3.x plus prises en charge => plus aucune correction de bug/failles/performance

* Utiliser TLS  
TLS (Transport Layer Security) est une évolution de SSL (Secure Socket Layer). 
Utilisation de Nginx.  
Outils: Let's Encrypt: autorité de certification gratuite, automatisée et ouverte => délivre gratuitement un certificat TLS  

* Utiliser Helmet  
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

* Utilisez les cookies de manière sécurisée  
Il existe 2 modules remplaçant des fonctionnalités d'express:  
..* express-session : stocke les données de session sur le serveur, et ne sauvegarde que l'ID de la session dans le cookie du client  
..* cookie-session : stocke les données de session dans le cookie lui-même, sérialise la session entière sur le cookie. À utiliser uniquement avec des données de session peu nombreuses.  

* Assurer la sécurisation des dépendances  
