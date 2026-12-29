[KHop](README.md) / Visite guidée

# Trois essais sur le site de la boulangerie Morel

[Ouvre la démo](https://kelyanholmiere.fr/khop/demo/) et sélectionne **boulangerie-morel.example** dans la liste des sites. Sur mobile, fais défiler la fiche pour retrouver les versions précédentes.

La démo utilise des données fictives. Tu peux te tromper sans toucher à un vrai site. Utilise les dossiers proposés et garde tes fichiers personnels sur ton appareil.

[![Accueil de la démo avec les trois sites. Ouvrir la fiche de la boulangerie.](images/demo-sites.png)](https://kelyanholmiere.fr/khop/demo/#/sites/boulangerie-morel.example)

## 1. Faire relire une page avant de la publier

1. Vérifie que la version 11 est en ligne.
2. Choisis **Déposer un dossier d’exemple**, puis **Envoyer en préproduction**.
3. Attends que la version 12 indique **Prête**. Regarde quelle version est encore en ligne.

![La version 12 est prête en préproduction. La version 11 reste publique.](images/demo-accord.png)

Trois actions répondent à trois besoins différents.

- **Créer un lien** pour montrer tes corrections au fil des envois.
- **Demander un accord** pour faire valider cette version précise.
- **Passer en production** pour rendre la nouvelle page publique dans la simulation.

## 2. Repérer une clé oubliée dans le code

Recharge la fiche pour repartir de la version 11. Choisis **Le même, avec un secret oublié**, puis **Mettre en ligne**.

![Mise en ligne bloquée à cause d’une clé Stripe fictive dans paiement.js, ligne 2.](images/demo-secret.png)

KHop indique où chercher dans `paiement.js`, à la ligne 2. La version 11 reste en ligne. Pour reprendre, clique sur **Choisir le dossier corrigé**. Pour arrêter, clique sur **Abandonner**.

Dans un vrai projet, si une clé a été exposée, révoque-la auprès du fournisseur. Retire-la du code public et configure sa remplaçante côté serveur. Un contrôle automatique peut manquer certains secrets.

## 3. Remettre une ancienne version en ligne

Recharge la fiche. Dans l’historique, retrouve **v10 · Bûches de Noël** et clique sur **Remettre en ligne**. Le haut de la fiche doit indiquer **En ligne, version 10**.

![La version 10 est redevenue publique et la version 11 reste dans l’historique.](images/demo-retour.png)

Tu peux refaire la même opération avec la version 11. Le retour change les fichiers servis. Les commandes de la boutique restent dans sa base de données. Pour récupérer des données effacées, consulte le [guide des sauvegardes](https://kelyanholmiere.fr/khop/docs/sauvegardes.html).

---

[Recommencer avec la boulangerie](https://kelyanholmiere.fr/khop/demo/#/sites/boulangerie-morel.example) · [Comprendre le fonctionnement de KHop](TECHNIQUE.md) · [Retour à l’accueil](README.md)
