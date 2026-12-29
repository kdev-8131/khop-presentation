# KHop

**Ton métier. Tes règles. Hop, c’est déployé.**

KHop est une plateforme d’hébergement autonome pour Linux, conçue pour remplacer nginx/Caddy, un outil de déploiement et une partie des fonctionnalités de Coolify, Cloudflare Pages ou Supabase.

## Site officiel

🌐 **[kelyanholmiere.fr/khop](https://kelyanholmiere.fr/khop)**

## Ce que KHop permet

- Hébergement de sites statiques en HTTP/2 avec certificats HTTPS automatiques
- Déploiement différentiel (seuls les nouveaux fichiers sont envoyés)
- Préproduction et liens privés pour validation client
- Détection automatique de secrets avant publication
- Coffre chiffré (LUKS2) et sauvegardes chiffrées
- Applications isolées avec Podman (Node, Next.js, PHP, Laravel, Python, Dockerfile)
- Dashboard multilingue (français / anglais)
- Gestion multi-serveurs
- Journal d’audit scellé

## Pour qui ?

- Développeurs qui veulent garder le contrôle de leur infrastructure
- Agences web qui gèrent plusieurs clients et plusieurs serveurs
- Ceux qui cherchent une alternative moderne et légère à Coolify ou à un stack nginx + scripts

## État du projet

KHop est en développement actif.  
Le cœur (hébergement, HTTPS, versions, préproduction, coffre, applications) est avancé.  
Certaines fonctionnalités (multi-serveurs en conditions réelles, bases PostgreSQL/MySQL, moteur métier) sont encore en cours.

## Liens

- Site : [kelyanholmiere.fr/khop](https://kelyanholmiere.fr/khop)
- Documentation : disponible sur le site

---

*Projet privé – Tous droits réservés.*
