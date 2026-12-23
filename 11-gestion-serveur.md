# Module 11 : Gestion de serveur Linux — les fondamentaux

## Table des matières

1. [Se connecter au serveur](#1-se-connecter-au-serveur)
2. [Connaître son serveur](#2-connaître-son-serveur)
3. [Gestion des fichiers et répertoires](#3-gestion-des-fichiers-et-répertoires)
4. [Utilisateurs et permissions](#4-utilisateurs-et-permissions)
5. [Gestion des processus](#5-gestion-des-processus)
6. [Gestion de la mémoire et du CPU](#6-gestion-de-la-mémoire-et-du-cpu)
7. [Gestion du disque](#7-gestion-du-disque)
8. [Réseau](#8-réseau)
9. [Services systemd](#9-services-systemd)
10. [Pare-feu (ufw / iptables)](#10-pare-feu)
11. [Logs système](#11-logs-système)
12. [Tâches planifiées (cron)](#12-tâches-planifiées-cron)
13. [SSH avancé](#13-ssh-avancé)
14. [Sécuriser son serveur](#14-sécuriser-son-serveur)
15. [Sauvegardes](#15-sauvegardes)
16. [Mises à jour](#16-mises-à-jour)
17. [Dépannage serveur](#17-dépannage-serveur)

---

## 1. Se connecter au serveur

### Connexion SSH basique

```bash
ssh root@<IP-du-VPS>
ssh -p 2222 root@<IP>           # port personnalisé
ssh -i ~/.ssh/ma_cle root@<IP>  # clé spécifique
```

### Clés SSH (au lieu du mot de passe)

```bash
# Générer une paire de clés (sur ton Mac)
ssh-keygen -t ed25519 -C "mon-email@exemple.com"

# Copier la clé publique sur le serveur
ssh-copy-id -i ~/.ssh/id_ed25519.pub root@<IP>

# Ou manuellement
cat ~/.ssh/id_ed25519.pub | ssh root@<IP> "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

### Fichier `~/.ssh/config` (sur ton Mac)

```
Host mon-vps
    HostName 123.45.67.89
    User root
    IdentityFile ~/.ssh/id_ed25519
    Port 22
```

Ensuite : `ssh mon-vps` suffit.

---

## 2. Connaître son serveur

```bash
# Système d'exploitation
cat /etc/os-release
uname -a

# Hostname
hostname

# IP publique
curl -s ifconfig.me

# IP privée
ip addr show

# Uptime (depuis quand le serveur tourne)
uptime

# Qui est connecté
who
w

# Historique des connexions
last | head -20

# Derniers redémarrages
last reboot
```

---

## 3. Gestion des fichiers et répertoires

```bash
# Naviguer
cd /chemin/du/dossier
pwd                    # où suis-je ?
ls -la                 # lister avec détails et fichiers cachés
ls -lah                # + tailles lisibles (Ko, Mo, Go)

# Créer
mkdir -p /root/projets/taskflow    # créer l'arborescence complète
touch fichier.txt                  # créer un fichier vide

# Copier / Déplacer / Supprimer
cp fichier.txt /destination/
cp -r dossier/ /destination/       # copier un dossier
mv fichier.txt /destination/       # déplacer ou renommer
rm fichier.txt                     # supprimer
rm -rf dossier/                    # supprimer un dossier (ATTENTION)

# Chercher
find / -name "docker-compose.yml" -maxdepth 4 2>/dev/null
find /root -name "*.env" -type f
find /var/log -mtime -1            # fichiers modifiés dans les 24h

# Lire / Éditer
cat fichier.txt                    # afficher tout
head -20 fichier.txt               # 20 premières lignes
tail -50 fichier.txt               # 50 dernières lignes
tail -f /var/log/syslog            # suivre en temps réel
nano fichier.txt                   # éditeur simple
vi fichier.txt                     # éditeur avancé

# Taille
du -sh /root/                     # taille d'un dossier
du -sh /root/* | sort -rh         # sous-dossiers triés par taille
```

---

## 4. Utilisateurs et permissions

```bash
# Utilisateur actuel
whoami
id

# Lister les utilisateurs
cat /etc/passwd | grep -v nologin | grep -v false

# Créer un utilisateur
adduser deployer
usermod -aG docker deployer    # ajouter au groupe docker
usermod -aG sudo deployer      # donner les droits sudo

# Permissions
chmod 755 script.sh            # rwxr-xr-x
chmod 600 ~/.ssh/id_ed25519    # rw------- (clés SSH)
chmod +x script.sh             # rendre exécutable

# Propriétaire
chown deployer:deployer /home/deployer/projet/
chown -R www-data:www-data /var/www/
```

### Comprendre les permissions

```
-rwxr-xr-x  1  root  root  4096  Dec 23  fichier.sh
│├──┤├──┤├──┤
│  u    g    o
│  │    │    └── others (tout le monde)
│  │    └── group
│  └── user (propriétaire)
└── type (- = fichier, d = dossier, l = lien)

r = read (4)   w = write (2)   x = execute (1)
755 = rwx r-x r-x    (proprio peut tout, les autres lisent/exécutent)
644 = rw- r-- r--    (proprio lit/écrit, les autres lisent)
600 = rw- --- ---    (proprio seulement)
```

---

## 5. Gestion des processus

```bash
# Voir les processus
ps aux                          # tous les processus
ps aux | grep nginx             # filtrer par nom
top                             # vue en temps réel (q pour quitter)
htop                            # vue améliorée (installer : apt install htop)

# Tuer un processus
kill <PID>                      # arrêt propre
kill -9 <PID>                   # arrêt forcé
killall nginx                   # tuer tous les processus nginx

# Processus en arrière-plan
./script.sh &                   # lancer en arrière-plan
nohup ./script.sh &             # survivre à la déconnexion SSH
jobs                            # lister les jobs en arrière-plan
fg                              # remettre au premier plan
```

---

## 6. Gestion de la mémoire et du CPU

```bash
# Mémoire
free -h                         # RAM utilisée/disponible
# total   used   free   available
# 4.0G    2.1G   0.3G   1.5G      ← "available" est ce qui compte

# CPU
nproc                           # nombre de cœurs
lscpu                           # détails du CPU

# Charge système
uptime
# load average: 0.52, 0.48, 0.45  ← 1 min, 5 min, 15 min
# Si > nombre de cœurs → le serveur est surchargé

# Top consommateurs
ps aux --sort=-%mem | head -10  # top 10 par mémoire
ps aux --sort=-%cpu | head -10  # top 10 par CPU

# Docker spécifique
docker stats --no-stream        # consommation de chaque conteneur
```

---

## 7. Gestion du disque

```bash
# Espace disque
df -h                           # partitions et espace disponible
df -h /                         # espace sur la partition principale

# Qu'est-ce qui prend de la place ?
du -sh /* 2>/dev/null | sort -rh | head -10
du -sh /var/lib/docker/*        # espace Docker
du -sh /opt/1panel/*            # espace 1Panel

# Docker spécifique
docker system df                # résumé espace Docker
docker system df -v             # détail par image/conteneur/volume

# Nettoyer
docker system prune             # conteneurs arrêtés + images orphelines
docker system prune -a          # + images non utilisées (libère beaucoup)
docker volume prune             # volumes orphelins (ATTENTION aux données)

# Nettoyer les logs Docker (peuvent être énormes)
truncate -s 0 /var/lib/docker/containers/*/*-json.log

# Trouver les gros fichiers
find / -type f -size +100M 2>/dev/null | head -20
```

---

## 8. Réseau

```bash
# IP du serveur
ip addr show
curl -s ifconfig.me             # IP publique

# Ports en écoute
ss -tlnp                        # TCP
ss -ulnp                        # UDP
# Ou :
netstat -tlnp

# Tester la connectivité
ping google.com -c 3
ping <IP-autre-serveur> -c 3

# Tester un port
nc -zv 127.0.0.1 5432           # PostgreSQL local
nc -zv <IP> 80                  # HTTP distant
curl -I http://localhost:8080   # tester un service web

# DNS
dig mondomaine.com
nslookup mondomaine.com

# Télécharger
wget https://example.com/fichier.tar.gz
curl -O https://example.com/fichier.tar.gz

# Transfert de fichiers (depuis ton Mac)
scp fichier.txt root@<IP>:/root/
scp -r dossier/ root@<IP>:/root/
rsync -avz dossier/ root@<IP>:/root/dossier/
```

---

## 9. Services systemd

La plupart des services Linux sont gérés par systemd.

```bash
# Statut d'un service
systemctl status nginx
systemctl status 1panel
systemctl status docker

# Démarrer / Arrêter / Redémarrer
systemctl start nginx
systemctl stop nginx
systemctl restart nginx
systemctl reload nginx          # recharger la config sans arrêter

# Activer au démarrage
systemctl enable nginx          # démarrer automatiquement au boot
systemctl disable nginx         # ne pas démarrer au boot

# Lister les services actifs
systemctl list-units --type=service --state=running

# Lister les services en échec
systemctl --failed
```

---

## 10. Pare-feu

### ufw (simple)

```bash
# Statut
ufw status verbose

# Activer/Désactiver
ufw enable
ufw disable

# Autoriser un port
ufw allow 22                    # SSH
ufw allow 80                    # HTTP
ufw allow 443                   # HTTPS
ufw allow 5560                  # pgAdmin (exemple)

# Autoriser depuis une IP spécifique
ufw allow from 1.2.3.4 to any port 5432

# Bloquer
ufw deny 3306                   # bloquer MySQL depuis l'extérieur

# Supprimer une règle
ufw delete allow 5560
```

### iptables (avancé)

```bash
# Lister les règles
iptables -L -n -v

# Autoriser un port
iptables -A INPUT -p tcp --dport 80 -j ACCEPT

# Bloquer un port
iptables -A INPUT -p tcp --dport 3306 -j DROP

# Sauvegarder
iptables-save > /etc/iptables.rules
```

---

## 11. Logs système

```bash
# Logs en temps réel
journalctl -f                               # tous les services
journalctl -u nginx -f                       # un service spécifique
journalctl -u 1panel -f                      # 1Panel
journalctl -u docker -f                      # Docker

# Logs récents
journalctl -u nginx --since "1 hour ago"
journalctl -u docker --since today
journalctl --since "2026-12-20" --until "2026-12-23"

# Fichiers de log classiques
tail -100 /var/log/syslog                    # log système
tail -100 /var/log/auth.log                  # connexions SSH
tail -100 /var/log/nginx/error.log           # erreurs Nginx

# Taille des logs
du -sh /var/log/
journalctl --disk-usage

# Nettoyer les vieux logs
journalctl --vacuum-time=7d                  # garder 7 jours
journalctl --vacuum-size=500M                # max 500 Mo
```

---

## 12. Tâches planifiées (cron)

```bash
# Éditer les tâches cron
crontab -e

# Lister les tâches
crontab -l

# Format cron
# ┌───── minute (0-59)
# │ ┌───── heure (0-23)
# │ │ ┌───── jour du mois (1-31)
# │ │ │ ┌───── mois (1-12)
# │ │ │ │ ┌───── jour de la semaine (0-7, 0 et 7 = dimanche)
# │ │ │ │ │
# * * * * * commande

# Exemples
0 3 * * * /root/scripts/backup.sh           # tous les jours à 3h
*/5 * * * * /root/scripts/check-health.sh   # toutes les 5 minutes
0 0 * * 0 docker system prune -f            # dimanche minuit : nettoyage Docker
0 2 * * * docker exec taskflow-db pg_dump -U taskflow_user taskflow | gzip > /root/backups/taskflow-$(date +\%Y\%m\%d).sql.gz
```

### Rediriger la sortie

```bash
# Log de la tâche
0 3 * * * /root/scripts/backup.sh >> /var/log/backup.log 2>&1

# Pas de mail
0 3 * * * /root/scripts/backup.sh > /dev/null 2>&1
```

---

## 13. SSH avancé

### Tunnel SSH (accéder à un service distant en local)

```bash
# Accéder à pgAdmin (port 5560 du VPS) en local
ssh -L 5560:127.0.0.1:5560 root@<IP-VPS>
# → Ouvrir http://localhost:5560

# Accéder à PostgreSQL (port 5432 du VPS) en local
ssh -L 5432:127.0.0.1:5432 root@<IP-VPS>
# → psql -h localhost -p 5432 -U user -d base

# Accéder à 1Panel
ssh -L 8888:127.0.0.1:8888 root@<IP-VPS>
# → Ouvrir http://localhost:8888/<chemin-sécurisé>
```

### Rebond SSH (passer par un bastion)

```bash
ssh -J user@bastion root@serveur-interne
```

### Garder la session ouverte

Ajouter dans `~/.ssh/config` :

```
Host *
    ServerAliveInterval 60
    ServerAliveCountMax 3
```

### tmux / screen (sessions persistantes)

```bash
# tmux
tmux new -s deploy              # nouvelle session
tmux attach -t deploy           # se rattacher
tmux ls                         # lister les sessions
# Ctrl+B puis D                 # détacher (sans fermer)

# screen
screen -S deploy
screen -r deploy                # se rattacher
# Ctrl+A puis D                 # détacher
```

---

## 14. Sécuriser son serveur

### Checklist de sécurité

```bash
# 1. Désactiver la connexion root par mot de passe
nano /etc/ssh/sshd_config
# PermitRootLogin prohibit-password    ← seules les clés SSH fonctionnent
# PasswordAuthentication no            ← pas de mot de passe du tout
systemctl restart sshd

# 2. Changer le port SSH (optionnel)
# Port 2222                            ← dans /etc/ssh/sshd_config
# ATTENTION : ouvrir le port dans le pare-feu AVANT de redémarrer sshd

# 3. Installer fail2ban (bannir les IP qui brute-forcent)
apt install -y fail2ban
systemctl enable fail2ban

# 4. Mises à jour automatiques de sécurité
apt install -y unattended-upgrades
dpkg-reconfigure -plow unattended-upgrades

# 5. Ne pas exposer les BD sur 0.0.0.0
# Toujours utiliser 127.0.0.1 dans les ports Docker
# Accéder via tunnel SSH ou reverse proxy
```

---

## 15. Sauvegardes

### Script de sauvegarde complet

```bash
#!/bin/bash
# /root/scripts/backup.sh

DATE=$(date +%Y%m%d-%H%M)
BACKUP_DIR="/root/backups"
mkdir -p $BACKUP_DIR

# Sauvegarde PostgreSQL (tous les projets)
for container in $(docker ps --format "{{.Names}}" | grep -iE "postgres|postgis"); do
    USER=$(docker inspect $container --format '{{range .Config.Env}}{{println .}}{{end}}' | grep POSTGRES_USER | cut -d= -f2)
    if [ -n "$USER" ]; then
        docker exec -t $container pg_dumpall -U $USER | gzip > $BACKUP_DIR/${container}-${DATE}.sql.gz
        echo "Backup $container → OK"
    fi
done

# Supprimer les backups de plus de 7 jours
find $BACKUP_DIR -name "*.sql.gz" -mtime +7 -delete

echo "Sauvegarde terminée : $DATE"
```

```bash
chmod +x /root/scripts/backup.sh
# Ajouter au cron : 0 3 * * * /root/scripts/backup.sh >> /var/log/backup.log 2>&1
```

---

## 16. Mises à jour

```bash
# Mettre à jour la liste des paquets
apt update

# Voir les mises à jour disponibles
apt list --upgradable

# Installer les mises à jour
apt upgrade -y

# Mise à jour complète (peut changer des paquets)
apt full-upgrade -y

# Nettoyer les paquets obsolètes
apt autoremove -y
apt autoclean

# Redémarrage nécessaire ?
[ -f /var/run/reboot-required ] && echo "REBOOT REQUIS" || echo "Pas de reboot nécessaire"
```

---

## 17. Dépannage serveur

### Le serveur est lent

```bash
# 1. Charge CPU
uptime
top -bn1 | head -5

# 2. Mémoire
free -h
# Si "available" < 200M → manque de RAM

# 3. Disque plein ?
df -h /
# Si Use% > 90% → il faut libérer de l'espace

# 4. I/O disque
iostat -x 1 3    # (installer : apt install sysstat)

# 5. Quel processus consomme ?
ps aux --sort=-%mem | head -5
ps aux --sort=-%cpu | head -5
docker stats --no-stream
```

### Un service ne démarre pas

```bash
systemctl status <service>
journalctl -u <service> --tail 50
# Lire le message d'erreur et chercher la cause
```

### Connexion SSH refusée

```bash
# Depuis un autre accès (console VPS du fournisseur) :
systemctl status sshd
ufw status           # le port 22 est-il ouvert ?
cat /var/log/auth.log | tail -20
```

### Docker ne démarre pas

```bash
systemctl status docker
journalctl -u docker --tail 50
# Souvent : disque plein ou problème de permissions
df -h /var/lib/docker
```

### Identifier ce qui a changé récemment

```bash
# Dernières connexions
last | head -10

# Fichiers modifiés récemment
find /root -mtime -1 -type f 2>/dev/null
find /opt -mtime -1 -type f 2>/dev/null

# Dernières commandes exécutées
history | tail -50

# Logs système récents
journalctl --since "1 hour ago" --priority err
```

---

## Exercice final

1. Vérifie l'espace disque de ton VPS et identifie ce qui prend le plus de place.
2. Crée un script de sauvegarde pour un de tes projets PostgreSQL.
3. Ajoute-le en tâche cron pour 3h du matin.
4. Configure un tunnel SSH pour accéder à pgAdmin depuis ton Mac.
5. Vérifie que `fail2ban` est installé et actif.
