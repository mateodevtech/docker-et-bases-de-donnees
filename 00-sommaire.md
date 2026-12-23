# Formation : Docker, bases de données, 1Panel et gestion de serveur

## Objectif
Savoir administrer un serveur Linux, gérer Docker, retrouver et administrer n'importe quelle base de données, et maîtriser 1Panel — même sans documentation.

## Modules

| # | Module | Fichier | Durée |
|---|--------|---------|-------|
| 1 | Les bases de Docker | `01-bases-docker.md` | 15 min |
| 2 | Lister et comprendre les conteneurs | `02-lister-conteneurs.md` | 20 min |
| 3 | Inspecter un conteneur | `03-inspecter-conteneur.md` | 25 min |
| 4 | Trouver la base de données d'un projet | `04-trouver-la-bd.md` | 20 min |
| 5 | Se connecter à PostgreSQL depuis un conteneur | `05-connexion-postgresql.md` | 25 min |
| 6 | pgAdmin : installation, accès, configuration | `06-pgadmin.md` | 20 min |
| 7 | Réseaux Docker et communication inter-conteneurs | `07-reseaux-docker.md` | 25 min |
| **8** | **Maîtriser 1Panel — guide complet** | `08-1panel.md` | **60 min** |
| 9 | Cas pratiques | `09-cas-pratiques.md` | 30 min |
| 10 | Aide-mémoire Docker (cheat sheet) | `10-cheat-sheet.md` | Référence |
| **11** | **Gestion de serveur Linux — les fondamentaux** | `11-gestion-serveur.md` | **60 min** |

## Prérequis
- Un VPS ou machine avec Docker installé
- 1Panel installé sur le VPS
- Accès SSH root (ou utilisateur dans le groupe `docker`)
- Un navigateur web (pour pgAdmin et 1Panel)

## Durée estimée
~5 heures pour tout parcourir, exercices compris.

## Modules phares

### Module 8 — Maîtriser 1Panel
Accès et credentials, navigation complète, gestion des BD (et pourquoi certaines n'apparaissent pas), Docker, sites web, SSL, cron, pare-feu, monitoring, App Store, commandes CLI, fichiers importants, config complète d'un projet de A à Z, dépannage.

### Module 11 — Gestion de serveur Linux
SSH et clés, connaissance du serveur, fichiers et permissions, processus, mémoire/CPU/disque, réseau, systemd, pare-feu, logs, cron, SSH avancé (tunnels, tmux), sécurisation, sauvegardes, mises à jour, dépannage.

## Repo
`github.com/mateodevtech/docker-et-bases-de-donnees`
