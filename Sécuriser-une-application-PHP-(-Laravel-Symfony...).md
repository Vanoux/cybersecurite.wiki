## Limiter la racine web à un index.php
* Diriger notre serveur web vers un répertoire contenant un index.php qui constituera le point d'entrée **unique** de l'ensemble du site.
* Aucuns fichiers de configuration ne doit être placé dans la racine web, car le serveur peut les diffuser publiquement.
* Seul les fichiers statiques devraient figurer dans la racine web (Javascript / Css / Images).

## Désactiver les erreurs d'affichages
* display_error permet d'afficher les erreurs qui se produisent lors de l’exécution avec un php.ini mais ces erreurs peuvent laisser échapper des informations importantes (notamment des informations secrètes et des reques SQL).
* Il est important de désactiver display_error en production.

## Utiliser password_hash 
* La meilleure façon de stocker et hacher les mots de passe, est d'utiliser la fonction php password_hash.
```
<?php

$hash = password_hash('iamapassword', PASSWORD_DEFAULT);
if (password_verify('iamapassword', $hash)) {
    echo "The hash matches!\n";
}
```
* On peut utiliser password_verify dans la fonction qui servira lorsque l'utilisateur se connectera.

## Crypter toutes les communications
* Lors de la communication avec d'autres services ou mécanismes de stockages, il est important de toujours utiliser des connexions chiffrées.
* Avec Curl et Soap, notamment, il faut toujours utiliser les https URL des API pour vérifier que les données en transit sont cryptées.

## Utiliser un template framework
* Pour éviter que des petits malins incorpore du code Javascript malveillant dans des formulaires ou pages contrôlées par l'utilisateur, on utilisera une solution de template personnalisée comme Twig.
* Twig utilise sa propre syntaxe de modèle qui vous évite d'oublier d'échapper aux données de l'utilisateur.