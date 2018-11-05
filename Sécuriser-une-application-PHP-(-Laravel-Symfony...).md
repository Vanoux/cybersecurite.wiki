## Limiter la racine web à un index.php
* Diriger notre serveur web vers un répertoire contenant un index.php qui constituera le point d'entrée **unique** de l'ensemble du site.
* Aucuns fichiers de configuration ne doit être placé dans la racine web, car le serveur peut les diffuser publiquement. ( comme le fichier .env par exemple)
* Seul les fichiers statiques devraient figurer dans la racine web (Javascript / Css / Images).

## Désactiver les rapports d'erreurs 
* display_error permet d'afficher La journalisation des erreurs qui se produisent pour repérer les points qui posent problème dans votre application. Mais ces erreurs peuvent laisser échapper des informations importantes (notamment des informations secrètes et des requêtes SQL).
* Il est important de désactiver display_error en production pour se protéger efficacement contre ce genre de problèmes. Il faudra configurer votre serveur différemment entre la version de développement et celle pour la production.

**Mode développement** : Configurez les paramètres suivants dans votre fichier php.ini pour afficher les erreurs en mode développement.
```
display_errors = On
display_startup_errors = On
error_reporting = -1
log_errors = On
```
**Mode Production** : Configurez votre fichier php.ini de cette façon pour cacher l’affichage d’erreurs dans votre environnement de production.
```
display_errors = Off
display_startup_errors = Off
error_reporting = E_ALL
log_errors = On
```
Avec cette configuration, les erreurs seront toujours enregistrées dans les journaux d’erreurs de votre serveur web mais ne seront pas affichées à l’utilisateur.


## Filtrer et valider toutes les données
* Quelle que soit l'origine des données, qu’il s’agisse d’un fichier de configuration, de l’environnement serveur, de GET et POST ou autre, il ne faut jamais faire confiance aux entrées extérieures dans votre code PHP. Pour cela il faut absolument prendre soin de **filtrer et valider** ces entrées. 
On peut utiliser les fonctions **filter_var** et **filter_input** pour nettoyer les entrées textuelles et valider les données comme les emails.
1.  [Doc PHP - filter_var](http://php.net/manual/fr/function.filter-var.php) : Filtre une variable avec un filtre spécifique. Retourne les données filtrées, ou FALSE si le filtre échoue. 
```
<?php
$email = "toto@example.com";

if (filter_var($email, FILTER_VALIDATE_EMAIL)) {
  echo("$email est un mail valide");
  } else {
    echo("$email n'est pas un mail valide");
    }
?>
```

2.  [Doc PHP - filter_input](http://www.php.net/manual/fr/function.filter-input.php) : Récupère une variable externe et la filtre
```
<?php
if (filter_input(INPUT_GET, "email", FILTER_VALIDATE_EMAIL)) {
    echo("l'Email est valide");
} else {
    echo("l'Email n'est pas valide");
}
?>
```
_Vérifie si la variable externe 'email' est envoyée à la page PHP, via la méthode 'get', et vérifie également si c'est une adresse email valide._


* Il y a pleins d'autres filtres de “nettoyage”. Ils consistent à supprimer (ou échapper) les caractères illégaux ou considérés comme dangereux. [Doc PHP - Liste des filtres de nettoyages](http://www.php.net/manual/fr/filter.filters.sanitize.php)

* La validation quand à elle, s’assure que les entrées extérieures correspondent à ce que vous attendiez. [Doc PHP - Liste des filtres de validation](http://www.php.net/manual/fr/filter.filters.validate.php).

* Des bibliothèques sont disponibles pour Symfony et Laravel : 
  * Symfony : [Doc Symfony - Validation](https://symfony.com/doc/current/validation.html)
  * Laravel : [Doc Laravel - Validation](https://laravel.com/docs/5.6/validation)


## Échapper un code HTML ou Utiliser un template framework
* Pour échapper du code HTML, il suffit d'utiliser la fonction htmlspecialchars() qui va transformer les chevrons des balises HTML<> en &lt; et &gt; respectivement. Cela provoquera l'affichage de la balise plutôt que son exécution. [Doc PHP - htmlspecialchars()](http://php.net/manual/fr/function.htmlspecialchars.php)
* Pour éviter que des petits malins incorpore du code Javascript malveillant dans des formulaires ou pages contrôlées par l'utilisateur (exploitant la faille XSS pour cross-site scripting) on peut aussi utiliser une solution de template personnalisée comme par exemple Twig. Twig utilise sa propre syntaxe de modèle qui sert de défense contre les injections de code dans du HTML en échappant (escape) toutes les données dynamiques incluses dans le code HTML. [Doc officielle Twig](https://twig.symfony.com/)

## Utiliser password_hash 
* Il est important que vous utilisiez correctement les fonctions de hachage avant de les stocker. Le hachage de mots de passe est une opération irréversible produisant une chaîne de caractères de longueur fixe. 
* La meilleure façon de stocker et hacher les mots de passe, est d'utiliser la fonction php password_hash qui utilise BCrypt, un algorithme très robuste.
```
<?php

$hash = password_hash('iamapassword', PASSWORD_DEFAULT);
if (password_verify('iamapassword', $hash)) {
    echo "The hash matches!\n";
}
?>
```
* On utilisera password_verify dans la fonction qui servira lorsque l'utilisateur se connectera.
* Plus d'info : [Doc PHP - password_hash](http://us2.php.net/manual/fr/function.password-hash.php)


## Crypter toutes les communications
* Lors de la communication avec d'autres services ou mécanismes de stockages, il est important de toujours utiliser des connexions chiffrées.
* Avec un logiciel de transfert de données comme Curl (qui est une librairie permettant de faire des requêtes URL aux client tout cela en ligne de commande) notamment, il faut toujours utiliser les https URL des API pour vérifier que les données en transit sont cryptées.
* Let's Encrypt est une autorité de certification, qui vous permettra d’obtenir un certificat pour le domaine de votre site Web et activer l'HTTPS. [Site officiel Let's Encrypt](https://letsencrypt.org/fr/)


## Utiliser des requêtes paramétrées
* Pour éviter les attaques par injection SQL, ne jamais concaténer ou interpoler des chaînes SQL avec des données externes. https://github.com/Vanoux/cybersecurite/wiki/S%C3%A9curiser-une-base-de-donn%C3%A9es
* On utilisera plutôt des requêtes paramétrées et des instructions préparées, dans le but de figer une requête afin de la réutiliser plus tard dans ton code. La requête est ainsi compilée et analysée une seule fois par la bdd. Les requêtes paramétrées permettent donc d'optimiser les requêtes redondantes et surtout d'éviter les injections SQL. : [PHP doc - Requêtes préparées](https://secure.php.net/manual/fr/mysqli.quickstart.prepared-statements.php)
```
$req = $db->prepare("SELECT nom, prenom FROM table WHERE id = :id AND nom = :nom");
$req->execute(array(
   "id" => $ton_id,
   "nom" => $un_nom_cible
));
```
_En supposant que la variable $db contienne l'objet PDO qui permet de se connecter à la BDD._


## Définir open_basedir
* La directive open_basedir limite les fichiers accessibles par PHP à l'arborescence de répertoires spécifiée, y compris le fichier lui-même. Cette directive n'est PAS affectée par l'activation ou la désactivation du mode sans échec. 
* Plus d'info : [Doc PHP - open_basedir](https://secure.php.net/manual/en/ini.core.php#ini.open-basedir)


