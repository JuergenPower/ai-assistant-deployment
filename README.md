# Deployment and Testing

## Local Testing

1. Repo parent directory: `docker compose -f docker-compose.dev.yml up --build`
2. => http://localhost:8080

If the image rebuild does not work as expected:

`docker compose -f docker-compose.dev.yml up --build --force-recreate`

### Database Migration

`docker compose -f docker-compose.dev.yml exec -it backend python -m alembic upgrade head`

### Admin User Creation

`docker compose -f docker-compose.dev.yml exec -it backend python -m auth.create_admin`

### User Creation

`docker compose -f docker-compose.dev.yml  exec -it backend python -m auth.create_user`

## Server Deployment

1. Run deployment workflows => new docker images
2. `scp docker-compose.prod.yml Caddyfile .env admin@85.215.189.16:/opt/ai-investigation-assistant/`
3. `ssh admin@85.215.189.16`
4. `sudo chmod 600 /opt/ai-investigation-assistant/.env` (.env based on .env example from the backend repository)
5. `cd /opt/ai-investigation-assistant`
6. `sudo docker compose -f docker-compose.prod.yml pull`
7. `sudo docker compose -f docker-compose.prod.yml up -d`

### Database Migration

`docker compose -f docker-compose.prod.yml  exec -it backend python -m alembic upgrade head`

### Admin User Creation

`docker compose -f docker-compose.prod.yml exec -it backend python -m auth.create_admin`

### User Creation

`docker compose -f docker-compose.prod.yml exec -it backend python -m auth.create_user`