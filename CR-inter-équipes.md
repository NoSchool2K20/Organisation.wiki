# CR point inter équipes

## 3/03/2020

Bonjour,

CR de la réunion de synchronisation entre les équipes techniques.

Les équipes ont exprimé le souhait de pouvoir collaborer sur l'implementation technique de certaiens technologies
Des channels Slack techniques ont été crées pour que les intervenants puisse y partager leurs expériences.

----

### Objectif : 10/03
* Equipe 1 : Présenter Route HelloWorld
* Equipe 2 : Mise de fond.
* Equipe 3 : Connexion Bdd Irmin.
* Equipe 4 : Connexion bdd Postgres + Lib ocaml.
* Equipe 5 : Push Conf Rabbit / Espace Slack / Consommation du file Hello World.

----

## 31/03/2020

Groupe 1 (présent : Valentin) :

* Mise en place de controlleur
* Interaction bdd via code (mysql)

----
Groupe 2 (présent: Léa):

* Affichage du site 
* Template ok avec tout le monde 
* ATTENTION: En attente de livraison des autres groupes

----
Groupe 3 (présent : Elise): 

* Partie front : Design correct , exploiter les animations
* Partie back: ça avance 
* bouton rafraichir plutôt que mise à jour directe

----
Groupe 4 (Absent en ce jour):

* Concernant le front, il avance
* le back, nous avons commencer à adapter le git du professeur pour qu'il corrèle à notre modèle de données. 
* La partie RabbitMQ est assez flou, nous ne savons pas ce que l'équipe qui s'en occupe nous fournira afin de gérer les assignment request (pour passer d'un rôle à un autre)

----
Groupe 5 (présent : Alexis, Anass):

* Envoie de mail via bs-axio/sendgrid OK
* Heroku start

----

## 7/04/2020

Groupe 1 - Présent: Axel Valentin Adrien 
* Reprise du projet du prof
* Fin de la gestion de cours et module des parcours de formation
* Lien du serve AWS dans le README

Objectifs : 

* Attente de retour de bugs
* voir RabbitMQ
---
Groupe 2 - Présent: Léa Aymerick

* Utilisation de l'api equipe 1 OK
* Attention : Composant forum et action en attente

Objectifs : 

* Réussir à parser du json pour tout affichier (voir code du prof)
* Faire fonctionner entièrement l'API du groupe 1
---
Groupe 3 - Présent: Elsa
*  Avancé au niveau du front.
*  En attente de la partie Back

Objectifs : 

*  livrer un composant à intégrer (même si toute les fonctionnalités ne sont pas encore OK)
----
Groupe 4 - Présent: Christopher Thomas
* Arthur : composant pour le groupe 2
* Christopher et Thomas : reprise du code du prof
* Nicolas : hébergement 

Objectifs : 
* crypter le mdp/ générer le token au front 
----
Groupe 5 - Présent: Alexis 
* Principalement rapport/ tenu de réunion
* attention si vous voulez tester l'envoi de mail évitez les outlooks.
Lien de la librairie qu'on utilise avec exemples : https://github.com/amsross/bs-amqp-connection-manager/tree/master/examples
----

## 14/04/2020

Groupe 1 - Présent: Axel Valentin Adrien 
* Retour du groupe 1 : Path sur recuperation de titres 
* Pas de retour de bug
* RabbitMQ commencé

* Objectifs : commencer le rapport + test non régression
----

Groupe 2 - Présent: Léa Aymerick
* Affichage avancé , json parsé 
* attente de la route de grp 1
* Objectifs : Intégration des autres projets
---
Groupe 3 - Présent: Timothey Lucas
* back : bien avancé -> partie API ok  (likes , insert/modif) 
* modification à faire sur les likes

* Objectifs : Voir pour règler le soucis sur le format dates
----
Groupe 4 - Présent: Christopher Thomas
* cryptage mdp / générer token jwt ok
* route de validation token ok 

* Objectifs: RabbitMQ
----
Groupe 5 - Présent: Alexis Edouard Anass
* tenu de réunion

Objectifs : 

* Anass -> codez d'iteration fichier subscribers
* Reste -> Documentations

----

## 21/04/2020

Groupe 1 - Présent: Valentin Adrien Axel
* Intégration continue avec travis + tests avec collection postman + route pour rechercher des cours ok
* RabbitMQ -> Notification OK sur la queue

* Blocage : Pas de route sur laquelle on peut taper (Attente du groupe 4)

* Objectifs : Deployer avec travis
* Notification complète
---
Groupe 2 - Présent: Léa Axelle

* Utilisation de la route + amélioration affichage
* Attente formulaire connexion + forum 

* Objectifs : Intégration forum groupe 3 / Intégration de la page de connexion/inscription groupe 4

---
Groupe 3 - Présent: Timothey Lucas Elise

* Problème de la semaine dernière OK. 
* Commencer le deployement sans travis 
* front : design pret

* Objectifs:  Brancher back front / deployement
----
Groupe 4 - Présent: Christopher Thomas Nicolas Arthur

* Composant ok connexion / inscription 
* Message rabbitOK
* Deployer leurs services sur clever

* Objectifs: Gestion de la clé sur clever
* travis

----
Groupe 5 - Présent: Alexis Anass

* Travail sur le CSV
* Reunion

* Objectifs :  Review de code / intégration 
* Objets des différents email à donner

----

## 28/04/2020

Groupe 1 - Présent: Adrien Axel Valentin
* Deploiement continue de travis -> suspendu
*gitlab CI CD
* rabbitmq 2eme queue bientot ok
* mise en place de l'authent

* Blocage : travis

* Objectifs : authentification sur toute les routes et finir rabbitmq
---
Groupe 2 - Présent: Axelle Lea
* Inclure le module connect/authent

* Blocage :
* décodage token en b64 -> voir avec valentin 

* Objectifs : deploiement / test / intégration grp 3
---
Groupe 3 - Présent: Elise / Elsa / Lucas / Tim 

* front: nickel
* back : ok 

* Blocage : jsx2 -> jsx3 // travis

* Objectifs:  jsx3 + deploi + doc + verif token jwt
----
Groupe 4 - Présent: Christopher Thomas 
* composant ok 
* route elevation ok 
* format de payload 
* Blocage : CI / CD

* Objectifs : gestion des erreurs dans l'api
----
Groupe 5 - Présent: Alexis

* Blocage : Travis

* Objectifs : Travis et rapport
----

## 05/05/2020

* Groupe 1 - Présent: Adrien Axel Valentin
* Tout est fini , il reste la recette et le rapport.

* Objectifs : recette et rapport
---
Groupe 2 - Présent: Axelle Lea Aymerick
* Intégration avec le groupe 3 en cours 

* Blocage : Problème sur le token -> n'arrive pas à décoder
* Objectifs : Résoudre le problème du token + intégration partie équipe 3
---
Groupe 3 - Présent: Elise Tim lukas
* front : From scratch en jsx3.
* back : Problème au niveau intégration avec travis -> circle ci avec deploy clever cloud. test back ok.

* Objectifs: Mettre en place le refresh.
----
Groupe 4 - Présent: Christopher Thomas Nicolas Arthur
* code en prod ok.

* Objectifs : rajouter des users avec chaque roles + circle ci ou travis.
----
Groupe 5 - Présent: Alexis
* Tenu de réunion et rapport
* Objectifs :
* Code: Générer le CSV a la reception des messages
* Code: consommer le csv mensuel pour envoyer des mails (construction du json a partir du CSV)
* deploy: passer des parametres au code: apikey sendgrid
* deploy: CI travis
* Rapport à finir.
----