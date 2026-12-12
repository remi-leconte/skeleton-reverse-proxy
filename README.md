# skeleton-reverse-proxy
Exemple d'un reverse proxy avec nginx qui gère les redirections vers une url de front et une url de back dans un environnement de production et un environnement de staging.

`projet.tld` et le préfixe des conteneurs `projet_` sont à remplacer par le domaine et le nom du projet. Avant le premier démarrage :
- créer le réseau Docker `global_proxy_network`, commun au proxy et aux applications : `docker network create global_proxy_network` ;
- créer `ovh.ini` (staging, ci-dessous) avec les permissions 600 : sinon Docker crée à sa place un dossier `ovh.ini` appartenant à root, à supprimer avant de créer le fichier ;
- obtenir les deux certificats avant de démarrer nginx ou de lui appliquer cette configuration : il refuse de démarrer s'il en manque un, production comprise. Celui du staging s'obtient sans nginx (commande DNS ci-dessous) ; le premier de production aussi, avec certbot en mode autonome sur le port 80 (`docker compose run --rm -p 80:80 --entrypoint certbot certbot certonly --standalone --cert-name projet.tld -d projet.tld -d www.projet.tld -d api.projet.tld`), puis passé en validation par le dossier servi par nginx une fois celui-ci démarré (`docker compose exec certbot certbot reconfigure --cert-name projet.tld --webroot -w /var/www/certbot`).

## Production
Ouverte à tous. Un certificat `projet.tld` couvre `projet.tld`, `www.projet.tld` et `api.projet.tld`, validé par HTTP (dossier `certbot/www`, servi par nginx). Le conteneur `certbot` le renouvelle toutes les 12 h, et nginx relit ses certificats toutes les 6 h (`command:` du service `reverse-proxy`), sans quoi il garderait l'ancien jusqu'à son redémarrage.

## Staging : réservé à un VPN
Les URL du front et de l'api en environnement de staging ne sont joignables que par un tunnel WireGuard installé sur l'hôte :
- leurs enregistrements DNS pointent vers l'adresse du serveur dans le tunnel (adresse privée) ; aucun ne doit rester vers l'adresse publique, IPv6 compris (sinon le navigateur peut le préférer et recevoir un 403). Certaines box ou résolveurs filtrent les réponses DNS qui contiennent une adresse privée (protection contre le « DNS rebinding ») : ajouter alors une ligne `DNS =` dans la configuration WireGuard de l'appareil, avec un résolveur public qui ne les filtre pas (joint hors du tunnel, pas l'adresse du serveur dans le tunnel, où aucun résolveur n'écoute) ;
- nginx n'accepte que la plage du tunnel (`allow 10.8.0.0/24; deny all;`, valeur d'exemple). Docker publie les ports par DNAT, qui garde l'adresse source : nginx voit l'adresse de l'appareil dans le tunnel ;
- les applications du staging ne publient leurs ports que sur `127.0.0.1` (`"127.0.0.1:<port>:80"`) : publiés sur toutes les interfaces, ils seraient joignables par l'adresse publique sans passer par nginx ;
- côté appareil, `AllowedIPs` se limite à l'adresse du serveur dans le tunnel : le reste de la navigation ne passe pas par le VPN.

Une adresse privée ne permet pas la validation par HTTP : le staging a son propre certificat (`staging.projet.tld`), validé par DNS. Exemple avec le plugin OVH de certbot (image `certbot/dns-ovh`), et une clé d'API OVH avec les droits que demande le plugin (voir sa documentation) dans `ovh.ini` (permissions 600, jamais commité) :

```ini
dns_ovh_endpoint = ovh-eu
dns_ovh_application_key = …
dns_ovh_application_secret = …
dns_ovh_consumer_key = …
```

Premier certificat, puis vérification du renouvellement :

```sh
docker compose run --rm --entrypoint certbot certbot certonly --dns-ovh --dns-ovh-credentials /ovh.ini --cert-name staging.projet.tld -d staging.projet.tld -d api-staging.projet.tld
docker compose exec certbot certbot renew --dry-run
```

En venant d'une configuration où le certificat `projet.tld` couvrait aussi le staging, le refaire sur les seuls noms de production, par le dossier servi par nginx, qui occupe déjà le port 80 (`docker compose run --rm --entrypoint certbot certbot certonly --webroot -w /var/www/certbot --cert-name projet.tld -d projet.tld -d www.projet.tld -d api.projet.tld`, puis recharger nginx) : sinon son renouvellement par HTTP échoue, les noms du staging pointant vers une adresse privée, injoignable pour la validation par HTTP.

Avec un autre hébergeur DNS, prendre l'image du plugin correspondant (`certbot/dns-<hébergeur>`), et changer aussi le fichier d'identifiants monté dans `compose.yml` et ignoré par `.gitignore`, ainsi que les options `--dns-<hébergeur>` de la commande.
