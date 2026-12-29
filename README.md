# KHop

**Ton métier. Tes règles. Hop, c’est déployé.**

KHop est une plateforme d’hébergement autonome pour Linux. Un seul programme remplace nginx ou Caddy, et reprend l’essentiel de Coolify, Cloudflare Pages et Supabase.

Depuis un même dashboard, tu publies une version, la fais approuver par un client, gères les accès et retrouves une sauvegarde.

## Site officiel

🌐 **[kelyanholmiere.fr/khop](https://kelyanholmiere.fr/khop)**

![Accueil](images/accueil.png)

---

## Fonctionnalités présentes

### 1. Publier un site et revenir en arrière
- Création de sites avec domaines et alias
- Envoi de dossiers ou d’archives ZIP (navigateur ou terminal)
- Déploiement différentiel : seuls les nouveaux fichiers sont envoyés
- Versions immuables et retour à n’importe quelle version antérieure
- Détection automatique de secrets (mots de passe, clés) avant publication
- Quotas et gestion de l’espace

![Page d'un site](images/site.png)

### 2. Faire valider une version et la livrer
- Préproduction (le public continue de voir l’ancienne version)
- Liens privés pour validation client
- Publication exacte de la version validée
- Export ZIP (site + données + descriptif)

![Préproduction](images/preproduction.png)

### 3. Servir les pages et reprendre nginx
- HTTPS automatique (Let’s Encrypt) + certificats manuels
- HTTP/1.1 et HTTP/2, Brotli et gzip
- Règles par chemin (redirections, reverse proxy, fichiers)
- Relais vers des programmes locaux (WebSocket, streaming)
- Analyse et migration depuis nginx
- Limitation de débit et protection contre l’affluence

### 4. Construire et exploiter une application
- Support Node.js, Next.js, PHP, Laravel, Python et Dockerfile
- Construction isolée avec Podman (sans privilèges, sans réseau pendant le build)
- Conteneurs isolés avec limites de mémoire et de processus
- Variables d’environnement secrètes
- Stockage persistant `/data`
- Journaux et redémarrage automatique

![Application](images/app.png)

### 5. Consulter et modifier les données SQLite
- Découverte automatique des bases dans `/data`
- Consultation, ajout, modification et suppression de lignes
- Accès séparé pour la production et la préproduction

### 6. Donner à chacun les bons accès
- Comptes avec droits par site (Voir, Proposer, Publier, Gérer, Admin)
- Passkeys et codes à six chiffres
- Jetons API limités (par site et par droits)
- Invitations et révocation

![Connexion](images/connexion.png)

### 7. Gérer plusieurs serveurs
- Serveur principal et serveurs secondaires
- Synchronisation des versions avant publication
- Conservation de la dernière version en cas d’indisponibilité
- Chaque machine garde son propre dashboard

### 8. Protéger les données et restaurer
- Coffre chiffré LUKS2
- Sauvegardes chiffrées et dédupliquées (disque, S3, SSH)
- Sauvegarde plus fréquente des données d’application
- Restauration sélective (code ou données)
- Feuille de secours pour remonter un serveur vide

![Sauvegardes](images/sauvegardes.png)

### 9. Surveiller les incidents
- Journal d’administration scellé
- Alertes SMTP (certificats, secrets, sauvegardes, disponibilité…)
- Vérification de la disponibilité des sites
- Journaux des applications

### 10. Installer, mettre à jour et automatiser
- Installation native Linux ou en conteneur
- Mises à jour signées
- Dashboard responsive (ordinateur et mobile)
- Français et anglais
- API HTTP complète (112 opérations) + OpenAPI
- Interface terminal

### 11. Compter les visites
- Compteur optionnel (pages, fichiers, robots)
- Rapports texte et CSV
- Possibilité de ne pas enregistrer les IP

---

## Ce qui est prévu

- Répartition automatique du trafic
- Support PostgreSQL et MySQL
- Espace client dédié
- Transfert direct entre installations KHop
- Statistiques et rapports périodiques
- Ouverture du coffre par clé USB ou autre serveur
- **Moteur métier** (règles compilées, stocks, réservations, transactions, webhooks fiables) — encore au stade de prototype / idée

---

## Pour qui ?

- Développeurs qui veulent garder le contrôle de leur infrastructure
- Agences web qui gèrent plusieurs clients et plusieurs serveurs
- Ceux qui cherchent une alternative moderne et légère à Coolify ou à un stack nginx + scripts

## État du projet

KHop est en développement actif.  
Le cœur (hébergement, HTTPS, versions, préproduction, coffre, applications, dashboard, API) est avancé.  
Certaines fonctionnalités (multi-serveurs en conditions réelles, bases PostgreSQL/MySQL, moteur métier) restent à éprouver ou à développer.

## Liens

- Site : [kelyanholmiere.fr/khop](https://kelyanholmiere.fr/khop)
- Documentation complète : disponible sur le site

---

*Projet privé – Tous droits réservés.*
