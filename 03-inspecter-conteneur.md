# Module 3 : Inspecter un conteneur

## Pourquoi inspecter ?
Quand tu ne sais pas comment un conteneur est configuré (BD, ports, mots de passe, réseaux), `docker inspect` te donne **tout**.

## La commande de base

```bash
docker inspect <nom-ou-id-conteneur>
```

Ça retourne un gros JSON. C'est trop long à lire. On utilise `--format` pour extraire ce qu'on veut.

## Extraire les variables d'environnement

C'est la technique la plus utile : les mots de passe, hôtes BD, noms de base sont dans les variables d'environnement.

```bash
# TOUTES les variables d'environnement
docker inspect <conteneur> --format '{{range .Config.Env}}{{println .}}{{end}}'
```

### Filtrer les variables intéressantes
```bash
# Variables liées à la BD
docker inspect <conteneur> --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -iE 'DB_|DATABASE|POSTGRES|MYSQL|MONGO|REDIS|PASSWORD|USER|HOST|PORT'
```

### Exemples concrets

Pour un conteneur **PostgreSQL** :
```bash
docker inspect taskflow-db --format '{{range .Config.Env}}{{println .}}{{end}}'
# Résultat typique :
# POSTGRES_DB=taskflow
# POSTGRES_USER=taskflow_user
# POSTGRES_PASSWORD=secret123
```

Pour un conteneur **applicatif** (API) :
```bash
docker inspect taskflow-api --format '{{range .Config.Env}}{{println .}}{{end}}'
# Résultat typique :
# DB_HOST=taskflow-db
# DB_PORT=5432
# DB_NAME=taskflow
# DB_USER=taskflow_user
# DB_PASSWORD=xxx
```

Pour **pgAdmin** :
```bash
docker inspect <conteneur-pgadmin> --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -iE 'EMAIL|PASS'
# Résultat typique :
# PGADMIN_DEFAULT_EMAIL=admin@example.com
# PGADMIN_DEFAULT_PASSWORD=monmotdepasse
```

## Autres informations utiles

### Voir les réseaux du conteneur
```bash
docker inspect <conteneur> --format '{{json .NetworkSettings.Networks}}' | python3 -m json.tool
```

### Voir les volumes montés
```bash
docker inspect <conteneur> --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{println ""}}{{end}}'
```

### Voir l'adresse IP interne
```bash
docker inspect <conteneur> --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'
```

### Voir la commande de démarrage
```bash
docker inspect <conteneur> --format '{{.Config.Cmd}}'
```

## Raccourci : `docker exec` + commande

Parfois c'est plus rapide d'exécuter une commande directement dans le conteneur :

```bash
# Lister les bases PostgreSQL
docker exec -it <conteneur-postgres> psql -U <utilisateur> -c "\l"

# Lister les bases MySQL
docker exec -it <conteneur-mysql> mysql -u root -p -e "SHOW DATABASES;"

# Lister les bases MongoDB
docker exec -it <conteneur-mongo> mongosh --eval "db.adminCommand('listDatabases')"
```

## Exercice
1. Inspecte un conteneur PostgreSQL de ton VPS pour trouver le nom de la BD, l'utilisateur et le mot de passe.
2. Inspecte le conteneur API du même projet pour vérifier qu'il pointe bien vers ce PostgreSQL.
3. Compare les deux : le `DB_HOST` de l'API correspond-il au nom du conteneur PostgreSQL ?
