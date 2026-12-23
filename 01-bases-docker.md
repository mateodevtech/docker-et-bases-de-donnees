# Module 1 : Les bases de Docker

## Qu'est-ce que Docker ?
Docker permet de faire tourner des applications dans des **conteneurs** : des environnements isolés, légers, qui embarquent tout ce dont l'application a besoin (code, dépendances, config).

## Les 3 concepts clés

### 1. Image
Un modèle en lecture seule. C'est le "plan" d'un conteneur.
```
postgres:16-alpine    ← image PostgreSQL 16 basée sur Alpine Linux
node:22-bookworm-slim ← image Node.js 22 basée sur Debian
redis:7-alpine        ← image Redis 7 basée sur Alpine
```

### 2. Conteneur
Une instance en cours d'exécution d'une image. Comme un processus isolé.
```
Image postgres:16-alpine → Conteneur "kav-postgres-dev" (en cours d'exécution)
```

### 3. Volume
Un espace de stockage persistant. Sans volume, les données d'un conteneur disparaissent quand il est supprimé.

## Commandes de base

```bash
# Voir les conteneurs en cours d'exécution
docker ps

# Voir TOUS les conteneurs (y compris arrêtés)
docker ps -a

# Voir les images téléchargées
docker images

# Voir les volumes
docker volume ls
```

## Docker Compose
La plupart des projets utilisent `docker-compose.yml` pour décrire plusieurs conteneurs ensemble (API + BD + Redis + etc.).

```bash
# Démarrer tous les services d'un projet
docker compose up -d

# Arrêter tous les services
docker compose down

# Voir les logs
docker compose logs -f
```

## Exercice
Sur ton VPS, exécute :
```bash
docker ps
docker images | head -20
docker volume ls | head -20
```
Compte combien de conteneurs tournent, combien d'images sont présentes, et combien de volumes existent.
