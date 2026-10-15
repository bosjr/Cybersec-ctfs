# Déroulé de test OWASP Juice Shop selon le WSTG

## 1. Objectif

L’objectif est de réaliser un audit applicatif méthodique de l’application OWASP Juice Shop en suivant les catégories du OWASP Web Security Testing Guide (WSTG).

Le test doit permettre :

* d’identifier les vulnérabilités ;
* de comprendre les mécanismes d’exploitation ;
* de produire des preuves techniques ;
* de proposer des recommandations.

---

## 2. Préparation de l’environnement

## Environnement de test

* Kali Linux ;
* navigateur Firefox/Chromium ;
* Burp Suite ;
* OWASP Juice Shop local ou distant.

## Vérifications initiales

* accessibilité de l’application ;
* configuration proxy Burp ;
* interception HTTP/HTTPS ;
* création d’un compte utilisateur de test.

---

## 3. Information Gathering (WSTG-INFO)

## Objectif - 3. Information Gathering

Cartographier l’application et identifier :

* technologies ;
* endpoints ;
* fonctionnalités ;
* surface d’attaque.

## Actions attendues

### Analyse de l’interface

Identifier :

* pages visibles ;
* fonctionnalités utilisateur ;
* formulaires ;
* appels API.

### Analyse des technologies

Identifier :

* Angular ;
* Node.js ;
* Express ;
* SQLite.

### Découverte d’endpoints

Exemples :

* `/api`
* `/rest`
* `/administration`
* `/ftp`

### Analyse JavaScript

Rechercher :

* endpoints cachés ;
* commentaires ;
* tokens ;
* logique métier côté client.

## Outils - 3. Information Gathering

* Burp Suite ;
* navigateur ;
* ffuf ;
* dirsearch;
* WhatWeb;
* DevTools navigateur

## Livrables attendus - 3. Information Gathering

* cartographie applicative ;
* liste des endpoints ;
* technologies identifiées ;
* captures Burp.

---

## 4. Configuration and Deployment Management Testing (WSTG-CONF)

## Objectif - 4. Configuration and Deployment Management Testing

Identifier des défauts de configuration.

## Tests attendus - 4. Configuration and Deployment Management Testing

### Headers HTTP

Vérifier :

* CSP ;
* HSTS ;
* X-Frame-Options ;
* X-Content-Type-Options.

### Fichiers exposés

Tester :

* backup ;
* logs ;
* fichiers temporaires ;
* source maps.

### Messages d’erreur

Identifier :

* stack traces ;
* informations techniques ;
* erreurs verbose.

## Livrables - 4. Configuration and Deployment Management Testing

* liste des mauvaises configurations ;
* preuves ;
* impact sécurité.

## Outils - 4. Configuration and Deployment Management Testing

| Outil | Usage |
| ------ | ------ |
| curl | Vérification headers |
| Nikto | Scan configuration |
| Burp Repeater | Analyse réponses |

---

## 5. Identity Management Testing (WSTG-IDNT)

## Objectif - 5. Identity Management Testing

Analyser la gestion des identités.

## Tests attendus - 5. Identity Management Testing

### Enumeration utilisateurs

Tester :

* messages différents ;
* récupération de compte ;
* API utilisateur.

### Analyse des profils

Identifier :

* rôles ;
* comptes spéciaux ;
* profils administrateurs.

## Livrables - 5. Identity Management Testing

* techniques d’énumération ;
* utilisateurs identifiés ;
* preuves.

## Outils - 5. Identity Management Testing

| Outil | Usage |
| ------ | ------ |
| Burp Intruder | Enumeration |
| Postman | API testing |
| ffuf | Fuzzing paramètres |

---

## 6. Authentication Testing (WSTG-ATHN)

## Objectif - 6. Authentication Testing

Évaluer les mécanismes d’authentification.

## Tests attendus - 6. Authentication Testing

### Politique de mot de passe

Tester :

* mots de passe faibles ;
* réutilisation ;
* longueur minimale.

### SQL Injection login

Tester :

```sql id="9w7vyl"
' OR 1=1--
```

### Password reset

Vérifier :

* questions secrètes ;
* jetons ;
* logique de récupération.

### JWT

Analyser :

* algorithmes ;
* expiration ;
* stockage ;
* secret faible.

## Livrables - 6. Authentication Testing

* comptes compromis ;
* vulnérabilités auth ;
* captures Burp ;
* PoC.

## Outils - 6. Authentication Testing

| Outil | Usage |
| ------ | ------ |
| Burp Intruder | Brute Force |
| Sqlmap | SQLi |
| jwt_tool | JWT |

---

## 7. Authorization Testing (WSTG-ATHZ)

## Objectif - 7. Authorization Testing

Identifier les défauts de contrôle d’accès.

## Tests attendus - 7. Authorization Testing

### Horizontal Privilege Escalation

Tester :

* accès à un autre panier ;
* modification d’autres profils ;
* consultation d’autres commandes.

### Vertical Privilege Escalation

Tester :

* accès administration ;
* fonctions réservées ;
* endpoints admin.

## Livrables - 7. Authorization Testing

* ressources accessibles sans autorisation ;
* preuves ;
* impact métier.

## Outils - 7. Authorization Testing

| Outil           | Usage             |
| --------------- | ----------------- |
| Burp Repeater   | Request tampering |
| Autorize (Burp) | BAC detection     |
| Postman         | API replay        |

---

## 8. Session Management Testing (WSTG-SESS)

## Objectif - 8. Session Management Testing

Analyser la gestion des sessions.

## Tests attendus - 8. Session Management Testing

### Analyse des cookies

Vérifier :

* HttpOnly ;
* Secure ;
* SameSite.

### Gestion JWT

Tester :

* réutilisation ;
* expiration ;
* modification ;
* stockage local.

### Déconnexion

Vérifier :

* invalidation réelle ;
* persistance session.

## Livrables - 8. Session Management Testing

* défauts session ;
* preuves ;
* risques.

| Outil      | Usage              |
| ---------- | ------------------ |
| Burp Suite | Interception       |
| jwt_tool   | Token manipulation |
| CyberChef  | Decode tokens      |

---

## 9. Input Validation Testing (WSTG-INPV)

## Objectif - 9. Input Validation Testing

Identifier les vulnérabilités d’injection.

## Tests attendus - 9. Input Validation Testing

### SQL Injection

Tester :

* paramètres GET ;
* POST ;
* API REST.

### Cross-Site Scripting

Tester :

```html id="b1s79n"
<script>alert(1)</script>
```

### File Upload

Tester :

* upload arbitraire ;
* extensions ;
* contournement MIME.

### Injection API

Tester :

* JSON ;
* paramètres API ;
* validation backend.

## Livrables - 9. Input Validation Testing

* PoC ;
* payloads ;
* captures ;
* criticité.

## Outils (Input Validation - WSTG-INPV)

| Outil | Usage |
| ------ | ------ |
| Burp Suite (Repeater) | Tests manuels d’injection (SQLi, XSS, API) |
| Burp Suite (Intruder) | Fuzzing automatisé des paramètres |
| sqlmap | Détection et exploitation SQL Injection |
| XSStrike | Détection et exploitation XSS |
| Dalfox | Analyse XSS avancée (reflected/stored/DOM) |
| wfuzz | Fuzzing de paramètres HTTP |
| ffuf | Fuzzing d’URL et paramètres |
| Nuclei | Scan basé sur templates de vulnérabilités |
| Postman | Tests API REST / JSON |
| curl | Tests HTTP rapides et validation brute |
| Burp Extensions (Param Miner, Logger++) | Découverte de paramètres cachés et analyse trafic |
| CyberChef | Encodage/décodage de payloads |
| Ghauri | Alternative moderne à sqlmap pour SQLi |

---

## 10. Business Logic Testing (WSTG-BUSL)

## Objectif - 10. Business Logic Testing

Identifier les failles métier.

## Tests attendus - 10. Business Logic Testing

### Manipulation panier

Tester :

* modification prix ;
* quantités négatives ;
* coupons abusifs.

### Workflow

Tester :

* contournement étapes ;
* accès direct fonctions.

### Promotions

Tester :

* réutilisation coupons ;
* remises excessives.

## Livrables - 10. Business Logic Testing

* scénarios d’abus ;
* impacts métier ;
* preuves.

| Outil            | Usage              |
| ---------------- | ------------------ |
| Burp Repeater    | Logic manipulation |
| Postman          | API replay         |
| Browser DevTools | Behavior analysis  |

---

## 11. Client-Side Testing (WSTG-CLNT)

## Objectif - 11. Client-Side Testing

Analyser les mécanismes côté client.

## Tests attendus - 11. Client-Side Testing

### Local Storage

Rechercher :

* JWT ;
* données sensibles ;
* secrets.

### DOM XSS

Analyser :

* manipulation DOM ;
* JavaScript dynamique.

### JavaScript Security

Identifier :

* endpoints cachés ;
* logique sécurité client-side.

## Livrables - 11. Client-Side Testing

* données sensibles exposées ;
* vulnérabilités DOM ;
* preuves.

| Outil            | Usage         |
| ---------------- | ------------- |
| DevTools         | DOM analysis  |
| Burp DOM Invader | XSS detection |
| Source maps      | JS analysis   |

---

## 12. Exploitation et validation

## Objectif - 12. Exploitation et validation

Démontrer l’impact réel des vulnérabilités.

## Exemples attendus

* accès administrateur ;
* vol de session ;
* accès données utilisateurs ;
* modification de commandes ;
* extraction d’informations sensibles.

| Outil      | Usage            |
| ---------- | ---------------- |
| Burp Suite | Exploitation     |
| sqlmap     | DB extraction    |
| Browser    | Proof of concept |

---

## 13. Reporting final

## Objectif - 13. Reporting final

Définir le format et les critères de rapport final.

## Contenu attendu

### Résumé exécutif

* niveau de risque global ;
* vulnérabilités majeures ;
* impact métier.

### Partie technique

Pour chaque vulnérabilité :

* description ;
* reproduction ;
* preuve ;
* criticité ;
* CWE ;
* OWASP Top 10 ;
* remédiation.

### Mapping ISO 27002

Associer :

* vulnérabilité ;
* domaine sécurité ;
* contrôle concerné.

| Outil    | Usage          |
| -------- | -------------- |
| Markdown | Report writing |
| Obsidian | Documentation  |
| Dradis   | Collaboration  |

---

## 14. Conclusion

Le WSTG permet d’obtenir une méthodologie complète et structurée pour tester OWASP Juice Shop.

L’approche couvre :

* la découverte ;
* l’authentification ;
* les contrôles d’accès ;
* les injections ;
* les failles métier ;
* les mécanismes client-side.

Cette démarche permet de produire un audit applicatif proche des pratiques professionnelles de pentest web.
