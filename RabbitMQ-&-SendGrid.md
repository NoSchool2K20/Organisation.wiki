# RabbitMQ

## Schéma de principe
![schéma](https://zupimages.net/up/20/10/68n0.png)

## Implémentation
* Pour le premier sprint, aucun acquittement du traitement du message n'est produit par le destinataire a l’émetteur du message. On échangera sur l’implémentation future (ou pas) au prochain point inter intervenants.

L'utilisation du connecteur rabbitMq [bs-amqp](https://github.com/amsross/bs-amqp-connection-manager/tree/master/examples) est privilégié pour l"émission et la réception de messages.

## Particularités Producteur
* Le **producteur** doit historiser de son coté le fait que le message ait été posté et dans cas contraire pouvoir le ré-émettre

Les projets émetteurs utiliseront le routing de message: [routing js](https://www.rabbitmq.com/tutorials/tutorial-four-javascript.html)

## Particularités Consumer

Coté channel réception, il est attendu un ack pour indiquer la bonne intégration d'un message, dans le cas contraire le message restera dans la file et sera représenté par rabbitMQ au(x) consommateur(s) de la file **(auto_ack=True interdit)**
[Consumer Acknowledgement](https://www.rabbitmq.com/confirms.html)

## Format des messages rabbit d'emission d'emails
Le service Echanges attend un format precis pour les emissions d'emails, veillez a produire un json comme suit:  

```javascript
{
    "personalizations": 
    [        
        {
            "to": 
            [                
                {
                    "email": "john.doe@noschool2k20.fr",
                    "name": "John Doe"
                }
            ],
            "subject": "Your subscription to the lesson"
        }
    ],
    "from": 
    {
        "email": "admin@noschool2k20.fr",
        "name": "NoReply NoSchool 2K20"
    },
    "content": 
    [        
        {
            "type": "text/plain",
            "value": "mail content..."
        }
    ]
}
```

Ce schéma est issue du schéma complexe requis pour utiliser l'api SendGrid.
La documentation SendGrid est disponible [ici](https://sendgrid.com/docs/API_Reference/Web_API_v3/Mail/index.html)

## Identifiants RabbitMQ & SendGrid

Les identifiants RabbitMQ sont disponibles sur le channel Annonce du discord dans les messages épinglés.

Les identifiants Sendgrid sont disponibles sur le channel Equipe5 du discord dans les messages épinglés.

En cas de besoin, Merci de contacter Alexis ou Mathieu. 