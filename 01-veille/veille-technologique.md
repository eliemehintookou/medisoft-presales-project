# Module 1 — Veille technologique : Sécurité Opérationnelle

**Objectif :** connaître le marché pour pouvoir, face à un client, recommander la bonne solution
et justifier ce choix. Une veille d'avant-vente ne se contente pas de lister les produits : elle répond à
« **qu'est-ce que je recommande à QUEL client, et POURQUOI ?** ».

**Méthode :** pour chacun des 5 domaines → (1) l'enjeu et la tendance du moment, (2) les familles de
solutions, (3) une matrice comparative, (4) la recommandation pour MediSoft.

**Critères de comparaison communs**

| Critère | Ce qu'on regarde |
|---|---|
| Couverture | Ce que la solution protège ou détecte réellement |
| Intégration Microsoft | Fonctionne-t-elle nativement avec AD / Entra ID / M365 ? |
| Mode de déploiement | SaaS, on-premise ou hybride |
| Modèle de licence | Par utilisateur, par actif, par certificat, par débit… |
| Complexité | Effort de déploiement et compétences nécessaires pour l'exploiter |
| Souveraineté | Éditeur français / européen, qualification ou certification ANSSI |
| Adapté PME | Coût et charge d'exploitation compatibles avec ~150 collaborateurs |

Légende des matrices : ●●● fort · ●● moyen · ● faible.
Les appréciations sont des **ordres de grandeur pour l'exercice**, à revérifier auprès des éditeurs
avant toute réponse réelle (une veille vieillit vite).

---

## Domaine 1 — Gestion de certificats (PKI / CLM)

### Enjeu
Un certificat expiré, c'est une panne de production (site, API, VPN) ; une PKI mal configurée,
c'est une porte d'entrée vers l'administrateur du domaine.

**Tendance clé (argument d'avant-vente fort) :** le CA/Browser Forum a voté en 2025 la réduction
progressive de la durée de vie maximale des certificats TLS publics : 200 jours depuis mars 2026,
100 jours en mars 2027, puis 47 jours en mars 2029. Renouveler à la main devient impossible :
**l'automatisation (CLM, protocole ACME) devient obligatoire.**

**Risque AD CS :** les mauvaises configurations de modèles de certificats AD CS (familles d'attaques
« ESC1 à ESC8 » publiées par SpecterOps en 2021) permettent à un simple utilisateur d'obtenir un
certificat au nom d'un administrateur. Outils d'audit : PingCastle, Locksmith, Certipy (offensif).

### Familles de solutions
- **PKI interne** : Microsoft AD CS (inclus dans Windows Server) — émet les certificats internes.
- **CLM** (Certificate Lifecycle Management) : inventorie tous les certificats, alerte, renouvelle
  automatiquement — Venafi (racheté par CyberArk en 2024), Keyfactor, DigiCert Trust Lifecycle Manager,
  Sectigo Certificate Manager, AppViewX.
- **Automatisation gratuite** : protocole ACME (Let's Encrypt, certbot) pour les certificats publics simples.

### Matrice
| Solution | Couverture | Intégration MS | Déploiement | Licence | Complexité | Adapté PME |
|---|---|---|---|---|---|---|
| AD CS (seul) | ● émission seule | ●●● | On-prem | Inclus Windows Server | ●● | ●●● |
| Venafi / CyberArk | ●●● | ●●● | SaaS / on-prem | Par certificat / machine | ●●● | ● |
| Keyfactor | ●●● | ●●● | SaaS / on-prem | Par certificat | ●●● | ●● |
| DigiCert TLM | ●●● | ●● | SaaS | Par certificat | ●● | ●● |
| ACME / certbot | ● public uniquement | ● | Scripts | Gratuit | ●● | ●● |

### Recommandation MediSoft
Audit et durcissement d'AD CS (correction des ESC) **+** un CLM SaaS pour inventorier et automatiser
le renouvellement des certificats exposés de la plateforme SaaS. Argument : « vos certificats expirés
en production vont devenir 4 fois plus fréquents avec la réduction à 100 jours ».

---

## Domaine 2 — Sécurité Microsoft (AD, Entra ID, M365)

### Enjeu
L'Active Directory est la cible n°1 des rançongiciels : qui contrôle l'AD contrôle tout le SI.
L'identité cloud (Entra ID) est devenue le nouveau périmètre : phishing, vol de jetons, absence de MFA.

### Familles de solutions
- **Briques natives Microsoft** : Entra ID (MFA, accès conditionnel, PIM), Defender for Endpoint (EDR),
  Defender for Identity (détection d'attaques AD), Defender for Office 365 (messagerie), Intune (gestion
  des postes). Les licences conditionnent tout : Microsoft 365 **Business Premium** (limitée à 300
  utilisateurs, inclut Entra ID P1, Intune, Defender for Business) vs **E3 / E5** (E5 = suite Defender
  complète + Entra ID P2).
- **Sécurité AD spécialisée** : Tenable Identity Exposure (ex-Tenable.ad), Semperis (protection et
  restauration de l'AD), Silverfort (MFA sur des protocoles qui n'en supportent pas), Netwrix PingCastle
  (audit gratuit en version de base), Purple Knight (audit gratuit de Semperis).
- **Méthodologie** : modèle d'administration en tiers (Tier 0/1/2), LAPS pour les mots de passe
  administrateur locaux, guides de durcissement ANSSI pour l'AD.

### Matrice
| Solution | Couverture | Intégration MS | Déploiement | Licence | Complexité | Adapté PME |
|---|---|---|---|---|---|---|
| M365 Business Premium | ●● | ●●● | SaaS | Par utilisateur | ●● | ●●● |
| M365 E5 (suite Defender) | ●●● | ●●● | SaaS | Par utilisateur | ●●● | ● (coût) |
| Tenable Identity Exposure | ●●● exposition AD | ●●● | SaaS / on-prem | Par compte AD | ●● | ●● |
| Semperis DSP | ●●● + restauration AD | ●●● | On-prem | Par compte AD | ●●● | ● |
| Silverfort | ●●● MFA étendue | ●●● | Hybride | Par utilisateur | ●● | ●● |
| PingCastle (audit) | ●● ponctuel | ●●● | Exécutable | Gratuit / payant pro | ● | ●●● |

### Recommandation MediSoft
Phase 1 : audit PingCastle + durcissement (tiering, LAPS, AD CS). Phase 2 : M365 Business Premium
(MFA + accès conditionnel + EDR Defender for Business). Phase 3 (option) : surveillance continue de
l'exposition AD. Argument : maximiser ce que le client **paie déjà** chez Microsoft avant d'ajouter des outils.

---

## Domaine 3 — Sécurité réseaux

### Enjeu
Segmenter pour qu'une compromission ne se propage pas ; sécuriser l'accès des collaborateurs
nomades ; filtrer ce qui entre et sort.

### Familles de solutions
- **Pare-feu nouvelle génération (NGFW)** : Fortinet FortiGate, Palo Alto Networks, Check Point,
  Stormshield (éditeur français, produits qualifiés par l'ANSSI).
- **Accès distant / SASE / ZTNA** : remplacer le VPN « tout ou rien » par un accès par application —
  Zscaler, Netskope, Fortinet FortiSASE, Palo Alto Prisma Access.
- **NAC** (contrôle d'accès au réseau) : Cisco ISE, Fortinet FortiNAC.

### Matrice
| Solution | Couverture | Intégration MS | Déploiement | Licence | Complexité | Souveraineté |
|---|---|---|---|---|---|---|
| Fortinet FortiGate | ●●● | ●● | Boîtier / VM | Matériel + abonnement services | ●● | ● |
| Palo Alto NGFW | ●●● | ●● | Boîtier / VM | Matériel + abonnement | ●●● | ● |
| Stormshield SNS | ●● | ●● | Boîtier / VM | Matériel + abonnement | ●● | ●●● (qualif. ANSSI) |
| Zscaler (SASE) | ●●● accès nomades | ●●● | SaaS | Par utilisateur | ●● | ● |

### Recommandation MediSoft
Segmentation du réseau interne (séparer postes, serveurs, administration) avec des NGFW sur les deux
sites, accès distant renforcé (MFA). Stormshield à proposer si le client de MediSoft exige de la
souveraineté (clinique, hôpital). *Atout personnel : certifications Fortinet → crédibilité sur FortiGate.*

---

## Domaine 4 — Gestion des vulnérabilités

### Enjeu
On ne protège pas ce qu'on ne connaît pas. Des milliers de CVE sont publiées chaque année : le
problème n'est plus de les trouver mais de **prioriser** celles qui sont réellement exploitées.

**Notions de priorisation (à citer en entretien) :**
- **CVSS** : la gravité théorique (0 à 10).
- **EPSS** (FIRST) : la probabilité d'exploitation dans les 30 jours.
- **CISA KEV** : le catalogue des vulnérabilités **activement exploitées** → à corriger en premier.

### Familles de solutions
Tenable (Nessus, Tenable Vulnerability Management), Qualys VMDR, Rapid7 InsightVM,
Microsoft Defender Vulnerability Management (intégré à l'EDR), Greenbone / OpenVAS (open source).

### Matrice
| Solution | Couverture | Intégration MS | Déploiement | Licence | Complexité | Adapté PME |
|---|---|---|---|---|---|---|
| Tenable VM | ●●● | ●● | SaaS | Par actif | ●● | ●● |
| Qualys VMDR | ●●● | ●● | SaaS | Par actif | ●● | ●● |
| Rapid7 InsightVM | ●●● | ●● | SaaS | Par actif | ●● | ●● |
| Defender Vuln. Mgmt | ●● postes/serveurs | ●●● | SaaS | Inclus ou add-on | ● | ●●● |
| Greenbone / OpenVAS | ●● | ● | On-prem | Gratuit (communautaire) | ●●● | ●● |

### Recommandation MediSoft
Scanner SaaS (Tenable ou Qualys) pour couvrir postes, serveurs **et** la plateforme exposée, plus un
**processus** : scan hebdomadaire, priorisation CVSS + EPSS + KEV, délais de correction par criticité
(SLA), reporting mensuel. Argument : « l'outil ne sert à rien sans le processus de remédiation ».

---

## Domaine 5 — Protection des données

### Enjeu
MediSoft traite des **données de santé** : catégorie particulière au sens du RGPD, hébergement soumis
à la certification HDS. Une fuite = sanction CNIL + perte de confiance des médecins clients.

### Familles de solutions
- **Classification et DLP** : Microsoft Purview (étiquettes de sensibilité, prévention des fuites),
  Varonis (analyse des droits et des accès aux données), Netwrix.
- **Chiffrement** : BitLocker (postes), chiffrement des bases, gestion des clés.
- **Sauvegarde résiliente** : sauvegardes immuables et hors ligne (ex. Veeam) — dernière ligne de
  défense contre les rançongiciels.

### Matrice
| Solution | Couverture | Intégration MS | Déploiement | Licence | Complexité | Adapté PME |
|---|---|---|---|---|---|---|
| Microsoft Purview | ●●● | ●●● | SaaS | Selon licence M365 | ●● | ●●● |
| Varonis | ●●● droits d'accès | ●●● | SaaS / on-prem | Par utilisateur | ●●● | ● |
| Netwrix | ●● | ●●● | On-prem | Par utilisateur | ●● | ●● |
| Veeam (immuable) | ●●● restauration | ●●● | On-prem / cloud | Par charge de travail | ●● | ●●● |

### Recommandation MediSoft
Classification des données avec Purview (déjà partiellement couvert par Business Premium),
politiques DLP sur les données patients, sauvegardes immuables testées. Argument : un projet de
protection des données commence par **savoir où sont les données sensibles**.

---

## Synthèse : la feuille de route recommandée à MediSoft

| Priorité | Domaine | Action | Pourquoi d'abord |
|---|---|---|---|
| 1 | Sécurité Microsoft | Audit et durcissement AD + MFA | L'AD est la cible n°1 des rançongiciels |
| 2 | Gestion de vulnérabilités | Scanner + processus de remédiation | Réduire la surface d'attaque exploitable |
| 3 | Certificats | Audit AD CS + CLM | Pannes de production + chemin vers l'admin du domaine |
| 4 | Protection des données | Classification + DLP + sauvegardes immuables | Exigences RGPD / HDS |
| 5 | Réseau | Segmentation + accès distant | Limiter la propagation |

Cette feuille de route servira de base au **mémoire technique (module 4)** et au **chiffrage (module 5)**.
