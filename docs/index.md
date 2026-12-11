# 👋 Bienvenue

![Bannière Support utilisateur](https://support-utilisateur.bts.loutik.fr/assets/banniere-support-utilisateur.png)

---

## 1. 🧭 Contexte

Cette documentation regroupe l'ensemble des procédures techniques, travaux pratiques et études réalisés dans le cadre du module **Support et mise à disposition de services informatiques** (BTS SIO - Lycée Paul-Louis Courier). Elle couvre le cycle de vie complet des services et du patrimoine informatique : déploiement et administration d'une plateforme ITSM/CMDB (GLPI), stratégies de sauvegarde et de restauration, tolérance aux pannes matérielles via RAID logiciel Linux, ainsi que l'étude des architectures Cloud et des plans de continuité et de reprise d'activité (PCA/PRA).

## 2. 🗺️ Navigation

L'arborescence de la documentation repose sur une logique de classement thématique : chaque dossier racine correspond à une notion clé du support utilisateur et regroupe les fichiers Markdown associés aux procédures et études.

```text
.
└── [notion]/
    ├── [procedure-notion].md
    └── [procedure-notion].md
```

## 3. 📚 Contenu

<!-- 
NE PAS SUPPRIMER CE COMMENTAIRE !!!

Message pour l'ia : Tu mets à jour avec les informations données en entrée dans le prompt et en utilisant la structure suivante

### [Catégorie | Ex. Cybersécurité, Administration et supervision des réseaux, Administration Windows, Cybersécurité, Exploitation des services]

- **[Nom de la technologie mise en place]** : [Bref description du contexte de mise en place de cette technologie]
-->

### Gestion de parc

- **GLPI 11 (Pile LAMP sur Debian 13)** : Déploiement complet de la solution ITSM et CMDB avec Apache2, PHP 8.4-FPM et MariaDB, incluant la sécurisation de l'arborescence et des cookies de session.
- **Entités et modèle RBAC GLPI** : Mise en place d'une architecture multi-tenant (isolation logique et héritage) et gestion des utilisateurs, profils et habilitations via l'interface web (IHM) et l'API REST.
- **Catégories ITIL** : Structuration du centre de services (Helpdesk) pour distinguer et router les incidents et les demandes de service via IHM et API REST.
- **Inventaire manuel et automatisé (GLPI Agent & GPO)** : Déclaration de postes (CI) dans la CMDB avec règles de réconciliation, et déploiement automatisé de l'agent GLPI sur les postes Windows par GPO Active Directory (MSI et clés de registre).

### Sauvegarde

- **Stratégie de sauvegarde GLPI (RPO / RTO)** : Identification des données critiques (base de données MariaDB, dossiers `files` et `config`, clé de chiffrement `glpicrypt.key`) et définition des fréquences et durées de rétention.
- **Sauvegarde manuelle et automatisée (`mysqldump`, `tar`, Bash, `cron`)** : Création d'exports SQL et d'archives compressées, automatisation via script Bash planifié avec gestion de la rétention et sécurisation des identifiants via `/root/.my.cnf`.
- **Restauration GLPI** : Procédure de réimportation de la base de données MariaDB et d'extraction des fichiers de configuration et pièces jointes à leurs emplacements d'origine.

### RAID

- **RAID logiciel Linux (`mdadm`)** : Création, formatage (`ext4`) et montage de grappes RAID 1 (miroir) et RAID 5 avec disque de secours (*spare*).
- **Simulation de pannes et intégrité** : Déclaration de disques défaillants, bascule automatique sur le disque *spare*, reconstruction des grappes et validation de l'intégrité des données via `sha256sum`.
- **Persistance au démarrage** : Enregistrement de la configuration des grappes dans `/etc/mdadm/mdadm.conf`, mise à jour de l'`initramfs` et montage automatique au boot via `/etc/fstab` (UUID).

### Cloud et continuité d'activité (PCA / PRA)

- **Cloud privé et Cloud public** : Étude comparative des modèles de déploiement (CAPEX vs OPEX, confidentialité, scalabilité, souveraineté des données, *vendor lock-in*) et schémas d'infrastructure associés.
- **Modèles de services Cloud (IaaS, PaaS, SaaS)** : Différenciation des périmètres de responsabilité entre fournisseur et client avec exemples d'usage.
- **Protection des données (Dell GDPI & règle 3-2-1-1-0)** : Analyse des impacts financiers des pertes de données et interruptions non planifiées, et mesures techniques et organisationnelles pour limiter les risques.
- **PCA et PRA** : Définition des indicateurs clés (RTO / DMIA, RPO / PDMA) et mise en perspective des mesures de continuité (haute disponibilité, réplication synchrone) et de reprise d'activité (sauvegardes immuables, IaC, procédures d'urgence).

## 4. 🧠 Compétences du référentiel de BTS SIO

<!-- 
NE PAS SUPPRIMER CE COMMENTAIRE !!!

Message pour l'ia : Tu mets à jour avec les informations données en entrée dans le prompt et en utilisant la structure suivante

### [Nom de la compétence principale]

- **[Sous-compétence mobilisée]** : justification
-->

### Gérer le patrimoine informatique

- **Recenser et identifier les ressources numériques** : Mise en place de la CMDB GLPI, création manuelle d'actifs (CI) et déploiement automatisé de GLPI Agent par GPO pour remonter l'inventaire matériel et logiciel.
- **Exploiter des référentiels, normes et standards adoptés par le prestataire informatique** : Application du référentiel ITIL dans GLPI pour classifier les incidents et les demandes, et respect de la règle de sauvegarde 3-2-1-1-0.
- **Mettre en place et vérifier les niveaux d'habilitation associés à un service** : Configuration du modèle RBAC (entités, profils, récursivité) dans GLPI et sécurisation des accès SQL via le principe de moindre privilège et `/root/.my.cnf`.
- **Vérifier les conditions de la continuité d'un service informatique** : Mise en œuvre de la tolérance aux pannes disque via RAID 1 et RAID 5 avec *spare* (`mdadm`), simulation de pannes, et définition des mesures PCA/PRA (RTO/RPO).
- **Gérer des sauvegardes** : Conception, automatisation par script Bash et `cron`, vérification et restauration des sauvegardes de la base de données, des fichiers et de la clé de chiffrement de GLPI.

### Répondre aux incidents et aux demandes d'assistance et d'évolution

- **Collecter, suivre et orienter des demandes** : Structuration des entités multi-tenant et de l'arborescence des catégories ITIL dans GLPI pour qualifier et router efficacement les tickets.
- **Traiter des demandes concernant les services réseau et système** : Administration de l'instance GLPI en IHM et via API REST, et gestion des incidents matériels simulés sur les grappes RAID Linux.

### Mettre à disposition des utilisateurs un service informatique

- **Déployer un service** : Installation et sécurisation complète de GLPI 11 sur Debian 13 (Apache2, PHP-FPM, MariaDB) et déploiement massif de l'agent d'inventaire par GPO.
- **Réaliser les tests d'intégration et d'acceptation d'un service** : Validation de la remontée d'inventaire GLPI, contrôle de l'intégrité des sauvegardes et vérification de l'intégrité des données RAID après panne (`sha256sum`) et redémarrage.

## 5. 🛠️ Comment utiliser la documentation ?

Ce site de documentation est généré automatiquement à partir de fichiers Markdown hébergés sur GitHub.

### 5.1 ✏️ Modifier la documentation

Pour contribuer ou mettre à jour la documentation, une approche GitOps est utilisée :

1. Cloner le dépôt en local :

```bash
git clone https://github.com/FireToak/support-utilisateur-docs.git
cd support-utilisateur-docs
```

2. Créer une nouvelle branche de travail :

```bash
git switch -c feat/nom-procedure
```

3. Créer ou modifier les fichiers `.md` dans le dossier thématique correspondant (ex : `gestion-de-parc/`, `sauvegarde/`, `raid/`, `cloud-pca-pra/`).

4. Indexer les modifications :

```bash
git add .
```

5. Créer un commit descriptif :

```bash
git commit -m "docs: ajout de la procédure"
```

6. Pousser la branche sur GitHub :

```bash
git push origin feat/nom-procedure
```

7. Ouvrir une Pull Request (PR) sur GitHub puis fusionner sur `main` après relecture.

*Une fois le `push` ou le `merge` effectué sur `main`, la chaîne CI/CD via GitHub Actions compile et déploie automatiquement la nouvelle version du site de documentation.*

---

## 👥 6. Auteur

- **Louis MEDO** : [LinkedIn](https://www.linkedin.com/in/louismedo/) | [Portfolio](https://louis.loutik.fr) | [GitHub](https://github.com/FireToak) | [Mail](mailto:louis.medo@loutik.fr)
