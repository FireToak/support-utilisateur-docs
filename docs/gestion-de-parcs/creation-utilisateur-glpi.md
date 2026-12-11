---
description: Procédure de création d'un utilisateur local et d'affectation des habilitations RBAC dans GLPI.
---

# Création d'un utilisateur local et affectation des habilitations RBAC dans GLPI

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
- [4. Création du compte utilisateur](#4-creation-du-compte-utilisateur)
- [5. Affectation des profils et entités (RBAC)](#5-affectation-des-profils-et-entites-rbac)

## 2. Contexte

Dans le cadre de la gestion des identités et des accès (IAM) sur la plateforme GLPI, la création d'un compte local et l'attribution de ses habilitations permettent de contrôler finement les permissions opérationnelles selon le modèle RBAC (Role-Based Access Control).

Le provisioning du compte `d.robic` et son rattachement à l'entité `LOUTIK` avec un profil `Super-Admin` en mode récursif assurent une administration centralisée tout en maintenant la traçabilité des actions et l'intégrité de l'historique ITSM.

## 3. Prérequis {#3-prerequis}

- Disposer d'un accès réseau vers l'interface web d'administration de GLPI.
- Être authentifié avec un compte disposant des droits de gestion sur les modules **Utilisateurs** et **Habilitations** (profil `Super-Admin`).
- Disposer d'un gestionnaire de mots de passe (vault) pour générer et stocker de manière sécurisée le mot de passe initial.
- Vérifier que l'entité cible `LOUTIK` existe dans l'arbre organisationnel.

## 4. Création du compte utilisateur {#4-creation-du-compte-utilisateur}

4.1. **Accès au gestionnaire des identités.** Navigation vers le répertoire consolidant les utilisateurs locaux et synchronisés.

```text title="Chemin de navigation GLPI"
Administration > Utilisateurs > Bouton "Ajouter"
```

- `Administration` : Regroupe la configuration globale du système et la gestion de l'IAM (Identity and Access Management).
- `Utilisateurs` : Interface listant les identités et permettant les opérations CRUD (Create, Read, Update, Delete).

![Capture d'écran - Accès au module Utilisateurs](./assets/creation-utilisateur-glpi/01-chemin.png)

4.2. **Déclaration des attributs du compte.** Saisie des informations fondamentales pour instancier l'utilisateur dans l'application.

| Paramètre      | Valeur                                           | Description                                                                                                                                      |
| :------------- | :----------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------- |
| `Identifiant`  | `d.robic`                                        | Le login de l'utilisateur (convention de nommage standardisée type `p.nom`).                                                                     |
| `Mot de passe` | `[Généré aléatoirement et stocké dans un vault]` | Secret d'authentification généré selon la politique de complexité en vigueur et consigné dans un coffre-fort de mots de passe.                   |
| `Actif`        | `Oui`                                            | Option permettant de désactiver l'accès au portail (lors de l'offboarding par exemple) tout en conservant l'intégrité de l'historique des tickets associés à l'utilisateur. |

![Capture d'écran - Création du compte utilisateur d.robic](./assets/creation-utilisateur-glpi/02-creation-compte.png)

## 5. Affectation des profils et entités (RBAC) {#5-affectation-des-profils-et-entites-rbac}

5.1. **Délégation des privilèges.** Attribution du couple entité/profil définissant le périmètre d'action de l'utilisateur dans l'application.

```text title="Chemin d'affectation des habilitations"
Fiche de l'utilisateur > Onglet "Habilitations" > Bouton "Ajouter une habilitation"
```

| Paramètre  | Valeur        | Description                                                                                                                                                                   |
| :--------- | :------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Entité`   | `LOUTIK`      | Restreint le périmètre opérationnel (l'axe « Où »).                                                                                                                           |
| `Profil`   | `Super-Admin` | Attribue le niveau de droits (l'axe « Quoi »). Exemples typiques : `Super-Admin` (bypass global), `Technician` (gestion du parc et résolution ITSM), `Self-Service` (portail restreint pour les déclarations d'incidents). |
| `Récursif` | `Oui`         | Active l'héritage récursif. Si `Oui`, les droits s'appliquent en cascade aux entités enfants selon l'arborescence définie.                                                    |

![Capture d'écran - Affectation des habilitations RBAC](./assets/creation-utilisateur-glpi/03-configuration-permission.png)

> [!warning] Habilitation obligatoire à la connexion
> Sans cette étape d'affectation d'une habilitation, l'utilisateur recevra une erreur fatale d'autorisation lors de sa tentative de connexion au portail GLPI.
