# Module 4 : Trouver la base de données d'un projet

## La méthode en 4 étapes

Quand tu arrives sur un VPS avec plein de projets Docker et que tu dois trouver la BD d'un projet précis :

### Étape 1 : Chercher un conteneur BD au nom du projet

```bash
docker ps --format "table {{.Names}}\t{{.Image}}" | grep -i "<nom-projet>"
```

**Exemple :**
```bash
docker ps --format "table {{.Names}}\t{{.Image}}" | grep -i "taskflow"
# taskflow-api-db-1          postgres:16-alpine      ← BD trouvée !
# taskflow-api-redis-1       redis:alpine
# taskflow-api-app-1         taskflow-api-app
```

Si tu vois un conteneur `postgres`, `mysql` ou `mongo` avec le nom du projet → c'est sa BD.

### Étape 2 : Si aucune BD propre, inspecter l'application

Certains projets n'ont pas leur propre conteneur BD (ils partagent une BD gérée par le panel).

```bash
docker inspect <conteneur-api-du-projet> --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -iE 'DB_|DATABASE|POSTGRES|MYSQL|MONGO|HOST|PORT|USER|PASS'
```

**Exemple avec un projet "invoicehub" sans BD propre :**
```bash
docker inspect invoicehub-api-1 --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -iE 'DB_|DATABASE|HOST'
# DB_HOST=1Panel-postgresql-abcd
# DB_NAME=invoicehub
# DB_PORT=5432
```

→ invoicehub utilise le PostgreSQL partagé installé via 1Panel.

### Étape 3 : Vérifier le fichier `.env` ou `docker-compose.yml`

Si `docker inspect` ne suffit pas, regarde les fichiers de config du projet :

```bash
# Trouver le dossier du projet
find / -maxdepth 4 -name "docker-compose.yml" 2>/dev/null | grep -i "<nom-projet>"

# Lire le .env
cat /chemin/du/projet/.env | grep -iE 'DB_|DATABASE|POSTGRES'

# Lire le docker-compose.yml
cat /chemin/du/projet/docker-compose.yml
```

### Étape 4 : Vérifier que la BD existe

Une fois que tu connais l'hôte et l'utilisateur :

```bash
# PostgreSQL
docker exec -it <conteneur-postgres> psql -U <utilisateur> -c "\l"

# MySQL
docker exec -it <conteneur-mysql> mysql -u <utilisateur> -p -e "SHOW DATABASES;"

# MongoDB
docker exec -it <conteneur-mongo> mongosh --eval "db.adminCommand('listDatabases')"
```

## Schéma de décision

```
Le projet a-t-il un conteneur BD propre ?
├── OUI → docker inspect ce conteneur → credentials
└── NON → docker inspect le conteneur API du projet
         ├── DB_HOST = nom d'un autre conteneur → BD partagée
         ├── DB_HOST = localhost/127.0.0.1 → BD sur l'hôte (1Panel)
         └── DB_HOST = IP externe → BD hébergée ailleurs
```

## Exercice
Sur ton VPS, choisis 3 projets et trouve la BD de chacun :
1. Un projet avec sa propre BD (facile)
2. Un projet sans BD propre — BD partagée (moyen)
3. Un projet dont tu ne connais rien — cherche dans docker-compose ou .env (difficile)
