# Docker Deployment

This repo is prepared for source-based Docker deployment, so custom changes are built into the `one-api-custom` image on the server.

## First Deploy

```bash
git clone https://github.com/michael7931/one-api.git /opt/one-api
cd /opt/one-api
cp .env.production.example .env.production
```

Edit `.env.production` and replace the password and secret placeholders.
Do not deploy with values that start with `replace-with-`.

```bash
docker compose --env-file .env.production -f docker-compose.prod.yml up -d --build
docker compose --env-file .env.production -f docker-compose.prod.yml ps
docker compose --env-file .env.production -f docker-compose.prod.yml logs -f one-api
```

The service listens on host port `ONE_API_HOST_PORT`, default `3000`. The initial web login is `root` / `123456`; change it immediately after first login.

If the server cannot build from source because image or package downloads are slow, deploy the prebuilt image first:

```bash
docker compose --env-file .env.production -f docker-compose.image.yml up -d
```

## Upgrade After Custom Development

```bash
cd /opt/one-api
git pull
docker compose --env-file .env.production -f docker-compose.prod.yml up -d --build
```

## Data

Persistent files are stored under:

- `./data/mysql`
- `./data/redis`
- `./data/oneapi`
- `./logs`

Do not commit `.env.production`, `data`, or `logs`.
