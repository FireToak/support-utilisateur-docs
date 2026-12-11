---
description: Procédure de déploiement, de test de tolérance aux pannes et de persistance de grappes RAID 1 et RAID 5 sous Linux avec mdadm.
---

# Déploiement et gestion de grappes RAID 1 et RAID 5 avec mdadm

![Bannière SUPPORT UTILISATEUR](https://support-utilisateur.bts.loutik.fr/assets/banniere-support-utilisateur.png)

---

> [!note] Informations
>
> - **Auteur :** Louis MEDO
> - **Date :** 11/12/2026
> - **Domaine :** Administration Système / Stockage Linux (RAID)

---

## 1. Sommaire

- [1. Sommaire](#1-sommaire)
- [2. Contexte](#2-contexte)
- [3. Identification des disques](#3-identification-des-disques)
- [4. Création du RAID 1](#4-creation-du-raid-1)
- [5. Simulation de panne sur le RAID 1](#5-simulation-de-panne-sur-le-raid-1)
- [6. Création du RAID 5](#6-creation-du-raid-5)
- [7. Simulation de panne sur le RAID 5](#7-simulation-de-panne-sur-le-raid-5)
- [8. Persistance de la configuration](#8-persistance-de-la-configuration)

## 2. Contexte

Cette procédure détaille la mise en place de deux grappes RAID logicielles sous Linux à l'aide de l'utilitaire `mdadm` :

- Une grappe **RAID 1** (`/dev/md0`, miroir sur 2 disques) destinée à assurer la haute disponibilité par réplication complète des données.
- Une grappe **RAID 5** (`/dev/md1`, parité distribuée sur 3 disques actifs + 1 disque de secours *hot spare*) permettant d'optimiser la capacité utile tout en tolérant la perte d'un disque avec reconstruction automatique.

Elle couvre également les tests de simulation de panne, la vérification de l'intégrité des données et la configuration de la persistance au redémarrage via `/etc/mdadm/mdadm.conf`, `initramfs` et `/etc/fstab`.

## 3. Identification des disques

3.1. **Inventaire des périphériques de stockage.** Affichage de l'arborescence des disques et de leurs tailles afin de distinguer le disque système des disques dédiés aux grappes RAID.

```bash title="Lister les disques disponibles"
lsblk
```

- `lsblk` : Liste les disques et partitions avec leur taille pour identifier le disque système (20 Go, à ne jamais utiliser) et les 6 disques de 1 Go.

| Rôle                                       | Repère | Nom du disque |
| :----------------------------------------- | :----- | :------------ |
| Disque système (20 Go) : à ne jamais utiliser | -      | `/dev/sda`    |
| RAID 1, disque A                           | `R1-A` | `/dev/sdb`    |
| RAID 1, disque B                           | `R1-B` | `/dev/sdc`    |
| RAID 5, disque A                           | `R5-A` | `/dev/sdd`    |
| RAID 5, disque B                           | `R5-B` | `/dev/sde`    |
| RAID 5, disque C                           | `R5-C` | `/dev/sdf`    |
| RAID 5, disque de secours                  | `SPARE`| `/dev/sdg`    |

> [!warning] Protection du disque système
> Ne jamais inclure `/dev/sda` dans une commande `mdadm` ou `mkfs` : il héberge le système d'exploitation.

## 4. Création du RAID 1 {#4-creation-du-raid-1}

4.1. **Assemblage de la grappe RAID 1.** Création du volume miroir `/dev/md0` à partir des deux disques dédiés (`R1-A` et `R1-B`).

```bash title="Création de la grappe /dev/md0"
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc
```

- `sudo` : Exécute la commande avec les droits administrateur.
- `mdadm --create /dev/md0` : Crée une nouvelle grappe RAID logicielle nommée `/dev/md0` (répondre `N` pour *write-intent bitmap* et `y` pour confirmer la création).
- `--level=1` : Définit le niveau de RAID (RAID 1, miroir).
- `--raid-devices=2 /dev/sdb /dev/sdc` : Indique le nombre de disques actifs (`2`) et les disques utilisés (`R1-A` et `R1-B`).

4.2. **Vérification de l'état de la grappe.** Contrôle de la synchronisation et des métadonnées de `/dev/md0`.

```bash title="Vérification de /dev/md0"
cat /proc/mdstat
sudo mdadm --detail /dev/md0
```

- `cat /proc/mdstat` : Affiche l'état synthétique en temps réel des grappes RAID actives.
- `mdadm --detail /dev/md0` : Affiche les informations détaillées de la grappe `/dev/md0` (niveau, capacité, état des disques).

4.3. **Formatage et montage du volume.** Création du système de fichiers `ext4` et montage sur `/mnt/raid1/mesDocuments`.

```bash title="Formatage et montage du RAID 1"
sudo mkfs.ext4 -L mesDocuments /dev/md0
sudo mkdir -p /mnt/raid1/mesDocuments
sudo mount /dev/md0 /mnt/raid1/mesDocuments
```

- `mkfs.ext4 -L mesDocuments /dev/md0` : Formate la grappe `/dev/md0` en système de fichiers `ext4` avec le nom (label) `mesDocuments`.
- `mkdir -p /mnt/raid1/mesDocuments` : Crée le répertoire de point de montage ainsi que les dossiers parents si nécessaire (`-p`).
- `mount /dev/md0 /mnt/raid1/mesDocuments` : Monte le volume RAID 1 dans le dossier cible.

4.4. **Validation de l'espace et écriture de test.** Contrôle de l'espace disponible et création d'un fichier témoin.

```bash title="Test d'écriture sur le RAID 1"
df -h /mnt/raid1/mesDocuments
echo "Test RAID 1" | sudo tee /mnt/raid1/mesDocuments/test.txt
```

- `df -h` : Affiche l'espace disque disponible et utilisé dans un format lisible (`-h` pour *human-readable*).
- `echo ... | sudo tee ...` : Crée le fichier `test.txt` dans `mesDocuments` et y écrit du texte avec les droits administrateur.

## 5. Simulation de panne sur le RAID 1

5.1. **Déclaration d'un disque défaillant.** Simulation de la perte du disque `R1-B` (`/dev/sdc`) et vérification de la continuité d'accès aux données.

```bash title="Simulation de panne sur /dev/sdc"
sudo mdadm --manage /dev/md0 --fail /dev/sdc
sudo mdadm --detail /dev/md0
cat /mnt/raid1/mesDocuments/test.txt
```

- `mdadm --manage /dev/md0 --fail /dev/sdc` : Déclare le disque `R1-B` (`/dev/sdc`) comme défaillant sur la grappe `/dev/md0`.
- `mdadm --detail /dev/md0` : Vérifie l'état dégradé de la grappe (ligne `State`).
- `cat /mnt/raid1/mesDocuments/test.txt` : Vérifie que le fichier reste lisible malgré la panne.

5.2. **Remplacement du disque et reconstruction.** Retrait du disque en panne puis réinsertion pour déclencher la resynchronisation du miroir.

```bash title="Retrait et réinsertion de /dev/sdc"
sudo mdadm --manage /dev/md0 --remove /dev/sdc
sudo mdadm --manage /dev/md0 --add /dev/sdc
cat /proc/mdstat
sudo mdadm --detail /dev/md0
```

- `--remove /dev/sdc` : Retire le disque défaillant de la grappe.
- `--add /dev/sdc` : Ajoute le disque (réutilisé comme disque neuf) dans la grappe pour lancer la reconstruction.
- `cat /proc/mdstat` et `mdadm --detail /dev/md0` : Observent la reconstruction puis le retour à l'état normal (`clean`).

## 6. Création du RAID 5 {#6-creation-du-raid-5}

6.1. **Assemblage de la grappe RAID 5 avec disque de secours.** Création du volume `/dev/md1` composé de 3 disques actifs (`R5-A`, `R5-B`, `R5-C`) et d'un disque *spare* (`SPARE`).

```bash title="Création de la grappe /dev/md1"
sudo mdadm --create /dev/md1 --level=5 --raid-devices=3 /dev/sdd /dev/sde /dev/sdf --spare-devices=1 /dev/sdg
sudo mdadm --detail /dev/md1
```

- `mdadm --create /dev/md1 --level=5` : Crée une grappe RAID 5 nommée `/dev/md1`.
- `--raid-devices=3 /dev/sdd /dev/sde /dev/sdf` : Associe les 3 disques actifs (`R5-A`, `R5-B`, `R5-C`).
- `--spare-devices=1 /dev/sdg` : Ajoute 1 disque de secours (`SPARE`).
- `mdadm --detail /dev/md1` : Observe la capacité utile et l'état de la grappe.

6.2. **Formatage et montage du volume.** Création du système de fichiers `ext4` et montage sur `/mnt/raid5/documents`.

```bash title="Formatage et montage du RAID 5"
sudo mkfs.ext4 -L documents /dev/md1
sudo mkdir -p /mnt/raid5/documents
sudo mount /dev/md1 /mnt/raid5/documents
df -h /mnt/raid5/documents
```

- `mkfs.ext4 -L documents /dev/md1` : Formate `/dev/md1` en `ext4` avec le label `documents`.
- `mkdir -p` et `mount` : Crée le point de montage et monte la grappe RAID 5.
- `df -h /mnt/raid5/documents` : Affiche l'espace disque du volume monté.

6.3. **Génération d'un fichier témoin et calcul d'empreinte.** Création d'un fichier aléatoire de 100 Mo et relevé de son empreinte SHA-256 avant simulation de panne.

```bash title="Création du fichier de test et empreinte SHA-256"
sudo dd if=/dev/urandom of=/mnt/raid5/documents/fichier.txt bs=1M count=100
sha256sum /mnt/raid5/documents/fichier.txt
```

- `dd` : Génère un fichier de 100 Mo (`bs=1M` pour des blocs de 1 Mo, `count=100` blocs) rempli de données aléatoires (`if=/dev/urandom`) vers `of=/mnt/raid5/documents/fichier.txt`.
- `sha256sum` : Calcule l'empreinte cryptographique SHA-256 du fichier pour vérifier son intégrité ultérieurement.

## 7. Simulation de panne sur le RAID 5

7.1. **Surveillance en temps réel.** Lancement d'une console dédiée au suivi de la reconstruction dans un second terminal.

```bash title="Suivi continu de /proc/mdstat (second terminal)"
watch -n 1 cat /proc/mdstat
```

- `watch -n 1` : Exécutée dans un second terminal, relance `cat /proc/mdstat` toutes les secondes (`-n 1`) pour surveiller la reconstruction en continu.

7.2. **Déclaration d'une panne et bascule sur le disque de secours.** Simulation de la défaillance du disque `R5-A` (`/dev/sdd`) et contrôle de l'intégrité du fichier témoin.

```bash title="Simulation de panne sur /dev/sdd (premier terminal)"
sudo mdadm --manage /dev/md1 --fail /dev/sdd
sudo mdadm --detail /dev/md1
sha256sum /mnt/raid5/documents/fichier.txt
```

- `--fail /dev/sdd` : Simule la panne du disque `R5-A` dans le premier terminal (le disque de secours `/dev/sdg` prend automatiquement le relais).
- `mdadm --detail /dev/md1` : Contrôle l'état de la grappe après reconstruction.
- `sha256sum` : Recalcule l'empreinte de `fichier.txt` pour vérifier qu'elle est identique à celle relevée avant la panne.

7.3. **Remplacement du disque défaillant.** Retrait de `/dev/sdd` puis réinsertion afin qu'il devienne le nouveau disque de secours.

```bash title="Retrait et réinsertion de /dev/sdd"
sudo mdadm --manage /dev/md1 --remove /dev/sdd
sudo mdadm --manage /dev/md1 --add /dev/sdd
sudo mdadm --detail /dev/md1
```

- `--remove /dev/sdd` : Retire le disque en panne de la grappe.
- `--add /dev/sdd` : Réinsère le disque dans la grappe (il devient alors le nouveau disque de secours `spare`).
- `mdadm --detail /dev/md1` : Vérifie le nouveau rôle du disque dans la grappe.

## 8. Persistance de la configuration

8.1. **Constat de non-persistance après redémarrage.** Redémarrage de la machine virtuelle avant configuration de la persistance pour observer le comportement par défaut.

```bash title="Redémarrage initial"
sudo reboot
```

```bash title="Vérification après redémarrage"
ls -la /mnt/raid1/mesDocuments /mnt/raid5/documents
df -h
cat /proc/mdstat
sudo mdadm --detail --scan
```

- `ls -la` : Vérifie l'absence des fichiers dans les dossiers (les grappes ne sont plus montées après redémarrage).
- `df -h` : Constate que `/dev/md0` et `/dev/md1` ne figurent plus dans les volumes montés.
- `cat /proc/mdstat` et `mdadm --detail --scan` : Repèrent les grappes existantes et leur nom actuel (ex. `/dev/md0`, `/dev/md1` ou `/dev/md126`, `/dev/md127`).

8.2. **Remontage manuel temporaire.** Vérification de la présence des données avant d'inscrire la configuration de façon permanente.

```bash title="Remontage manuel des volumes"
sudo mount /dev/md0 /mnt/raid1/mesDocuments
sudo mount /dev/md1 /mnt/raid5/documents
ls -la /mnt/raid1/mesDocuments /mnt/raid5/documents
```

- `mount` : Remonte manuellement les deux volumes.
- `ls -la` : Confirme que les fichiers `test.txt` et `fichier.txt` sont toujours présents.

8.3. **Enregistrement des grappes dans `mdadm.conf` et mise à jour d'`initramfs`.** Déclaration des grappes pour garantir leur assemblage automatique dès le démarrage du noyau.

```bash title="Sauvegarde de la configuration mdadm"
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm/mdadm.conf
sudo update-initramfs -u
```

- `mdadm --detail --scan | sudo tee -a /etc/mdadm/mdadm.conf` : Récupère la configuration des grappes et l'ajoute à la fin (`-a`) du fichier `/etc/mdadm/mdadm.conf` afin que le système les assemble correctement au démarrage.
- `update-initramfs -u` : Met à jour (`-u`) l'image de démarrage (`initramfs`) pour prendre en compte `mdadm.conf` dès le boot.

8.4. **Configuration du montage automatique dans `/etc/fstab`.** Relevé des UUID des systèmes de fichiers et ajout des entrées correspondantes.

```bash title="Relevé des UUID et édition de /etc/fstab"
sudo blkid /dev/md0 /dev/md1
sudo nano /etc/fstab
```

```text title="Lignes à ajouter dans /etc/fstab"
UUID=<UUID_de_md0>  /mnt/raid1/mesDocuments  ext4  defaults  0  2
UUID=<UUID_de_md1>  /mnt/raid5/documents     ext4  defaults  0  2
```

- `blkid` : Affiche les identifiants uniques (`UUID`) des systèmes de fichiers de `/dev/md0` et `/dev/md1`.
- `UUID=...` : Identifie la partition de façon fiable, indépendamment du nom du périphérique.
- `ext4` : Type de système de fichiers.
- `defaults` : Options de montage par défaut.
- `0` : Désactive la sauvegarde par `dump`.
- `2` : Ordre de vérification du système de fichiers au démarrage (`fsck`, `2` pour les partitions non-système).

8.5. **Validation finale de la persistance.** Test de la syntaxe `/etc/fstab` avant redémarrage, puis contrôle du montage automatique.

```bash title="Test de fstab et redémarrage"
sudo mount -a
sudo reboot
```

```bash title="Vérification après redémarrage"
ls -la /mnt/raid1/mesDocuments /mnt/raid5/documents
```

- `mount -a` : Teste le fichier `/etc/fstab` en montant toutes les entrées qui y figurent (aucune erreur ne doit s'afficher).
- `reboot` : Redémarre la machine pour valider la persistance.
- `ls -la` : Vérifie après redémarrage que les grappes sont bien montées automatiquement et que les fichiers sont présents.
