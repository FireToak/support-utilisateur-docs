---
description: Procédure de création et de configuration de l'entité PARIS dans l'arbre organisationnel GLPI.
---

# Création et configuration de l'entité PARIS dans GLPI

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
- [4. Création et configuration de l'entité](#4-creation-et-configuration-de-lentite)

## 2. Contexte

Dans le cadre de l'exploitation de la plateforme GLPI au sein de l'infrastructure, la mise en place d'entités permet de compartimenter logiquement le parc informatique, les tickets d'incidents et les droits d'administration par site ou par service.

La création de l'entité **PARIS** rattachée à l'entité parente **SUPPORT UTILISATEUR** s'intègre directement dans l'arbre d'héritage existant. Cette structuration garantit l'isolation des ressources locales tout en permettant la propagation descendante des profils configurés en mode récursif.

## 3. Prérequis {#3-prerequis}

- Disposer d'un accès réseau vers l'interface web d'administration de GLPI.
- Être authentifié avec un compte disposant des droits suffisants sur le module **Entités** (profil `Super-Admin` ou profil dédié avec droit de création).
- Vérifier que l'entité parente `SUPPORT UTILISATEUR` est déjà présente dans l'arborescence.

## 4. Création et configuration de l'entité {#4-creation-et-configuration-de-lentite}

4.1. **Accès au module d'administration.** Navigation dans l'interface de gestion structurelle pour configurer la compartimentation manuellement.

```text title="Chemin de navigation GLPI"
Administration > Entités > Bouton "Ajouter"
```

- `Administration` : Catégorie regroupant les paramètres globaux d'infrastructure et les profils.
- `Entités` : Module dédié à la création et l'édition de l'arbre organisationnel.

![Capture d'écran - Accès au module Entités](./assets/creation-gestion-entite-paris-glpi/01-creation-entites.png)

4.2. **Configuration des propriétés de base.** Renseignement des métadonnées permettant d'identifier l'entité dans l'arbre d'héritage.

| Paramètre      | Valeur                | Description                                                                                                          |
| :------------- | :-------------------- | :------------------------------------------------------------------------------------------------------------------- |
| `Nom`          | `PARIS`               | Nom d'affichage qui sera visible dans le sélecteur d'entité en haut à droite de l'écran pour les utilisateurs.       |
| `Entité parente` | `SUPPORT UTILISATEUR` | Détermine l'emplacement de rattachement dans l'arbre, impactant directement la propagation des profils récursifs. |

![Capture d'écran - Configuration de l'entité PARIS](./assets/creation-gestion-entite-paris-glpi/02-formulaire-creation-entite.png)

> [!warning] Propagation des droits récursifs
> Le choix de l'entité parente `SUPPORT UTILISATEUR` implique que tous les utilisateurs disposant d'un profil récursif sur cette dernière hériteront automatiquement de leurs permissions sur l'entité `PARIS` dès sa validation.
