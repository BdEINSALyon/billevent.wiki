## Fonctionnement de l'API
[WIP] on envoie l'id de la transaction à effectuer à /pay/{id}, l'api récupère le montant à faire payer depuis la DB et ça gère tout tout seul.

Après le paiement, le client est redirigé vers /pay/{id}/check/ pour que l'api vérifie la transaction auprès de mercanet.

**LE MONTANT EST EN CENTIMES**
## Petites astuces :100: 
 * le service Ultrahook permet de forwarder les requêtes POST vers un ordi dans le réseau local (il faut peut-être changer le DNS). il faut installer ``ruby``, ``gem`` et mettre sa clé d'API dans un fichier
 * Pour désactiver la vérification CSRF dans une fonction, faire ``from django.views.decorators.csrf import csrf_exempt`` puis ``@csrf_exempt`` avant la fonction
### L'objet Transaction

##### Les Attributs

| ID | Amount | State | Client | Cart | (Payment Mean) | Date | 
|----|--------|-------|--------|------|----------------|------|
| PK | int | INT | FK | FK | FK | Timestamp |


L'ID est l'ID unique de transaction, il est le même que celui qu'on envoie à la BNP.

Client représente le payeur (C PAS FRANCAIS).

Cart représente le panier du client

La date est celle de la création de la commande

Le STATE peut prendre 4 valeurs:
* 0->INITIATED: Si la transaction a été crée
* 1->WAITING: Si l'utilisateur a été redirigé vers MercaNet
* 2->PAID: Si la transaction a été payée
* 3->CANCELED: Si la transaction a été annulée

##### Les méthodes

initPayment -> Permet d'initialiser un paiement
getState -> Permet de récupérer l'état du paiement


A chaque transaction validée, on recalcule l'état payé ou non de la commande associée

### Documentation

https://documentation.mercanet.bnpparibas.net/index.php/Accueil
https://documentation.mercanet.bnpparibas.net/index.php/Interface_JSON
https://docs.python.org/2/library/json.html
http://www.django-rest-framework.org/api-guide/requests/
#### Identification des transaction
* mode TransactionReference qui est une référence unique pour toute la vie de la transaction (mode par défaut)
* mode TransactionId qui est un identifiant unique sur la journée (mode d’identification historique sur Mercanet), et il faut stocker l'ID et la date pour accéder aux opérations de caisse
#### Champs optionnels
il faut rajouter dans les requêtes tous les champs possibles (nom du client etc.... pour simplifier la gestion de la comptabilité depuis les reports MercaNET)

