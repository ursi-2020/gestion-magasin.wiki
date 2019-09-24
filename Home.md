# Gestion Magasin
## Sprint 1

* En tant que **Magasin**, nous voulons récupérer le référentiel produit chez **Catalogue** en appelant le web service: `catalogueproduit/api/data`.
* Nous voulons persister le référentiel produit dans notre base de donnée.
* Nous voulons pouvoir afficher l'ensemble des données du référentiel produit que nous avons sauvegarder, sur la page de notre application.
* Nous voulons pouvoir mettre à jour le référentiel produit depuis Catalogue.
* Nous voulons pouvoir envoyer le référentiel produit à l'appli Caisse en appelant le web service: `magasin/api/products`.

<br>

* En tant que **Magasin**, nous voulons récupérez le référentiel client chez **CRM** en appelant le web service: `crm/api/data`.
* Nous voulons persister le référentiel client dans notre base de donnée.
* Nous voulons pouvoir afficher l'ensemble des données du référentiel client que nous avons sauvegarder, sur la page de notre application.
* Nous voulons pouvoir mettre à jour le référentiel client depuis Catalogue.
* Nous voulons pouvoir envoyer le référentiel client à l'appli Caisse en appelant le web service: `magasin/api/customers`.

<br>

**Toutes les requêtes seront schedulées tous les jours.**