---
description: Synthèse des modèles de déploiement cloud (privé et public) et des modèles de services (IaaS, PaaS, SaaS).
---

# Les modèles de déploiement et de services Cloud

![Bannière SUPPORT UTILISATEUR](https://support-utilisateur.bts.loutik.fr/assets/banniere-support-utilisateur.png)

---

> [!note] Informations
>
> - **Auteur :** Louis MEDO
> - **Date :** 11/12/2026
> - **Domaine :** Architecture Cloud / Infrastructure

---

## 1. Sommaire

- [1. Sommaire](#1-sommaire)
- [2. Contexte](#2-contexte)
- [3. Modèles de déploiement : Cloud privé et Cloud public](#3-modeles-de-deploiement-cloud-prive-et-cloud-public)
- [4. Modèles de services : IaaS, PaaS et SaaS](#4-modeles-de-services-iaas-paas-et-saas)

## 2. Contexte

Le choix d'une architecture Cloud repose sur deux axes complémentaires : le **modèle de déploiement** (qui définit l'isolation physique et la propriété de l'infrastructure : cloud privé ou cloud public) et le **modèle de consommation de services** (qui définit la répartition des responsabilités techniques entre le fournisseur et le client : IaaS, PaaS ou SaaS).

Cette documentation présente les caractéristiques, avantages, limites et périmètres de gestion de chacune de ces approches.

## 3. Modèles de déploiement : Cloud privé et Cloud public {#3-modeles-de-deploiement-cloud-prive-et-cloud-public}

3.1. **Le cloud privé.** Modèle de déploiement dans lequel toutes les ressources matérielles (calcul, stockage, réseau) sont dédiées exclusivement à une seule organisation. Il peut être hébergé directement dans les locaux de l'entreprise (*on-premise*) ou dans un datacenter tiers.

**Points positifs :**

- **Confidentialité renforcée :** Les données sont isolées sur une infrastructure physique dédiée, sans partage avec d'autres clients. L'entreprise applique ses propres politiques de sécurité.
- **Personnalisation sur mesure :** Les équipes informatiques choisissent et configurent librement le matériel et les logiciels selon les besoins métier.
- **Conformité réglementaire facilitée :** La maîtrise totale de la localisation des serveurs facilite le respect de normes strictes (RGPD, secteur bancaire, santé).

**Points négatifs :**

- **Coût d'investissement initial élevé (CAPEX) :** Achat des serveurs, licences, équipements réseau et aménagement de la salle serveur.
- **Exploitation à la charge de l'entreprise :** La maintenance matérielle, les mises à jour, l'énergie, la climatisation et les compétences techniques reposent entièrement sur l'équipe interne.
- **Scalabilité limitée :** L'ajout de ressources nécessite d'acheter et d'installer du nouveau matériel, ce qui prend du temps et coûte cher.

![Schéma d'infrastructure - Cloud privé](./assets/modeles-deploiement-services-cloud/schema-cloud-prive.png)

3.2. **Le cloud public.** Infrastructure informatique mutualisée entre plusieurs clients (*multi-locataires*), accessible via Internet et facturée à l'usage (OPEX / *pay-as-you-go*). Exemples de fournisseurs : Infomaniak Public Cloud, AWS, Microsoft Azure, Google Cloud (GCP).

**Points positifs :**

- **Aucun investissement matériel initial (OPEX) :** L'entreprise paie uniquement ce qu'elle consomme.
- **Scalabilité et élasticité élevées :** Création, redimensionnement ou suppression de ressources en quelques secondes selon la charge.
- **Maintenance matérielle gérée :** Le fournisseur prend en charge le matériel, le refroidissement, l'énergie et la sécurité physique des datacenters.

**Points négatifs :**

- **Moins de contrôle :** L'entreprise ne choisit ni le matériel sous-jacent ni l'hyperviseur.
- **Souveraineté et localisation des données :** Risque d'hébergement hors UE ou de soumission à des lois extraterritoriales (ex. : Cloud Act) selon le fournisseur et la région choisis.
- **Dépendance fournisseur (*Vendor lock-in*) :** Difficulté à migrer vers un autre prestataire en cas d'utilisation de services propriétaires.
- **Coûts variables :** La facture peut vite dériver sans gouvernance FinOps (instances oubliées, frais de sortie réseau / *egress*).

![Schéma d'infrastructure - Cloud public](./assets/modeles-deploiement-services-cloud/schema-cloud-public.png)

3.3. **Différence fondamentale entre cloud privé et cloud public.**

> [!note] Synthèse comparative
> Le **cloud privé** dédie l'intégralité de l'infrastructure physique à une seule organisation (modèle **CAPEX**, maîtrise totale, mais gestion complète à assumer), tandis que le **cloud public** mutualise les ressources entre plusieurs clients via un fournisseur tiers (modèle **OPEX**, forte élasticité, mais dépendance au prestataire).

## 4. Modèles de services : IaaS, PaaS et SaaS {#4-modeles-de-services-iaas-paas-et-saas}

4.1. **Répartition des responsabilités par modèle de service.** Il existe plusieurs manières de consommer des services cloud selon le niveau d'abstraction technique souhaité par l'organisation.

| Modèle                                  | Explication                                                                                   | Géré par le fournisseur                                        | Géré par le client                           | Exemples                                                  |
| :-------------------------------------- | :-------------------------------------------------------------------------------------------- | :------------------------------------------------------------- | :------------------------------------------- | :-------------------------------------------------------- |
| **IaaS** *(Infrastructure as a Service)* | Location de ressources informatiques virtualisées (serveurs, stockage, réseau).               | Matériel physique, réseau, virtualisation.                     | OS, middlewares, applications, données.      | AWS EC2, Azure Virtual Machines, Infomaniak Public Cloud  |
| **PaaS** *(Platform as a Service)*       | Mise à disposition d'un environnement prêt à l'emploi pour déployer et exécuter des applications. | Matériel, virtualisation, OS, environnement d'exécution (runtime). | Code applicatif et données.                  | Azure App Service, AWS Elastic Beanstalk, Clever Cloud    |
| **SaaS** *(Software as a Service)*       | Logiciel complet accessible directement en ligne (souvent via navigateur), sans installation. | Toute l'infrastructure et l'application.                       | Configuration utilisateur et données saisies. | Notion, Canva, Microsoft 365, Google Workspace            |
