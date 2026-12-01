# Méthode Zéro-SSH

Déploiement continu d'applications Docker sur un VPS, sans jamais se connecter en SSH pour déployer et sans fichier `.env` sur le serveur.

**Stack :** GitHub Actions + GHCR + Watchtower + Nginx + Certbot

**Projets déjà déployés avec cette méthode :** Storybook (Havilla), UGD Web App.

---

## Sommaire

1. [Le principe en 30 secondes](#1-le-principe-en-30-secondes)
2. [Règles d'or](#2-règles-dor)
3. [Architecture](#3-architecture)
4. [Checklist de déploiement](#4-checklist-de-déploiement)
5. [Étape 1 : Dockerfile multi-étapes](#étape-1--dockerfile-multi-étapes)
6. [Étape 2 : Workflow GitHub Actions](#étape-2--workflow-github-actions)
7. [Étape 3 : Variables et secrets](#étape-3--variables-et-secrets)
8. [Étape 4 : Préparer le VPS](#étape-4--préparer-le-vps)
9. [Étape 5 : Nginx reverse proxy](#étape-5--nginx-reverse-proxy)
10. [Étape 6 : SSL avec Certbot](#étape-6--ssl-avec-certbot)
11. [Étape 7 : Watchtower](#étape-7--watchtower)
12. [Sécurisation du serveur](#sécurisation-du-serveur)
13. [Maintenance](#maintenance)
14. [Rollback](#rollback)
15. [Scripts de vérification](#scripts-de-vérification)
16. [Dépannage](#dépannage)
17. [Comparaison avec la méthode classique](#comparaison-avec-la-méthode-classique)
18. [Aide-mémoire](#aide-mémoire)

---

## 1. Le principe en 30 secondes

```
git push  ->  GitHub construit l'image  ->  GHCR la stocke  ->  Watchtower la détecte  ->  le conteneur redémarre
```

Trois idées à retenir :

| Idée | Signification |
| :--- | :--- |
| **Build ailleurs, run ici** | Le VPS ne compile rien. Il télécharge une image déjà prête. |
| **Zéro SSH** | Aucun script de déploiement distant. Le serveur tire (pull), GitHub ne pousse jamais dessus. |
| **Zéro secret sur le disque** | Pas de `.env` sur le VPS. Les valeurs sont injectées au build. |

Moyen mnémotechnique : **P.P.L.** = **P**ush, **P**ull, **L**ive.

---

## 2. Règles d'or

À relire avant chaque nouveau projet.

| | Règle | Pourquoi |
| :--- | :--- | :--- |
| ✅ | Utiliser `secrets.GITHUB_TOKEN` dans le CI | Jeton éphémère, expire à la fin du job |
| ✅ | PAT avec le seul scope `read:packages`, sur le VPS uniquement | Principe du moindre privilège |
| ✅ | Nom d'image GHCR en minuscules, avec le nom de l'organisation | GHCR rejette les majuscules |
| ✅ | Lier le conteneur à `127.0.0.1` | Seul Nginx doit être joignable depuis Internet |
| ✅ | Taguer chaque image avec le SHA du commit | Permet le rollback précis |
| ✅ | Redémarrer Watchtower après tout changement de `docker login` | Il ne relit le fichier qu'au démarrage |
| ❌ | Mettre un PAT dans les workflows GitHub | Fuite possible, durée de vie longue |
| ❌ | Mettre un vrai secret dans une variable `VITE_*` | Tout ce qui est `VITE_*` finit en clair dans le JavaScript servi au public |
| ❌ | Exposer `9060:9060` sans `127.0.0.1` | Contourne HTTPS et Nginx |
| ❌ | Utiliser `latest` comme seule référence | Aucun retour arrière possible |
| ❌ | Commiter un fichier `.env` | Fuite définitive dans l'historique Git |

### Point de sécurité important sur les variables frontend

Une application Vite/React est **servie telle quelle au navigateur**. Les variables `VITE_API_URL`, `VITE_KEYCLOAK_URL`, `VITE_KEYCLOAK_REALM`, `VITE_KEYCLOAK_CLIENT_ID` sont des **configurations publiques**, pas des secrets. GitHub Secrets les garde hors du dépôt et les masque dans les logs, mais n'importe quel visiteur peut les lire dans le bundle.

Conséquence : n'y mettez jamais de mot de passe, de clé privée, de `client_secret` ou de token. Un client OIDC d'application frontend doit être de type **public** (PKCE), sans secret.

---

## 3. Architecture

```
[ Développeur ]
      | git push sur main
      v
[ GitHub Actions ]  -- build Docker multi-étapes, secrets injectés en build-args
      | push avec GITHUB_TOKEN (automatique)
      v
[ GHCR ]  ghcr.io/<organisation>/<projet>:latest  et  :<sha>
      | pull avec PAT (read:packages)
      v
[ VPS Ubuntu + Watchtower ]  -- détecte la nouvelle image, recrée le conteneur
      v
[ Conteneur Docker ]  -- 127.0.0.1:9060
      | reverse proxy
      v
[ Nginx + Certbot ]  -- https://domaine.5.189.153.45.nip.io
```

### Qui détient quel droit

| Acteur | Credential | Droits |
| :--- | :--- | :--- |
| GitHub Actions | `GITHUB_TOKEN` (éphémère) | Écrire dans GHCR |
| VPS / Watchtower | PAT `read:packages` | Lire dans GHCR |
| Navigateur | aucun | Voir le bundle public |

Aucun acteur n'a plus de droits que nécessaire.

---
 
## 4. Checklist de déploiement

Cocher dans l'ordre. Chaque ligne renvoie à une étape.

**Dépôt**
- [ ] `Dockerfile` multi-étapes (étape 1)
- [ ] `.dockerignore` contenant `.env*` (étape 1)
- [ ] `nginx.conf` du conteneur (étape 1)
- [ ] `.github/workflows/deploy.yml` (étape 2)
- [ ] Secrets créés dans GitHub (étape 3)
- [ ] `scripts/check-repo.sh` passe sans erreur (section scripts)

**VPS**
- [ ] Pare-feu actif, ports 22, 80, 443 seulement (sécurisation)
- [ ] `docker login ghcr.io` fait avec un PAT limité (étape 4)
- [ ] `docker-compose.yml` avec port lié à `127.0.0.1` (étape 4)
- [ ] Configuration Nginx activée (étape 5)
- [ ] Certificat Certbot émis et renouvellement testé (étape 6)
- [ ] Watchtower en place, redémarré si le token a changé (étape 7)
- [ ] `scripts/check-vps.sh` passe sans erreur (section scripts)

**Validation finale**
- [ ] Test en navigation privée, cadenas valide
- [ ] Un `git push` de test aboutit à un redéploiement sans intervention

---

## Étape 1 : Dockerfile multi-étapes

### Pourquoi deux étapes

Node.js et pnpm servent à **compiler**, pas à **servir**. L'image finale ne contient que Nginx et les fichiers statiques : environ 25 à 40 Mo, surface d'attaque minimale (pas de Node, pas de pnpm, pas de code source).

### Exemple complet (Vite + React + pnpm)

```dockerfile
# syntax=docker/dockerfile:1

# ============================================
# Étape 1 : Builder (compile l'application)
# ============================================
FROM node:22-alpine AS builder
WORKDIR /app

RUN corepack enable && corepack prepare pnpm@10.18.3 --activate

# Manifests d'abord : maximise le cache des couches
COPY package.json pnpm-lock.yaml ./

RUN pnpm config set store-dir /pnpm/store \
 && pnpm config set fetch-retries 8 \
 && pnpm config set fetch-timeout 30000

# --frozen-lockfile : refuse toute dérive du lockfile
# --ignore-scripts  : empêche l'exécution de scripts tiers à l'installation
RUN --mount=type=cache,id=pnpm-store-front,target=/pnpm/store \
    pnpm install --frozen-lockfile --ignore-scripts

COPY . .

# Variables publiques injectées au build
ARG VITE_API_URL
ARG VITE_API_LOCATION
ARG VITE_KEYCLOAK_URL
ARG VITE_KEYCLOAK_REALM
ARG VITE_KEYCLOAK_CLIENT_ID
ARG VITE_PORT=9060

ENV VITE_API_URL=$VITE_API_URL \
    VITE_API_LOCATION=$VITE_API_LOCATION \
    VITE_KEYCLOAK_URL=$VITE_KEYCLOAK_URL \
    VITE_KEYCLOAK_REALM=$VITE_KEYCLOAK_REALM \
    VITE_KEYCLOAK_CLIENT_ID=$VITE_KEYCLOAK_CLIENT_ID \
    VITE_PORT=$VITE_PORT

# Garde-fou : le build échoue si une variable obligatoire est vide
RUN for v in VITE_API_URL VITE_KEYCLOAK_URL VITE_KEYCLOAK_REALM VITE_KEYCLOAK_CLIENT_ID; do \
      eval "val=\$$v"; \
      [ -n "$val" ] || { echo "ERREUR: $v est vide (secret GitHub manquant ?)"; exit 1; }; \
    done

RUN pnpm run build

# ============================================
# Étape 2 : Runner (Nginx léger)
# ============================================
FROM nginx:alpine

COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 9060

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD wget -q --spider http://127.0.0.1:9060/ || exit 1
```

Deux changements par rapport à la version d'origine, sans toucher à la logique :
- le `echo` qui affichait l'URL Keycloak est remplacé par une **vérification qui fait échouer le build** si une variable est vide (un déploiement silencieusement cassé est pire qu'un build rouge) ;
- un `HEALTHCHECK` permet à Docker de savoir si l'application répond vraiment.

### Fichier `nginx.conf` (SPA)

```nginx
server {
    listen 9060;
    server_name localhost;
    server_tokens off;

    root /usr/share/nginx/html;
    index index.html;

    # Fallback SPA : toute route inconnue renvoie index.html
    location / {
        try_files $uri $uri/ /index.html;
        add_header X-Content-Type-Options "nosniff" always;
        add_header X-Frame-Options "SAMEORIGIN" always;
        add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    }

    # Assets avec hash dans le nom : cache long
    location /assets/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        add_header X-Content-Type-Options "nosniff" always;
    }
}
```

### Fichier `.dockerignore`

```text
node_modules
dist
.git
.gitignore
.github
Dockerfile
docker-compose.yml
README.md
.env
.env.*
*.pem
*.key
```

---

## Étape 2 : Workflow GitHub Actions

### Fichier `.github/workflows/deploy.yml`

```yaml
name: Build and Push Docker image to GHCR

on:
  push:
    branches: [main]
  workflow_dispatch:

# Droits minimaux au niveau du workflow
permissions:
  contents: read
  packages: write   # indispensable : autorise le jeton temporaire à écrire dans GHCR

# Un seul build à la fois par branche
concurrency:
  group: deploy-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    timeout-minutes: 20
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      # GHCR exige des noms d'image en minuscules
      - name: Compute image name
        id: image
        run: echo "name=ghcr.io/$(echo '${{ github.repository_owner }}' | tr '[:upper:]' '[:lower:]')/front-web" >> "$GITHUB_OUTPUT"

      - name: Docker metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ steps.image.outputs.name }}
          tags: |
            type=raw,value=latest
            type=raw,value=${{ github.sha }}

      - name: Build and push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          build-args: |
            VITE_API_URL=${{ secrets.VITE_API_URL }}
            VITE_API_LOCATION=${{ secrets.VITE_API_LOCATION }}
            VITE_KEYCLOAK_URL=${{ secrets.VITE_KEYCLOAK_URL }}
            VITE_KEYCLOAK_REALM=${{ secrets.VITE_KEYCLOAK_REALM }}
            VITE_KEYCLOAK_CLIENT_ID=${{ secrets.VITE_KEYCLOAK_CLIENT_ID }}
            VITE_PORT=${{ secrets.VITE_PORT }}
```

### À retenir

1. **`GITHUB_TOKEN`** : généré à chaque exécution, expire à la fin du job. Aucune configuration manuelle.
2. **`tr '[:upper:]' '[:lower:]'`** : transforme `Team-Work-Collaboration` en `team-work-collaboration`.
3. **Cache `type=gha`** : réutilise les couches Docker, builds suivants beaucoup plus rapides.
4. **Double tag** : `latest` pour Watchtower, le SHA pour le rollback.
5. **`concurrency` et `timeout-minutes`** : évitent les builds parallèles qui se marchent dessus et les jobs bloqués.

### Durcissement optionnel

Épingler les actions tierces sur un SHA de commit plutôt qu'un tag mobile (`@v4`) protège d'une compromission de l'action. À faire quand le projet devient critique. Dependabot peut maintenir ces SHA à jour automatiquement.

---

## Étape 3 : Variables et secrets

### Principe

Pour un frontend, les valeurs sont injectées **au moment du build**. Un fichier `.env` sur le VPS ne sert à rien : l'image contient déjà du JavaScript compilé.

### Configuration

Dépôt GitHub, puis **Settings**, **Secrets and variables**, **Actions**, **New repository secret**.

| Nom | Contenu | Exemple |
| :--- | :--- | :--- |
| `VITE_API_URL` | URL de l'API backend | `https://api.tondomaine.com` |
| `VITE_API_LOCATION` | Chemin de l'API | `/api` |
| `VITE_KEYCLOAK_URL` | URL Keycloak | `https://auth.tondomaine.com` |
| `VITE_KEYCLOAK_REALM` | Nom du realm | `UGD_REALM` |
| `VITE_KEYCLOAK_CLIENT_ID` | ID du client OIDC public | `front-web-client` |
| `VITE_PORT` | Port du conteneur | `9060` |

Ces six valeurs sont publiques une fois l'application en ligne (voir la section Règles d'or). Les mettre dans GitHub Secrets sert à les centraliser et à ne pas les écrire dans le dépôt.

### Vérifier l'injection après build

```bash
docker exec front-web-ugd grep -l "auth.tondomaine.com" /usr/share/nginx/html/assets/*.js
```

Un nom de fichier en retour confirme que la variable est bien dans l'application.

### Vérifier qu'aucun vrai secret ne s'est glissé dans le bundle

```bash
docker exec front-web-ugd sh -c 'grep -rEil "(client_secret|password|BEGIN (RSA |EC )?PRIVATE KEY|ghp_|github_pat_)" /usr/share/nginx/html || echo "RAS"'
```

Le résultat attendu est `RAS`. Le script `check-image.sh` plus bas automatise ce contrôle.

---

## Étape 4 : Préparer le VPS

### 4.1 Authentification auprès de GHCR

Créer un PAT sur GitHub (Settings, Developer settings, Personal access tokens) avec :
- uniquement le scope `read:packages` ;
- une **date d'expiration** (90 jours maximum, avec un rappel calendrier pour le renouveler) ;
- si l'organisation utilise le SSO : bouton **Configure SSO** pour autoriser le token.

```bash
echo "TON_PAT" | docker login ghcr.io -u <utilisateur-github> --password-stdin
chmod 600 ~/.docker/config.json
```

Vérification :

```bash
cat ~/.docker/config.json     # doit contenir une entrée "ghcr.io"
stat -c %a ~/.docker/config.json   # doit afficher 600
```

Le PAT ne doit jamais être écrit dans l'historique du shell : `--password-stdin` suffit, mais pensez à préfixer la commande d'un espace ou à vider l'historique si vous avez tapé le token en clair.

### 4.2 Espace de travail

```bash
mkdir -p ~/apps/ugd-web-app
cd ~/apps/ugd-web-app
```

### 4.3 Docker Compose

`docker-compose.yml` :

```yaml
services:
  front-web:
    # Nom de l'organisation en minuscules, PAS le username personnel
    image: ghcr.io/team-work-collaboration/front-web:latest
    container_name: front-web-ugd
    restart: unless-stopped
    ports:
      - "127.0.0.1:9060:9060"     # joignable uniquement depuis le VPS (Nginx)
    labels:
      - "com.centurylinklabs.watchtower.enable=true"
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    cap_add:
      - CHOWN
      - SETGID
      - SETUID
      - NET_BIND_SERVICE
    mem_limit: 256m
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

Pourquoi `127.0.0.1:` devant le port : sans lui, Docker publie le port sur toutes les interfaces et **contourne le pare-feu UFW**. N'importe qui pourrait atteindre `http://IP:9060` en HTTP clair, sans passer par Nginx ni HTTPS.

### 4.4 Lancement

```bash
docker compose up -d
curl -I http://127.0.0.1:9060     # doit retourner HTTP/1.1 200 OK
docker ps                         # la colonne STATUS doit finir par (healthy)
```

---

## Étape 5 : Nginx reverse proxy

### 5.1 Fichier de configuration

```bash
sudo nano /etc/nginx/sites-available/ugd-web-app.conf
```

```nginx
# Redirection HTTP vers HTTPS
server {
    listen 80;
    listen [::]:80;
    server_name ugd-web-app.5.189.153.45.nip.io;    # remplacer par le vrai domaine
    return 301 https://$host$request_uri;
}

# HTTPS
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name ugd-web-app.5.189.153.45.nip.io;    # remplacer par le vrai domaine

    server_tokens off;

    access_log /var/log/nginx/ugd-web-app-access.log;
    error_log  /var/log/nginx/ugd-web-app-error.log;

    # En-têtes de sécurité
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    location / {
        proxy_pass http://127.0.0.1:9060;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Certificats (gérés par Certbot)
    ssl_certificate     /etc/letsencrypt/live/ugd-web-app.5.189.153.45.nip.io/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/ugd-web-app.5.189.153.45.nip.io/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
}
```

Le dossier `live/<nom>` doit porter **exactement le nom du certificat** émis par Certbot (voir `sudo certbot certificates`). Une incohérence entre le chemin du fichier `.conf` et le nom réel du certificat est une cause fréquente d'erreur.

Si votre version de Nginx est antérieure à 1.25.1, remplacer `http2 on;` par `http2` dans la ligne `listen 443 ssl`.

### 5.2 Activation

```bash
sudo ln -s /etc/nginx/sites-available/ugd-web-app.conf /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

Règle : **jamais de `reload` sans `nginx -t` avant**. Un `reload` sur une configuration invalide peut laisser Nginx dans un état incohérent.

---

## Étape 6 : SSL avec Certbot

### 6.1 Génération

```bash
sudo certbot --nginx --expand -d ugd-web-app.5.189.153.45.nip.io
```

- Choisir **Redirect** (option 2) pour forcer le HTTPS.
- Le message `Could not automatically find a matching server block` est sans gravité tant que `Successfully received certificate` apparaît.

### 6.2 Chemins manuels si nécessaire

Si Certbot n'a pas mis à jour le fichier, corriger les deux lignes `ssl_certificate` et `ssl_certificate_key` avec le bon dossier `live/`, puis :

```bash
sudo nginx -t && sudo systemctl reload nginx
```

### 6.3 Vérification

```bash
echo | openssl s_client -servername ugd-web-app.5.189.153.45.nip.io \
  -connect ugd-web-app.5.189.153.45.nip.io:443 2>/dev/null \
  | openssl x509 -noout -subject -dates
```

### 6.4 Renouvellement automatique (à ne jamais oublier)

Un certificat Let's Encrypt dure 90 jours. Vérifier que le renouvellement fonctionne **maintenant**, pas dans trois mois :

```bash
sudo certbot renew --dry-run
systemctl list-timers | grep certbot
```

Le dry-run doit se terminer par `Congratulations, all simulated renewals succeeded`.

---

## Étape 7 : Watchtower

### Principe

Watchtower interroge GHCR à intervalle régulier. Quand le digest du tag `latest` change :
1. il télécharge la nouvelle image ;
2. il arrête l'ancien conteneur proprement (SIGTERM) ;
3. il recrée le conteneur avec la même configuration ;
4. il supprime l'ancienne image si `CLEANUP` est actif.

### Configuration recommandée

```yaml
services:
  watchtower:
    image: containrrr/watchtower
    container_name: watchtower
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /home/<utilisateur>/.docker/config.json:/config.json:ro
    environment:
      - WATCHTOWER_POLL_INTERVAL=60
      - WATCHTOWER_CLEANUP=true
      - WATCHTOWER_LABEL_ENABLE=true
```

Deux points de sécurité :
- **`WATCHTOWER_LABEL_ENABLE=true`** : Watchtower ne touche que les conteneurs portant le label `com.centurylinklabs.watchtower.enable=true`. Sans cela, il met à jour tout le serveur, y compris des services que vous ne vouliez pas toucher. Avant d'activer cette option sur un serveur existant, ajoutez le label à **tous** les conteneurs que vous voulez voir mis à jour, sinon ils seront ignorés.
- **Accès au socket Docker** : Watchtower a un contrôle total sur Docker, donc sur la machine. Gardez son image à jour et ne l'exposez jamais à un réseau.

### Logs de succès attendus

```bash
docker logs watchtower --tail 20
```

```
level=info msg="Found new ghcr.io/team-work-collaboration/front-web:latest image (7a443dc9cc8f)"
level=info msg="Stopping /front-web-ugd (9c514ee88abd) with SIGTERM"
level=info msg="Creating /front-web-ugd"
level=info msg="Session done" Failed=0 Scanned=9 Updated=1 notify=no
```

### Piège critique

Après tout changement de `docker login` (nouveau token, nouvelle organisation) :

```bash
docker restart watchtower
```

Watchtower ne lit `config.json` qu'à son démarrage.

---

## Sécurisation du serveur

À faire une fois par VPS, avant le premier déploiement.

### Pare-feu

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status verbose
```

Rappel : un port publié par Docker sans `127.0.0.1:` **ignore UFW**. C'est pourquoi la règle d'or sur la liaison locale est obligatoire.

### SSH

Dans `/etc/ssh/sshd_config` :

```text
PasswordAuthentication no
PermitRootLogin no
```

```bash
sudo sshd -t && sudo systemctl reload ssh
```

Gardez une seconde session SSH ouverte pendant le test, pour ne pas vous enfermer dehors.

### Protection contre le brute force

```bash
sudo apt install -y fail2ban unattended-upgrades
sudo systemctl enable --now fail2ban
sudo dpkg-reconfigure -plow unattended-upgrades
```

### Durcissement Nginx global

Dans `/etc/nginx/nginx.conf`, section `http {` :

```nginx
server_tokens off;
proxy_headers_hash_max_size 512;
proxy_headers_hash_bucket_size 128;
```

### Gestion des credentials

| Élément | Bonne pratique |
| :--- | :--- |
| PAT GHCR | Scope `read:packages`, expiration 90 jours, rotation planifiée |
| `~/.docker/config.json` | Droits `600` |
| Secrets GitHub | Régénérer si un collaborateur quitte le projet |
| Clés SSH | Une clé par personne, révoquer à chaque départ |

---

## Maintenance

### Calendrier

| Fréquence | Action |
| :--- | :--- |
| Chaque déploiement | Regarder les logs Watchtower : `Failed=0` |
| Chaque semaine | Lancer `scripts/check-vps.sh` |
| Chaque mois | `docker system df`, nettoyage si besoin ; vérifier `certbot certificates` |
| Tous les 90 jours | Renouveler le PAT GHCR, puis `docker login` et `docker restart watchtower` |
| Tous les 3 à 6 mois | Mettre à jour les images de base (`node`, `nginx:alpine`) en relançant un build, et `containrrr/watchtower` |
| Chaque trimestre | Tester un rollback pour s'assurer que la procédure marche |

### Nettoyage de l'espace disque

```bash
docker system df
docker image prune -f              # images orphelines
docker builder prune -f            # cache de build éventuel
```

Éviter `docker system prune -a --volumes` en production : il supprime aussi des volumes de données.

### Sauvegardes minimales

Rien de critique ne vit dans les conteneurs frontend, mais sauvegardez ce qui permet de reconstruire le serveur :

```bash
tar czf ~/backup-config-$(date +%F).tgz \
  ~/apps \
  /etc/nginx/sites-available \
  /etc/letsencrypt
```

Copiez l'archive hors du VPS. Elle contient des clés privées : droits `600` et jamais dans un dépôt Git.

---

## Rollback

Chaque build pousse deux tags : `latest` et le SHA du commit. Pour revenir en arrière :

1. Identifier le SHA stable : onglet **Packages** du dépôt GitHub, ou `git log`.
2. Modifier `docker-compose.yml` :
   ```yaml
   image: ghcr.io/team-work-collaboration/front-web:<sha-complet>
   ```
3. Appliquer :
   ```bash
   docker compose up -d
   ```
4. Watchtower ne touchera plus à ce conteneur tant qu'il pointe sur un tag figé dont le digest ne change pas.
5. Corriger le code, pousser, puis remettre `:latest` dans le compose.

Alternative sans toucher au serveur : sur GitHub, revenir au commit précédent avec `git revert`, puis `git push`. Le pipeline reconstruit et redéploie automatiquement.

---

## Scripts de vérification

Placez-les dans un dossier `scripts/` du dépôt, puis `chmod +x scripts/*.sh`. Ils ne modifient rien, ils signalent seulement.

Codes de sortie : `0` si tout est bon, `1` si au moins une erreur.

### `scripts/check-repo.sh` : à lancer avant chaque push

```bash
#!/usr/bin/env bash
# Vérifie la conformité du dépôt avec la Méthode Zéro-SSH.
set -u
FAIL=0
ok()   { echo "[OK]   $*"; }
ko()   { echo "[FAIL] $*"; FAIL=1; }
warn() { echo "[WARN] $*"; }

WF=".github/workflows/deploy.yml"

[ -f Dockerfile ]   && ok "Dockerfile présent"   || ko "Dockerfile manquant"
[ -f nginx.conf ]   && ok "nginx.conf présent"   || ko "nginx.conf manquant"
[ -f "$WF" ]        && ok "workflow présent"     || ko "workflow manquant ($WF)"

# .dockerignore
if [ -f .dockerignore ]; then
  grep -qE '^\.env' .dockerignore && ok ".dockerignore exclut .env" || ko ".dockerignore n'exclut pas .env"
else
  ko ".dockerignore manquant"
fi

# Aucun .env suivi par Git
if git ls-files --error-unmatch .env >/dev/null 2>&1; then
  ko ".env est suivi par Git : git rm --cached .env"
else
  ok "aucun .env commité"
fi

# Secrets en clair dans le dépôt
if git grep -nEI '(ghp_[A-Za-z0-9]{20,}|github_pat_[A-Za-z0-9_]{20,}|BEGIN (RSA |EC )?PRIVATE KEY)' -- . ':!scripts/check-repo.sh' >/dev/null 2>&1; then
  ko "motif de secret détecté dans le dépôt (git grep ghp_ / github_pat_ / PRIVATE KEY)"
else
  ok "aucun token ou clé privée détecté"
fi

# Workflow
if [ -f "$WF" ]; then
  grep -q 'secrets.GITHUB_TOKEN' "$WF" && ok "CI utilise GITHUB_TOKEN" || ko "CI n'utilise pas GITHUB_TOKEN"
  grep -qE 'secrets\.(PAT|GHCR_PAT|GH_PAT|CR_PAT)' "$WF" && ko "un PAT est référencé dans le workflow" || ok "aucun PAT dans le workflow"
  grep -q 'packages: write' "$WF" && ok "permission packages: write présente" || ko "permission packages: write manquante"
  grep -q 'tr \[:upper:\] \[:lower:\]' "$WF" && ok "nom d'image forcé en minuscules" || warn "pas de mise en minuscules du nom d'image"
  grep -q 'github.sha' "$WF" && ok "tag SHA présent (rollback possible)" || warn "pas de tag SHA : rollback impossible"
fi

# Dockerfile
if [ -f Dockerfile ]; then
  grep -q 'AS builder' Dockerfile && ok "build multi-étapes" || warn "Dockerfile non multi-étapes"
  grep -qi 'HEALTHCHECK' Dockerfile && ok "HEALTHCHECK présent" || warn "pas de HEALTHCHECK"
  grep -qE '^FROM .*:latest' Dockerfile && warn "image de base en :latest, préférez une version fixe"
  grep -qE 'ARG .*(SECRET|PASSWORD|TOKEN|PRIVATE)' Dockerfile && ko "ARG sensible dans le Dockerfile (visible dans l'image)" || ok "aucun ARG sensible"
fi

echo
[ "$FAIL" -eq 0 ] && echo "Résultat : conforme." || echo "Résultat : corrigez les [FAIL] avant de pousser."
exit "$FAIL"
```

### `scripts/check-image.sh` : à lancer après un déploiement

```bash
#!/usr/bin/env bash
# Usage : ./scripts/check-image.sh <nom-conteneur> [texte-attendu]
# Exemple : ./scripts/check-image.sh front-web-ugd auth.tondomaine.com
set -u
C="${1:?Usage: $0 <conteneur> [texte-attendu]}"
EXPECT="${2:-}"
FAIL=0
ok()   { echo "[OK]   $*"; }
ko()   { echo "[FAIL] $*"; FAIL=1; }

docker inspect "$C" >/dev/null 2>&1 || { echo "[FAIL] conteneur $C introuvable"; exit 1; }

STATE=$(docker inspect -f '{{.State.Status}}' "$C")
[ "$STATE" = "running" ] && ok "conteneur en cours d'exécution" || ko "état : $STATE"

HEALTH=$(docker inspect -f '{{if .State.Health}}{{.State.Health.Status}}{{else}}none{{end}}' "$C")
case "$HEALTH" in
  healthy) ok "healthcheck : healthy" ;;
  none)    echo "[WARN] aucun healthcheck défini" ;;
  *)       ko "healthcheck : $HEALTH" ;;
esac

# Aucun secret évident dans le bundle servi
if docker exec "$C" sh -c 'grep -rEil "(client_secret|password|BEGIN (RSA |EC )?PRIVATE KEY|ghp_|github_pat_)" /usr/share/nginx/html' 2>/dev/null | grep -q .; then
  ko "motif de secret trouvé dans le bundle public"
else
  ok "aucun motif de secret dans le bundle"
fi

# Injection des variables
if [ -n "$EXPECT" ]; then
  if docker exec "$C" sh -c "grep -rl '$EXPECT' /usr/share/nginx/html/assets" 2>/dev/null | grep -q .; then
    ok "la valeur attendue ($EXPECT) est présente dans le bundle"
  else
    ko "la valeur attendue ($EXPECT) est absente : secrets GitHub mal injectés ?"
  fi
fi

exit "$FAIL"
```

### `scripts/check-vps.sh` : audit hebdomadaire du serveur

```bash
#!/usr/bin/env bash
# Usage : ./scripts/check-vps.sh <domaine> [conteneur]
# Exemple : ./scripts/check-vps.sh ugd-web-app.5.189.153.45.nip.io front-web-ugd
set -u
DOMAIN="${1:?Usage: $0 <domaine> [conteneur]}"
CONTAINER="${2:-}"
FAIL=0
ok()   { echo "[OK]   $*"; }
ko()   { echo "[FAIL] $*"; FAIL=1; }
warn() { echo "[WARN] $*"; }

echo "== Authentification GHCR =="
CFG="$HOME/.docker/config.json"
if grep -q 'ghcr.io' "$CFG" 2>/dev/null; then ok "docker login ghcr.io présent"; else ko "pas de docker login ghcr.io"; fi
PERM=$(stat -c %a "$CFG" 2>/dev/null || echo "?")
[ "$PERM" = "600" ] && ok "config.json en 600" || warn "config.json en $PERM (attendu 600)"

echo; echo "== Watchtower =="
if docker ps --format '{{.Names}}' | grep -qx watchtower; then
  ok "watchtower actif"
  if docker logs watchtower --since 24h 2>&1 | grep -qiE '403|unauthorized|auth: not present'; then
    ko "erreurs d'authentification dans les logs Watchtower (PAT expiré ? redémarrer après docker login)"
  else
    ok "aucune erreur d'authentification sur 24h"
  fi
else
  ko "watchtower non démarré"
fi

echo; echo "== Ports exposés sur Internet =="
EXPOSED=$(ss -tlnH | awk '{print $4}' | grep -E '^(0\.0\.0\.0|\[::\]|\*):' | sed 's/.*://' | sort -un)
for p in $EXPOSED; do
  case "$p" in
    22|80|443) ok "port $p ouvert (attendu)" ;;
    *)         ko "port $p écoute sur toutes les interfaces : lier à 127.0.0.1 ?" ;;
  esac
done

echo; echo "== Pare-feu =="
if command -v ufw >/dev/null 2>&1; then
  sudo ufw status 2>/dev/null | grep -q 'Status: active' && ok "UFW actif" || ko "UFW inactif"
else
  warn "ufw non installé"
fi

echo; echo "== Nginx =="
sudo nginx -t >/dev/null 2>&1 && ok "nginx -t valide" || ko "nginx -t en erreur"

echo; echo "== Certificat SSL =="
END=$(echo | openssl s_client -servername "$DOMAIN" -connect "$DOMAIN:443" 2>/dev/null | openssl x509 -noout -enddate 2>/dev/null | cut -d= -f2)
if [ -n "$END" ]; then
  DAYS=$(( ( $(date -d "$END" +%s) - $(date +%s) ) / 86400 ))
  if   [ "$DAYS" -lt 7 ];  then ko "certificat expire dans $DAYS jours"
  elif [ "$DAYS" -lt 21 ]; then warn "certificat expire dans $DAYS jours (renouvellement auto en retard ?)"
  else ok "certificat valide encore $DAYS jours"
  fi
else
  ko "impossible de lire le certificat de $DOMAIN"
fi
systemctl list-timers 2>/dev/null | grep -q certbot && ok "timer de renouvellement Certbot présent" || warn "timer Certbot introuvable"

if [ -n "$CONTAINER" ]; then
  echo; echo "== Conteneur $CONTAINER =="
  STATE=$(docker inspect -f '{{.State.Status}}' "$CONTAINER" 2>/dev/null || echo "absent")
  [ "$STATE" = "running" ] && ok "en cours d'exécution" || ko "état : $STATE"
  BIND=$(docker port "$CONTAINER" 2>/dev/null)
  echo "$BIND" | grep -q '0.0.0.0' && ko "port publié sur 0.0.0.0 : $BIND" || ok "port non exposé publiquement"
fi

echo; echo "== Disque =="
USE=$(df / --output=pcent | tail -1 | tr -dc '0-9')
if   [ "$USE" -ge 90 ]; then ko "disque à ${USE}%"
elif [ "$USE" -ge 75 ]; then warn "disque à ${USE}% : docker image prune -f"
else ok "disque à ${USE}%"
fi

echo
[ "$FAIL" -eq 0 ] && echo "Résultat : serveur conforme." || echo "Résultat : traitez les [FAIL]."
exit "$FAIL"
```

### Où les brancher

| Script | Moment | Automatisation possible |
| :--- | :--- | :--- |
| `check-repo.sh` | Avant `git push` | Hook Git `pre-push`, ou étape au début du workflow |
| `check-image.sh` | Après un déploiement | Manuel, ou après un `docker compose up -d` |
| `check-vps.sh` | Chaque semaine | `cron` avec envoi du résultat par mail ou vers un canal de messagerie |

Exemple de hook local :

```bash
printf '#!/usr/bin/env bash\n./scripts/check-repo.sh\n' > .git/hooks/pre-push
chmod +x .git/hooks/pre-push
```

---

## Dépannage

### 1. Keycloak : 403 Forbidden

**Symptôme :** l'application n'obtient pas de token.

**Causes probables :**
- variables mal injectées (contrôler avec `check-image.sh`) ;
- Web Origins non configurés dans Keycloak.

**Solution :**
1. Keycloak, Realm, Clients, client frontend.
2. Ajouter `https://ugd-web-app.5.189.153.45.nip.io` dans **Web Origins**.
3. Ajouter `https://ugd-web-app.5.189.153.45.nip.io/*` dans **Valid Redirect URIs**.
4. Sauvegarder et retester.

Évitez `*` comme Web Origin ou Redirect URI en production : cela annule la protection.

### 2. GHCR : image not found

**Symptôme :** `failed to resolve reference "ghcr.io/<user>/front-web:latest": not found`

**Cause :** confusion entre le nom d'utilisateur personnel et l'organisation propriétaire du dépôt.

**Solution :**
```yaml
image: ghcr.io/team-work-collaboration/front-web:latest
```

### 3. Watchtower : 403 Forbidden ou auth: not present

**Cause :** PAT expiré, révoqué, ou non autorisé via SSO.

**Solution :**
1. `echo "TON_PAT" | docker login ghcr.io -u <utilisateur-github> --password-stdin`
2. `docker restart watchtower` (obligatoire)
3. Si l'erreur persiste : GitHub, Settings, Developer settings, Personal access tokens, **Configure SSO**.

### 4. Certbot : Could not automatically find a matching server block

**Cause :** normal avec des fichiers de configuration personnalisés.

**Solution :** aucune si les chemins `ssl_certificate` sont déjà écrits à la main et corrects. Faire `sudo nginx -t && sudo systemctl reload nginx`.

### 5. Le navigateur affiche "Non sécurisé"

**Cause probable :** cache du navigateur.

**Solution :**
1. Fenêtre de navigation privée.
2. Taper explicitement `https://` devant l'adresse.
3. Sinon, contrôle avec `openssl` (étape 6.3).

### 6. Nginx : could not build optimal proxy_headers_hash

Ajouter dans `/etc/nginx/nginx.conf`, section `http {` :

```nginx
proxy_headers_hash_max_size 512;
proxy_headers_hash_bucket_size 128;
```

Puis `sudo nginx -t && sudo systemctl reload nginx`.

### 7. Le build GitHub échoue avec "VITE_... est vide"

**Cause :** un secret GitHub n'existe pas ou son nom est mal orthographié (la casse compte).

**Solution :** Settings, Secrets and variables, Actions : comparer chaque nom avec ceux du workflow et du Dockerfile. Relancer ensuite avec un commit vide :
```bash
git commit --allow-empty -m "ci: trigger rebuild"
git push
```

### 8. Le déploiement ne se fait pas alors que le build est vert

À vérifier dans l'ordre :
1. L'image existe-t-elle dans GHCR avec le bon nom ?
2. `docker logs watchtower --tail 50` : erreurs d'authentification ?
3. Le conteneur porte-t-il le label `com.centurylinklabs.watchtower.enable=true` (si `LABEL_ENABLE` est actif) ?
4. Le conteneur est-il épinglé sur un SHA (suite à un rollback) au lieu de `latest` ?

---

## Comparaison avec la méthode classique

| Critère | Classique (Next.js / NestJS) | Zéro-SSH (statique + GHCR) |
| :--- | :--- | :--- |
| Image finale | `node:alpine`, exécute `node server.js` | `nginx:alpine`, sert des fichiers |
| Processus en production | Serveur Node.js actif | Nginx passif |
| Variables d'environnement | Build et/ou runtime | Build uniquement (`build-args`) |
| Routage Nginx du VPS | Complexe (`/api` vers backend, `/` vers frontend) | Simple (un `proxy_pass` vers le conteneur) |
| Poids de l'image | 200 à 400 Mo | 25 à 40 Mo |
| RAM | Élevée (moteur V8) | Très faible |
| Token du CI | PAT stocké dans les secrets | `GITHUB_TOKEN` éphémère |
| Déploiement | Script SSH ou manuel | Watchtower automatique |
| Surface d'attaque | Node, npm, code source | Nginx et fichiers statiques |

Cette méthode convient aux **applications statiques** (SPA, Storybook, sites générés). Pour un backend avec des secrets d'exécution (base de données, clés d'API), les secrets ne doivent plus passer par `build-args` : utilisez des variables d'environnement au runtime ou un gestionnaire de secrets, et ne les mettez jamais dans l'image.

---

## Aide-mémoire

```bash
# === VPS ===
echo "TON_PAT" | docker login ghcr.io -u <utilisateur-github> --password-stdin
chmod 600 ~/.docker/config.json
cd ~/apps/ugd-web-app && docker compose up -d
docker ps
docker logs watchtower --tail 20
docker restart watchtower           # après tout changement de token

# === Nginx ===
sudo nginx -t && sudo systemctl reload nginx

# === Certbot ===
sudo certbot --nginx --expand -d ugd-web-app.5.189.153.45.nip.io
sudo certbot certificates
sudo certbot renew --dry-run
sudo certbot delete --cert-name ugd-web-app.5.189.153.45.nip.io

# === Contrôles ===
./scripts/check-repo.sh
./scripts/check-image.sh front-web-ugd auth.tondomaine.com
./scripts/check-vps.sh ugd-web-app.5.189.153.45.nip.io front-web-ugd

# === GitHub ===
git commit --allow-empty -m "ci: trigger rebuild" && git push
```

---

## Historique des versions

| Version | Date | Changements |
| :--- | :--- | :--- |
| 1.0 | 2026-10-31 | Version initiale (déploiements Havilla Storybook et UGD Web App) |
| 2.0 | 2026-12-01 | Méthode nommée Zéro-SSH, règles d'or, sécurisation du serveur, maintenance, rollback, scripts de vérification |

## Références

- [GitHub Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
- [Watchtower](https://containrrr.dev/watchtower/)
- [Certbot](https://certbot.eff.org/)
- [Nginx proxy module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
