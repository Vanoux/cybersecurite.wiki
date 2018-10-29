### Bien utiliser le HTTPS

***
* Il ne suffit pas d'activer le HTTPS, il faut correctement le paramétrer. Chaque année, de nouvelles faiblesses sont découvertes dans le protocole TLS sur lequel se base le HTTPS afin de chiffrer les échanges de données.
* Il est recommandé de n'utiliser que les versions les plus récentes du protocole TLS : TLS v1.1 et TLS v1.2.
### Utiliser des cypher suites
*Au niveau des recommandations, Mozilla fournit sur son wiki une page pour déterminer la cipher suite la plus adaptée en fonction des contraintes de compatibilité de l'environnement étudié. Trois configurations-type sont ainsi disponibles : "Old", "Intermediate" et "Modern".
### Utiliser les certificats
* Il est donc recommandé de faire appel à des autorités de certifications reconnues et réactives par rapport aux normes de sécurité.Nous recommandons Let's Encrypt ou StartSSL, qui ont l'avantage d'être gratuites.
### Les clés (publiques)
* Il est aujourd'hui recommandé d'utiliser des clés d'une taille minimale de 2048 bits, voire de 4096 bits lorsque cela est possible.
* Il est recommandé de désactiver la renégociation initiée par les clients, et d'activer le mode de renégociation sécurisée du serveur.
* Il est recommandé de désactiver la compression sur le protocole SSL/TLS afin d'éviter l'attaque CRIME.