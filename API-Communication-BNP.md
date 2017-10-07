La dévellopement se fera sur la branche feature/mercanet.

## Fonctionnement de l'API
### L'objet Transaction

Une transaction possède un ID, un montant et un état.

L'ID est l'ID unique de transaction, il est le même que celui qu'on envoie à la BNP.

L'état peut prendre 3 valeurs:
* INITIATED: Si la transaction a été crée
* WAITING: Si l'utilisateur a été redirigé vers MercaNet
* PAID: Si la transaction a été payée
* CANCELED: Si la transaction a été annulée


### Documentation

https://documentation.mercanet.bnpparibas.net/index.php/Accueil

https://docs.python.org/2/library/json.html