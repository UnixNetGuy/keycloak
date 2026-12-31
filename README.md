# Keycloak — Association

Ce dépôt contient la configuration Docker Compose pour déployer un serveur
[Keycloak](https://www.keycloak.org/) (IAM / SSO) avec une base PostgreSQL dédiée.

![Flow Keycloak](./keycloak.png)

## Sommaire

- [Prérequis](#prérequis)
- [Arborescence](#arborescence)
- [Configuration (`.env`)](#configuration-env)
- [Démarrage](#démarrage)
- [Première connexion](#première-connexion)
- [Reverse proxy (nginx)](#reverse-proxy-nginx)
- [Sauvegardes](#sauvegardes)
- [Mise à jour](#mise-à-jour)
- [Sécurité](#sécurité)
- [Dépannage](#dépannage)

## Prérequis

- Docker Engine + le plugin Docker Compose (`docker compose version`)
- Un nom de domaine pointant vers le serveur (ex. `auth.mon-asso.org`)
- Un reverse proxy en frontal qui gère le TLS (nginx dans les exemples
  ci-dessous, mais Traefik/Caddy fonctionnent aussi)
- Les ports 80/443 ouverts sur le serveur 

## Arborescence

```
.
├── compose.yml
├── .env              # secrets et config, JAMAIS commité dans git
└── README.md
```

Penser à ajouter `.env` au `.gitignore` si ce dossier est versionné.

## Configuration (`.env`)

Le fichier `.env` doit contenir au minimum :

```dotenv
# Mot de passe de l'utilisateur PostgreSQL "keycloak"
KEYCLOAK_DB_PASSWORD=change-moi

KEYCLOAK_ADMIN_PASSWORD=changeme

# Nom de domaine public utilisé pour accéder à Keycloak
KEYCLOAK_DOMAIN=auth.mon-asso.org
```

⚠️ **Manquant dans le `compose.yml` actuel : le compte administrateur.**
Sans ces variables, Keycloak démarre mais aucun compte admin exploitable
n'est créé automatiquement. Ajoute dans le service `keycloak` :

```yaml
    environment:
      # ... variables existantes ...
      KC_BOOTSTRAP_ADMIN_USERNAME: ${KEYCLOAK_ADMIN_USER}
      KC_BOOTSTRAP_ADMIN_PASSWORD: ${KEYCLOAK_ADMIN_PASSWORD}
```

et dans `.env` :

```dotenv
KEYCLOAK_ADMIN_USER=admin
KEYCLOAK_ADMIN_PASSWORD=un-mot-de-passe-solide-et-unique
```

> Ces variables ne servent qu'au **bootstrap** initial (création du premier
> compte admin). Elles ne sont utiles qu'au tout premier démarrage ; une
> fois le compte créé, il vit dans la base Postgres et ces variables
> peuvent rester dans `.env` sans risque (elles ne recréent pas le compte
> à chaque redémarrage).

Génère des mots de passe robustes, par exemple :

```bash
openssl rand -base64 32
```

## Démarrage

```bash
docker compose up -d
docker compose logs -f keycloak   # vérifier si il y a un possible probleme
```

Keycloak écoute en local sur `127.0.0.1:8081` (HTTP interne, non exposé
publiquement). C'est le reverse proxy qui doit le rendre accessible en
HTTPS sur `KEYCLOAK_DOMAIN`.

## Première connexion

1. Configurer le reverse proxy pour pointer `https://<KEYCLOAK_DOMAIN>` vers
   `127.0.0.1:8081` (voir exemple nginx plus bas).
2. se rendre sur `https://<KEYCLOAK_DOMAIN>/admin/`.
3. se connecter avec `KEYCLOAK_ADMIN_USER` / `KEYCLOAK_ADMIN_PASSWORD`.
4. Créer un **realm** dédié à l'association (ne pas utiliser le realm
   `master` pour les utilisateurs finaux — réservé à
   l'administration technique).
5. Dans ce realm, créer les **clients** (applications) qui utiliseront
   Keycloak comme fournisseur d'identité.

## Reverse proxy (nginx)

Exemple minimal de configuration nginx en frontal (TLS géré par
Certbot/Let's Encrypt, à adapter à votre setup existant) :

```nginx
server {
    listen 443 ssl http2;
    server_name auth.mon-asso.org;

    ssl_certificate     /etc/letsencrypt/live/auth.mon-asso.org/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/auth.mon-asso.org/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8081;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
    }
}

server {
    listen 80;
    server_name auth.mon-asso.org;
    return 301 https://$host$request_uri;
}
```

C'est cohérent avec `KC_PROXY_HEADERS: xforwarded` déjà présent dans le
`compose.yml` : Keycloak fait confiance aux en-têtes `X-Forwarded-*` envoyés
par nginx pour reconstruire les URLs publiques en HTTPS.

## Sauvegardes

Seule la base PostgreSQL (volume `keycloak_db_data`) contient les données
importantes (utilisateurs, realms, clients, secrets).

```bash
# Dump manuel
docker compose exec keycloak_db pg_dump -U keycloak keycloak > backup_$(date +%F).sql

# Restauration
cat backup_2026-08-03.sql | docker compose exec -T keycloak_db psql -U keycloak keycloak
```

Mettre en place un dump automatique régulier (cron) et stocker les sauvegardes
hors du serveur.

## Mise à jour

Keycloak fait des migrations de schéma automatiques au démarrage. Avant
une montée de version majeure :

1. Fais une sauvegarde de la base (voir ci-dessus).
2. Change le tag d'image dans `compose.yml` (ex. `26.0` → `26.1`).
3. Consulte le [guide de migration officiel](https://www.keycloak.org/docs/latest/upgrading/index.html)
   pour repérer d'éventuels changements cassants.
4. `docker compose pull && docker compose up -d`

## Sécurité

- Ne jamais utiliser le realm `master` pour les comptes utilisateurs finaux.
- Activer l'authentification à deux facteurs (OTP) sur le compte admin.
- Restreindre l'accès à `/admin/` si possible (VPN, liste d'IP, etc.).
- Garder `KC_HOSTNAME_STRICT: "false"` uniquement si nécessaire pour votre
  setup ; sinon préfèrer `"true"` avec `KC_HOSTNAME` fixé, plus strict.
- Ne jamais committer `.env` dans un dépôt git public ou privé partagé.

