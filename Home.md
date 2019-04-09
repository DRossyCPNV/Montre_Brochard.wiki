# Projet de développement - ECommerce Montre Brochard

## Outils

Afin de développer le site web client, nous avons utilisé:
* le logiciel WampServer (Version 3.1.7)
* le CMS WordPress (Version 5.1.1)
* le plugin WooCommerce (Version 3.5.6)

## Guide d'installation

## Problèmes rencontrés

### Adresse IP bloquée

Dans un premier temps, nous avons essayé d'installer le CMS via une machine virtuelle hébergée chez Bitnami. Cependant nous ne pouvions pas atteindre l'adresse IP donnée par l'hébergeur.

*Solutions explorées :*

1. Nous avons essayé de contacté l'hébergeur, mais celui-ci ne pouvant rien pour nous, nous avons simplement abandonné cette voix.

2. Nous avons installé le CMS directement sur une machine de nos locaux
   * La solution n'est pas optimale car la machine n'étant pas dédiée, quelques latences se font ressentir


### Téléverser une image sur WordPress

Lorsque nous voulions télécharger une image sur le site, afin de l'associer à un produit, nous obtenions l'erreur suivante :

>An error occurred while uploading the image. Please try later.

*Solution :*

Il s'agissait d'une erreur dans la barre d'adresse URL qui contenait un double slash. Afin de résoudre le problème, celui-ci à été retiré.

### Adresse IP de wordpress injoignable depuis une autre machine que l'hôte

### Port d'écoute WampServeur par défaut (80) indisponible