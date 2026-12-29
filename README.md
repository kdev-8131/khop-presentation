[![KHop — Ton métier. Tes règles. Hop, c’est déployé.](images/khop.svg)](https://kelyanholmiere.fr/khop/demo/)

# KHop · Héberge tes sites sur ton propre serveur

KHop réunit un serveur web écrit en Rust et un tableau de bord pour Linux. Tu peux y publier un site, faire valider une modification par ton client et revenir à la version précédente depuis ton téléphone. L’interface est disponible en français et en anglais.

**[Essayer la démo sans compte →](https://kelyanholmiere.fr/khop/demo/)** · [Visite guidée](VISITE.md) · [Architecture et performances](TECHNIQUE.md) · [Fiche PDF](https://kelyanholmiere.fr/khop/KHop-presentation.pdf)

## Ta cliente change ses horaires pour les fêtes

La boulangerie Morel te demande de modifier sa page d’accueil. Tu déposes ton dossier dans KHop. Les visiteurs voient toujours la **version 11**. Ta cliente reçoit un lien pour vérifier la **version 12** sans avoir accès à ton serveur.

[![Dans la démo, la version 11 est en ligne et la version 12 est prête à être relue. Ouvrir la boulangerie Morel.](images/demo-accord.png)](https://kelyanholmiere.fr/khop/demo/#/sites/boulangerie-morel.example)

**Et si tu modifies la page après l’avoir envoyée ?** Un lien de préproduction suit tes corrections. Une demande d’accord reste attachée à la version présentée. Tu sais donc exactement ce que ta cliente a relu.

[Essaie de publier, de bloquer un secret et de revenir en arrière →](VISITE.md)

## Ce que tu peux gérer avec KHop

| Ton besoin | Ce que tu peux faire |
| --- | --- |
| Publier un site | Dépose un dossier ou un ZIP. KHop envoie uniquement les fichiers manquants et conserve les versions précédentes. |
| Travailler en agence | Regroupe les sites de tes clients et choisis qui peut consulter, publier ou administrer chacun d’eux. |
| Héberger une application | Fais tourner une application isolée ou dirige les requêtes vers un service existant. Consulte ses journaux et ses données SQLite. |
| Gérer plusieurs serveurs | Choisis les machines qui reçoivent une version. Repère celle qui a pris du retard et relance sa copie. |
| Réagir à un incident | Reçois une alerte par e-mail, vérifie le journal des actions et restaure le code ou les données selon le problème. |
| Automatiser les publications | Utilise le terminal ou l’API HTTP avec un jeton limité aux sites concernés. |

[Découvrir le tableau de bord](https://kelyanholmiere.fr/khop/docs/dashboard.html) · [Explorer les sauvegardes](https://kelyanholmiere.fr/khop/demo/#/sauvegardes) · [Consulter le journal](https://kelyanholmiere.fr/khop/demo/#/journal)

## Où en est le projet ?

**Disponible dans KHop** — Hébergement HTTPS, versions, préproduction, applications, gestion des accès, coffre chiffré, sauvegardes, alertes et copie entre serveurs. [Voir les conditions et les limites techniques](TECHNIQUE.md).

**En développement** — Le compteur de visites existe sous forme de composant Rust. Son intégration au tableau de bord reste à faire. KHop Business explore les règles métier sur des exemples de [stock en boulangerie](https://kelyanholmiere.fr/khop/developpeurs/boulangerie.html), de réservation au salon et de devis en imprimerie.

**Envisagé** — Répartition automatique du trafic, prise en charge de PostgreSQL et MySQL, espace client dédié, rapports périodiques et transfert direct entre installations. Aucune date de sortie annoncée.

---

KHop est un projet propriétaire en développement. La démo publique simule les opérations dans ton navigateur. Ce dépôt présente le projet. Le code source et l’installation publique restent privés.

[Site officiel](https://kelyanholmiere.fr/khop/) · [Espace développeurs](https://kelyanholmiere.fr/khop/developpeurs/) · [Contact](mailto:admin@kelyanholmiere.fr) · [Mentions légales](https://kelyanholmiere.fr/khop/mentions-legales.html)
