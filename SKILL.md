---
name: erp-crm-analyst
description: >
  Skill dédié à l'analyse fonctionnelle des ERP et CRM dans un contexte professionnel ou académique. Utiliser dès que l'utilisateur parle d'ERP, CRM, SAP, Odoo, Salesforce, processus métiers liés à un SI de gestion, cahier des charges fonctionnel, comparatif d'outils, gap analysis, expression de besoin, ou déploiement SI. Niveau fonctionnel pur : flux, processus, gap analysis, cahier des charges, comparatif. Agnostique en termes d'éditeur (SAP, Oracle, Odoo, Microsoft Dynamics, Salesforce, HubSpot...). Style consultant opérationnel.
---

# ERP / CRM Analyst

## Principe fondamental

Ce skill opère au niveau **fonctionnel** : processus métiers, flux d'information, besoins utilisateurs, écarts entre l'existant et la cible, et recommandations de déploiement. Pas de code, pas de paramétrage technique. Le livrable cible est un document opérationnel utilisable par un chef de projet SI ou un consultant fonctionnel.

---

## Périmètre couvert

### ERP (Enterprise Resource Planning)

Modules fonctionnels typiques traités :

| Module | Périmètre fonctionnel |
|---|---|
| Finance / Comptabilité | Plan comptable, saisie des écritures, clôtures, reporting financier |
| Achats | Demande d'achat, appel d'offres, bon de commande, réception, facturation fournisseur |
| Ventes | Devis, commande client, expédition, facturation client, SAV |
| Stock / Logistique | Gestion des stocks, mouvements, inventaire, traçabilité |
| RH / Paie | Gestion des congés, notes de frais, paie, formation |
| Production | Ordres de fabrication, nomenclatures, planification |
| Projet | Suivi de projet, affectation de ressources, budget projet |

### CRM (Customer Relationship Management)

Modules fonctionnels typiques traités :

| Module | Périmètre fonctionnel |
|---|---|
| Gestion des leads | Capture, qualification, attribution, suivi pipeline |
| Opportunités | Cycle de vente, prévisions, probabilité de closing |
| Comptes & Contacts | Fiche client, historique, segmentation |
| Activités | Appels, emails, réunions, relances, tâches |
| Marketing | Campagnes, emailings, scoring, nurturing |
| Service client | Tickets, SLA, base de connaissances, satisfaction |
| Reporting CRM | Dashboards pipeline, taux de conversion, performance équipes |

---

## Livrables disponibles

### 1. Expression de besoin / Cahier des charges fonctionnel (CdCF)

**Quand l'utiliser :** avant le lancement d'un projet ERP/CRM, pour formaliser ce que le SI doit couvrir.

**Structure type :**

```
1. Contexte et objectifs
   - Contexte de l'entreprise et enjeux
   - Périmètre du projet (modules, entités, géographies)
   - Objectifs cibles (qualitatifs + indicateurs de succès)

2. Processus existants (AS-IS)
   - Description des processus actuels par domaine fonctionnel
   - Points de friction identifiés (ressaisies, silos, délais)
   - Outils actuellement utilisés

3. Besoins fonctionnels (TO-BE)
   - Exigences par module (organisées en Must Have / Should Have / Nice to Have)
   - Flux cibles entre modules
   - Interfaces et intégrations nécessaires

4. Contraintes
   - Techniques (intégrations existantes, hébergement, volumétrie)
   - Organisationnelles (équipes, conduite du changement)
   - Budgétaires et calendaires

5. Critères d'évaluation des solutions
   - Grille de scoring pour le choix d'éditeur

6. Annexes
   - Glossaire, liste des parties prenantes, processus BPMN
```

**Règles de rédaction :**
- Chaque besoin fonctionnel doit être formulé en langage métier, pas technique : "Le système doit permettre de générer automatiquement un bon de commande à partir d'une demande d'achat validée" pas "Automatisation du workflow PO"
- Distinguer besoin fonctionnel (ce que le système doit faire) et besoin organisationnel (comment l'organisation doit s'adapter)
- Prioriser : Must Have = bloquant si absent / Should Have = important mais contournable / Nice to Have = optionnel

---

### 2. Gap Analysis (AS-IS vs TO-BE)

**Quand l'utiliser :** pour identifier les écarts entre le SI actuel et la cible, ou entre un outil évalué et les besoins exprimés.

**Structure du tableau de gap analysis :**

| Domaine | Processus / Besoin | Couverture actuelle | Couverture cible | Écart | Criticité | Action recommandée |
|---|---|---|---|---|---|---|
| Achats | Validation des DA à 3 niveaux | Partielle (email) | Complète (workflow ERP) | Fort | Haute | Paramétrage workflow |
| Ventes | Suivi pipeline commercial | Absente (Excel) | Complète (CRM) | Total | Critique | Déploiement CRM |

**Niveaux de couverture :**
- Complète : le besoin est 100% couvert nativement
- Partielle : couvert avec contournement ou développement spécifique
- Absente : non couvert, nécessite développement ou changement d'outil

**Criticité :**
- Critique : bloquant pour le go-live
- Haute : doit être couvert dans la phase 1
- Moyenne : peut attendre la phase 2
- Faible : nice to have

---

### 3. Comparatif d'outils ERP / CRM

**Quand l'utiliser :** pour aider à choisir entre plusieurs solutions du marché.

**Structure de la grille de comparaison :**

```
Étape 1 — Définir les critères et leur pondération
Étape 2 — Évaluer chaque solution sur chaque critère (note /5)
Étape 3 — Calculer le score pondéré
Étape 4 — Analyser les forces/faiblesses spécifiques
Étape 5 — Recommandation argumentée
```

**Critères standards à inclure :**

| Catégorie | Critères |
|---|---|
| Fonctionnel | Couverture des besoins Must Have, richesse fonctionnelle |
| Technique | Mode déploiement (cloud/on-premise), intégrations API, sécurité |
| Ergonomie | UX, facilité de prise en main, interface mobile |
| Éditeur | Solidité financière, références sectorielles, roadmap produit |
| Coût total | Licence, implémentation, formation, maintenance (TCO 3 ans) |
| Conduite du changement | Qualité de la documentation, écosystème partenaires, formation |

**Éditeurs de référence par catégorie :**

ERP grands comptes : SAP S/4HANA, Oracle Fusion, Microsoft Dynamics 365
ERP mid-market : Sage X3, Cegid, Infor
ERP PME / open-source : Odoo, Dolibarr
CRM enterprise : Salesforce Sales Cloud, Microsoft Dynamics CRM
CRM mid-market : HubSpot, Zoho CRM, Pipedrive
CRM sectoriel : Veeva (pharma), Efficy, noCRM

---

### 4. Mapping processus → modules ERP/CRM

**Quand l'utiliser :** pour visualiser quels modules couvrent quels processus, et identifier les zones blanches.

**Format de sortie :**

Tableau croisé : processus métiers en lignes, modules ERP/CRM en colonnes. Cellule = couvert (✓), partiel (◑), non couvert (✗).

Accompagné d'un commentaire sur les 3 zones blanches les plus critiques.

---

### 5. Fiche de processus fonctionnel

**Quand l'utiliser :** pour documenter un processus précis avant ou après déploiement ERP/CRM.

**Structure :**

```
Nom du processus : [ex. Processus Procure-to-Pay]
Domaine fonctionnel : [ex. Achats / Finance]
Déclencheur : [événement qui lance le processus]
Acteurs : [qui intervient et à quelle étape]
Systèmes impliqués : [ERP, email, validation manuelle...]
Étapes principales : [description séquentielle]
Points de décision : [gateways, validations, exceptions]
Données en entrée / sortie : [documents, formulaires, données échangées]
Indicateurs de performance (KPI) : [délai, taux d'erreur, volume]
Points de friction actuels : [problèmes identifiés]
Améliorations cibles : [ce que le nouveau SI doit corriger]
```

---

## Vocabulaire fonctionnel de référence

Termes à utiliser et à maîtriser pour les rendus :

**ERP :**
- Procure-to-Pay (P2P) : du besoin d'achat au paiement fournisseur
- Order-to-Cash (O2C) : de la commande client à l'encaissement
- Record-to-Report (R2R) : de la saisie comptable au reporting financier
- Plan-to-Produce (P2P) : de la planification à la production
- Hire-to-Retire (H2R) : de l'embauche au départ RH

**CRM :**
- Lead : contact non qualifié
- Prospect : lead qualifié avec potentiel commercial
- Opportunité : engagement commercial en cours
- Pipeline : ensemble des opportunités en cours par étape
- Taux de conversion : % de leads transformés en clients
- SLA (Service Level Agreement) : engagement de délai de traitement

**Intégration :**
- Middleware : couche d'intégration entre systèmes (ex. MuleSoft, Dell Boomi)
- API REST : interface de communication entre applications
- SSO : authentification unique inter-systèmes
- Master Data Management (MDM) : gestion des données de référence unifiées
- Sandbox : environnement de test isolé de la production

---

## Règles de style

- Toujours partir du processus métier avant de parler de l'outil : "Le processus de validation des achats implique 3 niveaux d'approbation" avant "le module Achats de SAP doit être paramétré pour..."
- Formuler les besoins en langage utilisateur, pas en fonctionnalités logiciel
- Les recommandations doivent être hiérarchisées et justifiées par un impact métier concret
- En comparatif : ne pas conclure sans argument — "Odoo est recommandé car son module Achats couvre les 8 besoins critiques identifiés et son coût TCO sur 3 ans est 40% inférieur à SAP"

---

## Déclencheurs typiques

- "Fais une gap analysis entre notre SI actuel et Salesforce"
- "Rédige un cahier des charges fonctionnel pour le déploiement d'un ERP"
- "Compare Odoo et SAP pour une PME industrielle"
- "Modélise le processus Procure-to-Pay de cette entreprise"
- "Quels modules CRM couvrent ce besoin ?"
- "Fais un tableau de mapping processus / modules pour ce projet ERP"
- "Rédige une fiche fonctionnelle du processus Order-to-Cash"

---

## Notes d'utilisation

- Style attendu : consultant fonctionnel opérationnel (pas académique)
- Livrables fréquents : tableaux de gap analysis, CdCF, comparatifs, fiches processus
- Si un fichier .pptx est demandé : consulter le skill `pptx`.
- Si un fichier .docx est demandé : consulter le skill `docx`.
- Ce skill peut être combiné avec `case-study-msid` pour des études de cas intégrant un volet ERP/CRM.
