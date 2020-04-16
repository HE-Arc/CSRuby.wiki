Wiki du projet CSRuby (2020 - 2021) réalisé par Artan Sadiku, Nicolas Praz et Nicolas Minnig

Lien vers le site déployé : https://csruby.srvz-webapp.he-arc.ch/

# Table of content
*  [Cahier des charges](Cahier_des_charges)
*  [Maquette](Maquette)
*  [Conception](Conception)
*  [Descriptif détaillé](descriptif_detaille)
*  [Presentation](https://github.com/HE-Arc/CSRuby/wiki/presentation/presentation_CSRuby.pdf)
*  [Documentation de l'API](Documentation_de_API)

# Dépendances
Langages: Python, HTML5, CSS 3, et JavaScript.

Configuration du serveur local :
* Laragon version 4.0.16 (utilisé pour MySQL)
* virtualenv version 16.7.9
* virtualenvwrapper-win version 1.2.5
* Python version 3.8.1
* MySQL version 5.7.24

Environnement de développement
* Atom version 1.44.0

Outil(s)
* HeidiSQL version 10.2.0
* Mailtrap
    * Email: csruby.hearc@gmail.com
    * Mot de passe: csruby2020

Toolkit(s)
* Fontawesome version 5.13.0
* Django REST Framework version 3.11.0
* Bootstrap version 4.4.x

Framework
* Django version 3.0.3
* React.js version 16.12.0

Bilbiothèque(s)
* Chart.js version 2.9.3

# Problème connues
## Version déployé (production)
* Il y a un problème avec l'authentification sur la version déployée du site. Lorsqu'on est connecté et on rafraîchit la page, la vérification du token d'authentification ne se fait plus correctement et renvoie une erreur. En local ce problème n'est pas présent.