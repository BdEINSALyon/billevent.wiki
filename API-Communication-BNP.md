La dévellopement se fera sur la branche feature/mercanet.

## Fonctionnement de l'API

### L'objet Transaction

##### Les Attributs

Une transaction possède un ID, un montant et un état.

L'ID est l'ID unique de transaction, il est le même que celui qu'on envoie à la BNP.

L'état peut prendre 4 valeurs:
* INITIATED: Si la transaction a été crée
* WAITING: Si l'utilisateur a été redirigé vers MercaNet
* PAID: Si la transaction a été payée
* CANCELED: Si la transaction a été annulée

##### Les méthodes

initPayment -> Permet d'initialiser un paiement
getState -> Permet de récupérer l'état du paiement


A chaque transaction validée, on recalcule l'état payé ou non de la commande associée

### Documentation

https://documentation.mercanet.bnpparibas.net/index.php/Accueil
https://documentation.mercanet.bnpparibas.net/index.php/Interface_JSON
https://docs.python.org/2/library/json.html
#### Identification des transaction
* mode TransactionReference qui est une référence unique pour toute la vie de la transaction (mode par défaut)
* mode TransactionId qui est un identifiant unique sur la journée (mode d’identification historique sur Mercanet), et il faut stocker l'ID et la date pour accéder aux opérations de caisse
#### Champs optionnels
il faut rajouter dans les requêtes tous les champs possibles (nom du client etc.... pour simplifier la gestion de la comptabilité depuis les reports MercaNET)

