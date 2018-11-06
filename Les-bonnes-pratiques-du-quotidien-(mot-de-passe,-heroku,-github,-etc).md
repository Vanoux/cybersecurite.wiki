### Bien utiliser le HTTPS

***
* Il ne suffit pas d'activer le HTTPS, il faut correctement le paramétrer. Chaque année, de nouvelles faiblesses sont découvertes dans le protocole TLS sur lequel se base le HTTPS afin de chiffrer les échanges de données.
* Il est recommandé de n'utiliser que les versions les plus récentes du protocole TLS : TLS v1.2 et TLS v1.3.
### Utiliser des cypher suites
* Au niveau des recommandations, Mozilla fournit sur son wiki une page pour déterminer la cipher suite la plus adaptée en fonction des contraintes de compatibilité de l'environnement étudié. Trois configurations-type sont ainsi disponibles : "Old", "Intermediate" et "Modern".
### Utiliser les certificats
* Il est donc recommandé de faire appel à des autorités de certifications reconnues et réactives par rapport aux normes de sécurité.Nous recommandons Let's Encrypt ou StartSSL, qui ont l'avantage d'être gratuites.
### Les clés (publiques)
* Il est aujourd'hui recommandé d'utiliser des clés d'une taille minimale de 2048 bits, voire de 4096 bits lorsque cela est possible.
* Il est recommandé de désactiver la renégociation initiée par les clients, et d'activer le mode de renégociation sécurisée du serveur.
* Il est recommandé de désactiver la compression sur le protocole SSL/TLS afin d'éviter l'attaque CRIME.
### Les mots de passe
* Utilisez un mot de passe unique pour chaque service. En particulier, l’utilisation d’un même mot de passe entre sa messagerie professionnelle et sa messagerie personnelle est impérativement à proscrire 
* Choisissez un mot de passe qui n’a pas de lien avec vous (mot de passe composé d’un nom de société, d’une date de naissance, etc.) 
* Ne demandez jamais à un tiers de générer pour vous un mot de passe 
* Modifiez systématiquement et au plus tôt les mots de passe par défaut lorsque les systèmes en contiennent 
* Renouvelez vos mots de passe avec une fréquence raisonnable. Tous les 90 jours est un bon compromis pour les systèmes contenant des données sensibles 
* Ne stockez pas les mots de passe dans un fichier sur un poste informatique particulièrement exposé au risque (exemple : en ligne sur Internet), encore moins sur un papier facilement accessible 
* Ne vous envoyez pas vos propres mots de passe sur votre messagerie personnelle 
* Configurez les logiciels, y compris votre navigateur web, pour qu’ils ne se « souviennent » pas des mots de passe choisis.
* Choisissez des mots de passe d’au moins 12 caractères de types différents (majuscules, minuscules, chiffres, caractères spéciaux).

### Heroku 
* Utiliser les variables d'environnements
* Penser à indiquer le buildpack
* Faire un fichier procfile 
### Naviguer avec un navigateur à jour
* Ce qui est vrai pour un système d’exploitation, l’est également pour les logiciels qui y sont installés. Avant toute utilisation d’un navigateur, quel qu’il soit, il convient de s’assurer le plus tôt possible que celui-ci est à jour. Les navigateurs les plus récents proposent tous une fonctionnalité de mise jour automatique.
### Le paiement en ligne
* Lorsque que vous décidez de faire des achats sur internet, assurez-vous du caractère sérieux du site marchand et qu’il offre toutes les garanties de sécurité lorsque vous allez payer (chiffrement, possibilité de rétractation…). Il convient également d’être prudent sur la nature des données bancaires demandées lors d’un paiement en ligne.
Un site ne doit jamais vous demander de saisir votre code secret associé à votre carte bancaire. Si tel était le cas, signaler immédiatement le site aux points de contact.