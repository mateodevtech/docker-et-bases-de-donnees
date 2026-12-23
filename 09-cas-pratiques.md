# Module 9 : Cas pratiques

## Cas 1 : Trouver la BD de clepope (ce qu'on a fait ensemble)

### Situation
- Le projet `clepope` tourne sur le VPS
- Deux conteneurs : `clepope-api-api-1` et `clepope-api-preprod-api-1`
- Pas de conteneur BD propre visible dans `docker ps`

### Résolution étape par étape

```bash
# 1. Chercher un conteneur BD propre
docker ps --format "table {{.Names}}\t{{.Image}}" | grep -i clepope
# → Aucune BD, seulement les conteneurs API

# 2. Inspecter l'API pour trouver sa config BD
docker inspect clepope-api-api-1 --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -iE 'DB_|DATABASE|POSTGRES|HOST|PORT|USER|PASS'
# → Donne le host, le port, le nom de la BD et les credentials

# 3. Se connecter à la BD trouvée
docker exec -it <conteneur-bd-trouvé> psql -U <utilisateur> -d <nom-base> -c "\dt"

# 4. Accéder via pgAdmin
# → Récupérer les credentials pgAdmin :
docker inspect 1Panel-pgadmin4-lSKe --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -iE 'EMAIL|PASS'
# → Se connecter à http://<IP>:5560
# → Ajouter le serveur avec les infos trouvées à l'étape 2
```

---

## Cas 2 : Un conteneur redémarre en boucle

### Situation
```
fa94c35868cf   eops-dev-api-onlyoffice   Restarting (1) 55 seconds ago
```

### Résolution

```bash
# 1. Voir les logs
docker logs eops-dev-api-onlyoffice-1 --tail 50

# 2. Voir le code de sortie
docker inspect eops-dev-api-onlyoffice-1 --format '{{.State.ExitCode}}'
# Code 1 = erreur applicative, 137 = OOM killed, 139 = segfault

# 3. Vérifier la mémoire
docker stats eops-dev-api-onlyoffice-1 --no-stream

# 4. Vérifier les dépendances (BD, Redis, etc.)
docker inspect eops-dev-api-onlyoffice-1 --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -iE 'DB_|REDIS|HOST'
# → Vérifier que les services dépendants tournent
```

---

## Cas 3 : pgAdmin ne peut pas se connecter à un serveur PostgreSQL

### Situation
pgAdmin affiche : "could not translate host name to address"

### Résolution

```bash
# 1. Vérifier les réseaux des deux conteneurs
docker inspect 1Panel-pgadmin4-lSKe --format '{{range $k, $v := .NetworkSettings.Networks}}{{$k}}{{println ""}}{{end}}'
docker inspect 1Panel-postgresql-KvW4 --format '{{range $k, $v := .NetworkSettings.Networks}}{{$k}}{{println ""}}{{end}}'

# 2. S'ils ne partagent pas de réseau, les connecter
docker network connect <réseau-commun> 1Panel-pgadmin4-lSKe

# 3. Ou utiliser l'IP interne du conteneur PostgreSQL
docker inspect 1Panel-postgresql-KvW4 --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'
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

## Exercice final
Crée un fichier `inventaire-bd.md` sur ton VPS avec :
- La liste de tous les projets
- Pour chaque projet : le nom de la BD, le type (PostgreSQL/MySQL/MongoDB), le conteneur, et comment y accéder
