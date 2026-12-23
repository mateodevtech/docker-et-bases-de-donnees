# Module 10 : Aide-mémoire (Cheat Sheet)

## Lister

```bash
# Conteneurs actifs
docker ps

# Conteneurs actifs, format compact
docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Ports}}\t{{.Status}}"

# Seulement les BD
docker ps --format "{{.Names}}\t{{.Image}}" | grep -iE "postgres|mysql|mongo|redis"

# Conteneurs d'un projet
docker ps --filter "name=clepope"

# Réseaux
docker network ls

# Volumes
docker volume ls
```

## Inspecter

```bash
# Variables d'environnement (mots de passe, config BD)
docker inspect <conteneur> --format '{{range .Config.Env}}{{println .}}{{end}}'

# Filtrer les variables BD
docker inspect <conteneur> --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -iE 'DB_|DATABASE|POSTGRES|MYSQL|MONGO|USER|PASS|HOST|PORT'

# IP interne
docker inspect <conteneur> --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'

# Réseaux
docker inspect <conteneur> --format '{{range $k, $v := .NetworkSettings.Networks}}{{$k}}: {{$v.IPAddress}}{{println ""}}{{end}}'

# Volumes montés
docker inspect <conteneur> --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{println ""}}{{end}}'
```

## Se connecter aux BD

```bash
# PostgreSQL
docker exec -it <conteneur> psql -U <user> -d <base>

# MySQL
docker exec -it <conteneur> mysql -u <user> -p

# MongoDB
docker exec -it <conteneur> mongosh

# Redis
docker exec -it <conteneur> redis-cli
```

## Commandes psql (dans PostgreSQL)

```
\l          Lister les bases
\c base     Se connecter à une base
\dt         Lister les tables
\dt+        Tables avec taille
\d table    Décrire une table
\du         Lister les utilisateurs
\q          Quitter
```

## Sauvegardes

```bash
# Dump PostgreSQL
docker exec -t <conteneur> pg_dump -U <user> <base> > backup.sql

# Dump MySQL
docker exec -t <conteneur> mysqldump -u <user> -p <base> > backup.sql

# Dump MongoDB
docker exec -t <conteneur> mongodump --db <base> --archive > backup.archive
```

## Réseau

```bash
# Connecter deux conteneurs
docker network connect <réseau> <conteneur>

# Tester la connectivité
docker exec -it <conteneur> ping <autre-conteneur> -c 3

# Tester un port
docker exec -it <conteneur> sh -c "nc -zv <hôte> <port>"
```

## pgAdmin

```bash
# Trouver les credentials
docker inspect <pgadmin> --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -iE 'EMAIL|PASS'
```

## 1Panel

```bash
1pctl user-info     # URL + identifiants
1pctl reset         # Reset mot de passe admin
```

## Logs

```bash
# Dernières 50 lignes
docker logs <conteneur> --tail 50

# Suivre en temps réel
docker logs <conteneur> -f

# Avec timestamps
docker logs <conteneur> -t --tail 20
```

## Tunnel SSH (accès local depuis ton Mac)

```bash
# pgAdmin sur port 5560
ssh -L 5560:127.0.0.1:5560 root@<IP-VPS>

# PostgreSQL sur port 5432
ssh -L 5432:127.0.0.1:5432 root@<IP-VPS>
```
Puis ouvrir `localhost:<port>` dans le navigateur ou ton client BD.
