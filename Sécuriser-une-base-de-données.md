## Checklist

- Utiliser l'encryption pour les données concernant les utilisateurs (mots de passe, email, informations personnelles), ainsi que pour les données sensibles telles que les tokens, les adresses email et les informations liés à des paiements ou transactions.

- Toujours avoir des backups sur un lieu de stockage suplémentaire (en cas de vol, fuite ou corruption des donnés) pour les données et crypter celles-ci. Faire des sauvegardes régulières de la base de données.

- Attribuer les privilèges minimaux aux utilisateurs pour intéragir avec la base de données.

- Utiliser des mots de passe différents et sécurisés.

- Changer le nom d'utilisateur root.

```
use mysql;
update user set user='<Your new username>' where user='root';
flush privileges;
```

- Se prémunir des injections SQL en utilisant uniquement des requêtes préparés. Utiliser un framework ou un ORM peut aider mais ne protège pas systèmatiquement.

- Echapper tout charactères spéciaux dans les formulaires et nettoyer son code.

- Utiliser le port 55555 pour l'accès SSH au serveur au lieu de 22 pour disuader des attaques de force brute.

- Toujours mettre à jour le logiciel de base de données.

## Failles de sécurité : 

- Données de connexion trop faibles.
- Attaques DDoS. 
- Surcharge du buffer (Quand un programme essaye de mettre plus de données dans le buffer qu'il peut en contenir)
- Un mauvais déployement de la base de données.
- Une base de données non à jour et non protégée.
- Les fuites de données.
- Backup de base de données volés.
- Abuser des fonctionnalités.
- Un manque de hiérarchie dans les utilisateurs et leurs droits.
- Ne pas ségmenter la base de données en fonction des droits d'utilisateurs.
- Les injections SQL, NoSQL.
- Stocker les clés d'accès à la base de données sur des disques accessibles ou en ligne (e.g : [Trello](https://medium.freecodecamp.org/discovering-the-hidden-mine-of-credentials-and-sensitive-information-8e5ccfef2724)).

## Methodes pour sécuriser la base de données 

- Controller qui y a accès.
- Auditer régulièrement sa base de données.
- S'asurer d'avoir une bonne authentification.
- Encrypter les données et les backups.
- Faire des backups régulièrs.

[Confidentiality, Integrity & Availability](https://developer.mozilla.org/en-US/docs/Web/Security/Information_Security_Basics/Confidentiality,_Integrity,_and_Availability)