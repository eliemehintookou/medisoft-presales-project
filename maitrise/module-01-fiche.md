# Fiche de maîtrise — Modules 0 & 1

## Comment utiliser cette fiche (30 à 45 min)

1. **Lis** le module une fois en entier, sans prendre de notes (15 min).
2. **Ferme tout** et réponds à voix haute aux questions de la partie 3, comme face au recruteur.
3. **Compare** avec le corrigé (partie 4). Ce que tu as oublié = ce que tu relis.
4. **Récite le pitch** (partie 1) 3 fois, jusqu'à pouvoir le dire sans le lire.
5. Coche ce que tu maîtrises dans le carnet de maîtrise.

---

## 1. Le pitch de 30 secondes

> « Pour préparer ce stage, j'ai simulé un cycle d'avant-vente complet sur MediSoft, l'éditeur de
> logiciel de santé fictif sur lequel j'ai déjà fait une analyse de risques, un projet GRC et un SOC.
> Cette fois je me mets côté intégrateur. J'ai commencé par une veille sur les 5 sujets de votre pôle
> Sécurité Opérationnelle, avec une matrice de comparaison pour chacun. Ce qui m'a le plus marqué, c'est
> la réduction de la durée de vie des certificats à 47 jours d'ici 2029 : ça transforme la gestion
> de certificats en vrai sujet d'automatisation, donc en opportunité commerciale. »

Pourquoi ce pitch marche : il montre (1) la continuité de ton travail, (2) que tu connais leur métier,
(3) que tu raisonnes **en avant-vente** : une tendance technique = un besoin client = une opportunité.

---

## 2. Les 10 notions à savoir expliquer simplement

| Notion | En une phrase |
|---|---|
| Avant-vente | Le pont entre le besoin du client et la solution technique : on qualifie, conçoit, chiffre et soutient l'offre |
| RFP / AO | Demande formelle de propositions comparables envoyée par le client à plusieurs prestataires |
| Mémoire technique | Document où le prestataire montre qu'il a compris le besoin et décrit sa solution, sa méthode et son planning |
| Go / No-go | Décider si on répond à un AO selon nos chances et l'intérêt pour l'entreprise |
| CLM | Outil qui inventorie tous les certificats et les renouvelle automatiquement avant expiration |
| ESC1-ESC8 | Familles de mauvaises configurations AD CS qui permettent d'obtenir un certificat d'administrateur |
| Tiering AD | Séparer les comptes d'administration en niveaux (Tier 0 = contrôleurs de domaine) pour bloquer l'escalade |
| EPSS / KEV | EPSS = probabilité d'exploitation ; KEV = liste des failles réellement exploitées, donc prioritaires |
| DLP | Prévention des fuites : bloquer ou alerter quand une donnée sensible sort de l'entreprise |
| SASE / ZTNA | Accès aux applications par identité et par application, au lieu d'un VPN qui ouvre tout le réseau |

---

## 3. Questions d'entretien (réponds AVANT de lire le corrigé)

1. Pour vous, c'est quoi le rôle d'un consultant avant-vente ?
2. Pourquoi l'avant-vente et pas un poste purement technique ?
3. Comment faites-vous votre veille technologique ?
4. Un client a déjà Microsoft 365. Vous lui proposez quoi en premier pour sécuriser son AD ?
5. Pourquoi la gestion de certificats devient-elle un sujet important en ce moment ?
6. Un client a 2 000 vulnérabilités sur son rapport de scan. Par quoi commencez-vous ?
7. Quel est votre point fort pour ce poste ?

---

## 4. Corrigé (éléments attendus, à dire avec tes mots)

**Q1.** Faire le lien entre le besoin du client et la solution technique. Concrètement : qualifier
les opportunités avec le commercial, comprendre le besoin en rendez-vous, concevoir la solution,
la chiffrer de façon rentable, rédiger la réponse à appel d'offres et la défendre en soutenance.

**Q2.** J'aime la technique mais aussi comprendre le « pourquoi » business d'un projet. L'avant-vente
voit tous les sujets (certificats, AD, réseau, vulnérabilités, données) au lieu d'un seul, et parle
autant aux techniques qu'aux décideurs. Mon parcours (stages en Afrique de l'Ouest, projets GRC puis
SOC) m'a montré que je suis bon pour expliquer la technique à des non-techniciens.

**Q3.** Sources éditeurs et analystes, ANSSI et CERT-FR, CA/Browser Forum, catalogue KEV de la CISA,
LinkedIn et blogs d'experts. Et surtout : je structure ma veille en matrices comparatives par critères,
pour pouvoir **recommander** et pas seulement lister (montrer le module 1).

**Q4.** D'abord exploiter ce qu'il paie déjà : audit de l'AD (PingCastle), durcissement (tiering,
LAPS), MFA et accès conditionnel via Entra ID. Ensuite seulement, des outils spécialisés si besoin.
Ça montre au client qu'on optimise son budget → confiance.

**Q5.** La durée de vie maximale des certificats TLS publics diminue : 200 jours en 2026, 100 jours
en 2027, 47 jours en 2029. Le renouvellement manuel devient ingérable : il faut un inventaire et de
l'automatisation (CLM, ACME). En plus, AD CS mal configuré est un chemin connu vers l'admin du domaine.

**Q6.** Je ne trie pas seulement par score CVSS. Je priorise ce qui est réellement exploité (catalogue
KEV), puis la probabilité d'exploitation (EPSS), en croisant avec l'exposition (internet ou non) et la
criticité de l'actif. Puis je fixe des délais de correction par niveau et un suivi.

**Q7.** Profil hybride : bases techniques réelles (AD attaqué et défendu en lab, SOC Elastic,
certifications Fortinet) + capacité de rédaction et de méthode (EBIOS RM, ISO 27001) + bilingue
français-anglais, ce que l'offre demande.

---

## 5. Exercice oral (5 min, enregistre-toi sur ton téléphone)

Explique à voix haute, en 2 minutes maximum, la feuille de route recommandée à MediSoft
(les 5 priorités et **pourquoi cet ordre**). Réécoute-toi : as-tu dit « euh » plus de 5 fois ?
As-tu justifié chaque priorité ? Recommence jusqu'à une version fluide.
