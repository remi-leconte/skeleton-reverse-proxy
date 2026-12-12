# skeleton-reverse-proxy
Exemple d'un reverse proxy avec nginx qui gère les redirections vers une url de front et une url de back dans un environnement de production et un environnement de staging.

`projet.tld` et le préfixe des conteneurs `projet_` sont à remplacer par le domaine et le nom du projet. Le réseau Docker `global_proxy_network`, commun au proxy et aux applications, est créé avant le premier démarrage : `docker network create global_proxy_network`.

## Production
Ouverte à tous. Un certificat `projet.tld` couvre `projet.tld`, `www.projet.tld` et `api.projet.tld`, validé par HTTP (dossier `certbot/www`, servi par nginx). Le conteneur `certbot` le renouvelle toutes les 12 h, et nginx relit ses certificats toutes les 6 h (`command:` du service `reverse-proxy`), sans quoi il garderait l'ancien jusqu'à son redémarrage.

## Staging : réservé à un VPN
Les URL du front et de l'api en environnement de staging ne sont joignables que par un tunnel WireGuard installé sur l'hôte :
- leurs enregistrements DNS pointent vers l'adresse du serveur dans le tunnel (adresse privée), et non vers son adresse publique ;
- nginx n'accepte que la plage du tunnel (`allow 10.8.0.0/24; deny all;`, valeur d'exemple). Docker publie les ports par DNAT, qui garde l'adresse source : nginx voit l'adresse de l'appareil dans le tunnel ;
- côté appareil, `AllowedIPs` se limite à l'adresse du serveur dans le tunnel : le reste de la navigation ne passe pas par le VPN.

Une adresse privée ne permet pas la validation par HTTP : le staging a son propre certificat (`staging.projet.tld`), validé par DNS. Exemple avec le plugin OVH de certbot (image `certbot/dns-ovh`), et une clé d'API OVH limitée à la zone du domaine dans `ovh.ini` (permissions 600, jamais commité) :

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

Avec un autre hébergeur DNS, prendre l'image du plugin correspondant (`certbot/dns-<hébergeur>`).
