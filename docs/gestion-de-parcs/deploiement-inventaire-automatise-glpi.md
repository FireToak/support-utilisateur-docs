---
description: Procédure de déploiement et de configuration de l'agent GLPI sur Windows via GPO (Group Policy Object).
---

# Déploiement de l'agent GLPI sur Windows via GPO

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
- [3. Activation de l'inventaire dans GLPI](#3-activation-de-linventaire-dans-glpi)
- [4. Création de la GPO pour déployer l'agent GLPI](#4-creation-de-la-gpo-pour-deployer-lagent-glpi)
- [5. Test et validation](#5-test-et-validation)

## 2. Contexte

L'agent GLPI est basé sur l'agent open source FusionInventory. Il permet d'inventorier automatiquement les équipements (ordinateurs, smartphones, tablettes) pour remonter les informations matérielles et logicielles dans GLPI. L'agent est compatible avec plusieurs systèmes d'exploitation, incluant Windows (32 et 64 bits), macOS, Linux et Android.

Cette procédure détaille l'activation de l'inventaire natif dans GLPI ainsi que le déploiement automatisé et la configuration de l'agent sur les postes Windows via une **GPO (Group Policy Object)**.

## 3. Activation de l'inventaire dans GLPI

3.1. **Activer la fonctionnalité.** Contrairement aux versions précédentes nécessitant un plugin, la fonction d'inventaire est native dans GLPI 10+ mais désactivée par défaut.

```text title="Chemin de navigation GLPI"
Administration > Inventaire > Cocher "Activer l'inventaire" > Sauvegarder
```

- `Administration` : Menu latéral pour les paramètres globaux.
- `Inventaire` : Section dédiée à la configuration de la remontée d'informations.
- `Activer l'inventaire` : Option à cocher pour autoriser GLPI à recevoir les données des agents.

![Capture d'écran - Activation de l'inventaire dans GLPI](./assets/deploiement-inventaire-automatise-glpi/01-activer-inventaire-glpi.png)

## 4. Création de la GPO pour déployer l'agent GLPI {#4-creation-de-la-gpo-pour-deployer-lagent-glpi}

4.1. **Préparation du package d'installation.** Téléchargez le package MSI de l'agent GLPI depuis le dépôt GitHub officiel et placez-le sur un partage réseau accessible en lecture par le groupe `Ordinateurs du domaine`.

- [GitHub Releases - GLPI Agent](https://github.com/glpi-project/glpi-agent/releases)
- Procédure de création d'un partage réseau sur Windows Server

4.2. **Création et liaison de la GPO.** Dans la console **Gestion de stratégie de groupe**, créez une GPO nommée `Logiciel - Agent GLPI - Installer` et liez-la à l'Unité d'Organisation (OU) contenant les postes cibles.

![Capture d'écran - Création et liaison de la GPO](./assets/deploiement-inventaire-automatise-glpi/02-creer-objet-gpo.png)

> [!note] Informations
> Si vous créez la GPO directement à la racine du domaine, l'agent GLPI sera installé sur toutes les machines du domaine (serveurs et ordinateurs).

4.3. **Configuration du déploiement logiciel.** Paramétrez l'installation du package MSI via la GPO. Pour ouvrir la configuration de la GPO, faites un clic droit dessus, puis cliquez sur **Modifier**.

```text title="Chemin GPO - Installation de logiciel"
Configuration ordinateur > Stratégies > Paramètres du logiciel > Installation de logiciel
```

| Paramètre             | Valeur                                                        | Description                                                                   |
| :-------------------- | :------------------------------------------------------------ | :---------------------------------------------------------------------------- |
| `Action`              | `Clic droit > Nouveau > Package`                              | Déclare un nouveau paquet MSI à déployer.                                     |
| `Chemin`              | `\\GLPI-AD\applications-commun\...`                           | Chemin UNC de votre partage SMB contenant le fichier `.msi`.                  |
| `Type de déploiement` | `Attribué`                                                    | Force l'installation automatique du package MSI au démarrage du poste client. |

- `Installation de logiciel` : Permet de forcer l'installation du package MSI au démarrage du poste.
- `Attribué` : L'installation se fera automatiquement.

![Capture d'écran - Déploiement du package MSI via GPO](./assets/deploiement-inventaire-automatise-glpi/03-configuration-deploiement-logiciel.png)

4.4. **Configuration de l'agent via le Registre.** Configurez les paramètres de l'agent GLPI en définissant des clés de registre via la GPO.

```text title="Chemin GPO - Préférences Registre"
Configuration ordinateur > Préférences > Paramètres Windows > Registre
```

Action : `Clic droit > Nouveau > Élément Registre`

**Valeur 1 : Serveur GLPI**

| Paramètre              | Valeur                                              |
| :--------------------- | :-------------------------------------------------- |
| `Action`               | `Mettre à jour`                                     |
| `Ruche`                | `HKEY_LOCAL_MACHINE`                                |
| `Chemin d'accès`       | `SOFTWARE\GLPI-Agent`                               |
| `Nom de valeur`        | `server`                                            |
| `Type de valeur`       | `REG_SZ`                                            |
| `Données de valeur`    | `https://glpi.yourdomain.lan` *(URL de votre GLPI)* |

![Capture d'écran - Configuration des clés de registre](./assets/deploiement-inventaire-automatise-glpi/04-registre-serveur-glpi.png)

**Valeur 2 : Tag (Optionnel)**

| Paramètre              | Valeur                                         |
| :--------------------- | :--------------------------------------------- |
| `Action`               | `Mettre à jour`                                |
| `Ruche`                | `HKEY_LOCAL_MACHINE`                           |
| `Chemin d'accès`       | `SOFTWARE\GLPI-Agent`                          |
| `Nom de valeur`        | `tag`                                          |
| `Type de valeur`       | `REG_SZ`                                       |
| `Données de valeur`    | `client` *(Votre tag, ex : client ou serveur)* |

![Capture d'écran - Configuration des clés de registre](./assets/deploiement-inventaire-automatise-glpi/05-registre-tag-glpi.png)

## 5. Test et validation

5.1. **Application de la GPO sur un poste.** Sur un poste de travail membre de l'OU ciblée, forcez la mise à jour des stratégies de groupe.

```cmd title="Forcer la mise à jour des GPO"
gpupdate /force
```

- `/force` : Réapplique l'ensemble des stratégies de groupe, même celles qui n'ont pas été modifiées, et propose un redémarrage si un déploiement logiciel est en attente.

![Capture d'écran - Résultat du gpupdate /force](./assets/deploiement-inventaire-automatise-glpi/06-gpupdate-force-glpi.png)

- Après le redémarrage, vérifiez que **GLPI Agent** est bien présent dans la liste des applications installées.

5.2. **Forcer l'inventaire manuellement.** Par défaut, l'inventaire ne se lance pas immédiatement (il faut patienter environ 1 heure). Pour tester immédiatement, accédez à l'interface web locale de l'agent.

```text title="Interface locale de l'agent GLPI"
URL locale : http://127.0.0.1:62354
Action     : Cliquer sur "Force an inventory"
```

- L'interface locale permet de déclencher manuellement la remontée d'informations vers le serveur GLPI.

![Capture d'écran - Interface locale de l'agent GLPI](./assets/deploiement-inventaire-automatise-glpi/07-force-inventaire-glpi.png)

5.3. **Vérification dans GLPI.** Vérifiez que l'agent et la machine sont bien remontés dans l'interface web de GLPI.

```text title="Chemins de vérification dans GLPI"
Vérification de l'agent      : Administration > Inventaire > Agents
Vérification de l'équipement : Parc > Ordinateurs
```

![Capture d'écran - Vérification de la remontée dans GLPI](./assets/deploiement-inventaire-automatise-glpi/08-agents-glpi.png)
