# Module 6 : pgAdmin — installation, accès, configuration

## Qu'est-ce que pgAdmin ?
pgAdmin est une interface web pour gérer PostgreSQL : voir les bases, les tables, exécuter des requêtes SQL, gérer les utilisateurs, etc.

## Trouver pgAdmin sur ton VPS

```bash
docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Ports}}" | grep pgadmin
```

Résultat typique :
```
mon-pgadmin             dpage/pgadmin4:9.11    443/tcp, 0.0.0.0:5560->80/tcp
projet-x-pgadmin        dpage/pgadmin4:latest   443/tcp, 127.0.0.1:36560->80/tcp
```

- `0.0.0.0:5560->80` → accessible depuis l'extérieur sur le port **5560**
- `127.0.0.1:36560->80` → accessible **uniquement en local** sur le port 36560

## Récupérer les identifiants de connexion

```bash
docker inspect <conteneur-pgadmin> --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -iE 'EMAIL|PASS'
```

Résultat :
```
PGADMIN_DEFAULT_EMAIL=admin@example.com
PGADMIN_DEFAULT_PASSWORD=motdepasse123
```

## Se connecter à pgAdmin

1. Ouvrir le navigateur : `http://<IP-VPS>:<port-pgadmin>`
2. Entrer l'email et le mot de passe trouvés ci-dessus
3. Tu arrives sur le tableau de bord pgAdmin

## Ajouter un serveur PostgreSQL dans pgAdmin

Une fois connecté à pgAdmin :

1. **Clic droit** sur "Servers" → "Register" → "Server..."
2. Onglet **General** :
   - Name : `taskflow` (ou le nom de ton choix)
3. Onglet **Connection** :
   - Host : `taskflow-db` (le nom du conteneur PostgreSQL)
   - Port : `5432`
   - Maintenance database : `postgres` (ou le nom de la BD)
   - Username : (trouvé via `docker inspect`)
   - Password : (trouvé via `docker inspect`)
4. Cliquer **Save**

### Quel Host utiliser ?

| Situation | Host à utiliser |
|-----------|----------------|
| pgAdmin et PostgreSQL sont dans le **même réseau Docker** | Nom du conteneur (ex: `taskflow-db`) |
| pgAdmin est dans un **autre réseau Docker** | IP interne du conteneur ou `host.docker.internal` |
| PostgreSQL expose un port sur l'hôte | `host.docker.internal` ou IP du VPS |

### Vérifier si deux conteneurs partagent un réseau

```bash
# Voir les réseaux d'un conteneur
docker inspect <conteneur> --format '{{json .NetworkSettings.Networks}}' | python3 -m json.tool

# Ou plus lisible :
docker network ls
docker network inspect <nom-reseau>
```

## pgAdmin accessible uniquement en local ?

Si pgAdmin écoute sur `127.0.0.1` (pas accessible de l'extérieur), utilise un **tunnel SSH** :

```bash
# Depuis ton Mac :
ssh -L 5560:127.0.0.1:5560 root@<IP-VPS>
```

Puis ouvrir `http://localhost:5560` dans ton navigateur.

## Exercice
1. Trouve les identifiants du conteneur pgAdmin de ton VPS avec `docker inspect`.
2. Connecte-toi via le navigateur.
3. Ajoute un serveur PostgreSQL d'un de tes projets (trouve ses credentials avec `docker inspect`).
4. Ajoute le serveur PostgreSQL 1Panel pour voir les bases partagées.
5. Navigue dans les tables d'une des bases.
