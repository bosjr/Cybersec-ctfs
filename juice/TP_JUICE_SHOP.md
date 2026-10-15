Parfait. Cette sortie permet maintenant de construire l'ED **exactement sur ta Juice Shop v19.1.1**. Et on voit aussi que **Login Admin est déjà validé** (`true`).

Pour un public débutant, je ne garderais pas mon scénario précédent tel quel. Je partirais sur des challenges **difficulté 1 et 2**, puis une montée progressive.

## ED proposé — Juice Shop v19.1.1

### Parcours étudiant

| Étape | Challenge           | Difficulté | Notion                  |
| ----- | ------------------- | ---------: | ----------------------- |
| 1     | Score Board         |          1 | Reconnaissance          |
| 2     | DOM XSS             |          1 | XSS côté client         |
| 3     | Bonus Payload       |          1 | XSS                     |
| 4     | Login Admin         |          2 | SQL Injection           |
| 5     | View Basket         |          2 | Broken Access Control   |
| 6     | Admin Section       |          2 | Contrôle d'accès        |
| 7     | Exposed credentials |          2 | Sensitive Data Exposure |
| 8     | Reflected XSS       |          2 | XSS                     |
| 9     | Password Strength   |          2 | Authentification        |
| 10    | CSRF                |          3 | Bonus                   |

Je supprimerais pour l'instant **les challenges niveau 4–6** : ils sont intéressants, mais ils cassent la progression d'un premier ED.

---

# ED — Pentest Web avec Juice Shop

## Mission

Vous êtes chargé d'effectuer un test d'intrusion sur une application web.

### Cible

```text
http://127.0.0.1:42000
```

### Contraintes

Vous êtes autorisé à tester **uniquement cette application**.

Vous devez travailler comme un pentester :

```text
Reconnaissance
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

---

# Étape 1 — Reconnaissance

### 1.1 Vérifier le service

```bash
nmap -sV -p 42000 127.0.0.1
```

**Question 1**

Complétez :

```text
IP :
Port :
État :
Service :
```

---

### 1.2 Identifier les technologies

```bash
curl -I http://127.0.0.1:42000
```

**Question 2**

Relevez trois informations présentes dans la réponse HTTP.

---

# Étape 2 — Score Board

Dans Juice Shop, recherchez la fonctionnalité :

> **Score Board**

### Question 3

Comment avez-vous découvert cette fonctionnalité ?

Plusieurs possibilités :

* interface ;
* code JavaScript ;
* URL ;
* documentation ;
* autre.

### Question 4

Pourquoi un **score board** exposé publiquement peut-il constituer une faiblesse de sécurité ?

---

### Objectif pédagogique

Faire comprendre que la première phase d'un pentest consiste à **observer avant d'attaquer**.

---

# Étape 3 — DOM XSS

Challenge :

> **DOM XSS — difficulté 1**

C'est notre premier véritable exercice d'exploitation.

### Indice 1

Une DOM XSS se produit côté **navigateur**.

### Indice 2

Cherchez une fonctionnalité dans laquelle votre saisie apparaît dans la page.

### Indice 3

Observez les paramètres de l'URL lorsque vous utilisez la recherche.

Utilisez les outils développeur :

```text
F12
→ Network
→ Sources
```

### Question 5

Quelle donnée contrôlée par l'utilisateur est injectée dans la page ?

---

### Test

Essayez :

```html
<script>alert(1)</script>
```

Si nécessaire, essayez une variante adaptée au contexte HTML rencontré.

### Question 6

Que démontre l'exécution de `alert(1)` ?

---

### À retenir

```text
Entrée utilisateur
       ↓
JavaScript côté client
       ↓
DOM
       ↓
Code interprété
       ↓
XSS
```

### Remédiation

L'application doit notamment :

* éviter l'injection directe de données non fiables dans le DOM ;
* utiliser des API sûres ;
* encoder correctement les données ;
* appliquer une CSP appropriée.

---

# Étape 4 — Login Admin

Celui-ci est déjà validé dans ton installation.

Challenge :

> **Login Admin — Injection — difficulté 2**

## Question 7

Quel est l'objectif du challenge ?

> Obtenir une session avec les privilèges administrateur sans connaître le mot de passe.

---

### Étape 1

Ouvrir :

```text
Account → Login
```

Intercepter la requête avec Burp Suite.

Identifier :

```text
POST ...
```

et les paramètres d'authentification.

### Question 8

Quels paramètres sont transmis au serveur ?

---

### Étape 2

Tester une entrée SQL dans le champ approprié.

Le test que tu as déjà validé est :

```text
' OR 1=1--
```

### Question 9

Que se passe-t-il ?

Dans ton cas :

```text
SQL Injection
       ↓
Authentification contournée
       ↓
Compte administrateur
```

### Question 10

Quelle est la gravité de cette vulnérabilité ?

Justifiez.

---

## Question importante

Pourquoi :

```text
' OR 1=1--
```

peut-il modifier la logique d'une requête SQL ?

Le but est que l'étudiant comprenne le mécanisme, et ne se contente pas de mémoriser le payload.

---

# Étape 5 — View Basket

Challenge :

> **View Basket — Broken Access Control — difficulté 2**

C'est ici que je remplacerais le scénario IDOR générique de mon premier ED par **le véritable challenge de ta version**.

### Situation

Vous êtes connecté avec votre compte.

Vous pouvez consulter votre panier.

### Question 11

Dans Burp, recherchez la requête permettant de consulter le panier.

Identifiez :

```text
Méthode :
Endpoint :
Identifiant éventuel :
```

---

### Indice 1

Le serveur doit savoir **quel panier** vous souhaitez consulter.

### Indice 2

Cherchez une valeur numérique dans l'URL ou dans la requête.

### Indice 3

Modifiez cette valeur.

---

### Question 12

Que se passe-t-il lorsque vous utilisez un autre identifiant ?

Si vous obtenez le panier d'un autre utilisateur :

```text
Utilisateur A
     ↓
modifie l'identifiant
     ↓
Panier utilisateur B
```

vous venez de démontrer un problème de **Broken Access Control**.

---

# Étape 6 — Admin Section

Challenge :

> **Admin Section — Broken Access Control — difficulté 2**

Vous avez obtenu un compte administrateur avec le challenge précédent.

Mais maintenant, nous allons raisonner différemment.

### Question 13

Un utilisateur normal peut-il accéder à la section d'administration ?

Essayez d'abord avec un compte non administrateur.

---

### Indice

Cherchez dans :

```text
Burp
Sources
URLs
JavaScript
```

une route qui semble liée à l'administration.

### Question 14

Quelle URL/route avez-vous découverte ?

---

### Question 15

Que devrait faire le serveur lorsqu'un utilisateur non autorisé demande cette ressource ?

```text
GET /administration
        ↓
____________________
        ↓
Accès / refus
```

---

# Étape 7 — Exposed Credentials

Challenge :

> **Exposed credentials — Sensitive Data Exposure — difficulté 2**

L'objectif est maintenant de montrer qu'un pentest ne consiste pas uniquement à exploiter des injections.

### Mission

Vous devez rechercher des **identifiants exposés** dans l'application.

### Indice 1

Utilisez :

```text
F12
```

et observez les ressources chargées.

### Indice 2

Cherchez dans les fichiers JavaScript :

```text
password
```

puis :

```text
username
```

puis :

```text
credential
```

### Question 16

Avez-vous trouvé des informations sensibles ?

Si oui :

```text
Type de donnée :
Emplacement :
Impact :
```

---

# Étape 8 — Reflected XSS

Challenge :

> **Reflected XSS — XSS — difficulté 2**

Nous avons déjà vu la DOM XSS.

Cette fois, l'objectif est de comparer :

### DOM XSS

```text
Navigateur
   ↓
JavaScript
   ↓
DOM
```

### Reflected XSS

```text
Navigateur
   ↓
Requête HTTP
   ↓
Serveur
   ↓
Réponse
   ↓
Navigateur
```

### Mission

Trouvez la fonctionnalité concernée.

Utilisez Burp pour observer les paramètres.

### Question 17

Quelle différence constatez-vous entre la DOM XSS et la Reflected XSS ?

---

# Étape 9 — Password Strength

Challenge :

> **Password Strength — Broken Authentication — difficulté 2**

Cette fois, nous allons examiner la politique de mot de passe.

### Mission

Créez un compte avec un mot de passe volontairement faible.

### Question 18

Quelles règles de complexité sont imposées ?

Par exemple :

```text
Longueur minimale :
Majuscule :
Minuscule :
Chiffre :
Caractère spécial :
```

### Question 19

Pourquoi une politique de mot de passe insuffisante augmente-t-elle le risque d'attaque par dictionnaire ou credential stuffing ?

---

# Étape 10 — Synthèse

Complétez le tableau :

| Challenge           | Vulnérabilité | Impact | Remédiation |
| ------------------- | ------------- | ------ | ----------- |
| DOM XSS             |               |        |             |
| Login Admin         |               |        |             |
| View Basket         |               |        |             |
| Admin Section       |               |        |             |
| Exposed credentials |               |        |             |
| Reflected XSS       |               |        |             |
| Password Strength   |               |        |             |

---

# Étape 11 — Classement des risques

Classez les vulnérabilités découvertes.

### Question 20

Laquelle vous semble la plus critique ?

Justifiez avec :

```text
Exploitabilité
+
Impact
+
Privilèges obtenus
+
Données accessibles
```

---

# Étape 12 — Rapport PTES

Le rapport final doit suivre :

```text
1. Périmètre
2. Reconnaissance
3. Surface d'attaque
4. Vulnérabilités
5. Exploitation
6. Impact
7. Remédiation
8. Conclusion
```

Pour chaque vulnérabilité :

```text
VULN-01 — Nom

Description
-----------

Méthode de découverte
---------------------

Preuve de concept
-----------------

Impact
------

Sévérité
--------

Remédiation
-----------
```

---

## Parcours pédagogique

Je ferais même **deux niveaux d'indices** dans la version distribuée aux étudiants :

```text
QUESTION
   ↓
INDICE 1
   ↓
INDICE 2
   ↓
INDICE 3
   ↓
SOLUTION
```

Le **corrigé formateur** contiendrait les manipulations complètes, tandis que la fiche étudiant s'arrêterait normalement avant la solution.

Et surtout, avec ta sortie API, on peut maintenant faire quelque chose de beaucoup plus propre : **je peux te préparer le document étudiant + le corrigé formateur pour les 7 challenges ci-dessus, spécifiquement v19.1.1**, en utilisant les noms exacts de tes challenges et les indices progressifs.
