---
description: Procédure de création et structuration des catégories ITIL dans GLPI via API REST et interface web.
---

# Configuration des catégories ITIL dans GLPI

![Bannière SUPPORT UTILISATEUR](https://support-utilisateur.bts.loutik.fr/assets/banniere-support-utilisateur.png)

---

> [!note] "Informations"
>
> - **Auteur :** Louis MEDO
> - **Date :** 11/12/2026
> - **Domaine :** ITSM / GLPI

---

## 1. Sommaire

- [1. Sommaire](#1-sommaire)
- [2. Contexte](#2-contexte)
- [3. Création d'une catégorie](#4-creation-dune-categorie)

## 2. Contexte

ITIL (*Information Technology Infrastructure Library*) est un référentiel mondial regroupant les bonnes pratiques du management du système d'information (ITSM). Il standardise les processus d'assistance afin d'aligner les services IT sur les besoins métier de l'organisation.

Dans GLPI, les catégories ITIL permettent de classifier structurellement les sollicitations du centre de services (*Helpdesk*). Elles séparent de manière fondamentale les interruptions de service (**Incidents**) des demandes de nouveaux services (**Demandes**).

> [!info] Terminologie ITIL (Incident vs Demande)
>
> - **Incident :** Une interruption non planifiée ou une dégradation de la qualité d'un service IT (ex. : *« Le serveur Web ne répond plus »*).
> - **Demande de service :** Une sollicitation formelle d'un utilisateur pour obtenir une ressource ou une prestation standardisée (ex. : *« Demande d'accès au dossier partagé »*, *« Création d'une VM »*).

## 3. Création d'une catégorie {#4-creation-dune-categorie}

4.1. **Accès au dictionnaire ITIL.** Navigation vers les intitulés pour structurer l'arbre de classification depuis l'interface d'administration GLPI.

**Menu de navigation :** `Configuration` > `Intitulés` > `Assistance` > `Catégories ITIL` > Bouton **Ajouter**

- `Configuration` : Regroupe les paramètres structurels du comportement de GLPI.
- `Intitulés` : Module gérant les listes déroulantes, nomenclatures et dictionnaires de l'application.

![Accès au dictionnaire des catégories ITIL](./assets/creation-categories-itil-glpi/01-chemin-categorie-itil.png)

4.2. **Déclaration des attributs.** Saisie des caractéristiques de classification pour créer la sous-catégorie `Réseau` rattachée à `Infrastructure`.

| Attribut | Valeur |
| :------- | :----- |
| **Nom** | `Réseau` |
| **Comme enfant de** | `Infrastructure` |
| **Visible pour un incident** | `Oui` |
| **Visible pour une demande** | `Oui` |
| **Sous-entités** | `Coché` |

- `Nom` : L'intitulé de la catégorie qui sera affiché aux utilisateurs et techniciens.
- `Comme enfant de` : Permet de construire la hiérarchie de l'arborescence (ex. : `Infrastructure > Réseau`).
- `Visible pour un incident` / `Visible pour une demande` : Définit la portée d'affichage de la catégorie selon le type de ticket.
- `Sous-entités` : Autorise les entités enfants de l'arborescence GLPI à hériter et utiliser cette catégorie.
