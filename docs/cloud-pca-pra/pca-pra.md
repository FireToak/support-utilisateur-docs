---
description: Définition, indicateurs clés et méthodologie de mise en œuvre des Plans de Continuité (PCA) et de Reprise d'Activité (PRA).
---

# Plan de Continuité d'Activité (PCA) et Plan de Reprise d'Activité (PRA)

![Bannière SUPPORT UTILISATEUR](https://support-utilisateur.bts.loutik.fr/assets/banniere-support-utilisateur.png)

---

> [!note] Informations
>
> - **Auteur :** Louis MEDO
> - **Date :** 11/12/2026
> - **Domaine :** Résilience / Continuité d'Activité (PCA / PRA)

---

## 1. Sommaire

- [1. Sommaire](#1-sommaire)
- [2. Contexte](#2-contexte)
- [3. Indicateurs : RTO et RPO](#3-indicateurs-rto-et-rpo)
- [4. Définitions et mesures concrètes](#4-definitions-et-mesures-concretes)
- [5. Méthodologie de réalisation d'un PCA et d'un PRA](#5-methodologie-de-realisation-dun-pca-et-dun-pra)

## 2. Contexte

Pour se prémunir des conséquences des pannes majeures (sinistre physique, défaillance matérielle critique, coupure réseau) et des cyberattaques (rançongiciel, sabotage), les organisations s'appuient sur deux dispositifs complémentaires : le **Plan de Continuité d'Activité (PCA)** et le **Plan de Reprise d'Activité (PRA)**.

Cette documentation définit chacun de ces plans, précise les indicateurs qui les pilotent et détaille la démarche structurée permettant de les concevoir, les déployer et les maintenir en conditions opérationnelles.

## 3. Indicateurs : RTO et RPO {#3-indicateurs-rto-et-rpo}

3.1. **Pilotage par les objectifs de résilience.** La conception technique et organisationnelle d'un PCA ou d'un PRA repose sur deux métriques fondamentales définies pour chaque service critique.

| Indicateur | Équivalent français | Définition                                                                                                    | Impact technique principal                                               |
| :--------- | :------------------ | :------------------------------------------------------------------------------------------------------------ | :----------------------------------------------------------------------- |
| **RTO**    | **DMIA**            | *Recovery Time Objective* (Durée Maximale d'Interruption Admissible) : temps maximal acceptable pour rétablir un service. | Conditionne l'architecture de bascule (haute disponibilité vs reconstruction). |
| **RPO**    | **PDMA**            | *Recovery Point Objective* (Perte de Données Maximale Admissible) : volume maximal de données pouvant être perdu, exprimé en temps. | Conditionne la fréquence des sauvegardes ou le type de réplication (synchrone vs asynchrone). |

## 4. Définitions et mesures concrètes {#4-definitions-et-mesures-concretes}

4.1. **Le Plan de Continuité d'Activité (PCA).** Ensemble de stratégies et de procédures permettant à une organisation de maintenir ses activités essentielles sans interruption (éventuellement en mode dégradé) pendant une crise majeure, puis de revenir à un fonctionnement normal.

**Exemples de mesures concrètes :**

- **Haute disponibilité matérielle et logicielle :** Mise en place de clusters actif/actif, double alimentation électrique couplée à des onduleurs et groupes électrogènes, et double lien Internet (FAI redondés).
- **Réplication synchrone des données :** Synchronisation en temps réel vers un second site distant afin de basculer automatiquement en cas de sinistre sur le site principal.
- **Continuité organisationnelle :** Solution de télétravail immédiat ou mise à disposition de locaux de repli prêts à accueillir les équipes critiques.

4.2. **Le Plan de Reprise d'Activité (PRA).** Ensemble de procédures documentées permettant de reconstruire et relancer le système d'information après un arrêt causé par un incident majeur, dans le respect du délai défini (RTO).

**Exemples de mesures concrètes :**

- **Stratégie de sauvegarde robuste :** Restauration des serveurs et bases de données à partir de sauvegardes externalisées et immuables selon la règle **3-2-1-1-0** (3 copies, 2 supports différents, 1 copie hors site, 1 copie immuable ou hors ligne / *air-gapped*, 0 erreur après vérification).
- **Reconstruction rapide de l'infrastructure :** Déploiement automatisé via *Infrastructure as Code* (Ansible, Terraform) ou bascule vers un cloud public de secours.
- **Procédures d'urgence hors ligne :** Documentation papier accessible sans le SI (composition de la cellule de crise, annuaire de contacts hors ligne, fiches réflexes de redémarrage des services par ordre de priorité).

4.3. **Synthèse comparative entre PCA et PRA.**

| Critère              | PCA (Continuité)                                 | PRA (Reprise)                                      |
| :------------------- | :----------------------------------------------- | :------------------------------------------------- |
| **Objectif**         | Maintenir l'activité sans coupure (ou en mode dégradé). | Relancer le système d'information après un arrêt.  |
| **RTO / RPO visés**  | Très faibles à quasi nuls.                       | Modérés à élevés selon la criticité des services.  |
| **Approche**         | Préventive et redondante (actif/actif, synchrone). | Curative et de reconstruction (sauvegardes, IaC).  |
| **Coût de mise en œuvre** | Généralement élevé (infrastructure doublée).     | Plus maîtrisé (stockage de sauvegarde, ressources à la demande). |

## 5. Méthodologie de réalisation d'un PCA et d'un PRA

5.1. **Réalisation du bilan d'impact sur l'activité (BIA).** Identification et hiérarchisation des processus métier critiques afin de déterminer quels services doivent être protégés en priorité.

- Recenser les activités essentielles de l'organisation et leurs dépendances informatiques (serveurs, bases de données, annuaire, réseau, prestataires).
- Évaluer les conséquences financières, juridiques et opérationnelles d'une indisponibilité pour chaque service.

5.2. **Analyse des risques et définition des objectifs (RTO / RPO).** Cartographie des scénarios de crise probables (cyberattaque, incendie, panne électrique, erreur humaine) et fixation des seuils cibles.

- Attribuer un **RTO** et un **RPO** réalistes à chaque brique applicative en accord avec la direction métier.
- Arbitrer entre un dispositif de **PCA** (pour les services critiques ne tolérant aucune coupure) et un **PRA** (pour les services supportant un délai de reprise).

5.3. **Conception et déploiement des solutions techniques et organisationnelles.** Traduction des objectifs RTO/RPO en architectures concrètes.

- Déployer les mécanismes de redondance, de réplication et de sauvegardes immuables adaptés aux cibles retenues.
- Mettre en place l'automatisation du redéploiement (*Infrastructure as Code*) et sécuriser les accès d'administration d'urgence (comptes *break-glass* stockés hors ligne).
- Constituer la cellule de crise et définir clairement les rôles de chacun (décision, technique, communication interne et externe).

5.4. **Rédaction des procédures opérationnelles (Runbooks).** Formalisation pas-à-pas des actions à exécuter en situation de stress, sans dépendre de la mémoire individuelle.

- Rédiger des fiches réflexes détaillant l'ordre de redémarrage des services (ex. : infrastructure réseau → annuaire/authentification → bases de données → applications métier).
- Conserver une copie des procédures et des contacts clés sur un support indépendant du SI (format papier en coffre sécurisé ou stockage hors ligne).

5.5. **Tests réguliers et Maintien en Conditions Opérationnelles (MCO).** Validation périodique de l'efficacité réelle des plans et mise à jour continue face aux évolutions du système d'information.

- Planifier des exercices réguliers : tests de restauration de sauvegardes, simulations de bascule sur site de secours et exercices de cellule de crise.
- Mesurer les délais réels obtenus lors des tests pour vérifier leur conformité aux RTO/RPO visés et corriger les écarts via un retour d'expérience (REX).
- Mettre à jour la documentation à chaque changement majeur d'architecture, d'application ou d'équipe.

> [!warning] Validation en conditions réelles
> Un PCA ou un PRA uniquement théorique comporte un risque élevé d'échec lors d'un incident majeur. La réalisation de tests de restauration périodiques est indispensable pour valider à la fois l'intégrité des sauvegardes, la justesse des procédures et la réactivité des équipes.

> [!note] Référence méthodologique
> Source : **[SGDSN](https://www.sgdsn.gouv.fr/)** – *Guide pour réaliser un Plan de Continuité d'Activité*.
