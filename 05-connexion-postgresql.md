# Module 5 : Se connecter à PostgreSQL depuis un conteneur

## Connexion directe avec `psql`

```bash
docker exec -it <conteneur-postgres> psql -U <utilisateur> -d <nom-base>
```

**Exemples :**
```bash
# KAV
docker exec -it kav-postgres-dev psql -U kav_user -d kav

# Conteneur 1Panel
docker exec -it 1Panel-postgresql-KvW4 psql -U <utilisateur> -d <nom-base>
```

## Erreur fréquente : "role does not exist"

```
FATAL: role "postgres" does not exist
```

**Cause :** le rôle par défaut n'est pas `postgres`. Il faut trouver le bon utilisateur.

**Solution :** inspecter les variables d'environnement :
```bash
docker inspect <conteneur-postgres> --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -i USER
```

Ou lister les rôles existants directement :
```bash
docker exec -it <conteneur-postgres> psql -U $(docker inspect <conteneur-postgres> --format '{{range .Config.Env}}{{println .}}{{end}}' | grep POSTGRES_USER | cut -d= -f2) -c "\du"
```

## Commandes psql essentielles

Une fois connecté à `psql` :

```sql
-- Lister toutes les bases
\l

-- Se connecter à une base
\c nom_de_la_base

-- Lister les tables
\dt

-- Lister les tables avec détails (taille, etc.)
\dt+

-- Décrire une table (colonnes, types)
\d nom_table

-- Compter les lignes d'une table
SELECT COUNT(*) FROM nom_table;

-- Voir les 5 premières lignes
SELECT * FROM nom_table LIMIT 5;

-- Lister les utilisateurs/rôles
\du

-- Quitter
\q
```

## Connexion depuis l'hôte (sans entrer dans le conteneur)

Si le port est publié (visible dans `docker ps`) :

```bash
# Installer psql sur l'hôte si nécessaire
apt install -y postgresql-client

# Connexion
psql -h 127.0.0.1 -p <port-publié> -U <utilisateur> -d <nom-base>
```

**Exemple :**
```bash
# medico-api-db-1 expose le port 5455
psql -h 127.0.0.1 -p 5455 -U medico_user -d medico
```

## Faire un dump (sauvegarde)

```bash
# Depuis le conteneur
docker exec -t <conteneur-postgres> pg_dump -U <utilisateur> <nom-base> > backup.sql

# Dump compressé
docker exec -t <conteneur-postgres> pg_dump -U <utilisateur> -Fc <nom-base> > backup.dump
```

## Restaurer un dump

```bash
# SQL brut
docker exec -i <conteneur-postgres> psql -U <utilisateur> -d <nom-base> < backup.sql

# Dump compressé
docker exec -i <conteneur-postgres> pg_restore -U <utilisateur> -d <nom-base> < backup.dump
```

## Exercice
1. Connecte-toi à `kav-postgres-dev` et liste les tables.
2. Fais un dump de la base KAV dans `/root/backups/`.
3. Essaie de te connecter à `1Panel-postgresql-KvW4` : trouve d'abord le bon utilisateur.
