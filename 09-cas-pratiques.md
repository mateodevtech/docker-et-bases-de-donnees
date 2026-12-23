# Module 9 : Cas pratiques

## Cas 1 : Trouver la BD d'un projet sans conteneur BD propre

### Situation
- Le projet `invoicehub` tourne sur le VPS
- Deux conteneurs : `invoicehub-api-1` et `invoicehub-preprod-api-1`
- Pas de conteneur BD propre visible dans `docker ps`

### Résolution étape par étape

```bash
# 1. Chercher un conteneur BD propre
docker ps --format "table {{.Names}}\t{{.Image}}" | grep -i invoicehub
# → Aucune BD, seulement les conteneurs API

# 2. Inspecter l'API pour trouver sa config BD
docker inspect invoicehub-api-1 --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -iE 'DB_|DATABASE|POSTGRES|HOST|PORT|USER|PASS'
# → Donne le host, le port, le nom de la BD et les credentials

# 3. Se connecter à la BD trouvée
docker exec -it <conteneur-bd-trouvé> psql -U <utilisateur> -d <nom-base> -c "\dt"

# 4. Accéder via pgAdmin
# → Récupérer les credentials pgAdmin :
docker inspect <conteneur-pgadmin> --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -iE 'EMAIL|PASS'
# → Se connecter à http://<IP>:<port-pgadmin>
# → Ajouter le serveur avec les infos trouvées à l'étape 2
```

---

## Cas 2 : Un conteneur redémarre en boucle

### Situation
```
fa94c35868cf   taskflow-worker   Restarting (1) 55 seconds ago
```

### Résolution

```bash
# 1. Voir les logs
docker logs taskflow-worker --tail 50

# 2. Voir le code de sortie
docker inspect taskflow-worker --format '{{.State.ExitCode}}'
# Code 1 = erreur applicative, 137 = OOM killed, 139 = segfault

# 3. Vérifier la mémoire
docker stats taskflow-worker --no-stream

# 4. Vérifier les dépendances (BD, Redis, etc.)
docker inspect taskflow-worker --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -iE 'DB_|REDIS|HOST'
# → Vérifier que les services dépendants tournent
```

---

## Cas 3 : pgAdmin ne peut pas se connecter à un serveur PostgreSQL

### Situation
pgAdmin affiche : "could not translate host name to address"

### Résolution

```bash
# 1. Vérifier les réseaux des deux conteneurs
docker inspect <conteneur-pgadmin> --format '{{range $k, $v := .NetworkSettings.Networks}}{{$k}}{{println ""}}{{end}}'
docker inspect <conteneur-postgres> --format '{{range $k, $v := .NetworkSettings.Networks}}{{$k}}{{println ""}}{{end}}'

# 2. S'ils ne partagent pas de réseau, les connecter
docker network connect <réseau-commun> <conteneur-pgadmin>

# 3. Ou utiliser l'IP interne du conteneur PostgreSQL
docker inspect <conteneur-postgres> --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'
# → Utiliser cette IP comme Host dans pgAdmin
```

---

## Cas 4 : Trouver toutes les BD d'un VPS

### Script complet

```bash
#!/bin/bash
echo "=== BASES DE DONNÉES SUR CE VPS ==="
echo ""

echo "--- Conteneurs PostgreSQL ---"
docker ps --format "{{.Names}}\t{{.Image}}\t{{.Ports}}" | grep -i postgres
echo ""

echo "--- Conteneurs MySQL ---"
docker ps --format "{{.Names}}\t{{.Image}}\t{{.Ports}}" | grep -i mysql
echo ""

echo "--- Conteneurs MongoDB ---"
docker ps --format "{{.Names}}\t{{.Image}}\t{{.Ports}}" | grep -i mongo | grep -v express
echo ""

echo "--- Conteneurs Redis ---"
docker ps --format "{{.Names}}\t{{.Image}}\t{{.Ports}}" | grep -i redis
echo ""

echo "--- Interfaces d'administration ---"
docker ps --format "{{.Names}}\t{{.Image}}\t{{.Ports}}" | grep -iE "pgadmin|phpmyadmin|mongo-express|adminer"
```

---

## Cas 5 : Déployer un projet complet "taskflow" (API + BD + Redis)

### Situation
Tu veux déployer un projet Django nommé "taskflow" avec PostgreSQL et Redis sur ton VPS via Docker.

### docker-compose.yml

```yaml
version: "3.8"

services:
  api:
    build: .
    container_name: taskflow-api
    restart: unless-stopped
    ports:
      - "127.0.0.1:8085:8000"
    environment:
      DB_HOST: taskflow-db
      DB_PORT: 5432
      DB_NAME: taskflow
      DB_USER: taskflow_user
      DB_PASSWORD: ${DB_PASSWORD}
      REDIS_URL: redis://taskflow-redis:6379/0
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    networks:
      - taskflow-net

  db:
    image: postgres:16-alpine
    container_name: taskflow-db
    restart: unless-stopped
    environment:
      POSTGRES_DB: taskflow
      POSTGRES_USER: taskflow_user
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - taskflow-db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U taskflow_user -d taskflow"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - taskflow-net

  redis:
    image: redis:7-alpine
    container_name: taskflow-redis
    restart: unless-stopped
    networks:
      - taskflow-net

  worker:
    build: .
    container_name: taskflow-worker
    command: celery -A config worker -l info
    restart: unless-stopped
    environment:
      DB_HOST: taskflow-db
      DB_PORT: 5432
      DB_NAME: taskflow
      DB_USER: taskflow_user
      DB_PASSWORD: ${DB_PASSWORD}
      REDIS_URL: redis://taskflow-redis:6379/0
    depends_on:
      - db
      - redis
    networks:
      - taskflow-net

volumes:
  taskflow-db-data:

networks:
  taskflow-net:
    driver: bridge
```

### .env

```bash
DB_PASSWORD=un_mot_de_passe_tres_fort_ici
```

### Déployer

```bash
cd /root/taskflow
docker compose up -d

# Vérifier
docker ps --filter "name=taskflow"
# taskflow-api      Up (healthy)
# taskflow-db       Up (healthy)
# taskflow-redis    Up
# taskflow-worker   Up

# Exécuter les migrations
docker exec -it taskflow-api python manage.py migrate

# Vérifier les tables
docker exec -it taskflow-db psql -U taskflow_user -d taskflow -c "\dt"
```

### Configurer le reverse proxy dans 1Panel

1. **Websites** → **Create** → **Reverse Proxy**
2. Domain : `taskflow.mondomaine.com`
3. Proxy : `http://127.0.0.1:8085`
4. HTTPS → Let's Encrypt

### Configurer la sauvegarde

```bash
# Cron de sauvegarde quotidienne
docker exec -t taskflow-db pg_dump -U taskflow_user taskflow | gzip > /root/backups/taskflow-$(date +%Y%m%d).sql.gz
```

Ou via 1Panel : **Cronjobs** → **Backup** → Database.

## Exercice final
Crée un fichier `inventaire-bd.md` sur ton VPS avec :
- La liste de tous les projets
- Pour chaque projet : le nom de la BD, le type (PostgreSQL/MySQL/MongoDB), le conteneur, et comment y accéder
