# Module 8 : Maîtriser 1Panel — guide complet

## Table des matières
1. [Qu'est-ce que 1Panel ?](#1-quest-ce-que-1panel)
2. [Accéder à 1Panel](#2-accéder-à-1panel)
3. [Navigation dans l'interface](#3-navigation-dans-linterface)
4. [Gestion des bases de données](#4-gestion-des-bases-de-données)
5. [Pourquoi une BD n'apparaît pas dans 1Panel](#5-pourquoi-une-bd-napparaît-pas-dans-1panel)
6. [Gestion des conteneurs Docker](#6-gestion-des-conteneurs-docker)
7. [Sites web et reverse proxy](#7-sites-web-et-reverse-proxy)
8. [Certificats SSL](#8-certificats-ssl)
9. [Tâches planifiées (Cron)](#9-tâches-planifiées-cron)
10. [Pare-feu et sécurité](#10-pare-feu-et-sécurité)
11. [Fichiers et terminal](#11-fichiers-et-terminal)
12. [Surveillance et logs](#12-surveillance-et-logs)
13. [App Store 1Panel](#13-app-store-1panel)
14. [Commandes CLI de 1Panel](#14-commandes-cli-de-1panel)
15. [Fichiers et répertoires importants](#15-fichiers-et-répertoires-importants)
16. [Configurer un projet complet avec 1Panel](#16-configurer-un-projet-complet-avec-1panel)
17. [Dépannage courant](#17-dépannage-courant)
18. [Ce qu'on a fait ensemble (session réelle)](#18-ce-quon-a-fait-ensemble)

---

## 1. Qu'est-ce que 1Panel ?

1Panel est un panneau d'administration open-source pour serveurs Linux. Il fournit une interface web pour gérer :
- Docker (conteneurs, images, réseaux, volumes)
- Bases de données (PostgreSQL, MySQL, MongoDB, Redis)
- Sites web (reverse proxy avec OpenResty/Nginx)
- Certificats SSL (Let's Encrypt)
- Pare-feu
- Tâches cron
- Fichiers du serveur
- Sauvegardes

**En coulisses, 1Panel utilise Docker pour tout.** Quand tu "installes PostgreSQL" via 1Panel, il crée un conteneur Docker.

---

## 2. Accéder à 1Panel

### Trouver l'URL de connexion

```bash
# Sur le VPS (en SSH) :
1pctl user-info
```

Résultat :
```
Panel address: http://IP:PORT/chemin-securise
Username: admin
Password: xxxxxxxx
```

**Le chemin sécurisé** est un suffixe aléatoire (ex: `/a3f8b2c1`) ajouté à l'URL pour éviter que n'importe qui tombe sur la page de connexion.

### Si tu as oublié le mot de passe

```bash
# Réinitialiser le mot de passe
1pctl reset

# Changer le mot de passe
1pctl update password
```

### Si tu as oublié le port

```bash
# Voir le port configuré
1pctl user-info

# Ou dans la config
grep listen /opt/1panel/conf/app.yaml
```

### Accès bloqué / "Access Temporarily Unavailable"

Ce message apparaît quand :
- Tu accèdes directement à l'IP:PORT sans le chemin sécurisé
- Le pare-feu bloque le port

**Solution :**
```bash
1pctl user-info   # donne l'URL COMPLÈTE avec le chemin sécurisé
```

---

## 3. Navigation dans l'interface

### Menu principal (barre latérale gauche)

| Icône | Section | Ce qu'on y fait |
|-------|---------|----------------|
| 📊 | **Dashboard** | Vue d'ensemble : CPU, RAM, disque, conteneurs |
| 🌐 | **Websites** | Gérer les sites web, reverse proxy, SSL |
| 🗄️ | **Databases** | Gérer PostgreSQL, MySQL, MongoDB, Redis |
| 📦 | **Containers** | Gérer Docker : conteneurs, images, réseaux, volumes |
| 📁 | **File Manager** | Naviguer dans les fichiers du serveur |
| ⏱️ | **Cronjobs** | Tâches planifiées (sauvegardes, scripts) |
| 🔒 | **Firewall** | Règles pare-feu (ports, IP) |
| 🖥️ | **Terminal** | Terminal SSH dans le navigateur |
| 📈 | **Monitoring** | Graphiques CPU, RAM, réseau, disque |
| 📋 | **Logs** | Logs du système et de 1Panel |
| 🛒 | **App Store** | Installer des applications (pgAdmin, Redis, etc.) |
| ⚙️ | **Settings** | Config de 1Panel, sécurité, sauvegardes |

### Dashboard — ce qu'il montre
- **System Info** : OS, kernel, uptime, IP
- **Ressources** : CPU, RAM, swap, disque (graphiques en temps réel)
- **Docker** : nombre de conteneurs (running/stopped), images, volumes
- **Applications installées** : statut de chaque app 1Panel

---

## 4. Gestion des bases de données

### Onglet Databases

**Databases → PostgreSQL / MySQL / MongoDB / Redis**

Chaque type de BD a son propre onglet. Pour chaque BD installée via 1Panel, tu vois :
- Nom de la base
- Utilisateur
- Statut
- Actions : connexion, backup, suppression

### Installer une BD via 1Panel

1. **App Store** → chercher "PostgreSQL" (ou MySQL, MongoDB, Redis)
2. **Install** → choisir la version, le port, le mot de passe root
3. 1Panel crée un conteneur Docker automatiquement

### Créer une base dans une BD existante

1. **Databases** → **PostgreSQL** (ou MySQL)
2. Cliquer sur l'instance installée
3. **Create Database** → nom, utilisateur, mot de passe
4. La base est créée dans le conteneur

### Connexion depuis 1Panel

1. **Databases** → cliquer sur une base
2. **Connection Info** → affiche host, port, user, password
3. Bouton **phpPgAdmin** ou **Terminal** pour ouvrir un client

### Mot de passe oublié

1. **Databases** → cliquer sur la base
2. **Change Password** → nouveau mot de passe
3. ⚠️ Penser à mettre à jour le `.env` des projets qui utilisent cette base

---

## 5. Pourquoi une BD n'apparaît pas dans 1Panel

**C'est le problème qu'on a rencontré avec clepope.**

### 1Panel ne montre que ce qu'il a installé lui-même

1Panel a sa propre base de données interne. Il ne montre dans l'onglet **Databases** que les bases qu'il a créées via son interface ou son App Store.

**Ce qui apparaît dans 1Panel :**
- BD installées via App Store → ✅
- Bases créées via le bouton "Create Database" de 1Panel → ✅

**Ce qui N'apparaît PAS dans 1Panel :**
- Conteneurs BD créés par `docker-compose.yml` d'un projet → ❌
- Bases créées manuellement en ligne de commande dans un conteneur → ❌
- Bases créées par un ORM/migration (Django, Laravel, etc.) dans un conteneur 1Panel → ❌ (le conteneur apparaît, mais pas forcément la base)

### Exemple concret

Un projet "taskflow" dont le `docker-compose.yml` crée son propre conteneur `taskflow-db` (postgres:16-alpine). Ce conteneur n'apparaît pas dans **Databases** de 1Panel, même s'il tourne parfaitement.

En revanche, le PostgreSQL installé via l'App Store de 1Panel (nommé `1Panel-postgresql-xxxx`) apparaît bien.

### Comment voir les BD "cachées"

**Méthode 1 : Via Docker dans 1Panel**
1. **Containers** → chercher le conteneur BD (ex: `taskflow-db`)
2. Cliquer dessus → **Terminal** → exécuter `psql -U user -c "\l"`

**Méthode 2 : Via pgAdmin** (voir module 6)

**Méthode 3 : En ligne de commande**
```bash
# Lister les bases d'un conteneur PostgreSQL
docker exec -it taskflow-db psql -U <user> -c "\l"
```

**Méthode 4 : Inspecter le conteneur applicatif**
```bash
docker inspect taskflow-api --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -iE 'DB_|DATABASE'
```

---

## 6. Gestion des conteneurs Docker

### Containers → Containers

Liste tous les conteneurs Docker du serveur (ceux de 1Panel ET ceux créés manuellement).

Pour chaque conteneur :
- **Nom**, **Image**, **Statut**, **Ports**
- Actions : **Start**, **Stop**, **Restart**, **Logs**, **Terminal**, **Delete**

### Containers → Images

Liste toutes les images Docker téléchargées. Tu peux :
- Supprimer les images inutilisées (libérer de l'espace)
- Tirer (pull) une nouvelle image

### Containers → Networks

Liste les réseaux Docker. Utile quand pgAdmin ne peut pas joindre une BD (module 7).

### Containers → Volumes

Liste les volumes Docker. Les données des BD sont stockées dans des volumes.

### Containers → Compose

1Panel peut aussi gérer des fichiers `docker-compose.yml` :
1. **Compose** → **Create**
2. Coller le contenu du `docker-compose.yml`
3. 1Panel lance les conteneurs

---

## 7. Sites web et reverse proxy

### Comment ça marche

1Panel utilise **OpenResty** (basé sur Nginx) comme reverse proxy. Quand tu crées un "site web", tu crées en fait une règle de proxy :

```
domaine.com → http://conteneur:port
```

### Créer un site web (reverse proxy)

1. **Websites** → **Create Website**
2. Type : **Reverse Proxy**
3. **Domain** : `monprojet.mondomaine.com`
4. **Proxy Address** : `http://127.0.0.1:3203` (le port du conteneur)
5. **Save**

### Exemple avec clepope

```
clepope.tondomaine.com → http://127.0.0.1:3203 (clepope-api-api-1)
```

### Voir la config Nginx générée

Dans 1Panel : **Websites** → cliquer sur le site → **Config**

Ou en ligne de commande :
```bash
# Les configs sont dans :
ls /opt/1panel/apps/openresty/openresty/www/sites/
```

---

## 8. Certificats SSL

### Installer un certificat Let's Encrypt

1. **Websites** → cliquer sur le site → **HTTPS**
2. **Enable HTTPS**
3. Méthode : **Let's Encrypt** → **HTTP-01** (ou DNS-01 pour wildcard)
4. 1Panel génère et installe le certificat automatiquement
5. Renouvellement automatique via un cron interne

### Certificat wildcard (*.mondomaine.com)

1. Nécessite la méthode **DNS-01**
2. **Settings** → **SSL** → **Acme Accounts** → créer un compte
3. **DNS Accounts** → ajouter ton fournisseur DNS (Cloudflare, OVH, etc.)
4. Créer le certificat avec la méthode DNS

---

## 9. Tâches planifiées (Cron)

### Créer une tâche

1. **Cronjobs** → **Create Cronjob**
2. Types disponibles :
   - **Shell** : exécuter un script bash
   - **Backup** : sauvegarder une BD ou un site
   - **Curl** : appeler une URL
   - **Directory** : sauvegarder un dossier

### Sauvegarder une BD automatiquement

1. **Cronjobs** → **Create** → Type : **Backup**
2. Choisir : **Database** → PostgreSQL → la base à sauvegarder
3. **Schedule** : tous les jours à 3h du matin
4. **Retention** : garder les 7 derniers backups

### Sauvegarder vers un stockage externe

1. **Settings** → **Backup** → ajouter un compte S3, MinIO, SFTP, etc.
2. Dans le cronjob, choisir ce compte comme destination

---

## 10. Pare-feu et sécurité

### Firewall → Ports

Liste les ports autorisés. Pour exposer un service :

1. **Firewall** → **Ports** → **Create Rule**
2. **Port** : 5560 (exemple pour pgAdmin)
3. **Strategy** : Allow
4. **Source** : All (ou une IP spécifique)

### Firewall → IP Rules

Bloquer ou autoriser des IP spécifiques.

### Bonnes pratiques sécurité

- Ne pas exposer les ports BD sur `0.0.0.0` (utiliser `127.0.0.1`)
- Utiliser des tunnels SSH pour accéder aux services internes
- Changer le port par défaut de 1Panel
- Activer l'authentification à deux facteurs (Settings → Security)

---

## 11. Fichiers et terminal

### File Manager

1Panel inclut un gestionnaire de fichiers web :
- Naviguer dans l'arborescence du serveur
- Éditer des fichiers texte (`.env`, configs)
- Uploader / télécharger des fichiers
- Changer les permissions

### Terminal

**Terminal** dans le menu → ouvre un terminal SSH dans le navigateur. Pas besoin d'un client SSH séparé.

Tu peux aussi ouvrir un terminal dans un conteneur :
1. **Containers** → cliquer sur un conteneur → **Terminal**
2. Ça fait l'équivalent de `docker exec -it <conteneur> bash`

---

## 12. Surveillance et logs

### Monitoring

Graphiques en temps réel :
- CPU, RAM, Swap
- Disque (I/O et espace)
- Réseau (entrée/sortie)

### Logs

- **System Logs** : logs du système Linux
- **1Panel Logs** : logs de l'interface 1Panel
- **Login Logs** : qui s'est connecté, quand, depuis quelle IP

---

## 13. App Store 1Panel

### Applications disponibles

L'App Store propose des applications pré-configurées :

| Catégorie | Applications |
|-----------|-------------|
| **Bases de données** | PostgreSQL, MySQL, MariaDB, MongoDB, Redis, Memcached |
| **Administration BD** | pgAdmin, phpMyAdmin, Adminer, Mongo Express |
| **Serveur web** | OpenResty (Nginx), Apache, Caddy |
| **CI/CD** | Jenkins, Gitea, Drone |
| **Monitoring** | Uptime Kuma, Grafana, Prometheus |
| **Stockage** | MinIO, Nextcloud |
| **Outils** | n8n, Portainer, VS Code Server |

### Installer une application

1. **App Store** → chercher l'application
2. **Install** → configurer les paramètres (port, mot de passe)
3. 1Panel crée le conteneur Docker et le configure

### Mettre à jour une application

1. **App Store** → **Installed** → voir les mises à jour disponibles
2. **Update** (⚠️ faire un backup avant)

---

## 14. Commandes CLI de 1Panel

```bash
# Informations de connexion (URL, user, password)
1pctl user-info

# Réinitialiser le mot de passe admin
1pctl reset

# Changer le mot de passe
1pctl update password

# Changer le port d'écoute
1pctl update port <nouveau-port>

# Redémarrer 1Panel
systemctl restart 1panel

# Arrêter 1Panel
systemctl stop 1panel

# Statut de 1Panel
systemctl status 1panel

# Logs de 1Panel
journalctl -u 1panel -f

# Version de 1Panel
1pctl version

# Mettre à jour 1Panel
1pctl update

# Réinitialiser complètement (attention !)
1pctl reset mfa       # Désactiver le 2FA
1pctl reset entrance   # Réinitialiser le chemin sécurisé
1pctl reset https      # Désactiver le HTTPS de 1Panel
1pctl reset domain     # Supprimer la restriction de domaine
```

---

## 15. Fichiers et répertoires importants

```
/opt/1panel/                     ← Répertoire principal de 1Panel
├── conf/
│   └── app.yaml                 ← Config principale (port, langue, etc.)
├── apps/                        ← Applications installées via App Store
│   ├── postgresql/
│   │   └── postgresql/          ← Config et données PostgreSQL
│   ├── openresty/
│   │   └── openresty/
│   │       └── www/
│   │           └── sites/       ← Configs des sites web
│   ├── pgadmin4/                ← Config pgAdmin
│   └── ...
├── docker/
│   └── compose/                 ← Fichiers docker-compose gérés par 1Panel
├── backup/                      ← Sauvegardes
├── log/                         ← Logs de 1Panel
└── db/
    └── 1Panel.db                ← Base SQLite interne de 1Panel
```

### Accéder aux configs des apps

```bash
# Config PostgreSQL
cat /opt/1panel/apps/postgresql/postgresql/docker-compose.yml
cat /opt/1panel/apps/postgresql/postgresql/.env

# Config pgAdmin
cat /opt/1panel/apps/pgadmin4/pgadmin4/docker-compose.yml

# Config OpenResty (reverse proxy)
ls /opt/1panel/apps/openresty/openresty/www/sites/

# Config d'un site spécifique
cat /opt/1panel/apps/openresty/openresty/www/sites/<site>/server.conf
```

---

## 16. Configurer un projet complet avec 1Panel

### Scénario : déployer "taskflow" (API Django + PostgreSQL + Redis + pgAdmin)

#### Étape 1 : Installer les services via App Store

1. **App Store** → Installer **PostgreSQL 16**
   - Port : 5432 (interne)
   - User : `taskflow_user`
   - Password : (générer un mot de passe fort)

2. **App Store** → Installer **Redis 7**

3. **App Store** → Installer **pgAdmin** (si pas déjà fait)

#### Étape 2 : Créer la base de données

1. **Databases** → **PostgreSQL** → **Create Database**
   - Name : `taskflow_db`
   - User : `taskflow_user`
   - Password : (mot de passe fort)

#### Étape 3 : Déployer l'application

**Option A : Via docker-compose dans 1Panel**

1. **Containers** → **Compose** → **Create**
2. Coller :

```yaml
version: "3.8"
services:
  api:
    build: /root/taskflow
    container_name: taskflow-api
    restart: unless-stopped
    ports:
      - "127.0.0.1:8085:8000"
    environment:
      DB_HOST: 1Panel-postgresql-xxxx
      DB_PORT: 5432
      DB_NAME: taskflow_db
      DB_USER: taskflow_user
      DB_PASSWORD: ${DB_PASSWORD}
      REDIS_URL: redis://1Panel-redis-xxxx:6379/0
    networks:
      - 1panel-network

networks:
  1panel-network:
    external: true
```

**Option B : Via SSH classique**

```bash
cd /root/taskflow
docker compose up -d
```

#### Étape 4 : Connecter au réseau 1Panel

Si l'API doit joindre la BD 1Panel :

```bash
# Trouver le réseau de la BD 1Panel
docker inspect 1Panel-postgresql-xxxx --format '{{range $k, $v := .NetworkSettings.Networks}}{{$k}}{{println ""}}{{end}}'

# Connecter l'API au même réseau
docker network connect <réseau-1panel> taskflow-api
```

#### Étape 5 : Configurer le reverse proxy

1. **Websites** → **Create Website** → **Reverse Proxy**
2. Domain : `taskflow.mondomaine.com`
3. Proxy : `http://127.0.0.1:8085`

#### Étape 6 : Installer le certificat SSL

1. **Websites** → `taskflow.mondomaine.com` → **HTTPS**
2. **Let's Encrypt** → **HTTP-01** → **Apply**

#### Étape 7 : Configurer les sauvegardes

1. **Cronjobs** → **Create** → Type : **Backup**
2. Database → `taskflow_db`
3. Schedule : tous les jours à 3h

#### Étape 8 : Ouvrir le port dans le pare-feu (si nécessaire)

Le reverse proxy gère le trafic HTTP/HTTPS (ports 80/443). Ne pas ouvrir le port 8085 directement.

#### Étape 9 : Vérifier dans pgAdmin

1. Ouvrir pgAdmin (`http://IP:<port-pgadmin>`)
2. Ajouter le serveur PostgreSQL 1Panel
3. Vérifier que `taskflow_db` est bien créée et contient les tables

---

## 17. Dépannage courant

### "Access Temporarily Unavailable"
```bash
1pctl user-info   # Récupérer l'URL complète avec le chemin sécurisé
```

### Mot de passe oublié
```bash
1pctl reset
```

### pgAdmin ne se connecte pas à PostgreSQL
1. Vérifier qu'ils sont dans le même réseau Docker (module 7)
2. Utiliser l'IP interne au lieu du nom de conteneur
3. Vérifier le pare-feu

### Une BD n'apparaît pas dans l'onglet Databases
→ Voir section 5 de ce module. 1Panel ne montre que les BD qu'il a créées.

### Conteneur en boucle de redémarrage
```bash
docker logs <conteneur> --tail 50
docker inspect <conteneur> --format '{{.State.ExitCode}}'
# 1 = erreur app, 137 = mémoire insuffisante, 139 = crash
```

### Espace disque plein
```bash
# Voir l'espace utilisé par Docker
docker system df

# Nettoyer les images et conteneurs inutilisés
docker system prune -a
```

### 1Panel ne démarre plus
```bash
systemctl status 1panel
journalctl -u 1panel --tail 100
systemctl restart 1panel
```

---

## 18. Méthode complète : retrouver une BD introuvable

Voici la démarche type quand un projet tourne mais que tu ne trouves pas sa BD :

### 1. Lister les conteneurs du projet
```bash
docker ps --format "table {{.Names}}\t{{.Image}}" | grep -i "<nom-projet>"
```
→ Si tu vois un conteneur API mais **aucun conteneur BD** → la BD est partagée ou externe.

### 2. Identifier les BD candidates sur le VPS
```bash
docker ps --format "{{.Names}}\t{{.Image}}" | grep -iE "postgres|mysql|mongo"
```
→ Liste tous les conteneurs BD du serveur.

### 3. Tenter une connexion directe
```bash
docker exec -it <conteneur-postgres> psql -U postgres -c "\l"
```
Si erreur `role "postgres" does not exist` → le rôle par défaut a un autre nom.

### 4. Trouver le bon utilisateur
```bash
docker inspect <conteneur-postgres> --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -iE 'USER|PASS|DB'
```
→ Donne le `POSTGRES_USER` correct.

### 5. Chercher dans 1Panel (interface web)
- Accès à 1Panel via `1pctl user-info`
- Onglet **Databases** → si la base **n'apparaît pas** → elle a été créée en dehors de 1Panel (voir section 5)

### 6. Inspecter le conteneur applicatif
```bash
docker inspect <conteneur-api> --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -iE 'DB_|DATABASE|HOST|PORT|USER|PASS'
```
→ Donne exactement l'hôte, le port, le nom de la base et les credentials.

### 7. Accéder via pgAdmin
```bash
# Trouver les identifiants pgAdmin
docker inspect <conteneur-pgadmin> --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -iE 'EMAIL|PASS'
```
→ Se connecter à `http://IP:<port>` avec ces credentials, puis ajouter le serveur PostgreSQL avec les infos trouvées à l'étape 6.

### Leçon
**1Panel ne voit pas tout.** C'est un outil de gestion, pas un scanner. Pour les BD créées en dehors de 1Panel, il faut utiliser `docker inspect` et pgAdmin.
