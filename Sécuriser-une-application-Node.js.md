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