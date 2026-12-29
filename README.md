# KHop

**Ton métier. Tes règles. Hop, c’est déployé.**

KHop est une plateforme d’hébergement autonome pour Linux, conçue pour remplacer nginx/Caddy, un outil de déploiement et une partie des fonctionnalités de Coolify, Cloudflare Pages ou Supabase.

## Site officiel

🌐 **[kelyanholmiere.fr/khop](https://kelyanholmiere.fr/khop)**

![Accueil](images/accueil.png)

## Fonctionnalités

### Hébergement et serveur web
- Hébergement de sites statiques en HTTP/2
- Certificats HTTPS automatiques via Let’s Encrypt
- Reverse proxy et relais vers des applications locales
- Redirections et règles par chemin
- Migration depuis nginx

![Page d'un site](images/site.png)

### Déploiement
- Déploiement par empreintes (seuls les nouveaux fichiers sont envoyés)
- Versions immuables et retour à une version antérieure
- Préproduction avec liens privés pour validation client
- Export ZIP
- Recherche automatique de mots de passe, clés ou secrets avant publication

![Préproduction](images/preproduction.png)

### Sécurité
- Coffre chiffré sur disque (LUKS2), ouvert par une clé
- Sauvegardes chiffrées et dédupliquées (disque, S3 ou SSH)
- Comptes, passkeys, codes à six chiffres
- Jetons API avec droits configurables par site
- Journal d’administration scellé
- Alertes SMTP
- Surveillance des certificats, des sauvegardes et de la disponibilité

![Sauvegardes](images/sauvegardes.png)

### Applications
- Construction et exécution d’applications dans des conteneurs Podman isolés
- Support Node.js, Next.js, PHP, Laravel, Python et Dockerfile
- Stockage persistant `/data`
- Limites de mémoire et de processus
- Surveillance et redémarrage automatique
- Consultation et modification de bases SQLite depuis le dashboard ou l’API

![Application](images/app.png)

### Interface et API
- Dashboard web multilingue (français / anglais)
- API HTTP complète
- Interface terminal
- OpenAPI

![Connexion](images/connexion.png)

### Multi-serveurs
- Gestion centralisée de plusieurs serveurs
- Synchronisation des versions
- Conservation de la dernière version si une machine est indisponible

### Autres
- Comptage optionnel des visites
- Rapports CSV / texte
- Rapports de performances

## Pour qui ?

- Développeurs qui veulent garder le contrôle de leur infrastructure
- Agences web qui gèrent plusieurs clients et plusieurs serveurs
- Ceux qui cherchent une alternative moderne et légère à Coolify ou à un stack nginx + scripts

## État du projet

KHop est en développement actif.  
Le cœur (hébergement, HTTPS, versions, préproduction, coffre, applications, dashboard) est avancé.  
Certaines fonctionnalités (multi-serveurs en conditions réelles, bases PostgreSQL/MySQL, moteur métier) sont encore en cours ou à éprouver.

## Liens

- Site : [kelyanholmiere.fr/khop](https://kelyanholmiere.fr/khop)
- Documentation : disponible sur le site

---

*Projet privé – Tous droits réservés.*
