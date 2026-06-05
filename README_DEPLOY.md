# Deploiement Boursa — VPS Docker

Stack : Astro SSR (web) + Laravel (api) + Postgres/PostGIS + Redis + MinIO + nginx + Caddy.
Domaines : boursa.x (web), api.boursa.x (api), media.boursa.x (images).

## 1. VPS
Hetzner CX22 (~4 EUR/mois), Ubuntu 24.04. Noter l'IP.

## 2. DNS (FreeDNS / Open Domains)
3 enregistrements A vers l'IP : boursa.<dom>, api.boursa.<dom>, media.boursa.<dom>

## 3. Docker
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER

## 4. Cloner (meme arborescence)
cd ~/projects/boursa ; git clone <url> boursa-api ; git clone <url> boursa-web ; git clone <url> docker

## 5. .env
docker/.env : cp .env.prod.example .env  (domaines, mots de passe, PUBLIC_API_URL, PUBLIC_SITE_URL)
boursa-api/.env : cp .env.prod.example .env  (memes mots de passe, APP_URL, AWS_URL=https://media.<dom>/boursa-media)
APP_KEY : docker run --rm -v "$PWD":/app -w /app php:8.4-cli-alpine php artisan key:generate --show

## 6. Lancer
docker compose -f docker-compose.prod.yml --env-file .env build
docker compose -f docker-compose.prod.yml --env-file .env up -d

## 7. Init
docker compose -f docker-compose.prod.yml exec api php artisan migrate --force
docker compose -f docker-compose.prod.yml exec api php artisan config:cache

## 8. MinIO
Creer bucket boursa-media en lecture PUBLIQUE (sinon images invisibles).

## 9. Verifs
web charge en HTTPS, api repond JSON, images depuis media.<dom>, OTP dans logs api.

## Deploiements suivants
API : git pull + docker compose restart api queue
Web : git pull + docker compose build web && up -d web
