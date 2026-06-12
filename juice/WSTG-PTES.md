
# Analyse de sécurité de OWASP Juice Shop selon WSTG, PTES et ISO/IEC 27002

## 1. Contexte

Dans le cadre d’un exercice de pentest applicatif, une analyse de sécurité a été réalisée sur l’application volontairement vulnérable OWASP Juice Shop.

L’objectif était :

* d’identifier des vulnérabilités web ;
* d’appliquer une méthodologie de test structurée ;
* d’évaluer les impacts sécurité ;
* d’associer les vulnérabilités identifiées aux contrôles de sécurité de la norme ISO/IEC 27002.

L’analyse s’appuie principalement sur :

* OWASP Web Security Testing Guide (WSTG) ;
* PTES (Penetration Testing Execution Standard) ;
* ISO/IEC 27002.

---

## 2. Méthodologie utilisée

## 2.1 OWASP WSTG

Le WSTG a été utilisé pour guider les tests techniques applicatifs.

Les catégories suivantes ont été étudiées :

* Information Gathering ;
* Authentication Testing ;
* Authorization Testing ;
* Session Management ;
* Input Validation ;
* Business Logic Testing ;
* Client-Side Testing.

## WSTG

Le OWASP WSTG fournit :

* une checklist technique très détaillée ;
* des cas de tests web ;
* des procédures reproductibles ;
* des références vers :
* injections,
* authentification,
* gestion de session,
* contrôle d’accès,
* API,
* client-side,
* logique métier.

Il est orienté :

* audit applicatif,
* bug bounty,
* revue sécurité web,
* DevSecOps.

Documentation officielle :
[OWASP WSTG](https://owasp.org/www-project-web-security-testing-guide/?utm_source=chatgpt.com)

Cette approche a permis d’effectuer des tests manuels détaillés sur l’application.

---

## 2.2 PTES

PTES a été utilisé comme cadre méthodologique global du pentest.

Les phases suivantes ont été suivies :

1. Pré-engagement ;
2. Collecte d’informations ;
3. Modélisation des menaces
4. Analyse des vulnérabilités ;
5. Exploitation ;
6. Évaluation des impacts ;
7. Reporting.

Cette méthodologie a permis de structurer l’ensemble de la mission et d’intégrer les aspects métier et organisationnels.

## Objectif général

| Méthodologie                                  | Objectif principal                                                         |
| --------------------------------------------- | -------------------------------------------------------------------------- |
| OWASP Web Security Testing Guide (WSTG)       | Tester la sécurité des applications web de manière structurée et détaillée |
| PTES (Penetration Testing Execution Standard) | Encadrer un pentest complet, toutes cibles confondues                      |

Le WSTG est spécialisé applicatif web.
PTES est une méthodologie globale de test d’intrusion.

---

## Comparaison détaillée

| Critère                      | WSTG               | PTES                              |
| ---------------------------- | ------------------ | --------------------------------- |
| Portée                       | Applications web   | Pentest complet                   |
| Niveau de détail technique   | Très élevé         | Moyen à élevé                     |
| Orientation                  | Applicative        | Méthodologique globale            |
| Type de cible                | Web/API            | Toute infrastructure              |
| Approche                     | Checklist de tests | Processus de mission              |
| Reporting                    | Peu détaillé       | Partie importante                 |
| Post-exploitation            | Limité             | Oui                               |
| Threat modeling              | Peu présent        | Oui                               |
| DevSecOps                    | Très adapté        | Peu orienté DevOps                |
| Red Team                     | Non                | Possible                          |
| Blue Team                    | Partiellement      | Oui                               |
| Référentiel pédagogique      | Excellent          | Excellent                         |
| Utilisation en certification | OSWE, audits web   | Pentest professionnel généraliste |

---

## Structure des phases

## PTES

```text
Pré-engagement
    ↓
Reconnaissance
    ↓
Threat Modeling
    ↓
Vulnerability Analysis
    ↓
Exploitation
    ↓
Post-Exploitation
    ↓
Reporting
```

---

## WSTG

```text
Information Gathering
    ↓
Configuration & Deployment Management
    ↓
Identity Management
    ↓
Authentication
    ↓
Authorization
    ↓
Session Management
    ↓
Input Validation
    ↓
Error Handling
    ↓
Cryptography
    ↓
Business Logic
    ↓
Client-side Testing
    ↓
API Testing
```

---

## Différence philosophique

## WSTG

Le WSTG répond à :

> "Comment tester techniquement une application web ?"

C’est essentiellement :

* un guide opérationnel ;
* une bibliothèque de techniques ;
* une checklist offensive web.

---

## PTES

PTES répond à :

> "Comment conduire un pentest professionnel de bout en bout ?"

Il inclut :

* cadrage client,
* règles d’engagement,
* gestion des risques,
* exploitation,
* reporting exécutif.

---

## Exemple concret

## Audit d’une application e-commerce

### Avec WSTG

Le testeur vérifie :

* SQLi,
* XSS,
* CSRF,
* JWT,
* contrôle d’accès,
* upload,
* logique métier,
* API GraphQL,
* CSP,
* cookies.

Approche très technique.

---

### Avec PTES

Le testeur :

* définit le scope ;
* réalise l’OSINT ;
* identifie les actifs ;
* cartographie le SI ;
* exploite les vulnérabilités ;
* pivote éventuellement ;
* effectue de la post-exploitation ;
* rédige un rapport risque métier.

Le web n’est qu’une composante.

---

## Complémentarité

En pratique professionnelle :

| Usage                           | Référentiel |
| ------------------------------- | ----------- |
| Cadre global de mission         | PTES        |
| Tests applicatifs web détaillés | WSTG        |

Ils sont souvent utilisés ensemble :

```text
PTES = structure du pentest
WSTG = méthodologie web interne au pentest
```

---

## Positionnement par rapport à d’autres standards

| Standard        | Orientation                                 |
| --------------- | ------------------------------------------- |
| OWASP WSTG      | Tests web détaillés                         |
| PTES            | Pentest global                              |
| OWASP ASVS      | Exigences de sécurité applicative           |
| OWASP MASVS     | Sécurité mobile                             |
| NIST SP 800-115 | Guide gouvernemental de tests               |
| OSSTMM          | Méthodologie orientée mesure opérationnelle |
| MITRE ATT&CK    | Cartographie TTP adverses                   |
| CIS Controls    | Mesures défensives                          |

---

## Recommandation pédagogique

Pour un parcours Analyste SOC / Pentest :

| Niveau             | Recommandation |
| ------------------ | -------------- |
| Débutant pentest   | PTES           |
| Spécialisation web | WSTG           |
| DevSecOps          | WSTG + ASVS    |
| Red Team           | PTES + ATT&CK  |
| Audit applicatif   | WSTG           |
| Rapport client     | PTES           |

---

## Résumé

| WSTG                                    | PTES                                               |
| --------------------------------------- | -------------------------------------------------- |
| Spécialisé web                          | Généraliste                                        |
| Très technique                          | Très méthodologique                                |
| Checklist offensive                     | Cadre complet de mission                           |
| Axé vulnérabilités applicatives         | Axé cycle de pentest                               |
| Excellent pour bug bounty et audits web | Excellent pour missions professionnelles complètes |


---

## 3. Vulnérabilités identifiées

## 3.1 SQL Injection

### Description

Une injection SQL a été identifiée au niveau du mécanisme d’authentification.

### Exemple

```sql
' OR 1=1--
```

### Impact

* contournement de l’authentification ;
* accès non autorisé ;
* compromission potentielle de la base de données.

### Référence OWASP

OWASP Top 10 :

* A03:2021 – Injection.

### Correspondance ISO 27002

| Domaine ISO 27002          | Justification                       |
| -------------------------- | ----------------------------------- |
| Développement sécurisé     | Validation des entrées insuffisante |
| Gestion des vulnérabilités | Contrôles applicatifs absents       |
| Sécurité des applications  | Requêtes non sécurisées             |

### Recommandations

* utiliser des requêtes préparées ;
* mettre en place une validation stricte des entrées ;
* appliquer des revues de code sécurité.

---

## 3.2 Cross-Site Scripting (XSS)

### Description XSS

Une vulnérabilité XSS a été identifiée dans les champs utilisateur.

### Exemple script

```html
<script>alert(1)</script>
```

### Impact XSS

* exécution de code JavaScript ;
* vol de session ;
* compromission de comptes utilisateurs.

### Référence OWASP XSS

OWASP Top 10 :

* A03:2021 – Injection.

### Correspondance ISO 27002 XSS

| Domaine ISO 27002      | Justification               |
| ---------------------- | --------------------------- |
| Développement sécurisé | Encodage insuffisant        |
| Protection des données | Risque de vol de session    |
| Sécurité applicative   | Contrôles de sortie absents |

### Recommandations XSS

* encoder les données en sortie ;
* filtrer les entrées utilisateur ;
* déployer une Content Security Policy (CSP).

---

## 3.3 Broken Access Control 

### Description BAC

Des défauts de contrôle d’accès permettent l’accès à des ressources non autorisées.

### Impact BAC

* accès à des données sensibles ;
* élévation de privilèges ;
* compromission de comptes.

### Référence OWASP BAC

OWASP Top 10 :

* A01:2021 – Broken Access Control.

### Correspondance ISO 27002 BAC

| Domaine ISO 27002         | Justification                       |
| ------------------------- | ----------------------------------- |
| Contrôle d’accès          | Gestion des privilèges insuffisante |
| Gestion des identités     | Séparation des rôles absente        |
| Sécurité des applications | Vérifications serveur insuffisantes |

### Recommandations BAC

* implémenter des contrôles RBAC ;
* vérifier les autorisations côté serveur ;
* appliquer le principe du moindre privilège.

---

## 3.4 Faiblesses JWT et gestion de session

### Description JWT

Des défauts de gestion des tokens JWT ont été observés.

### Impact JWT

* usurpation de session ;
* réutilisation de tokens ;
* compromission d’utilisateurs.

### Correspondance ISO 27002 JWT

| Domaine ISO 27002    | Justification                  |
| -------------------- | ------------------------------ |
| Gestion des secrets  | Secret JWT faible              |
| Gestion des sessions | Expiration insuffisante        |
| Contrôle d’accès     | Validation de token incorrecte |

### Recommandations JWT

* utiliser des secrets robustes ;
* limiter la durée de validité des tokens ;
* implémenter une rotation des secrets.

---

## 4. Analyse méthodologique

## Apport du WSTG

Le WSTG a permis :

* une approche technique détaillée ;
* l’identification méthodique des vulnérabilités ;
* une couverture complète des tests web.

---

## Apport du PTES

PTES a permis :

* de structurer la mission ;
* d’intégrer la notion d’impact métier ;
* de formaliser les étapes du pentest ;
* d’améliorer le reporting.

---

## Apport d’ISO 27002

Le mapping ISO 27002 a permis :

* de relier les vulnérabilités à des contrôles sécurité ;
* d’intégrer une vision gouvernance ;
* de proposer des recommandations organisationnelles et techniques.

---

## 5. Conclusion

Cette analyse a permis de mettre en évidence plusieurs vulnérabilités critiques au sein de l’application OWASP Juice Shop.

L’utilisation combinée :

* du WSTG pour les tests techniques ;
* de PTES pour la méthodologie globale ;
* et d’ISO 27002 pour la gouvernance sécurité ;

a permis d’obtenir une approche complète associant :

* technique offensive ;
* gestion des risques ;
* conformité ;
* recommandations de sécurité.

Cette démarche se rapproche des pratiques professionnelles utilisées lors d’audits applicatifs et de missions de pentest en entreprise.

