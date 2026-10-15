# Exercice dirigé — Pentest Web avec OWASP Juice Shop

**Niveau :** débutant
**Durée indicative :** 3 h 30
**Environnement :** Kali Linux
**Cible :** OWASP Juice Shop v19.1.1
**Méthodologie :** PTES simplifié

---

## 1. Contexte

Vous êtes membre d'une équipe de sécurité chargée d'effectuer un test d'intrusion sur une application web avant sa mise en production.

L'application **OWASP Juice Shop** est volontairement vulnérable et constitue votre environnement de laboratoire.

Votre objectif est de suivre une démarche de pentest structurée plutôt que de rechercher directement des solutions.

Vous devrez :

* identifier la surface d'attaque ;
* observer les échanges HTTP ;
* utiliser Burp Suite ;
* formuler des hypothèses ;
* tester ces hypothèses ;
* exploiter certaines vulnérabilités ;
* évaluer leur impact ;
* proposer des mesures de remédiation.

> **Périmètre autorisé :** uniquement l'application Juice Shop fournie dans le laboratoire.

---
Trouvez le **Score Board** — Découverte du Score Board.

## 2. Objectifs pédagogiques

À la fin de l'exercice, vous devez être capable de :

Vous devez obtenir un accès administrateur sans connaître le mot de passe du compte — SQL Injection.

* effectuer une reconnaissance élémentaire ;
* identifier des fonctionnalités intéressantes d'une application web ;
* intercepter une requête HTTP avec Burp Suite ;
* modifier une requête ;
Expliquez avec vos propres mots pourquoi une entrée utilisateur peut modifier le comportement d'une requête SQL — SQL Injection.
* comprendre le principe d'une XSS ;
* identifier un problème de contrôle d'accès ;
* analyser l'impact d'une vulnérabilité ;
* proposer une remédiation.

## 3. Méthodologie

Nous utiliserons une version simplifiée de la méthodologie PTES :
Reconnaissance
      ↓
Identification de la surface d'attaque
      ↓
Exploitation contrôlée
      ↓
Analyse de l'impact
      ↓
Remédiation

```

À chaque étape, pensez à distinguer :

---

## 4. Préparation

## 4.1 Vérifier Juice Shop

L'application est accessible à l'adresse :

```text
http://127.0.0.1:42000
```

Ouvrez cette adresse dans Firefox.

### Question 1

L'application est-elle accessible ?

```text
Réponse :
........................................................................
........................................................................
```

---

## 4.2 Vérifier le service

Dans un terminal :

```bash
ss -lntp | grep 42000
```

Puis :

```bash
curl -I http://127.0.0.1:42000
```

### Question 2

Relevez les informations suivantes :

| Élément                            | Résultat |
| Adresse IP                         |          |
| Port                               |          |
| Protocole                          |          |
| Code HTTP                          |          |
| Serveur / technologie identifiable |          |

---

## 5. Étape 1 — Reconnaissance réseau

Cette étape correspond à la phase **Intelligence Gathering**.

Lancez :

```bash
nmap -sV -p 42000 127.0.0.1

### Question 3

Complétez :

| Élément | Résultat |
| ------- | -------- |
| Port    |          |
| État    |          |
| Service |          |
| Version |          |

### Question 4

À quoi sert l'option `-sV` de Nmap ?

```text
........................................................................
........................................................................
```

### Question 5

Pourquoi un pentester commence-t-il généralement par la reconnaissance avant de tenter une exploitation ?

```text
........................................................................
........................................................................
```

---

## 6. Étape 2 — Reconnaissance applicative

Ouvrez Juice Shop et explorez l'application.

Ne cherchez pas encore à exploiter une vulnérabilité.

Identifiez les fonctionnalités disponibles.

### Question 6

Notez au moins **cinq fonctionnalités** intéressantes :

```text
1. ....................................................................
2. ....................................................................
3. ....................................................................
4. ....................................................................
5. ....................................................................
```

### Question 7

Parmi ces fonctionnalités, lesquelles pourraient constituer une surface d'attaque intéressante ?

Expliquez pourquoi.

```text
........................................................................
........................................................................
........................................................................
```

---

Juice Shop possède un mécanisme permettant d'afficher les challenges disponibles.

### Mission

Trouvez le **Score Board**.

Vous pouvez utiliser :

* l'interface ;
* les outils développeur du navigateur ;
* les ressources JavaScript ;
* Burp Suite.

### Question 8

Comment avez-vous découvert le Score Board ?

```text
........................................................................
........................................................................
```

### Question 9

Pourquoi l'existence d'une telle fonctionnalité peut-elle constituer une information intéressante pour un attaquant ?

```text
........................................................................
........................................................................
```

---

## 8. Étape 4 — Prise en main de Burp Suite

Lancez :

```bash
burpsuite
```

Configurez Firefox pour utiliser :

```text
Proxy : 127.0.0.1
Port  : 8080
```

Dans Burp :

```text
Proxy → Intercept
```

Effectuez ensuite une action simple dans Juice Shop, par exemple une recherche.

---

## Observation d'une requête

Repérez une requête HTTP correspondant à cette action.

### Question 10

Complétez :

```text
Méthode HTTP :
........................................................................

URL :
........................................................................

Paramètres :
........................................................................

Code HTTP :
........................................................................
```

### Question 11

Quelle partie de la requête est contrôlée directement ou indirectement par l'utilisateur ?

```text
........................................................................
```

---

## 9. Étape 5 — DOM XSS

Challenge :

> **DOM XSS**

### Difficulté : 1

Nous allons commencer par une vulnérabilité côté client.

### Mission

Trouvez dans Juice Shop une fonctionnalité permettant d'injecter une donnée contrôlée par l'utilisateur dans la page.

Utilisez notamment :

```text
F12 → Network
```

et :

```text
F12 → Sources
```

### Indice 1

Cherchez une fonctionnalité utilisant un paramètre fourni par l'utilisateur.

### Question 12

Quel paramètre ou quelle donnée avez-vous identifié ?

```text
........................................................................
```

---

## Test

Testez dans le contexte approprié :

```html
<script>alert(1)</script>

### Question 13

Que constatez-vous ?

```text
........................................................................
........................................................................
```

### Question 14

Quel est le rôle de `alert(1)` dans ce test ?

```text
........................................................................
```

---

## Compréhension

Complétez le schéma :

```text
Entrée utilisateur
        ↓
      ______
        ↓
       DOM
        ↓
   ______________
```

### Question 15

Pourquoi cette vulnérabilité est-elle appelée **DOM XSS** ?

```text
........................................................................
........................................................................
```

---

## 10. Étape 6 — SQL Injection : Login Admin

Challenge :

> **Login Admin**

**Catégorie :** Injection
**Difficulté : 2**

## Objectif

Vous devez obtenir un accès administrateur sans connaître le mot de passe du compte.

---

## Étape 1 — Observer

Ouvrez la page de connexion.

Entrez volontairement de faux identifiants.

Interceptez la requête avec Burp Suite.

### Question 16

Quelle méthode HTTP est utilisée ?

```text
........................................................................
```

### Question 17

Quels paramètres sont transmis au serveur ?

```text
........................................................................
........................................................................
```

---

## Étape 2 — Formuler une hypothèse

Un pentester doit maintenant formuler une hypothèse.

> **Hypothèse :** une donnée saisie dans le formulaire pourrait être interprétée comme une partie d'une requête SQL.

### Question 18

Quel champ vous paraît le plus intéressant à tester ?

Pourquoi ?

```text
........................................................................
........................................................................
```

---

## Étape 3 — Test

Envoyez la requête dans **Repeater**.

Testez une entrée SQL permettant de vérifier votre hypothèse.

Vous pouvez commencer par :

```text
'
```

Observez la réponse.

### Question 19

Qu'avez-vous constaté ?

```text
........................................................................
........................................................................
```

---

## Étape 4 — Exploitation

À partir de votre observation, recherchez une manière de contourner l'authentification.

### Indice 1

Pensez à une condition SQL qui serait **toujours vraie**.

### Indice 2

Testez :

```text
' OR 1=1--
```

### Question 20

Quel résultat obtenez-vous ?

```text
........................................................................
........................................................................
```

### Question 21

Quel niveau de privilège avez-vous obtenu ?

```text
........................................................................
```

---

## 11. Analyse de la SQL Injection

### Question 22

Expliquez avec vos propres mots pourquoi une entrée utilisateur peut modifier le comportement d'une requête SQL.

```text
........................................................................
........................................................................
........................................................................
```

### Question 23

Complétez :

```text
Entrée utilisateur
        ↓
      ______
        ↓
Requête SQL
        ↓
      ______
        ↓
Authentification
```

### Question 24

Quel est l'impact potentiel d'une SQL Injection permettant de contourner l'authentification ?

Cochez les réponses pertinentes :

* [ ] Accès à un compte
* [ ] Accès administrateur
* [ ] Lecture de données
* [ ] Modification de données
* [ ] Compromission potentielle de l'application

Justifiez votre réponse.

---

## 12. Étape 7 — View Basket

Challenge :

> **View Basket**

**Catégorie :** Broken Access Control
**Difficulté : 2**

Cette fois, nous allons nous intéresser au **contrôle d'accès**.

## Objectif

Déterminer si un utilisateur peut accéder à une ressource appartenant à un autre utilisateur.

---

## Étape 1 — Observer

Connectez-vous avec un compte utilisateur.

Accédez à votre panier.

Dans Burp, recherchez la requête correspondant à l'affichage du panier.

### Question 25

Complétez :

```text
Méthode :
........................................................................

Endpoint :
........................................................................

Identifiant éventuel :
........................................................................
```

---

## Étape 2 — Analyse

### Question 26

Pourquoi un identifiant présent dans la requête pourrait-il être intéressant pour un pentester ?

```text
........................................................................
........................................................................
```

### Indice 1

Le serveur doit déterminer quel panier vous souhaitez consulter.

### Indice 2

Cherchez une valeur numérique.

### Étape 3 — Test

Envoyez la requête dans Repeater.

Modifiez uniquement l'identifiant.

### Question 27

Que constatez-vous ?

```text
........................................................................
........................................................................
```

### Question 28

Si vous pouvez consulter le panier d'un autre utilisateur, quelle vulnérabilité avez-vous mise en évidence ?

```text
........................................................................
```

---

## 13. Étape 8 — Admin Section

Challenge :

> **Admin Section**

**Catégorie :** Broken Access Control
**Difficulté : 2**

## Mission

Déterminez si un utilisateur non administrateur peut accéder à une fonctionnalité réservée à l'administration.

### Étape 1

Connectez-vous avec un compte utilisateur normal.

### Étape 2

Explorez l'application et observez les requêtes HTTP.

Utilisez également les outils développeur.

### Indice 1

Cherchez des termes associés à :

```text
admin
administration
```

### Question 29

Quelle route ou ressource avez-vous identifiée ?

```text
........................................................................
```

### Question 30

Un utilisateur normal peut-il y accéder ?

```text
........................................................................
```

### Question 31

Quel contrôle de sécurité devrait être réalisé par le serveur ?

```text
Utilisateur
     ↓
Requête vers une ressource protégée
     ↓
_______________________________
     ↓
Accès / Refus
```

---

## 14. Étape 9 — Exposed Credentials

Challenge :

> **Exposed credentials**

**Catégorie :** Sensitive Data Exposure
**Difficulté : 2**

## Mission

Recherchez des informations d'authentification exposées dans l'application.

Utilisez les outils développeur :

```text
F12
```

Explorez notamment :

```text
Sources
Network
```

### Indice 1

Les applications web modernes téléchargent souvent de nombreux fichiers JavaScript.

### Indice 2

Recherchez des chaînes contenant :

```text
password
```

puis :

```text
username
```

### Question 32

Avez-vous trouvé des informations potentiellement sensibles ?

```text
Oui / Non
```

Si oui :

```text
Type de donnée :
........................................................................

Emplacement :
........................................................................

Impact potentiel :
........................................................................
```

> Ne recopiez pas de véritables informations sensibles dans votre compte rendu si elles ne sont pas nécessaires à la démonstration.

---

## 15. Étape 10 — Reflected XSS

Challenge :

> **Reflected XSS**

**Catégorie :** XSS
**Difficulté : 2**

Nous avons précédemment étudié la DOM XSS.

L'objectif est maintenant de comprendre une différence importante.

### Question 33

Complétez les deux schémas.

**DOM XSS**

```text
Utilisateur
     ↓
Navigateur
     ↓
JavaScript
     ↓
__________
```

**Reflected XSS**

```text
Utilisateur
     ↓
Requête HTTP
     ↓
__________
     ↓
Réponse HTTP
     ↓
Navigateur
```

---

## Mission

Identifiez la fonctionnalité concernée par la Reflected XSS.

Observez les paramètres avec Burp Suite.

Testez une charge XSS adaptée au contexte.

### Question 34

Quel comportement observez-vous ?

```text
........................................................................
........................................................................
```

### Question 35

Quelle différence principale avez-vous constatée avec la DOM XSS ?

```text
........................................................................
........................................................................
```

---

## 16. Étape 11 — Password Strength

Challenge :

> **Password Strength**

**Catégorie :** Broken Authentication
**Difficulté : 2**

## Mission

Étudiez la politique de mot de passe appliquée lors de la création d'un compte.

### Question 36

Quelles contraintes avez-vous identifiées ?

| Critère           | Contraint ? |
| ----------------- | ----------- |
| Longueur minimale |             |
| Majuscule         |             |
| Minuscule         |             |
| Chiffre           |             |
| Caractère spécial |             |

### Question 37

Pourquoi un mot de passe faible facilite-t-il les attaques automatisées ?

```text
........................................................................
........................................................................
```

---

## 17. Synthèse des vulnérabilités

Complétez le tableau.

| ID      | Challenge           | Catégorie | Difficulté | Impact |
| ------- | ------------------- | --------- | ---------: | ------ |
| VULN-01 | DOM XSS             |           |          1 |        |
| VULN-02 | Login Admin         |           |          2 |        |
| VULN-03 | View Basket         |           |          2 |        |
| VULN-04 | Admin Section       |           |          2 |        |
| VULN-05 | Exposed credentials |           |          2 |        |
| VULN-06 | Reflected XSS       |           |          2 |        |
| VULN-07 | Password Strength   |           |          2 |        |

---

## 18. Classement des risques

Classez les vulnérabilités découvertes de la plus critique à la moins critique.

```text
1. ....................................................................

2. ....................................................................

3. ....................................................................

4. ....................................................................

5. ....................................................................

6. ....................................................................

7. ....................................................................
```

### Question 38

Justifiez votre classement.

Prenez en compte :

* facilité d'exploitation ;
* privilèges obtenus ;
* données accessibles ;
* impact sur la confidentialité ;
* impact sur l'intégrité ;
* impact sur la disponibilité.

```text
........................................................................
........................................................................
........................................................................
```

---

## 19. Remédiation

Un pentest ne s'arrête pas à l'exploitation.

Pour chaque vulnérabilité, proposez au moins une mesure corrective.

| Vulnérabilité         | Remédiation |
| --------------------- | ----------- |
| SQL Injection         |             |
| DOM XSS               |             |
| Reflected XSS         |             |
| Broken Access Control |             |
| Exposed credentials   |             |
| Password Strength     |             |

---

## 20. Rapport final

Vous devez maintenant produire une synthèse professionnelle de votre intervention.

Pour chaque vulnérabilité, utilisez le modèle suivant.

## VULN-XX — Nom de la vulnérabilité

### Description

Décrivez le problème.

```text
........................................................................
........................................................................
```

### Méthode de découverte

Expliquez comment vous avez identifié la vulnérabilité.

```text
........................................................................
........................................................................
```

### Preuve de concept

Présentez les éléments permettant de reproduire le problème.

```text
........................................................................
........................................................................
```

### Impact

Expliquez ce qu'un attaquant pourrait obtenir.

```text
........................................................................
........................................................................
```

### Gravité

```text
Faible / Moyenne / Haute / Critique
```

Justification :

```text
........................................................................
```

### Remédiation

Expliquez comment corriger ou réduire le risque.

```text
........................................................................
........................................................................
```

---

## 21. Bilan PTES

Complétez le parcours réalisé pendant l'exercice :

```text
Définition du périmètre
          ↓
          ?
          ↓
Analyse des vulnérabilités
          ↓
          ?
          ↓
Analyse de l'impact
          ↓
          ?
          ↓
Remédiation
```

### Question 39

Associez vos activités aux différentes phases du pentest.

| Phase               | Activités réalisées |
| ------------------- | ------------------- |
| Reconnaissance      |                     |
| Analyse             |                     |
| Exploitation        |                     |
| Analyse de l'impact |                     |
| Reporting           |                     |

---

## 22. Questions de conclusion

### Question 40

Quelle est la différence entre :

**vulnérabilité**, **exploit**, et **impact** ?

```text
........................................................................
........................................................................
........................................................................
```

### Question 41

Pourquoi un pentester doit-il documenter ses résultats au lieu de simplement montrer qu'une attaque fonctionne ?

```text
........................................................................
........................................................................
```

### Question 42

Quelle vulnérabilité vous a semblé la plus facile à identifier ?

Pourquoi ?

```text
........................................................................
........................................................................
```

### Question 43

Quelle vulnérabilité vous a semblé la plus difficile ?

Pourquoi ?

```text
........................................................................
........................................................................
```

---

## 23. Travail supplémentaire — Challenge libre

Vous avez terminé les exercices guidés.

Il reste de nombreux challenges dans Juice Shop.

Choisissez **un challenge de difficulté 3** que nous n'avons pas traité.

Votre objectif est de travailler cette fois avec moins d'indices.

Documentez votre démarche :

```text
Challenge :
........................................................................

Catégorie :
........................................................................

Hypothèse :
........................................................................

Méthode de découverte :
........................................................................

Exploitation :
........................................................................

Impact :
........................................................................

Remédiation :
........................................................................
```

### Règle

Ne cherchez pas directement un write-up.

Votre objectif est de reproduire la démarche d'un pentester :

```text
Observer
   ↓
Comprendre
   ↓
Formuler une hypothèse
   ↓
Tester
   ↓
Analyser
   ↓
Documenter
```

---

## Fin de l'exercice

**Livrables :**

* réponses aux questions ;
* captures d'écran pertinentes ;
* tableau des vulnérabilités ;
* preuves de concept ;
* analyse des impacts ;
* recommandations de remédiation ;
* rapport final.

Cette version est volontairement **sans corrigé**. Les indices sont présents mais les réponses et les payloads ne sont pas systématiquement donnés, afin que l'étudiant fasse réellement la démarche de recherche.
