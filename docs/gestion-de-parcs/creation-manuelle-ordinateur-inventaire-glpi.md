---
description: Procédure de création manuelle et d'enrichissement technique d'un ordinateur dans l'inventaire GLPI.
---

# Création manuelle d'un ordinateur dans l'inventaire GLPI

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
- [3. Prérequis](#3-prerequis)
- [4. Création de la fiche ordinateur](#4-creation-de-la-fiche-ordinateur)
- [5. Liaisons et composants de l'actif](#5-liaisons-et-composants-de-lactif)

## 2. Contexte

Dans le cadre de la gestion de parc et de la CMDB au sein de l'infrastructure, l'enregistrement manuel d'un poste de travail dans GLPI permet de référencer les équipements avant même le déploiement d'un agent d'inventaire automatisé.

L'association de l'ordinateur `PC-COMPTA-01` à un lieu physique, un statut de cycle de vie et un usager (`l.medo`) assure la traçabilité du matériel et permet son rattachement direct lors de la création de tickets depuis le portail Self-Service.

## 3. Prérequis {#3-prerequis}

- Disposer d'un accès réseau vers l'interface web d'administration de GLPI.
- Être authentifié avec un compte disposant des droits de création sur le module **Parc > Ordinateurs**.
- Avoir sélectionné l'entité cible appropriée dans le sélecteur d'entité en haut à droite de l'interface.
- Disposer des informations matérielles et réseau de la machine (adresse MAC, adresse IP, numéro de série, localisation).

## 4. Création de la fiche ordinateur {#4-creation-de-la-fiche-ordinateur}

4.1. **Accès au module d'inventaire.** Navigation vers le registre des ordinateurs pour créer l'enregistrement en base.

```text title="Chemin de navigation GLPI"
Parc > Ordinateurs > Bouton "Ajouter"
```

- `Parc` : Catégorie regroupant l'ensemble des éléments matériels et immatériels du système d'information.
- `Ordinateurs` : Module spécifique gérant les stations de travail, les serveurs et les machines virtuelles.

4.2. **Saisie des caractéristiques générales.** Renseignement des champs d'identification et d'affectation fonctionnelle de l'actif.

| Paramètre | Valeur                  | Description                                                                                                                     |
| :-------- | :---------------------- | :------------------------------------------------------------------------------------------------------------------------------ |
| `Nom`     | `PC-COMPTA-01`          | Nom NetBIOS/DNS de la machine. Il doit impérativement respecter la convention de nommage de l'entreprise.                       |
| `Lieu`    | `Bâtiment A - Bureau 204` | Emplacement physique facilitant les interventions sur site des techniciens.                                                     |
| `Usager`  | `l.medo`                | Permet d'associer la machine à son propriétaire ou service fonctionnel (essentiel pour le portail Self-Service de création de tickets). |
| `Statut`  | `En production`         | Indique la phase du cycle de vie, permettant de filtrer les vues de la CMDB.                                                    |
| `Type`    | `Bureau`                | Définit la typologie matérielle du poste de travail.                                                                            |

## 5. Liaisons et composants de l'actif

5.1. **Ajout des composants matériels et réseau.** Une fois la « coquille » de l'ordinateur créée, il faut l'enrichir techniquement pour refléter sa configuration réelle.

```text title="Onglets de la fiche ordinateur"
Fiche de l'ordinateur > Onglet "Composants" (pour CPU, RAM, Disques durs)
Fiche de l'ordinateur > Onglet "Ports réseau" (pour la connectivité IP/MAC)
```

- `Composants` : Spécification des ressources système. Permet d'anticiper les obsolescences ou les goulets d'étranglement capacitifs.
- `Ports réseau` : Renseignement manuel de la carte réseau, de l'adresse IP et surtout de l'adresse MAC.

> [!warning] Règle de réconciliation (Adresse MAC)
> Si l'équipement est amené à recevoir l'agent GLPI ultérieurement, la saisie exacte de l'**Adresse MAC** ou du **Numéro de série** (dans l'onglet principal) est capitale. Ces champs sont utilisés par le moteur de règles de GLPI pour effectuer la réconciliation : l'agent mettra à jour cette fiche manuelle au lieu de créer un doublon dans l'inventaire.
