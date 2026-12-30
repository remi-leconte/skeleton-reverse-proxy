# skeleton-reverse-proxy
Modèle d'un reverse proxy nginx, en Docker, placé devant les applications d'un projet sur un seul serveur :
- toutes les visites passent en HTTPS (le port 80 ne sert qu'à rediriger et à valider les certificats) ;
- quatre sites, chacun vers son application : le front et l'API de production (`projet.tld` et `www.projet.tld`, `api.projet.tld`), ouverts à tous, et ceux de la recette (`staging.projet.tld`, `api-staging.projet.tld`), réservés aux appareils reliés au serveur par un VPN ;
- l'adresse du visiteur est transmise aux applications ;
- les accès à tous les sites sont notés par le proxy seul, sans les paramètres de l'adresse ni la page d'origine (« Journaux ») ;
- les certificats Let's Encrypt sont obtenus et renouvelés par un conteneur certbot.

Toutes les valeurs sont des exemples : `projet.tld` (domaine), le préfixe des conteneurs `projet_`, la plage du tunnel `10.8.0.0/24`, et l'hébergeur DNS OVH (voir « Autre hébergeur DNS »).

## Installation sur un serveur neuf
Prérequis : Docker avec Compose et des journaux limités (« Journaux »), les ports 80 et 443 ouverts, le tunnel WireGuard installé avec ses appareils autorisés (« Recette réservée à un VPN »), et les enregistrements DNS : les noms de production vers l'adresse IPv4 publique du serveur, sans enregistrement AAAA (« Ce que le proxy garantit aux applications »), ceux de la recette vers son adresse dans le tunnel.

1. Copier `compose.yml`, `nginx.conf` et `cli.ini` (réglages de certbot) dans un dossier du serveur, et y remplacer les valeurs d'exemple. `nginx.conf` impose HTTPS aux navigateurs pour un an, ce qui ne se retire pas d'un coup : lire « HTTPS imposé au navigateur (HSTS) » avant de démarrer. Les noms des conteneurs (`projet_front_prod-front-1`…) sont ceux que Docker Compose donne aux applications (`<projet>-<service>-1`).

   Sur une installation existante aussi, `cli.ini` doit être en place avant toute commande `docker compose` : sinon Docker crée à sa place un dossier `cli.ini` appartenant à root, et toutes les commandes certbot échouent, renouvellements compris. Supprimer alors ce dossier, copier le fichier et recréer le conteneur (`docker compose up -d --force-recreate certbot`).
2. Créer le réseau commun au proxy et aux applications : `docker network create global_proxy_network`.
3. Créer `ovh.ini` (« Certificat de la recette ») avec les permissions 600, avant toute commande `docker compose` : sinon Docker crée à sa place un dossier `ovh.ini` appartenant à root, à supprimer avant de créer le fichier.
4. Obtenir les deux certificats avant de démarrer nginx, qui refuse de démarrer s'il en manque un, production comprise :
   - celui de la recette, par DNS (commande de « Certificat de la recette ») ;
   - celui de production, avec certbot en mode autonome sur le port 80, encore libre :
     ```sh
     docker compose run --rm -p 80:80 --entrypoint certbot certbot certonly --standalone --cert-name projet.tld -d projet.tld -d www.projet.tld -d api.projet.tld
     ```
5. Démarrer : `docker compose up -d`.
6. Passer le certificat de production en validation par le dossier servi par nginx, sinon ses renouvellements reprendraient le mode autonome et échoueraient, nginx occupant le port 80 ; puis vérifier un renouvellement à blanc :
   ```sh
   docker compose exec certbot certbot reconfigure --cert-name projet.tld --webroot -w /var/www/certbot
   docker compose exec certbot certbot renew --dry-run
   ```
7. Lancer les applications sur `global_proxy_network`, avant ou après le proxy : nginx cherche chaque application à chaque requête (`resolver` de `nginx.conf`), et répond 502 pour celle qui n'est pas lancée, sans bloquer les autres. Il garde chaque réponse du DNS 10 s (`valid=10s`), même « nom introuvable » : une application lancée ou recréée (déploiement) peut encore recevoir des 502 pendant 10 s au plus après être prête.

Essai sans application, avec un conteneur jetable au nom attendu :

```sh
docker run -d --rm --name projet_front_prod-front-1 --network global_proxy_network nginx:alpine
```

`https://projet.tld` affiche alors la page d'accueil de nginx ; l'API de production répond 502, comme la recette depuis un appareil du tunnel (403 depuis ailleurs). Arrêter l'essai : `docker stop projet_front_prod-front-1`.

Après une modification de `nginx.conf` : `docker compose exec reverse-proxy nginx -t && docker compose exec reverse-proxy nginx -s reload`.

## Certificats
- **Production** : un certificat `projet.tld` couvre `projet.tld`, `www.projet.tld` et `api.projet.tld`, validé par HTTP (dossier `certbot/www`, servi par nginx).
- **Recette** : un certificat `staging.projet.tld` couvre `staging.projet.tld` et `api-staging.projet.tld`, validé par DNS (« Certificat de la recette »).
- **Renouvellement** : le conteneur `certbot` lance `certbot renew` toutes les 12 h (limite de ses journaux : « Journaux »), chaque certificat avec sa méthode de validation. nginx relit ses certificats toutes les 6 h (`command:` du service `reverse-proxy`), sans quoi il garderait l'ancien jusqu'à son redémarrage.

### Ajouter un domaine
1. Créer son enregistrement DNS : l'adresse publique pour un nom ouvert à tous, l'adresse dans le tunnel pour un nom de recette.
2. L'ajouter au certificat concerné, en redonnant tous ses noms (certbot demande de confirmer le changement de liste) :
   - production, par le dossier servi par nginx : `docker compose run --rm --entrypoint certbot certbot certonly --webroot -w /var/www/certbot --cert-name projet.tld -d projet.tld -d www.projet.tld -d api.projet.tld -d <nouveau nom>` ;
   - recette, par DNS : la commande de « Certificat de la recette », avec `-d <nouveau nom>` en plus.
3. Dans `nginx.conf` : un bloc `server` sur le port 443 pour le nouveau nom, sur le modèle des autres (pour un nom de recette, avec les lignes `allow` et `deny`) ; un nom de production s'ajoute aussi au `server_name` du bloc du port 80.
4. Vérifier et recharger nginx (commande ci-dessus).

## Recette réservée à un VPN
Les noms de la recette ne sont joignables que par un tunnel WireGuard installé sur l'hôte (documentation de WireGuard, `wg-quick`) : une interface avec une adresse privée, un port UDP ouvert dans le pare-feu, un pair par appareil autorisé.
- Leurs enregistrements DNS pointent vers l'adresse du serveur dans le tunnel (adresse privée) ; aucun ne doit rester vers l'adresse publique, IPv6 compris (sinon le navigateur peut le préférer et recevoir un 403). Certaines box ou résolveurs filtrent les réponses DNS qui contiennent une adresse privée (protection contre le « DNS rebinding ») : ajouter alors une ligne `DNS =` dans la configuration WireGuard de l'appareil, avec un résolveur public qui ne les filtre pas (joint hors du tunnel, pas l'adresse du serveur dans le tunnel, où aucun résolveur n'écoute).
- nginx n'accepte que la plage du tunnel (`allow 10.8.0.0/24; deny all;`). Docker publie les ports en IPv4 par DNAT, qui garde l'adresse source : nginx voit l'adresse de l'appareil dans le tunnel.
- Côté appareil, `AllowedIPs` se limite à l'adresse du serveur dans le tunnel : le reste de la navigation ne passe pas par le VPN.

### Certificat de la recette
Une adresse privée ne permet pas la validation par HTTP : la recette a son propre certificat, validé par DNS. Exemple avec le plugin OVH de certbot (image `certbot/dns-ovh`), et une clé d'API OVH avec les droits que demande le plugin (voir sa documentation) dans `ovh.ini` (permissions 600, jamais commité) :

```ini
dns_ovh_endpoint = ovh-eu
dns_ovh_application_key = …
dns_ovh_application_secret = …
dns_ovh_consumer_key = …
```

Premier certificat :

```sh
docker compose run --rm --entrypoint certbot certbot certonly --dns-ovh --dns-ovh-credentials /ovh.ini --cert-name staging.projet.tld -d staging.projet.tld -d api-staging.projet.tld
```

En venant d'une configuration où le certificat `projet.tld` couvrait aussi la recette, le refaire sur les seuls noms de production, par le dossier servi par nginx, qui occupe déjà le port 80 (`docker compose run --rm --entrypoint certbot certbot certonly --webroot -w /var/www/certbot --cert-name projet.tld -d projet.tld -d www.projet.tld -d api.projet.tld`, puis recharger nginx) : sinon son renouvellement par HTTP échoue, les noms de la recette pointant vers une adresse privée, injoignable pour la validation par HTTP.

### Autre hébergeur DNS
Prendre l'image du plugin correspondant (`certbot/dns-<hébergeur>`), et changer aussi le fichier d'identifiants monté dans `compose.yml` et ignoré par `.gitignore`, ainsi que les options `--dns-<hébergeur>` des commandes.

## Ce que le proxy garantit aux applications
Les applications écoutent en HTTP sur le port 80 de `global_proxy_network`, et comptent sur le proxy pour :
- **HTTPS** : le chiffrement s'arrête au proxy ; `X-Forwarded-Proto` donne le protocole d'origine (`https`) à une application qui fabrique des adresses absolues ou des cookies sécurisés ;
- **HTTPS imposé au navigateur** (HSTS) : chaque site répond avec `Strict-Transport-Security`, et retire celui qu'enverrait une application : seule la durée du proxy compte (« HTTPS imposé au navigateur (HSTS) ») ;
- **l'adresse du visiteur** : `X-Real-IP`, et `X-Forwarded-For`, auquel le proxy ajoute en dernier l'adresse qu'il voit. Les valeurs précédentes viennent du visiteur et peuvent être inventées : l'application ne fait confiance qu'au proxy (sa plage d'adresses Docker) et ne lit que la dernière valeur. Exemple pour un nginx d'application : `set_real_ip_from <plage du réseau Docker>; real_ip_header X-Forwarded-For; real_ip_recursive off;`. Journaux, limitation du nombre d'essais ou blocage d'adresses en dépendent. Cette adresse n'est juste qu'en IPv4 : `global_proxy_network` étant créé sans IPv6, Docker relaie une connexion IPv6 par son propre proxy, et nginx verrait l'adresse de la passerelle Docker pour tous les visiteurs en IPv6. D'où l'absence d'enregistrement AAAA pour les noms servis ; servir en IPv6 demanderait un réseau Docker en IPv6, hors de ce modèle ;
- **le nom demandé**, transmis dans `Host` ;
- **seul point d'entrée** : une application ne publie pas de port, ou seulement sur `127.0.0.1` (`"127.0.0.1:<port>:80"`, par exemple pour un contrôle local après un déploiement). Publié sur toutes les interfaces, un port serait joignable par l'adresse publique sans passer par le proxy : sans HTTPS, et sans la restriction de la recette.

La version de nginx n'est pas annoncée (`server_tokens off`) : le proxy écrit lui-même l'en-tête `Server`, et remplace celui des applications. Il transmet en revanche leurs pages d'erreur telles quelles : une application servie par nginx a besoin du même réglage pour ne pas y écrire sa version.

## Journaux
Le proxy est le seul endroit où noter les accès : il voit l'adresse du visiteur et tous les sites. Couper le journal des accès de chaque application (`access_log off;` pour un nginx) évite de noter une visite plusieurs fois.
- **Accès**, sur la sortie du conteneur : adresse du visiteur, date, site, méthode et page, réponse, taille, navigateur. Les paramètres de l'adresse (après le `?`) et la page d'origine (`Referer`) n'y sont pas : ils peuvent contenir un code secret ou une recherche. La page est notée telle que reçue (`$request_uri`), et non décodée et simplifiée par nginx (`$uri`), pour qu'une tentative d'attaque reste reconnaissable. Une requête mal formée, que nginx refuse aussitôt (400), est notée sans sa page.
- **Erreurs**, sur la sortie d'erreur du conteneur (réglage de l'image nginx) : leur format ne se règle pas, et une erreur recopie l'adresse complète de la page et la page d'origine, paramètres compris. Une application ne devrait donc mettre aucun code secret dans une adresse envoyée au serveur : dans les paramètres, il serait noté avec les erreurs ; dans le chemin, avec les accès et les erreurs.
- **Taille et durée** : à limiter sur le serveur. Le pilote de journaux par défaut de Docker (`json-file`) ne fixe aucune limite et peut remplir le disque ; `local` limite la taille, `journald` confie les journaux à `systemd-journald`, qui limite la taille et la durée ([documentation de Docker](https://docs.docker.com/engine/logging/configure/)). Un conteneur garde le pilote en place à sa création : le régler avant de créer les conteneurs, sinon les recréer.
- **certbot** : le détail de ses commandes est dans des fichiers du volume `certbot_logs`, que le pilote de Docker ne limite pas. Ils ne contiennent aucune donnée de visiteur. Un fichier s'ajoute à chaque commande, lancée par la boucle ou à la main, et `cli.ini` en garde 200, soit environ 100 jours (`max-log-backups`), au lieu de 1 000 par défaut, plus d'un an. Ce réglage n'efface pas les fichiers au-delà de ce nombre laissés par une limite plus haute : les supprimer une fois à la main.

## HTTPS imposé au navigateur (HSTS)
`Strict-Transport-Security: max-age=31536000; includeSubDomains` dit au navigateur de n'utiliser que HTTPS pour le nom visité et tous ses sous-domaines, pendant un an à partir de sa dernière visite. Une adresse tapée sans `https://` ne part alors plus en clair, où quelqu'un sur le même réseau pourrait l'intercepter. Restent exposées la première visite d'un nom qu'aucun domaine parent déjà visité ne couvre (une visite de `www.projet.tld` ne protège pas `projet.tld`), et une visite faite après la fin de la durée. L'en-tête n'est pas envoyé sur le port 80, où la [RFC 6797](https://www.rfc-editor.org/rfc/rfc6797#section-7.2) l'interdit.

- **Avant de l'activer** : tous les sous-domaines du domaine, même ceux que ce proxy ne sert pas, doivent répondre en HTTPS ; un sous-domaine en HTTP seulement deviendrait injoignable pour les visiteurs déjà venus.
- **Sur un domaine déjà ouvert au public** : commencer par une durée courte (`max-age=604800`, une semaine), et ne passer à un an qu'une fois cette durée écoulée sans problème.
- **Certificat expiré ou invalide** : le navigateur ne propose plus de passer outre son avertissement. Le site est fermé aux visiteurs déjà venus jusqu'au retour d'un certificat valide.
- **Retrait** : supprimer la ligne ne suffit pas, chaque navigateur garde la consigne jusqu'à la fin de sa durée. Envoyer `max-age=0`, qui l'efface à la visite suivante en HTTPS.
- **Pas de `preload`** : l'inscription dans la liste intégrée aux navigateurs couvrirait aussi la première visite, mais en sortir prend des mois, et [hstspreload.org](https://hstspreload.org/), qui tient cette liste, la déconseille.

## Versions
Les images sont épinglées dans `compose.yml` (`nginx:<version>-alpine<version>`, `certbot/dns-ovh:v<version>`), pour qu'un redémarrage ne change pas de version à l'improviste. Elles se mettent à jour à la main, dans le dossier du proxy :
1. Lire les notes de version ([nginx](https://nginx.org/en/CHANGES), [certbot](https://github.com/certbot/certbot/blob/main/certbot/CHANGELOG.md)) et les [failles de nginx](https://nginx.org/en/security_advisories.html).
2. Garder l'ancien fichier (`cp compose.yml compose.yml.avant`), puis changer seulement les étiquettes dans `compose.yml`.
3. Télécharger les images, puis contrôler `nginx.conf` et un renouvellement à blanc avec les nouvelles, pendant que les anciennes tournent encore :
   ```sh
   docker compose pull
   docker compose run --rm --no-deps reverse-proxy nginx -t
   docker compose run --rm --entrypoint certbot certbot renew --dry-run
   ```
   En cas d'erreur, remettre l'ancien fichier (`mv compose.yml.avant compose.yml`) : rien n'a été remplacé.
4. Remplacer les conteneurs : `docker compose up -d`. Tous les sites sont coupés quelques secondes.
5. Vérifier `docker compose exec reverse-proxy nginx -v`, `docker compose exec certbot certbot renew --dry-run` (cette fois par le nouveau nginx, qui sert la validation du certificat de production) et l'ouverture des sites. Supprimer `compose.yml.avant` une fois toutes les vérifications réussies.

Retour arrière après l'étape 4 : `mv compose.yml.avant compose.yml && docker compose up -d`.
