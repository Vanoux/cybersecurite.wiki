### Meilleures pratiques en production : Sécurité  
***
#### 1. Ne pas utiliser de versions obsolètes ou vulnérables d’Express  
Version 2.x et 3.x plus prises en charge => plus aucune correction de bug/failles/performance

#### 2. Utiliser TLS  
TLS (Transport Layer Security) est une évolution de SSL (Secure Socket Layer). 
Utilisation de Nginx.  
Outils: Let's Encrypt: autorité de certification gratuite, automatisée et ouverte => délivre gratuitement un certificat TLS  

#### 3. Utiliser Helmet  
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
#### 4. Utilisez les cookies de manière sécurisée  
Il existe 2 modules remplaçant des fonctionnalités d'express:  
1.. express-session : stocke les données de session sur le serveur, et ne sauvegarde que l'ID de la session dans le cookie du client  
2.. cookie-session : stocke les données de session dans le cookie lui-même, sérialise la session entière sur le cookie. À utiliser uniquement avec des données de session peu nombreuses.  

#### 5. Assurer la sécurisation des dépendances  
npm est un outil de gestion des dépendances. Mais les packages sont susceptibles de contenir des vulnérabilités critiques qui risquent d’affecter l'application entière.

Les outils suivants permettent garantir la sécurité des packages tiers : nsp et requireSafe.  
`nsp` est un outil en ligne de commande qui vérifie dans la base de données des vulnérabilités Node Security Project si votre application utilise des packages qui présentent des vulnérabilités connues. Installez-le comme suit :

