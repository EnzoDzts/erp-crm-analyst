# erp-crm-analyst

Skill Claude pour l'analyse fonctionnelle des ERP et CRM. Produit des livrables opérationnels de type consultant : gap analysis, cahier des charges fonctionnel, comparatif d'outils, mapping processus/modules, fiches de processus.

## Ce que ce skill fait

Quand tu lui soumets un contexte ERP/CRM (entreprise, projet, processus métier, choix d'outil), Claude raisonne au niveau fonctionnel — processus, flux, besoins, écarts — et produit le livrable adapté sans dériver vers du paramétrage technique.

## Livrables disponibles

| Livrable | Déclencheur typique |
|---|---|
| Cahier des charges fonctionnel | "Rédige un CdCF pour le déploiement d'un ERP" |
| Gap analysis (AS-IS vs TO-BE) | "Fais une gap analysis entre notre SI et Salesforce" |
| Comparatif d'outils | "Compare Odoo et SAP pour une PME" |
| Mapping processus → modules | "Quels modules couvrent ces processus ?" |
| Fiche de processus fonctionnel | "Modélise le processus Procure-to-Pay" |

## Périmètre fonctionnel couvert

**ERP :** Finance, Achats (P2P), Ventes (O2C), Stock/Logistique, RH, Production, Projet

**CRM :** Leads, Opportunités, Comptes/Contacts, Marketing, Service client, Reporting

## Agnostique en termes d'éditeur

Compatible avec tous les éditeurs du marché : SAP, Oracle, Microsoft Dynamics, Odoo, Sage, Cegid, Salesforce, HubSpot, Zoho, Pipedrive et autres.

## Installation

1. Copier `SKILL.md` dans `/mnt/skills/user/erp-crm-analyst/SKILL.md` sur ton instance Claude.
2. Le skill est détecté automatiquement via la description dans le frontmatter YAML.

## Compatibilité

Peut être combiné avec :
- `case-study-msid` — pour des études de cas avec volet ERP/CRM
- `pptx` — pour livrer les analyses en présentation PowerPoint
- `docx` — pour livrer en document Word formaté
- `pro-writing-fr` — pour les communications associées au projet SI

## Contexte

Conçu pour le Master MSID de l'EMLV (labellisé AIM), alternance, style de rendu consultant fonctionnel opérationnel.
