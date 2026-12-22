# TP 20 — Enrichir la réponse Voiture avec RestTemplate

Le service Voiture lit la voiture dans MariaDB. Pour obtenir son client, il appelle le service Client avec `RestTemplate` en passant par Gateway. Eureka fournit à Gateway les instances à joindre.

## Installer les services dans l’ordre

Avec Java 17 et une instance MariaDB sur le port 3306, utiliser les bases `clientservicedb` et `carservicedb`. Connector/J peut créer les bases si le compte en a le droit. Hibernate gère les tables. Avant de lancer les deux modules qui accèdent à la base, définir `DB_USER` et `DB_PASSWORD` dans leur environnement.

```bash
read -rp 'Compte MariaDB : ' DB_USER
read -rsp 'Mot de passe MariaDB : ' DB_PASSWORD
export DB_USER DB_PASSWORD
```

Depuis chaque module, lancer `./mvnw spring-boot:run`. Démarrer `eureka-server` (8761), `client-service` (8081), `gateway` (8888), puis `car-service` (8082).

## Préparer un client et une voiture d’essai

Sur des bases vides, créer un client avec `POST /api/client`. Reprendre l’identifiant reçu pour le champ `client_id` dans `carservicedb`. L’exemple SQL emploie 1 pour le client et suppose que l’identifiant de voiture 1 est libre.

```bash
curl -i http://localhost:8081/api/client \
  -H 'Content-Type: application/json' \
  -d '{"nom":"Amine SAFI","age":23}'
```

```sql
INSERT INTO car (id, brand, model, matricule, client_id)
VALUES (1, 'Ford', '2022', '12 A 2345', 1);
```

## Lire les captures dans l’ordre du démarrage

Le registre est vide lorsque seul Eureka est lancé. [Tableau de bord Eureka](http://localhost:8761/)

![Eureka avant l’enregistrement de services](Screenshot_20261116_092131_eureka-vide.png)

Les lignes de la liste Client confirment le passage de la requête par Gateway. [Liste des clients](http://localhost:8888/SERVICE-CLIENT/api/client)

![Liste Client accessible via Gateway](Screenshot_20261116_092220_gateway-clients.png)

Une fois la pile lancée, Gateway, `SERVICE-CAR` et `SERVICE-CLIENT` apparaissent avec le statut **UP**.

![Services disponibles dans le registre](Screenshot_20261116_092250_eureka-services.png)

La liste Voiture inclut le client associé. À ce stade, le service Client renvoie `nom`, tandis que le modèle de Voiture attend `name`. L’objet imbriqué affiche donc `"name": null`, avec l’identifiant et l’âge renseignés. [Liste des voitures](http://localhost:8888/SERVICE-CAR/api/car)

![Voitures enrichies dans la réponse de la passerelle](Screenshot_20261116_092251_gateway-voitures.png)

Un appel direct permet de retrouver la voiture 1 sans utiliser la route de Gateway. [Voiture 1](http://localhost:8082/api/car/1)

![Résultat direct de la requête sur la voiture](Screenshot_20261116_092251_voiture-1.png)
