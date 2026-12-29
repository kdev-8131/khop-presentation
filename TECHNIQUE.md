[KHop](README.md) / Architecture et performances

# Du dépôt de fichiers à la première visite

Dans le cas de la boulangerie Morel, deux opérations se déroulent en parallèle. Le serveur web continue de répondre avec la version 11 pendant que l’agence prépare la version 12.

```mermaid
flowchart TD
    A["Agence · tableau de bord, terminal ou API"] --> C["khop-control · droits et publications"]
    C --> P["v12 · préproduction"]
    P -->|Mise en ligne par une personne autorisée| V["Version publique · v11 puis v12"]
    U["Visiteur"] -->|HTTPS| E["khop-edge · serveur web"]
    E -->|Site statique| V
    E -->|Route dynamique| S["Application ou service existant"]
    S --> D["Données persistantes de l’application"]
```

Le schéma représente les rôles logiques sur une machine. Une publication change la version publique. Elle ne remet pas la base de données à une date antérieure. Avant une migration, vérifie que l’ancienne application saura encore lire les nouvelles données si tu dois revenir en arrière.

## Quel chemin pour ton projet ?

| Projet | Chemin suivi | Point à vérifier |
| --- | --- | --- |
| Site vitrine | KHop sert directement les fichiers de la version active. | Donne un nom versionné aux ressources qui doivent rester longtemps en cache. |
| API déjà en service | Une règle envoie par exemple `/api/` au programme local. Le reste du site peut rester statique. | Vérifie les chemins, les limites d’envoi et les connexions WebSocket. |
| Application à construire | KHop privilégie le `Dockerfile` puis reconnaît Node.js, Next.js, Python, PHP ou Laravel. | Prépare les images et fournis les dépendances. La construction se déroule sans Internet. |
| Site nginx existant | L’analyse relève les règles comprises et signale les autres. | Essaie la configuration à côté de nginx avant de basculer le domaine. |

L’hébergement d’applications demande une installation Linux de KHop hors conteneur. Les applications utilisent Podman sans privilèges. Garde les données persistantes sous `/data` et les secrets dans les variables côté serveur. Les outils SQLite permettent de consulter et modifier les données de l’application. Une base externe comme Supabase reste un service distinct.

## Ce que tu peux automatiser

Le tableau de bord, le terminal et l’API permettent de publier une version. Pour un outil interne, limite le jeton au site concerné et garde-le côté serveur.

1. Annonce la liste des fichiers et leurs empreintes.
2. Envoie les fichiers manquants et finalise la version.
3. Vérifie la préproduction. Si le client doit donner son accord, conserve le numéro exact de la version présentée.
4. Active cette version et contrôle la réponse du domaine public.

[Premier appel](https://kelyanholmiere.fr/khop/docs/api-debuter.html) · [Envois avancés](https://kelyanholmiere.fr/khop/docs/api-avance.html) · [Référence HTTP](https://kelyanholmiere.fr/khop/docs/api.html)

## Que se passe-t-il avec deux serveurs ?

Le principal peut publier la même version sur plusieurs machines. Si une copie échoue, l’agence peut identifier la machine en retard et reprendre la publication. Chaque serveur conserve sa copie locale.

**Pour une boutique**, copier les fichiers ne synchronise ni les paniers ni les stocks. La répartition automatique des visites et la reprise de l’adresse publique après une panne restent prévues. Avant de distribuer les écritures, il faut définir où sont enregistrées les commandes et comment éviter deux ventes du dernier article.

## Performances observées

Le banc initial utilisait une page statique HTTPS de **164 062 octets**, sans compression ni reprise de session TLS. Chaque instance disposait d’un cœur et de 512 Mio de mémoire au maximum. Les pointes locales duraient deux secondes.

| Scénario | Résultat observé |
| --- | --- |
| Lenovo seul puis HP seul | 900 pages/s sur chaque machine |
| Deux générateurs locaux, un par machine | 1 800 pages/s au total |
| Mémoire maximale observée en duo | 21,4 Mio sur le Lenovo et 19,1 Mio sur le HP |
| Entrée commune à 100 pages/s | 95 % des pages reçues en 19,26 ms ou moins en duo, contre 8,80 ms sur le HP seul |

À 900 pages/s, le contenu seul représente environ **1,18 Gbit/s**. Le générateur local évite le câble réseau. Une liaison à 1 Gbit/s ne peut donc pas transporter ce même débit sans réduire les octets transmis. Dans l’essai avec une entrée commune, le HP seul répondait plus vite au 95ᵉ centile.

Ces mesures précèdent les changements de limites de ressources. Elles ne donnent ni le débit soutenu sur Internet ni le nombre d’acheteurs simultanés. Pour une boutique, il reste à mesurer un parcours complet avec consultation, panier et écriture de commande concurrente.

[Lire les conditions de mesure et les autres essais](https://kelyanholmiere.fr/khop/docs/performances.html)

## Exploitation et reprise

- **Trafic** — HTTP/1.1 et HTTP/2, compression gzip et Brotli, cache mémoire des petits fichiers, limites de connexions et de requêtes. Seuls les proxys de confiance déclarés peuvent transmettre l’adresse du visiteur.
- **Accès** — Droits par site, clés d’accès, codes à six chiffres et journal d’administration scellé. Le coffre chiffré utilise LUKS2 sur une installation native.
- **Sauvegardes** — Copies chiffrées et dédupliquées sur disque, S3 ou SSH. Vérifie séparément la restauration des fichiers et celle des données sur un environnement d’essai.
- **Alertes** — KHop regroupe les incidents et signale le rétablissement par e-mail. Si le serveur est éteint ou le coffre fermé, l’envoi est impossible. Prévois une surveillance depuis une autre machine.

[Guide utilisateur](https://kelyanholmiere.fr/khop/docs/utilisateur.html) · [Sauvegardes](https://kelyanholmiere.fr/khop/docs/sauvegardes.html) · [Essayer la démo guidée](VISITE.md)
