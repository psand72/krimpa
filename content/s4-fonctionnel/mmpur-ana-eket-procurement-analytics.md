---
title: "MMPUR_ANA_EKET et Procurement Analytics dans SAP S/4HANA"
description: "Table analytique MMPUR_ANA_EKET (échéances EKKO/EKPO/EKET dénormalisées, quantités et montants ouverts, scores de délai) : Procurement Analytics, activation irréversible, migration MM_PUR_ANA_SCHDLN_MIGRATION, mise à jour ME_UPDATE_ANALYTICAL_DATA_V1, applis Fiori, vues CDS, extraction, upgrade 2022/2023."
tags: ["s4hana", "mm-pur", "achats", "procurement-analytics", "mmpur-ana-eket", "fiori", "cds", "evaluation-fournisseur"]
date: "2026-12-02"
draft: false
---

> [!abstract] En bref
> MMPUR_ANA_EKET est une table de persistance analytique, disponible à partir de S/4HANA 1909. Elle regroupe en une seule ligne par échéance les données d'EKKO, EKPO et EKET, avec des indicateurs précalculés. Les applis Fiori de Procurement Analytics la lisent à la place des tables d'achat, ce qui les rend plus rapides.
>
> - **Contenu** : une ligne par échéance de commande ou de contrat d'approvisionnement, avec en plus les quantités et montants ouverts (dans deux devises de reporting), les scores d'écart de délai et les dates du premier et du dernier EM.
> - **Alimentation** : un chargement initial par le report MM_PUR_ANA_SCHDLN_MIGRATION. Ensuite, la mise à jour est automatique à chaque création ou modification de document et à chaque EM, via le module fonction ME_UPDATE_ANALYTICAL_DATA_V1.
> - **Activation** : par customizing (MMPURANA_V_PRFSW). Elle est **irréversible**. Depuis 2023, une Silent Data Migration recharge la table après un upgrade, sans arrêt du système.
> - **Usages** : 11 applis Fiori et 23 vues CDS de consommation en 2022. En 2023 s'y ajoutent deux vues d'extraction au niveau de l'échéance (C_PurOrdSchedLineEnhcdDEX, C_SchdAgrSchdLnEnhcdDEX).

**Périmètre** : S/4HANA on-premise de 1909 à 2023, avec un éclairage sur la release 2023. Contexte Public Cloud cité quand il éclaire le fonctionnement.

**Niveaux de fiabilité** : *[Vérifié]* = écrit dans une note ou une documentation SAP consultée ; *[Déduction]* = raisonnement à partir de ces sources ; *[Hypothèse]* = supposition à vérifier. Une affirmation sans marqueur est vérifiée dans les sources SAP.

## Procurement Analytics : la fonctionnalité

Procurement Analytics est l'analytique embarquée des achats de S/4HANA. Elle est livrée sous le scope item **1JI** (Real-Time Reporting and Monitoring for Procurement) et le composant **MM-FIO-PUR-ANA**. Ce sont des applis Fiori (KPI, Analytical List Pages, Overview Page) bâties sur des vues CDS C_, qui lisent les données en temps réel, sans extraction.

**Domaines couverts**

| Domaine | Applis représentatives (ID) |
| --- | --- |
| Suivi des commandes | Monitor Purchase Order Items (F2358), Overdue Purchase Order Items (F0343), Purchase Order Value and Scheduling Agreement Value (F1378), Purchase Order Changes (F3791) |
| Dépenses | Spend Analysis (F2835), Purchasing Spend (F0683), Off-Contract Spend (F0572), Non-Managed Spend (F0571), Spend Variance (F1377), Contract Leakage (F0681) |
| Évaluation fournisseur | Supplier Evaluation by Time (F1664/F1664A), by Quantity (F1661), by Price (F1663), Operational (F1662), Overall (F2019), by Quality, by Questionnaire, Parts per Million (F4885) |
| Contrats | Unused Contracts (F0575), Quantity/Value Contract Consumption (F2012/F2013), Scheduling Agreement Consumption (F3192) |
| Pilotage | Procurement Overview Page (F1990) |

**Les persistances de Procurement Analytics.** La fonctionnalité repose surtout sur des vues CDS en lecture directe. Pour quelques besoins de performance ou d'historique, elle s'appuie aussi sur des tables alimentées à part :

| Persistance | Rôle | Alimentation |
| --- | --- | --- |
| **MMPUR_ANA_EKET** | Échéances dénormalisées avec indicateurs précalculés | Migration initiale, puis mise à jour automatique à chaque document ou EM |
| MMPUR_ANA_CONF | Configuration, dont le flag `migration_completed` | Positionné par le report de migration |
| Table analytique du hub Central Procurement (*[Hypothèse]* MMPUR_ANAEXTEKET) | Données d'achat centralisées pour Global Purchasing Spend | Appli *Schedule Extraction of Central Purchasing Data for Analytics* |
| Historique des scores fournisseur (MMPUR_ANA_SESCR, selon la KBA 3394027) | Scores d'évaluation historisés | Appli *Schedule Persistency of Supplier Evaluation Scores* (job) |
| Données PPM | Critère « Parts per Million » de l'évaluation fournisseur | Appli *Schedule Persistency of Parts Per Million Data* (job) |

Le customizing se trouve dans SPRO, sous *Gestion des articles > Achats > Procurement Analytics* (devises de reporting, optimisation de performance), et sous *Achats > Supplier Evaluation* (critères, pondérations, périmètre par catégorie de document).

## MMPUR_ANA_EKET : rôle et contenu

MMPUR_ANA_EKET (« Analytical Data for Schedule Lines ») est une table transparente du package ME. Elle contient une ligne par échéance de document d'achat, déjà jointe à l'en-tête et au poste, et complétée par des valeurs précalculées. EKKO, EKPO et EKET restent les tables de référence : la migration ne les modifie pas.

**Documents couverts** : commandes d'achat et contrats d'approvisionnement, une fois sauvegardés. Les documents en attente ou parqués n'y figurent pas.

**Groupes de champs** (environ 114 champs selon un site tiers ; à confirmer en SE11 sur votre release) :

| Groupe | Champs principaux | Origine |
| --- | --- | --- |
| Clé et identifiants | MANDT, EBELN, EBELP, ETENR, BE_SOURCE_SYS (système connecté), UNIQUEID (concaténation de la clé) | EKET, plus Central Procurement |
| En-tête | EKORG, EKGRP, BUKRS, LIFNR, BSTYP, BSART, STATU, PROCSTAT, BEDAT_POHDR, LOEKZ_POHDR, MEMORY, FRGRL, RESWK | EKKO |
| Poste | WERKS, MATNR, MATKL, PSTYP, KNTTP, KONNR/KTPNR, MENGE_EKPO, NETPR, PEINH, ELIKZ, WEPOS, WEBRE, RETPO, PRODUCTTYPE, unités et conversions | EKPO |
| Échéance | EINDT, SLFDT, MENGE, WEMNG, WAMNG, BANFN/BNFPO, dates logistiques (MBDAT, LDDAT, WADAT, ELDAT…), période de prestation | EKET |
| Montants et quantités ouverts | NETWR et NETPR en devise du document, en devise société et en deux devises de reporting ; OBMNG et montants ouverts dans les mêmes devises | Calculés |
| Indicateurs de livraison | FINALSCHEDULELINE, NDD (prochaine ligne de livraison), TOTALEXPECTEDQUANTITY, LASTEXPECTEDQUANTITY, FIRSTGRPOSTINGDATE, FINALGRPOSTINGDATE, dernier document article (GJAHR, BELNR, BUZEI, BUDAT) | Calculés à partir de l'historique de commande et des EM |
| Évaluation fournisseur | TIMEVARIANCESCORE, TIMEVARIANCESCOREBYDELIVDATE, TIMEVARIANCEINDAYS, TIMEVARIANCEINPCT… | Calculés à partir du customizing Supplier Evaluation |
| Vieillissement des données | ISAGED, _DATAAGING | Technique |
| Extensibilité | Includes EKKO_INCL_EEW_PS_ANA et EKPO_INCL_EEW_PS_ANA (à partir de 2022), plus les appends clients | Champs clients d'EKKO et EKPO |

**Devises** : la conversion vers les devises de reporting utilise le type de cours **M**, à la **date du document d'achat**. Si l'utilisateur choisit l'une de ces deux devises dans une appli, les montants sont lus directement dans la table. Pour toute autre devise, la conversion se fait à la volée.

## Activation et chargement initial

La table ne se remplit qu'une fois l'optimisation de performance activée et le chargement initial terminé. **L'activation est définitive** : SAP ne prévoit pas de retour arrière (note 3015247).

**Prérequis**

1. Les derniers support packages de la release et les notes listées dans la FAQ 2988790.
2. Les **devises de reporting** : SPRO, *Achats > Procurement Analytics > Setup Analytical Reporting Currencies*. La FAQ en demande deux, le What's New 2023 en demande au moins une (voir les points ouverts).
3. Le customizing **Supplier Evaluation**, puisque le score d'écart de délai est précalculé.
4. L'activation dans la vue **MMPURANA_V_PRFSW** : SPRO, *Achats > Procurement Analytics > Enable Performance Optimization for Purchasing Analytics Apps*.

**Chargement initial** avec le report **MM_PUR_ANA_SCHDLN_MIGRATION** (SA38) ou l'appli *Schedule Migration of Purchasing Data for Analytics* :

| Mode | Usage |
| --- | --- |
| Initial Load | Charge tous les documents d'achat |
| Reprocess Records | Reprend les documents en erreur et tous les documents ou postes manquants |
| Delta Load | Traitement ciblé, filtré par date de commande, fournisseur ou numéro de commande. Sert aussi à nettoyer des entrées orphelines |
| Remove Data (before upgrade) | Vide la table. Possible seulement tant que le flag n'est pas posé |

Paramètres : Tolerance Limit (nombre de documents en erreur toléré), Log Level (Basic ou Advanced), Number of Tasks, Package Size, Server Group. Les jobs peuvent être planifiés et récurrents.

**Contrôle et bascule**

1. Les erreurs, par exemple un cours de change manquant, sont journalisées dans **MMPUR_RC_ANA_LOG** (classe de messages MMPUR_ANA_LOG_MSG).
2. On compare le nombre de lignes de MMPUR_ANA_EKET à celui de la vue **PSCHDLNMIGRATION**.
3. Si le nombre d'erreurs reste sous la tolérance, le report pose automatiquement le flag `migration_completed` dans **MMPUR_ANA_CONF**. Il ne faut jamais le poser à la main.
4. Une fois le flag posé, les applis ne lisent plus que MMPUR_ANA_EKET. Un document absent de la table devient invisible pour elles.

**Consignes SAP** : pas de migration partielle (par société ou par organisation d'achat), pas d'arrêt du système nécessaire, pas de mode expert (paramètre ANA_EXPERT_MODE, réservé au support SAP). Si le groupe de serveurs manque de processus libres, des documents peuvent être sautés : il faut alors relancer en mode Reprocess Records.

**Option *Activate Performance Optimization*** : la FAQ 2988790 interdit de la cocher. Les aides 1909 et 2023 la demandent pour les « nouveaux clients ». *[Déduction]* La FAQ vise une installation avec un historique de documents, et l'option correspondrait à un système vierge. À faire confirmer par SAP avant une première activation, puisqu'elle est irréversible.

## Mise à jour au fil de l'eau et cycle de vie

Une fois le flag posé, la table se met à jour toute seule à chaque création ou modification de document d'achat et à chaque entrée de marchandises. La migration n'est faite qu'une fois, sans job récurrent.

**Mécanisme d'écriture**

- L'écriture passe par le module fonction **ME_UPDATE_ANALYTICAL_DATA_V1**. Pour les mouvements de stock (EM en MIGO, EM reçues par la file entrante EWM), la note cite aussi **ME_UPDATE_ANALYTICS_FROM_GM** (note 3248635, composant MM-PUR-GF-LIS, Statistics Update).
- *[Déduction]* Le suffixe « V1 » et le composant LIS laissent penser que la mise à jour s'appuie sur la tâche de mise à jour des statistiques achats, après le COMMIT. Cela explique le léger décalage avec ME23N/MIGO décrit par la KBA 3198700 : les quantités s'alignent après coup.
- Pour toute modification pertinente d'un poste, **tout le document** est recalculé puis réinséré.

**Événements déclencheurs**

| Événement | Effet sur MMPUR_ANA_EKET | Fiabilité |
| --- | --- | --- |
| Création ou modification d'une commande ou d'un contrat d'approvisionnement | Recalcul complet du document | [Vérifié] |
| Entrée de marchandises (MIGO, file entrante EWM) | Mise à jour des quantités reçues, dates d'EM, quantités ouvertes et scores | [Vérifié] |
| Facture ou avoir sur un poste sans EM | Recalcul de la quantité ouverte, qui en dépend | [Hypothèse] |
| Suppression de toutes les échéances avec code suppression sur le poste | Suppression des lignes du poste | [Vérifié] |
| Document en attente ou parqué | Aucun effet tant qu'il n'est pas sauvegardé | [Vérifié] |

**Suppression et réorganisation**

- La suppression d'archivage de l'objet **MM_EKKO** purge les documents archivés.
- Le blocage d'un fournisseur en fin de finalité (RGPD) supprime tous ses documents de la table.
- Les entrées restées à tort se suppriment avec le report de migration en mode Delta Load, sur les documents concernés.
- La purge complète (mode Remove Data) n'est possible qu'avant la pose du flag.

**Après un upgrade, depuis 2023** : la classe **CL_SDM_MMPUR_ANA_EKET_MIGRATN** (framework Silent Data Migration, note 3259890) recharge les tables analytiques pendant que le système tourne, sans arrêt. L'application reste utilisable pendant cette migration.

**Changement de devise de reporting** : il faut relancer la migration pour recalculer les montants (aide 2023).

## Règles de calcul utiles à l'interprétation

Ces règles expliquent la plupart des écarts entre les applis analytiques et les transactions ME23N ou ME2L.

| Règle | Effet | Source |
| --- | --- | --- |
| Code livraison finale (EKPO-ELIKZ) coché | La quantité ouverte (OBMNG) et la « Quantity to be Delivered » tombent à 0, même si tout n'a pas été reçu | KBA 3801049, 3204161 |
| Poste sans EM prévue | La quantité et le montant ouverts se calculent à partir des quantités facturées et des avoirs. *[Déduction]* Les débits et crédits ultérieurs devraient aussi compter | Note 2988356 |
| Ajout d'une échéance après des documents de suite | La quantité ouverte peut rester non nulle un court instant, le temps de la mise à jour | KBA 3198700 |
| Supplier Evaluation by Time : division cédante | Seules les commandes sans division cédante (EKKO-RESWK vide) sont évaluées. Les commandes de transfert (STO) sont exclues | KBA 3432062 |
| Supplier Evaluation by Time : types de mouvement | Seuls les mouvements dont la chaîne de comptabilisation est rattachée au 101 (T156-BUSTR) comptent. Depuis 2021, il faut aussi SHKZG = 'S' et un mouvement qui n'est pas une annulation (XSTBW vide) ; vue P_MATERIALDOCTIMEVARIANCE | KBA 3400857 |
| Supplier Evaluation by Time : qualité | Les documents liés au contrôle qualité ne comptent pas dans le calcul de l'écart | Note 3020476 |
| Évaluation fournisseur à partir de 2023 | Les postes de service et les limites sont exclus des KPI | What's New 2023 |
| Central Procurement | Une même commande peut apparaître en double si BE_SOURCE_SYS prend deux valeurs différentes | Note 2988356 |

## Usages : applis, vues CDS, extraction

Selon la FAQ 2988790, 11 applis et 23 vues CDS de consommation lisent MMPUR_ANA_EKET en 2022. Le What's New 2023 y ajoute deux vues d'extraction au niveau de l'échéance, probablement alimentées par la table.

**Applis qui utilisent la table**

| Depuis | Applis |
| --- | --- |
| 1909 | Monitor Purchase Order Items (F2358), Overdue Purchase Order Items (F0343), Purchase Order Value and Scheduling Agreement Value (F1378), Off-Contract Spend (F0572), Spend Analysis (F2835), Supplier Evaluation by Time (F1664) |
| 2020 | Procurement Overview Page (F1990), Overall Supplier Evaluation (F2019) |
| 2021 | Operational Supplier Evaluation (F1662) |
| 2022 | Supplier Evaluation by Quantity (F1661), Supplier Evaluation by Price (F1663) |
| Autres | Joule pour l'analytique MM (KBA 3715984). Public Cloud : vue I_PURORDSCHEDLINEENHCDAPI01 et API YY1_SupplierEvalScore (KBA 3561564) |

**Vues CDS de consommation qui lisent la table**

| Depuis | Vues |
| --- | --- |
| 1909 | C_PurchaseOrderItemMoni, C_OverduePO, C_PurchaseOrderValueQuery, C_PurgSpenndOffContract, C_PurOrdValueWithPlnd, C_SuplrEvalChangedScores, C_SupplierEvalOverall, C_SupplierEvalOverallQry, C_SupplierEvaluation, C_TimeVariance, C_OperationalEvalSupplierScore |
| 2020 | C_MntrPurchaseOrderOvwPage, C_SupplierEvalOverallOvwPg |
| 2021 | C_OperationalSuplrEvalCube, C_OperationalSuplrEvalQry, C_TimeVarianceQuery |
| 2022 | C_POItemClsdSchedLinesCalc, C_PriceVarianceQuery, C_PurOrdItm, C_SuplrEvalByQltyNotifQry, C_SuplrEvalByQualityQry, C_SuplrEvalByQuantityCube, C_SuplrEvalByQuantityQry |

**Extraction vers BW/4HANA ou Datasphere**

- En 2023, SAP ajoute les vues d'extraction **C_PurOrdSchedLineEnhcdDEX** (commandes) et **C_SchdAgrSchdLnEnhcdDEX** (contrats d'approvisionnement). Elles gèrent les métadonnées et le delta.
- *[Déduction]* Leur nom reprend celui de I_PURORDSCHEDLINEENHCDAPI01, qui repose sur MMPUR_ANA_EKET. Ce seraient donc les sources standard pour extraire les échéances enrichies (quantités et montants ouverts, scores de délai, dates d'EM), sans reconstruire ces calculs dans l'entrepôt de données. À vérifier dans ADT.
- Limites : la table ne couvre que les commandes et contrats d'approvisionnement sauvegardés, et seulement si la migration a été faite.
- Autres vues d'extraction du domaine : C_PurchaseOrderItemDEX (8 champs ajoutés en 2023), C_RequestForQuotationDEX, C_SupplierQuotationDEX. Rien n'indique qu'elles lisent la table.

## Spécificités S/4HANA 2023 (S4CORE 108)

La release 2023 n'apporte aucun changement documenté du rôle de MMPUR_ANA_EKET. Elle change la façon de la recharger après un upgrade et élargit ses usages.

| Nouveauté 2023 | Effet sur la table ou ses usages |
| --- | --- |
| Silent Data Migration (CL_SDM_MMPUR_ANA_EKET_MIGRATN, note 3259890) | Rechargement après upgrade sans arrêt du système. Prérequis : optimisation activée et au moins une devise de reporting |
| Vues d'extraction C_PurOrdSchedLineEnhcdDEX et C_SchdAgrSchdLnEnhcdDEX | Extraction des échéances enrichies avec delta (voir Usages) |
| Nouvelles dimensions : société et société de la division réceptrice (F0343, F1378, F0572, F0683, F1377, F0571, F0681, F3791), région du fournisseur (évaluation fournisseur), pays de la société et de la division (F1378) | *[Hypothèse]* De nouveaux champs ajoutés à la table et remplis par la Silent Data Migration. À comparer en SE11 avec 2022 |
| Postes de service et limites exclus de l'évaluation fournisseur ; applis renommées F1664A, F1661A, F1663A… | Changement de la logique de lecture des applis |
| Procurement Overview : cartes « Purchase Order Item by Delivery Schedule Date » et « Monitor PO Items Sorted by Overdue Dates and Value » | *[Déduction]* Elles exploitent des données au niveau de l'échéance |
| Nouvelle vue C_PURGSPENDOFFCONTRACT2 | *[Hypothèse]* Elle succède à C_PurgSpenndOffContract, qui lit la table |
| Appli *Schedule Extraction of Central Purchasing Data for Analytics* | Table analytique séparée pour le hub Central Procurement (Global Purchasing Spend). Modes : Process Extraction, Reprocess Error Records, Reprocess Extraction |

**Upgrade vers 2023** : pour les achats, la note 3340515 ne liste que la note 3092824 (intégration des CI includes aux includes EEW), et seulement en cas d'upgrade. Les notes FAQ et de fonctionnement s'arrêtent à S4CORE 107. *[Déduction]* Leurs corrections font partie du code standard de 2023.

## Extensibilité et upgrade

Les champs clients d'EKKO et EKPO se retrouvent dans MMPUR_ANA_EKET par des includes dédiés. Depuis 2022, ceux des CI includes doivent y être ajoutés à la main.

- **Jusqu'en 2021** : la table inclut directement EKKO_INCL_EEW_PS et EKPO_INCL_EEW_PS.
- **À partir de 2022** : SAP intègre CI_EKKODB et CI_EKPODB dans ces includes EEW, pour que les champs clients soient utilisables dans Fiori (note 3092824). Si un même nom de champ figure dans les CI includes d'EKKO et d'EKPO, l'activation de MMPUR_ANA_EKET échoue pendant l'upgrade (phase ACT_UPG, champ en double).
- **Solution** (notes 3326565 et 3349593, à appliquer dans la release source) :
  1. Les structures dédiées **EKKO_INCL_EEW_PS_ANA** et **EKPO_INCL_EEW_PS_ANA** remplacent les includes EEW dans la table.
  2. Un report de génération y recopie les champs EEW. Son nom diffère selon la note : MMPUR_ANA_EKET_GEN_EEW_FIELDS (3326565) ou MMPUR_ANA_GEN_EEW_FIELDS (3349593 et Simplification List).
  3. Les champs des CI includes ne sont pas repris automatiquement : il faut un append manuel.
- **Bonne pratique SAP** : des noms de champs uniques entre les CI includes d'EKKO et d'EKPO (notes 2899836, 3101906).
- L'item « S4TWL - CI Include Conflicts in Table MMPUR_ANA_EKET » figure dans les Simplification Lists 2022, 2023 et 2025, avec la classe de contrôle CLS4SIC_MM_PUR_ANA_CHECKS (note 3335646).

## Limites et contre-indications

SAP déconseille d'activer l'optimisation dans deux cas : les documents avec beaucoup d'échéances, et les systèmes connectés à EWM.

- **Gros documents** (contrats d'approvisionnement ou commandes avec beaucoup de postes ou d'échéances) : comme tout le document est recalculé à chaque modification, il peut rester verrouillé plusieurs minutes après sauvegarde, par exemple en ME38.
- **EWM** : les files entrantes EWM postent des EM de plusieurs centaines de postes, ce qui peut provoquer un manque de mémoire (MEMORY_NO_MORE_PAGING dans ME_UPDATE_ANALYTICAL_DATA_V1, note 3248635). *[Déduction]* Les notes visent la file entrante, donc surtout l'EWM décentralisé. Pour l'EWM embarqué, aucune source ne se prononce.
- **Irréversibilité** : une fois activée, l'optimisation ne se désactive pas (note 3015247).
- **Couverture** : pas de migration partielle. Les documents en attente sont exclus. Les documents non migrés deviennent invisibles dans les applis dès que le flag est posé.

## Points ouverts et vérifications

Quatre divergences entre sources SAP et trois déductions structurantes restent à trancher, de préférence directement sur un système 2023.

**Divergences entre documents SAP**

- Nombre de devises de reporting : deux selon la FAQ 2988790, au moins une selon le What's New 2023.
- Option *Activate Performance Optimization* : interdite par la FAQ, demandée aux nouveaux clients par les aides 1909 et 2023.
- Nom du report de génération EEW : MMPUR_ANA_EKET_GEN_EEW_FIELDS ou MMPUR_ANA_GEN_EEW_FIELDS.
- Portée de la recommandation EWM : EWM décentralisé seulement, ou aussi EWM embarqué ?

**Vérifications sur le système**

- [ ] SE11 : structure de MMPUR_ANA_EKET en 2023 (nouveaux champs société ou région ?), à comparer avec la liste de 114 champs
- [ ] ADT : source de C_PurOrdSchedLineEnhcdDEX et C_SchdAgrSchdLnEnhcdDEX (lisent-elles MMPUR_ANA_EKET ?), ainsi que DDLDEPENDENCY pour toutes les vues qui lisent la table
- [ ] SE37 : recherche d'utilisation de ME_UPDATE_ANALYTICAL_DATA_V1, pour confirmer les déclencheurs (commande, EM, facture)
- [ ] SE38 : nom exact du report de génération EEW
- [ ] SPRO et SE16 : contenu de MMPURANA_V_PRFSW et de MMPUR_ANA_CONF (fonction active ? flag `migration_completed` posé ?)
- [ ] SPRO : nombre minimal de devises de reporting accepté

**Documents à obtenir**

- Note 3259890 (Silent Data Migration) : ce qui est recalculé, suivi de l'avancement.
- Note 3340526 (actions après upgrade vers 2023).
- Page « Data Extraction for Analytics » pour C_PurOrdSchedLineEnhcdDEX : source et mécanisme de delta.
- Rôle des tables MMPUR_ANA_CHNGPD et MMPUR_ANA_EKETDATA, qu'aucune source consultée ne décrit.

## Sources

**Notes et KBA SAP** (PDF fournis, consultés le 02/12/2026) :

- 2988790 – FAQ : Migration of Purchasing Data to Optimize Performance in MM Analytical Apps (v4, 10/09/2025)
- 3015247 – Performance Optimization in Procurement Embedded Analytics in S/4HANA 1909
- 2988356 – Migration Report for Analytics : Incomplete transferral of Purchasing Documents
- 3248635 – Performance Optimization Analytics (MEMORY_NO_MORE_PAGING, EWM)
- 3326565 et 3349593 – Doublons de champs dans MMPUR_ANA_EKET à l'upgrade vers 2022
- 3092824 – Nouveaux includes dans EKKO_INCL_EEW_PS et EKPO_INCL_EEW_PS (2022 et suivantes)
- 3340515 – S/4HANA 2023 : notes applicatives pour la phase de préparation
- 3198700, 3801049, 3204161, 3432062, 3400857, 3020476, 3561564, 3715984 – KBA de fonctionnement des applis
- 2944816, 2980071, 2991178, 3050506, 2972059 – corrections de performance et de données (non détaillées ici)

**Documentation SAP** (exports PDF de help.sap.com fournis) :

- What's New in SAP S/4HANA 1909 – Procurement Analytics
- What's New in SAP S/4HANA 2023 – Procurement Analytics
- SAP S/4HANA 2023 – Sourcing and Procurement : Schedule Migration of Purchasing Data for Analytics, Schedule Extraction of Central Purchasing Data for Analytics, Schedule Persistency of Supplier Evaluation Scores, Schedule Persistency of Parts Per Million Data

**Pages web consultées** :

- [Simplification List SAP S/4HANA 2022 (v1.29, 25/05/2023)](https://help.sap.com/doc/59bf7d0f62d24af78f87c560da8f18ce/2022/en-US/SIMPL_OP2022.pdf)
- [Simplification List SAP S/4HANA 2025 (sommaire)](https://help.sap.com/doc/0df2ffddebab40cf9338488b2f18dc41/2025.latest/en-US/SIMPL_OP2025.pdf)
- [Monitor Purchase Order Items – aide SAP](https://help.sap.com/docs/SAP_S4HANA_CLOUD/0e602d466b99490187fcbb30d1dc897c/82f1e2574096f432e10000000a441470.html)
- [Enhancements in Schedule Migration of Purchasing Data for Analytics (2021)](https://help.sap.com/doc/474a13c5e9964c849c3a14d6c04339b5/100/en-US/ab2f2ef7213342d5be5e06ecad570144.html)
- [KBA 3394027 – Supplier Evaluation Score History (aperçu)](https://userapps.support.sap.com/sap/support/knowledge/en/3394027)
- [SAP Product Versions – S4CORE 108 = S/4HANA 2023](https://support.sap.com/en/my-support/software-downloads/support-package-stacks/product-versions.html)
- [trailsap.com – liste des champs de MMPUR_ANA_EKET (site non officiel)](https://trailsap.com/sap-s4-hana-tables/?sap-table=mmpur_ana_eket)

## Voir aussi

- [[versions-commandes-achat-s4hana-2023]]
- [[modele-donnees-ecc-s4hana]]
