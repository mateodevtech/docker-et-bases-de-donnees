# Module 7 : Réseaux Docker et communication inter-conteneurs

## Pourquoi c'est important ?
Quand pgAdmin ne peut pas joindre PostgreSQL, ou quand une API ne trouve pas sa BD, c'est souvent un problème de **réseau Docker**.

## Les types de réseaux Docker

```bash
docker network ls
```

| Driver | Usage |
|--------|-------|
| `bridge` | Réseau par défaut. Chaque `docker-compose.yml` crée le sien. |
| `host` | Le conteneur partage le réseau de l'hôte (pas d'isolation). |
| `none` | Pas de réseau. |

## Comment les conteneurs se parlent

### Même docker-compose (même réseau bridge)
Les conteneurs d'un même `docker-compose.yml` partagent un réseau. Ils se joignent **par leur nom de service**.

```yaml
# docker-compose.yml
services:
  api:
    image: mon-api
    environment:
      DB_HOST: db        # ← utilise le nom du service
  db:
    image: postgres:16
```

### Conteneurs de projets différents
Par défaut, ils ne se voient **pas**. Solutions :

#### Solution 1 : Réseau externe partagé
```bash
# Créer un réseau partagé
docker network create shared-network

# Connecter un conteneur existant
docker network connect shared-network 1Panel-postgresql-KvW4
docker network connect shared-network clepope-api-api-1
```

#### Solution 2 : Utiliser l'IP de l'hôte
```yaml
environment:
  DB_HOST: host.docker.internal   # Pointe vers le VPS
  DB_PORT: "5432"                 # Port publié sur l'hôte
```

## Diagnostic réseau

### Voir les réseaux d'un conteneur
```bash
docker inspect <conteneur> --format '{{range $k, $v := .NetworkSettings.Networks}}{{$k}}: {{$v.IPAddress}}{{println ""}}{{end}}'
```

### Voir tous les conteneurs d'un réseau
```bash
docker network inspect <nom-reseau> --format '{{range .Containers}}{{.Name}}: {{.IPv4Address}}{{println ""}}{{end}}'
```

### Tester la connectivité entre deux conteneurs
```bash
# Depuis le conteneur A, essayer de joindre le conteneur B
docker exec -it <conteneur-A> ping <conteneur-B> -c 3

# Ou tester un port spécifique (installer netcat si nécessaire)
docker exec -it <conteneur-A> sh -c "nc -zv <conteneur-B> 5432"
```

### Problème classique : "could not translate host name to address"
```
could not translate host name "1Panel-postgresql-KvW4" to address
```
→ Les conteneurs ne sont pas dans le même réseau. Utilise `docker network connect` pour les relier.

## Exercice
1. Liste tous les réseaux : `docker network ls`
2. Trouve dans quel réseau est `1Panel-postgresql-KvW4`
3. Vérifie si `1Panel-pgadmin4-lSKe` est dans le même réseau
4. Si non, connecte pgAdmin au même réseau et teste la connexion
