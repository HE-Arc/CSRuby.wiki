# Spécifications détaillées
## Fonctionnalités de base
* Compte utilisateur
    * authentification
        * email
        * mot de passe
        * vérification de l'email
    * profil
        * public
        * username
        * lien vers profil steam (optionnel)
            * partie fixe de l'url non modifiable
                * https://steamcommunity.com/profiles/<SteamID>
            * partie modifiable: SteamID
    * items qui l'intéressent
        * date de création
        * item (nom + image + rareté)
    * items qu'il vend
        * date de création
        * item (nom + image + rareté)
    * items favoris
        * item (nom + image + rareté)
* Items de CS:GO
    * item
        * nom
        * rareté
        * image
        * prix de vente le plus bas
        * prix de vente moyen
        * prix de vente le plus haut
    * page de l'item
        * graphe de l'évolution du prix
        * utilisateur recherchant l'item
        * utilisateur vendant l'item
* recherche d'items
    * critère de recherche
        * nom
        * rareté
        * tranche de prix
            * slider avec
                * min : item le moins cher
                * max : item le plus cher
    * tri
        * prix ascendant
        * prix descendant

## Fonctionnalités supplémentaires
* Compte utilisateur
    * authentification
        * utilisation de Steam Web API pour connexion avec compte steam
        * utilisation d'[OpenID](https://openid.net/)
* Proposition d'échange
    * création d'un "trade"
        * date de création
        * item(s) à vendre
        * item(s) à recevoir
* Envoi de message privé à un utilisateur
    * chat en ligne
        * envoyer un message (bouton sur le "trade")
* Items de TF2 (Team Fortress 2)
    * items de TF2 (attributs similaires à ceux de CSGO)
    * recherche d'item (même critère que ceux de CSGO)
    * page de l'item (même que ceux de CSGO)
    * récupération de l'inventaire steam des utilisateurs connectés avec OpenID
        * utilisation de Steam Web API