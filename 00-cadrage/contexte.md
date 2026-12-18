# Module 0 — Cadrage du projet

## 1. Les acteurs (tous fictifs)

### Le client : MediSoft
| Élément | Hypothèse retenue pour ce projet |
|---|---|
| Activité | Éditeur d'un logiciel de gestion de cabinet médical, vendu en SaaS |
| Taille | ~150 collaborateurs, siège à Lyon + une agence à Paris |
| SI | Active Directory on-premise synchronisé avec Microsoft 365 (Entra ID), postes Windows 11, plateforme SaaS hébergée chez un hébergeur certifié HDS |
| Données sensibles | Données de santé de patients (traitées pour le compte des médecins clients) |
| Contraintes | RGPD, certification HDS de l'hébergeur, exigences de sécurité de ses clients (cabinets, cliniques) |
| Historique cyber | Analyse de risques EBIOS RM réalisée, programme GRC ISO 27001 lancé, SOC Elastic en place |
| Déclencheur | Un audit interne et le SOC ont mis en évidence des failles de protection : certificats expirés en production, AD jamais durci, pas de scan de vulnérabilités régulier, aucune classification des données |

### Le prestataire : Héliade Cyber
Intégrateur et cabinet de conseil français fictif, pure player cybersécurité.
Son pôle **Sécurité Opérationnelle** conçoit, déploie et maintient des solutions de protection.
Je joue le rôle de **consultant avant-vente** (stagiaire encadré par un consultant senior).

## 2. Le rôle de l'avant-vente en une image

```
 Marketing / commercial            AVANT-VENTE (moi)                       Delivery
 ─────────────────────   ───────────────────────────────────────   ───────────────────
  Lead entrant  ───────▶ Qualifier ▶ Découvrir le besoin ▶ Concevoir ▶ Chiffrer ▶ Soutenir ──▶ Projet
                         (Module 2)   (Module 2)          (M3-M4)    (M5)       (M6)
                         ▲
                         └── Veille technologique permanente (Module 1)
```

L'avant-vente est le **pont entre le besoin du client et la solution technique** : assez technique pour
concevoir une architecture crédible, assez business pour la chiffrer, la rendre rentable et la vendre.

## 3. Le cycle de vie d'un appel d'offres (vocabulaire à maîtriser)

| Terme | Signification |
|---|---|
| **RFI** (Request For Information) | Le client se renseigne sur le marché, sans engagement |
| **RFP / AO** (Request For Proposal / appel d'offres) | Le client demande des propositions formelles, comparables |
| **DCE** | Dossier de Consultation des Entreprises : l'ensemble des pièces de l'AO |
| **CCTP** | Cahier des Clauses Techniques Particulières : le besoin technique détaillé |
| **Mémoire technique** | La réponse rédigée du prestataire : compréhension, solution, méthodo, équipe, planning |
| **BPU / DPGF** | Bordereau de prix / décomposition du prix : la partie financière |
| **Go / No-go** | Décision de répondre ou non, selon les chances de gain et l'intérêt |
| **Soutenance** | Présentation orale de l'offre devant le comité de sélection du client |
| **POC** | Proof of Concept : démonstration de la solution sur le périmètre du client |

## 4. Le fil rouge à raconter en entretien

> « J'ai construit une série de projets sur une même entreprise fictive, MediSoft. J'ai d'abord analysé
> ses risques avec EBIOS RM, puis structuré sa conformité ISO 27001, puis monté son SOC. Dans ce dernier
> projet, je change de casquette : je me mets côté intégrateur, et je réponds à l'appel d'offres de
> MediSoft pour sécuriser son SI, de la veille technologique jusqu'à la soutenance. »

C'est ce fil rouge qui rend le projet captivant : tu ne présentes pas un exercice isolé, mais
**un client que tu connais par cœur**, vu sous 4 angles différents.
