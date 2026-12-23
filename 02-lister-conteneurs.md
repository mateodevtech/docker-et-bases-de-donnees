# Module 2 : Lister et comprendre les conteneurs

## La commande `docker ps`

```bash
docker ps
```

Chaque colonne a un sens :

| Colonne | Signification |
|---------|--------------|
| CONTAINER ID | Identifiant court unique (12 caractères) |
| IMAGE | L'image source utilisée |
| COMMAND | La commande lancée au démarrage |
| CREATED | Quand le conteneur a été créé |
| STATUS | État actuel (Up, Restarting, Exited) |
| PORTS | Ports exposés (crucial pour les BD) |
| NAMES | Nom du conteneur (ce qu'on utilise pour interagir) |

## Lire la colonne PORTS

C'est la colonne la plus importante pour trouver une BD :

```
127.0.0.1:5432->5432/tcp     ← accessible en local uniquement, port 5432
0.0.0.0:5455->5432/tcp       ← accessible depuis l'extérieur, port 5455
5432/tcp                     ← port interne seulement (pas d'accès direct depuis l'hôte)
```

### Comprendre la notation
```
[hôte]:[port-hôte]->[port-conteneur]/protocole
```

- `127.0.0.1:5432->5432` : accessible uniquement depuis le VPS, port 5432
- `0.0.0.0:5455->5432` : accessible de partout, port 5455 sur l'hôte → 5432 dans le conteneur
- `5432/tcp` (sans flèche) : le port est ouvert dans le conteneur mais **pas publié** sur l'hôte

## Identifier les conteneurs de BD

Les BD utilisent des images reconnaissables :

| Image | Type de BD |
|-------|-----------|
| `postgres:*`, `postgis/postgis:*` | PostgreSQL |
| `mysql:*`, `mariadb:*` | MySQL / MariaDB |
| `mongo:*` | MongoDB |
| `redis:*` | Redis (cache / queue) |
| `dpage/pgadmin4:*` | pgAdmin (interface web pour PostgreSQL) |
| `mongo-express:*` | Interface web pour MongoDB |

## Filtrer par nom

```bash
# Chercher tous les conteneurs liés à un projet
docker ps --filter "name=clepope"

# Chercher tous les conteneurs PostgreSQL
docker ps --filter "ancestor=postgres:16-alpine"

# Format personnalisé (nom + image + ports)
docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Ports}}"
```

## Exercice
Exécute sur ton VPS :
```bash
docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Ports}}" | grep -iE "postgres|mysql|mongo|redis"
```
Liste toutes les BD qui tournent et identifie à quel projet chacune appartient grâce au préfixe du nom.
