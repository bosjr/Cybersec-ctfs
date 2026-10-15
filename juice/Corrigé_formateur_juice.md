# Corrigé formateur — Pentest Web avec OWASP Juice Shop v19.1.1

**Niveau :** débutant
**Durée :** 3 h 30 environ
**Cible :** OWASP Juice Shop v19.1.1
**URL du laboratoire :** `http://127.0.0.1:42000`

---

## 1. Objectifs du corrigé

L'objectif n'est pas uniquement de faire résoudre les challenges Juice Shop.

L'étudiant doit comprendre la démarche :

```text
Reconnaissance
      ↓
Observation
      ↓
Hypothèse
      ↓
Test
      ↓
Exploitation
      ↓
Impact
      ↓
Remédiation
```

Le formateur doit donc éviter de donner immédiatement le payload ou l'URL.

Utiliser les indices progressivement.

---

# 2. Préparation

## démarrage

```bash
juice-shop-start
```

## Vérification

```bash
ss -lntp | grep 42000
```

Puis :

```bash
curl -I http://127.0.0.1:42000
```

Réponse attendue :

```text
HTTP/1.1 200 OK
```

Le détail des headers peut varier selon la configuration.

---

# 3. Reconnaissance Nmap

Commande :

```bash
nmap -sV -p 42000 127.0.0.1
```

### Réponse attendue

Le port `42000` doit être identifié comme ouvert.

Les informations exactes du service peuvent varier selon la manière dont Juice Shop est installé.

### Question 4

`-sV` demande à Nmap de tenter d'identifier la version du service découvert.

### Point pédagogique

Faire comprendre :

> Un pentest commence par réduire l'incertitude sur la cible.

On ne commence pas par envoyer immédiatement des payloads.

---

# 4. Reconnaissance applicative

Les étudiants doivent identifier plusieurs fonctionnalités :

* authentification ;
* inscription ;
* recherche ;
* produits ;
* panier ;
* profil ;
* avis/commentaires ;
* Score Board ;
* etc.

Il n'est pas nécessaire qu'ils trouvent exactement les mêmes cinq fonctionnalités.

### Question 7

Réponses pertinentes :

* login → authentification ;
* panier → contrôle d'accès ;
* recherche → injection/XSS ;
* avis → injection/XSS ;
* inscription → validation des entrées ;
* profil → données personnelles ;
* administration → privilèges.

### Point pédagogique

Faire émerger la notion de :

> **surface d'attaque**

Une fonctionnalité qui accepte une entrée utilisateur constitue potentiellement une surface d'attaque.

---

# 5. Score Board

Challenge :

```text
Score Board
```

Clé :

```text
scoreBoardChallenge
```

Difficulté :

```text
1
```

### Réponse

L'objectif est simplement de découvrir le mécanisme de Score Board.

### Point pédagogique

Le Score Board constitue une information intéressante car il permet notamment d'identifier :

* les challenges présents ;
* les catégories de vulnérabilités ;
* leur difficulté ;
* les fonctionnalités à examiner.

Dans un véritable pentest, un attaquant ne disposerait évidemment pas d'un tel tableau explicitement présenté.
inspecteur
[http://127.0.0.1:42000/#/score-board](http://127.0.0.1:42000/#/score-board)

sinon console

javascript:location.hash='#/score-board'

---

# 6. Burp Suite

L'étudiant doit intercepter une requête générée par une action simple.

Par exemple une recherche.

La structure peut ressembler à :

```http
GET /rest/products/search?q=apple HTTP/1.1
Host: 127.0.0.1:42000
```

La structure exacte peut varier.

### Réponses attendues

**Méthode :**

```text
GET
```

**Endpoint :**

```text
/rest/products/search
```

**Paramètre :**

```text
q
```

### Point pédagogique

Faire identifier :

```text
HTTP
 ↓
Méthode
 ↓
URL
 ↓
Paramètres
 ↓
Réponse
```

Puis expliquer que Burp repeaer (banana) permet au pentester de modifier les données avant qu'elles arrivent au serveur.

---

# 7. DOM XSS

Challenge :

```text
DOM XSS
```

Clé :

```text
localXssChallenge
```

Difficulté :

```text
1
```

## Objectif pédagogique

Faire comprendre la différence entre :

```text
XSS côté serveur
```

et :

```text
XSS manipulée directement dans le DOM
```

---

## Indices progressifs

### Indice 1

> Cherchez une fonctionnalité qui récupère une donnée contrôlée par l'utilisateur.

### Indice 2

> Observez l'URL après avoir effectué une recherche.

### Indice 3

> Regardez comment JavaScript récupère les paramètres de l'URL et les utilise.

---

## Test

Dans le contexte approprié, utiliser :

```html
<script>alert(1)</script>
<h1>XSS</h1>
<iframe src="javascript:alert(`xss`)">
<iframe src%3D"javascript:alert(`xss`)">
```

Si le contexte HTML ne permet pas l'exécution directe, adapter le test au contexte observé.

### Résultat attendu

Une boîte de dialogue JavaScript apparaît.

Le challenge doit être validé par Juice Shop.

### Explication

Le problème vient du traitement côté navigateur d'une donnée contrôlée par l'utilisateur.

Schéma :

```text
Entrée utilisateur
       ↓
JavaScript
       ↓
DOM
       ↓
Interprétation
       ↓
XSS
```

### Remédiation

* éviter les sinks dangereux ;
* préférer des API DOM sûres ;
* encoder les données selon le contexte ;
* mettre en place une CSP appropriée.

Voir document Remédiation_DOMXSS.md

---

## 8. Login Admin — SQL Injection

Challenge :

```text
Login Admin
```

Clé :

```text
loginAdminChallenge
```

Difficulté :

```text
2
```

---

## Méthode attendue

L'étudiant intercepte la requête de connexion avec BurpSuite

Il identifie notamment :

```text
email
password
```

Le test initial :

```text
'
```

permet de rechercher un comportement anormal.

Puis une condition SQL toujours vraie peut être testée.

Payload utilisé dans le TP :

```text
' OR 1=1-- via reoeater ou champ email, page de login
```

### Résultat

L'authentification est contournée.

L'étudiant obtient un compte administrateur.

---

## 9. Explication SQL

Le principe à faire comprendre est conceptuel.

Une application vulnérable pourrait construire quelque chose ressemblant à :

```text
SELECT ...
FROM Users
WHERE email = '<entrée utilisateur>'
AND password = '<mot de passe>'
```

Une entrée malveillante peut modifier la logique de la condition.

L'idée essentielle :

```text
Donnée
   ↓
Concaténation
   ↓
Requête SQL
   ↓
Interprétation par le SGBD
```

### Mauvaise pratique

Construire dynamiquement une requête SQL avec des données non maîtrisées.

### Remédiation

Utiliser :

* requêtes préparées ;
* paramètres liés ;
* validation des entrées ;
* compte SQL avec privilèges minimaux.

---

## 10. Analyse de l'impact SQLi

Réponses attendues :

* accès à un compte : oui ;
* accès administrateur : oui, dans ce challenge ;
* accès potentiel à des données : oui ;
* modification potentielle : dépend des privilèges et fonctionnalités ;
* compromission de l'application : impact potentiellement important.

### Point pédagogique important

Faire distinguer :

```text
Vulnérabilité
SQL Injection

       ↓

Exploitation
Contournement du login

       ↓

Résultat
Compte administrateur

       ↓

Impact
Accès à des fonctionnalités privilégiées
```

---

## 11. View Basket

Challenge :

```text
View Basket
```

Clé :

```text
basketAccessChallenge
```

Difficulté :

```text
2
```

---

## Objectif

Démontrer un défaut de contrôle d'accès permettant de consulter le panier d'un autre utilisateur.

### Méthode

L'étudiant :

1. crée/connecte un compte ;
2. commande ;
3. active proxy et intercepte la requête consulte son panier ;
4. identifie la valeur permettant de déterminer le panier ;
5. envoie la requête dans Repeater ;
6. modifie l'identifiant (1 par exemple) ;
7. observe la réponse.

### Point pédagogique

Le serveur ne doit pas simplement vérifier :

```text
"l'utilisateur est-il connecté ?"
```

Il doit également vérifier :

```text
"cet utilisateur a-t-il le droit d'accéder à CETTE ressource ?"
```

---

## 12. Broken Access Control (View Basket)

Schéma à faire retenir :

```text
Authentification
      ≠
Autorisation
```

Un utilisateur peut être parfaitement authentifié tout en étant **non autorisé** à accéder à une ressource.

### Exemple

```text
Utilisateur A
     ↓
requête pour ressource B
     ↓
serveur
     ↓
Vérification de l'autorisation
     ↓
REFUS
```

Le contrôle doit être effectué **côté serveur**.

---

## 13. Admin Section

Challenge :

```text
Admin Section
```

Clé :

```text
adminSectionChallenge
```

Difficulté :

```text
2
```

## Méthode

L'étudiant doit rechercher une route liée à l'administration.

```sh
gobuster dir -u http://127.0.0.1:42000 -w /usr/share/wordlists/dirb/common.txt

gobuster dir -u http://127.0.0.1:42000 -w /usr/share/wordlists/dirb/common.txt --exclude-length 75055
```

sinon F12, Débogueur, CTRL+Shift+F admin ou administration

Un élément important à découvrir est :

```text
/administration
```

### Test

Tester l'accès avec un compte utilisateur ne disposant pas des privilèges administrateur.

### Point pédagogique

La présence d'une route protégée côté interface ne suffit pas.

Il faut vérifier :

```text
UI
 ↓
API
 ↓
Serveur
 ↓
Contrôle d'autorisation
```

Masquer un bouton n'est pas un mécanisme de sécurité.

---

## 14. Exposed credentials

Challenge :

```text
Exposed credentials
```

Clé :

```text
exposedCredentialsChallenge
```

Difficulté :

```text
2
```

## Méthode

Utiliser :

```text
F12 → Sources
```

et :

```text
F12 → Network
```

Chercher dans les ressources chargées des termes tels que :

```text
password
username
credential
```

résultat : Username="<testing@juice-sh.op>";testingPassword="IamUsedForTesting"

### Objectif pédagogique

Faire comprendre qu'une information envoyée au navigateur doit être considérée comme potentiellement accessible à l'utilisateur.

### Principe

```text
Serveur
   ↓
JavaScript / donnée sensible
   ↓
Navigateur
   ↓
Utilisateur
```

Si un secret est réellement nécessaire pour la sécurité côté serveur, il ne doit pas être exposé au client.

---

## 15. Reflected XSS

Challenge :

```text
Reflected XSS
```

Clé :

```text
reflectedXssChallenge
```

Difficulté :

```text
2
```

## Objectif

Comparer avec la DOM XSS.

### Schéma

**Reflected XSS :**

```text
Utilisateur
     ↓
Requête
     ↓
Serveur
     ↓
Réponse contenant la donnée
     ↓
Navigateur
```

**DOM XSS :**

```text
Utilisateur
     ↓
Navigateur
     ↓
JavaScript
     ↓
DOM
```

Champ recherche : <img src=x onerror=alert(1)> ou <iframe src="javascript:alert(`xss`)">
<http://127.0.0.1:42000/#/search?q=%3Cimg%20src%3Dx%20onerror%3Dalert(1)%3E>

### Point pédagogique

La différence porte notamment sur l'endroit où la donnée est réinjectée/interprétée.

| Challenge         | Champ     | Type                                               |
| ----------------- | --------- | -------------------------------------------------- |
| **DOM XSS**       | Recherche | XSS exécutée côté navigateur via le DOM            |
| **Reflected XSS** | Recherche | Entrée reflétée par l'application puis interprétée |

DOM XSS : la valeur saisie est manipulée côté navigateur par JavaScript et injectée dans le DOM.
Reflected XSS : la valeur contrôlée par l'utilisateur est renvoyée par l'application dans une réponse, puis interprétée comme du HTML/JavaScript.

---

## 16. Password Strength

Challenge :

```text
Password Strength
```

Clé :

```text
weakPasswordChallenge
```

Difficulté :

```text
2
```

## Objectif

Observer les règles de création de mot de passe.

### Réponse attendue

Les étudiants doivent identifier les contraintes effectivement appliquées par leur instance.

Ne pas imposer une liste de règles dans le corrigé si elle n'a pas été observée.

### Point pédagogique

Un mot de passe faible augmente la faisabilité de :

* dictionnaire ;
* brute force ;
* credential stuffing ;
* réutilisation de mots de passe compromis.

### Remédiation

* longueur suffisante ;
* blocage des mots de passe compromis ;
* MFA lorsque pertinent ;
* limitation des tentatives ;
* surveillance des authentifications anormales.

<admin@juice-sh.op> (canistel)
0 st4rs f0r 7h3 h0rr1bl3 s3cur17y (carrot)
Le texte se décode en leetspeak :

0  → O
4  → A
7  → T
3  → E

ce qui donne approximativement :

O stars for the horrible security

admin
password
123456
admin123 *
password123

---

## 17. Synthèse des vulnérabilités

Tableau attendu :

| ID      | Challenge           | Catégorie               | Difficulté | Impact                                                    |
| ------- | ------------------- | ----------------------- | ---------: | --------------------------------------------------------- |
| VULN-01 | DOM XSS             | XSS                     |          1 | Exécution de JavaScript dans le contexte de l'application |
| VULN-02 | Login Admin         | Injection               |          2 | Contournement de l'authentification / accès admin         |
| VULN-03 | View Basket         | Broken Access Control   |          2 | Accès à une ressource d'un autre utilisateur              |
| VULN-04 | Admin Section       | Broken Access Control   |          2 | Accès potentiel à une fonctionnalité privilégiée          |
| VULN-05 | Exposed credentials | Sensitive Data Exposure |          2 | Divulgation d'informations sensibles                      |
| VULN-06 | Reflected XSS       | XSS                     |          2 | Exécution de contenu contrôlé par l'attaquant             |
| VULN-07 | Password Strength   | Broken Authentication   |          2 | Facilitation des attaques sur les comptes                 |

---

## 18. Classement des risques

Il n'existe pas nécessairement un classement unique.

Une proposition pédagogique :

### 1 — Login Admin

Parce que l'exploitation permet directement d'obtenir un compte administrateur.

### 2 — Broken Access Control

Parce qu'un défaut de contrôle d'accès peut permettre d'accéder à des données ou fonctions auxquelles l'utilisateur ne devrait pas avoir accès.

### 3 — Exposed Credentials

Selon la nature des données exposées, l'impact peut devenir important.

### 4 — XSS

L'impact dépend du contexte et des privilèges de la victime.

### 5 — Password Strength

Risque réel mais généralement moins immédiat que le contournement d'authentification démontré.

### Point pédagogique

> **La difficulté du challenge n'est pas la gravité de la vulnérabilité.**

Un challenge difficulté 1 peut correspondre à une vulnérabilité très importante.

---

## 19. Remédiations attendues

| Vulnérabilité         | Remédiation                                     |
| --------------------- | ----------------------------------------------- |
| SQL Injection         | Requêtes préparées, paramètres liés, validation |
| DOM XSS               | API DOM sûres, encodage, CSP                    |
| Reflected XSS         | Encodage des sorties, validation, CSP           |
| Broken Access Control | Contrôle d'autorisation côté serveur            |
| Exposed credentials   | Ne jamais exposer de secrets au client          |
| Password Strength     | Politique adaptée, mots de passe compromis, MFA |
| Admin Section         | Vérification serveur des privilèges             |

---

## 20. Bilan PTES

Faire associer les activités :

| Phase            | Activités                                               |
| ---------------- | ------------------------------------------------------- |
| Reconnaissance   | Nmap, curl, exploration de l'application                |
| Analyse          | Burp, observation des requêtes, recherche de paramètres |
| Exploitation     | SQLi, XSS, manipulation d'identifiants                  |
| Analyse d'impact | compte admin, données accessibles, ressources protégées |
| Reporting        | preuves, description, impact, gravité                   |
| Remédiation      | mesures correctives                                     |

---

## 21. Question fondamentale : vulnérabilité / exploit / impact

### Réponse attendue

**Vulnérabilité**

> Faiblesse de sécurité présente dans le système.

**Exploit**

> Technique ou moyen utilisé pour tirer parti de cette faiblesse.

**Impact**

> Conséquence de l'exploitation sur le système, les données ou les utilisateurs.

### Exemple avec Juice Shop

```text
SQL Injection
      ↓
Vulnérabilité

Payload SQL
      ↓
Exploitation

Accès administrateur
      ↓
Impact
```

---

## 22. Pourquoi rédiger un rapport ?

Réponse attendue :

Le rapport permet notamment de :

* conserver une preuve ;
* expliquer le risque ;
* permettre la reproduction ;
* prioriser les corrections ;
* transmettre les résultats aux équipes techniques ;
* suivre la remédiation ;
* fournir une trace de l'intervention.

Le pentest ne se résume donc pas à :

```text
"J'ai réussi à hacker l'application."
```

mais à :

```text
"Voici la faiblesse,
voici comment elle est exploitable,
voici son impact,
voici comment la corriger."
```

---

## 23. Challenge libre

Pour la dernière partie, laisser les étudiants choisir un challenge de difficulté 3.

Quelques challenges intéressants présents dans la v19.1.1 :

```text
Admin Registration
CAPTCHA Bypass
Forged Feedback
Forged Review
Login Jim
Reset Jim's Password
CSRF
NoSQL Manipulation
XXE Data Access
```

Pour un premier cours, je recommande plutôt :

```text
Admin Registration
       ou
Forged Feedback
       ou
Login Jim
```

Les challenges plus complexes comme :

```text
SSRF
SSTi
XXE
NoSQL Exfiltration
Arbitrary File Write
Successful RCE DoS
```

peuvent être conservés pour une séance avancée.

---

## 24. Points de vigilance formateur

## Ne pas faire apprendre les payloads par cœur

L'objectif n'est pas :

```text
SQLi = ' OR 1=1--
```

mais :

```text
Je vois une entrée utilisateur
        ↓
Je me demande comment elle est traitée
        ↓
Je teste une entrée anormale
        ↓
J'observe le résultat
        ↓
Je formule une hypothèse
        ↓
Je confirme
```

---

## Faire verbaliser les étudiants

Après chaque exploitation, poser systématiquement quatre questions :

### 1. Qu'avez-vous observé ?

### 2. Quelle hypothèse avez-vous formulée ?

### 3. Comment avez-vous vérifié cette hypothèse ?

### 4. Quel est l'impact ?

Cette méthode évite l'approche :

> « J'ai trouvé le payload sur Internet et je l'ai copié. »

---

## 25. Débrief final

Faire terminer le TP par ce schéma :

```text
             PENTEST
                │
       ┌────────┴────────┐
       │                 │
 Reconnaissance      Exploitation
       │                 │
       └────────┬────────┘
                ↓
             Impact
                ↓
            Risque
                ↓
          Remédiation
                ↓
             Rapport
```

### Message à faire retenir

> **Un pentest n'est pas une collection de commandes ou de payloads. C'est une démarche d'investigation permettant d'identifier, démontrer et caractériser un risque de sécurité.**

Pour le cours, je recommande de **ne pas remettre ce corrigé aux étudiants** : la fiche étudiant garde les questions et les indices, tandis que ce document sert de guide d'animation et de correction.

Oui. Dans **Juice Shop v19.1.1**, il y a plusieurs fonctionnalités permettant de travailler les XSS. Pour un ED débutant, je les classerais par difficulté plutôt que de faire tester tous les champs au hasard.

### Champs/fonctionnalités intéressants

| Fonctionnalité            | Challenge                      | Type            | Difficulté |
| ------------------------- | ------------------------------ | --------------- | ---------: |
| Recherche                 | **DOM XSS**                    | DOM XSS         |          1 |
| Recherche / paramètre URL | **Reflected XSS**              | Reflected XSS   |          2 |
| Avis utilisateur          | **Forged Feedback** / autres   | Selon contexte  |         3+ |
| Commentaires / feedback   | **Server-side XSS Protection** | XSS persistante |          4 |
| Nom d'utilisateur         | **Client-side XSS Protection** | XSS persistante |          3 |
| En-têtes HTTP             | **HTTP-Header XSS**            | XSS             |          4 |
| CSP                       | **CSP Bypass**                 | XSS             |          4 |
| Vidéo                     | **Video XSS**                  | XSS             |          6 |
| API                       | **API-only XSS**               | XSS             |          3 |

Dans ta liste v19.1.1, on retrouve effectivement :

```text
DOM XSS                         difficulté 1
Bonus Payload                   difficulté 1
Reflected XSS                   difficulté 2
Client-side XSS Protection      difficulté 3
API-only XSS                    difficulté 3
HTTP-Header XSS                 difficulté 4
Server-side XSS Protection      difficulté 4
CSP Bypass                      difficulté 4
Video XSS                       difficulté 6
```

### Pour ton ED, je privilégierais

### 1. DOM XSS

Pour apprendre à identifier :

```text
source → JavaScript → sink → DOM
```

### 2. Reflected XSS

Pour montrer :

```text
requête HTTP
    ↓
serveur
    ↓
réponse
    ↓
navigateur
```

### 3. Client-side XSS Protection

Très intéressant pédagogiquement ensuite : l'étudiant découvre qu'une protection côté client peut elle-même être contournée.

#### 4. Server-side XSS Protection

À garder pour une séance suivante : cela permet de discuter des différences entre sanitization côté serveur et côté client.

### Et surtout pour les étudiants

Je ne leur donnerais pas une liste de champs à tester.

Je mettrais plutôt une consigne du type :

> **Identifiez au moins trois fonctionnalités de Juice Shop qui acceptent une donnée contrôlée par l'utilisateur. Pour chacune, déterminez où cette donnée apparaît dans le DOM ou dans la réponse HTTP avant de tester une charge XSS.**

Cela transforme l'exercice en véritable **recherche de surface d'attaque**, plutôt qu'en simple chasse aux champs vulnérables.

Pour ton ED actuel, **DOM XSS → Reflected XSS → Client-side XSS Protection** constitue une très bonne progression.

Bonus Payload

<iframe width="100%" height="166" scrolling="no" frameborder="no" allow="autoplay" src="https://w.soundcloud.com/player/?url=https%3A//api.soundcloud.com/tracks/771984076&color=%23ff5500&auto_play=true&hide_related=false&show_comments=true&show_user=true&show_reposts=false&show_teaser=true"></iframe>
