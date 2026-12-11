---
description: Procédure de sauvegarde manuelle, d'automatisation via cron et de restauration des données et de la base GLPI.
---

# Sauvegarde et restauration de GLPI

![Bannière SUPPORT UTILISATEUR](https://support-utilisateur.bts.loutik.fr/assets/banniere-support-utilisateur.png)

---

> [!note] Informations
>
> - **Auteur :** Louis MEDO
> - **Date :** 11/12/2026
> - **Domaine :** Support Utilisateur / GLPI

---

## 1. Sommaire

- [1. Sommaire](#1-sommaire)
- [2. Contexte](#2-contexte)
- [3. Lancer une sauvegarde manuelle](#3-lancer-une-sauvegarde-manuelle)
- [4. Automatiser la sauvegarde](#4-automatiser-la-sauvegarde)
- [5. Restauration des données GLPI](#5-restauration-des-donnees-glpi)

## 2. Contexte

La pérennité d'une instance GLPI repose sur la sauvegarde régulière et cohérente de deux éléments indissociables : la base de données MariaDB (contenant l'inventaire, les tickets et les utilisateurs) et les fichiers système délocalisés (`/var/lib/glpi/files` pour les pièces jointes et `/etc/glpi` pour la configuration et la clé de chiffrement `glpicrypt.key`).

Cette procédure détaille la réalisation d'une sauvegarde manuelle, son automatisation quotidienne avec rétention de 7 jours via `cron`, ainsi que la marche à suivre pour restaurer l'environnement en cas d'incident.

## 3. Lancer une sauvegarde manuelle

3.1. **Création du répertoire de sauvegarde et attribution des droits.** Préparation du dossier `/var/backups` avec l'utilisateur système `debian` comme propriétaire.

```bash title="Préparation du répertoire de sauvegarde"
sudo mkdir /var/backups
sudo chown debian:debian -R /var/backups
```

- `mkdir` : Crée le répertoire `/var/backups`.
- `chown -R` : Attribue récursivement l'utilisateur et le groupe `debian` comme propriétaires du dossier.

3.2. **Export de la base de données.** Création du sous-dossier dédié et sauvegarde logique de la base MariaDB `glpi`.

```bash title="Export générique avec mysqldump"
mkdir -p /var/backups/glpi
mysqldump -u [utilisateur_sql] -p [nom_base] > /var/backups/glpi/glpi_db_$(date +%F_%H%M).sql
```

```bash title="Export appliqué à l'installation GLPI"
mysqldump -u glpi_adm -p glpi > /var/backups/glpi/glpi_db_$(date +%F_%H%M).sql
```

- `mysqldump` : Utilitaire permettant d'exporter le contenu d'une base de données.
- `-u` : Spécifie le nom de l'utilisateur pour la connexion à la base.
- `-p` : Demande la saisie du mot de passe de l'utilisateur.
- `>` : Redirige le résultat de la commande (l'export) vers un fichier cible.
- `$(date +%F_%H%M)` : Exécute la commande `date` pour formater le nom du fichier avec la date du jour, l'heure et les minutes.

3.3. **Vérification de l'export SQL.** Contrôle de la taille du fichier généré et consultation de ses premières lignes pour confirmer l'intégrité du dump.

```bash title="Contrôle du fichier SQL"
ls -lh /var/backups/glpi/
head /var/backups/glpi/glpi_db_*.sql
```

- `ls -lh` : Liste les fichiers avec des détails (`-l`) et affiche leur taille dans un format lisible (`-h`).
- `head` : Affiche par défaut les 10 premières lignes du fichier pour contrôler son contenu.

```text title="Exemple de résultat"
total 1,2M
-rw-rw-r-- 1 debian debian    0 16 oct.  10:36 glpi_db_2026-10-16_1036.sql
-rw-rw-r-- 1 debian debian 1,2M 16 oct.  10:40 glpi_db_2026-10-16_1040.sql
==> /var/backups/glpi/glpi_db_2026-10-16_1036.sql <==

==> /var/backups/glpi/glpi_db_2026-10-16_1040.sql <==
/*M!999999\- enable the sandbox mode */ 
-- MariaDB dump 10.19-11.8.6-MariaDB, for debian-linux-gnu (x86_64)
--
-- Host: localhost    Database: glpi
-- ------------------------------------------------------
-- Server version       11.8.6-MariaDB-0+deb13u1 from Debian

/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
```

3.4. **Archivage des fichiers de configuration et des données.** Sauvegarde des pièces jointes, de la configuration et de la clé de chiffrement.

```bash title="Création de l'archive compressée"
tar czf /var/backups/glpi/glpi_files_$(date +%F_%H%M).tar.gz /var/lib/glpi/files /etc/glpi
```

- `tar` : Utilitaire permettant de regrouper et d'archiver des fichiers.
- `c` : Crée une nouvelle archive.
- `z` : Compresse l'archive au format gzip.
- `f` : Indique le nom du fichier d'archive à créer.

3.5. **Vérification de la présence de la clé de chiffrement.** Contrôle du contenu de l'archive sans l'extraire pour s'assurer que `glpicrypt.key` est bien incluse.

```bash title="Vérification de glpicrypt.key dans l'archive"
tar tzf /var/backups/glpi/glpi_files_*.tar.gz | grep glpicrypt.key
```

- `t` : Liste le contenu de l'archive sans l'extraire.
- `z` : Traite l'archive compressée avec gzip.
- `f` : Indique le fichier d'archive à lire.
- `| grep` : Filtre la sortie pour n'afficher que la ligne contenant le nom de la clé de chiffrement.

> [!note] Référence et rappel d'extraction
> - Source : [IT-Connect - Sauvegarder et restaurer une base de données avec mysqldump](https://www.it-connect.fr/comment-sauvegarder-et-restaurer-une-base-de-donnees-avec-mysqldump/)
> - Pour extraire une archive `.tar` standard : `tar -xvf fichier.tar`

## 4. Automatiser la sauvegarde

4.1. **Création du script de sauvegarde.** Création du script `/usr/local/bin/sauvegarde/glpi.sh` et attribution des droits d'exécution.

```bash title="Création du dossier et édition du script"
sudo mkdir /usr/local/bin/sauvegarde
sudo nano /usr/local/bin/sauvegarde/glpi.sh
```

```bash title="/usr/local/bin/sauvegarde/glpi.sh"
#!/bin/bash
# Sauvegarde de GLPI : base de données + fichiers + clé
DEST=/var/backups/glpi
DATE=$(date +%F_%H%M)
GLPI_DIR=/var/lib/glpi/files
DB_NAME=glpi
DB_USER=glpi_adm
RETENTION=7

# 1. Dump de la base (les identifiants sont lus depuis /root/.my.cnf)
mysqldump $DB_NAME > $DEST/glpi_db_$DATE.sql

# 2. Archive des fichiers et de la clé
tar czf $DEST/glpi_files_$DATE.tar.gz $GLPI_DIR /etc/glpi

# 3. Rétention : supprimer les sauvegardes de plus de $RETENTION jours
find $DEST -type f -mtime +$RETENTION -delete
echo "$(date) : sauvegarde terminée"
```

```bash title="Attribution des droits d'exécution"
sudo chmod +x /usr/local/bin/sauvegarde/glpi.sh
```

- `chmod +x` : Rend le script exécutable par le système.
- `find ... -mtime +$RETENTION -delete` : Supprime automatiquement les fichiers de sauvegarde âgés de plus de 7 jours.

4.2. **Sécurisation des identifiants SQL.** Utilisation d'un fichier `/root/.my.cnf` restreint au compte `root` pour éviter de stocker le mot de passe en clair dans le script et permettre l'exécution non interactive par `cron`.

```bash title="Création et sécurisation de /root/.my.cnf"
sudoedit /root/.my.cnf
```

```ini title="/root/.my.cnf"
[client]
user=glpi_adm
password=Azertyuiop123456*
```

```bash title="Restriction des permissions sur /root/.my.cnf"
sudo chmod 600 /root/.my.cnf
```

- `chmod 600` : Restreint la lecture et l'écriture du fichier uniquement à son propriétaire (`root`).

> [!warning] Exécution non interactive
> Ne pas utiliser l'option `-p` dans la commande `mysqldump` du script automatisé : avec `/root/.my.cnf`, le client MariaDB lit automatiquement l'utilisateur et le mot de passe sans demander de saisie interactive.

4.3. **Planification de la tâche quotidienne.** Configuration de la `crontab` du compte `root` pour lancer la sauvegarde tous les jours à 2h00.

```bash title="Ouverture de la crontab root"
sudo crontab -e
```

```text title="Sélection de l'éditeur (choisir l'option 2)"
no crontab for root - using an empty one
Select an editor.  To change later, run select-editor again.
1. /bin/nano        <---- easiest
2. /usr/bin/vim.basic
3. /usr/bin/vim.tiny
```

```cron title="Entrée à ajouter dans la crontab root"
# m h  dom mon dow   command
0 2 * * * /usr/local/bin/sauvegarde/glpi.sh >> /var/log/sauvegarde_glpi.log 2>&1
```

- `0 2 * * *` : Exécute la tâche tous les jours à 02h00.
- `>> /var/log/sauvegarde_glpi.log 2>&1` : Redirige la sortie standard et les erreurs vers un fichier de journalisation dédié en mode ajout.

## 5. Restauration des données GLPI {#5-restauration-des-donnees-glpi}

5.1. **Restauration de la base de données.** Réimportation du fichier SQL de sauvegarde dans la base `glpi`.

```bash title="Restauration de la base MariaDB"
mysql -u glpi_adm -p glpi < /var/backups/glpi/glpi_db_[DATE_HEURE].sql
```

- `mysql` : Utilitaire client permettant d'importer des données ou d'interagir avec une base de données.
- `-u` : Spécifie le nom de l'utilisateur pour la connexion à la base.
- `-p` : Demande la saisie du mot de passe de l'utilisateur.
- `<` : Redirige le contenu du fichier SQL de sauvegarde en entrée de la commande pour écraser et restaurer la base.

5.2. **Restauration des fichiers et de la configuration.** Extraction de l'archive vers la racine du système afin de replacer `/var/lib/glpi/files` et `/etc/glpi` (incluant `glpicrypt.key`) à leurs emplacements d'origine.

```bash title="Restauration des fichiers GLPI"
tar -xzf /var/backups/glpi/glpi_files_[DATE_HEURE].tar.gz -C /
```

- `tar` : Utilitaire permettant de manipuler ou d'extraire des archives.
- `-x` : Extrait les fichiers de l'archive.
- `-z` : Traite l'archive décompressée avec gzip.
- `-f` : Indique le nom du fichier d'archive à lire.
- `-C /` : Change le répertoire de destination vers la racine (`/`) avant l'extraction afin de replacer exactement les dossiers sauvegardés à leurs emplacements absolus d'origine (`/var/lib/glpi/files` et `/etc/glpi`).
