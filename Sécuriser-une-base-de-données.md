## Checklist

- Utiliser l'encryption pour les données concernant les utilisateurs (mots de passe, email, informations personnelles), ainsi que pour les données sensibles telles que les tokens, les adresses email et les informations liés à des paiements ou transactions.

- Toujours avoir un lieu de stockage suplémentaire (en cas de vol, fuite ou corruption des donnés) pour les données et crypter celles-ci.

- Attribuer les privilèges minimaux aux utilisateurs pour intéragir avec la base de données.

- Utiliser des mots de passe différents et sécurisés.

- Changer le nom d'utilisateur root.

```
use mysql;
update user set user='<Your new username>' where user='root';
flush privileges;
```

- Se prémunir des injections SQL en utilisant uniquement des requêtes préparés. Utiliser un framework ou un ORM peut aider mais ne protège pas systèmatiquement.

- Echaper tout charactères spéciaux dans les formulaires et nettoyer son code.

- Utiliser le port 55555 pour l'accès SSH au serveur au lieu de 22 pour disuader des attaques de force brute.

- Toujours mettre à jour le logiciel de base de données.
