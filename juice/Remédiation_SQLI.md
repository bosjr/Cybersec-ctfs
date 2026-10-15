# Remédiation SQL Injection

L'objectif est de corriger **la cause** de la SQL Injection, et non de rechercher une liste de caractères à bloquer.

Le principe général est :

```text
Entrée utilisateur
       ↓
Validation
       ↓
Paramètre SQL
       ↓
Requête préparée
       ↓
SGBD
```

---

## 1. Utiliser des requêtes préparées

### Le problème

Une application vulnérable peut construire une requête par concaténation :

```javascript
const query =
    "SELECT * FROM Users WHERE email = '" +
    email +
    "' AND password = '" +
    password +
    "'";
```

Le problème est fondamental :

> **Les données utilisateur et la syntaxe SQL sont mélangées.**

Une entrée comme :

```text
' OR 1=1--
```

peut alors modifier la logique de la requête.

Conceptuellement :

```text
Donnée utilisateur
       +
Syntaxe SQL
       ↓
Une seule chaîne
       ↓
Interprétation par le SGBD
```

---

### La bonne approche

La requête est définie séparément des données :

```sql
SELECT *
FROM Users
WHERE email = ?
AND password = ?
```

Puis les valeurs sont fournies séparément :

```text
email    → valeur utilisateur
password → valeur utilisateur
```

Le SGBD sait alors que les valeurs sont des **données**, et non des instructions SQL.

### Principe à retenir

```text
❌ Concaténer
SQL + donnée utilisateur

✅ Paramétrer
SQL séparé des données
```

---

# 2. Utiliser des paramètres liés

Les **paramètres liés** sont le mécanisme permettant d'associer les valeurs utilisateur aux paramètres de la requête.

Par exemple, avec une API de type Node.js :

```javascript
const query = `
    SELECT *
    FROM Users
    WHERE email = ?
    AND password = ?
`;

db.query(query, [email, password]);
```

Ici :

```text
? → email
? → password
```

Les valeurs ne sont pas incorporées directement dans la chaîne SQL.

---

## Pourquoi cela empêche la SQLi ?

Si l'utilisateur fournit :

```text
' OR 1=1--
```

le SGBD doit traiter cette valeur comme **une valeur du paramètre**.

Il ne transforme pas automatiquement :

```text
' OR 1=1--
```

en :

```sql
OR 1=1
```

### Schéma

```text
               REQUÊTE
                  │
       SELECT ... WHERE email = ?
                  │
                  │
           paramètre lié
                  │
                  ↓
       "' OR 1=1--"
                  │
                  ↓
              DONNÉE
```

et non :

```text
               REQUÊTE
                  │
                  ↓
       concaténation de chaînes
                  │
                  ↓
        nouvelle syntaxe SQL
                  │
                  ↓
             SQL Injection
```

---

# 3. Validation des entrées

Les requêtes préparées constituent la défense principale contre la SQL Injection.

Mais il faut également vérifier que les données reçues correspondent à ce que l'application attend.

### Exemple

Si l'application attend un identifiant numérique :

```text
basketId = 42
```

elle peut vérifier :

```text
42 → valide
abc → invalide
42xyz → invalide
```

Si elle attend une adresse e-mail :

```text
user@example.com
```

elle peut vérifier que la donnée respecte le format attendu.

---

## Attention

La validation des entrées **ne remplace pas les requêtes préparées**.

Mauvaise approche :

```text
"Je bloque les caractères ' et ; donc je suis protégé."
```

Pourquoi ?

Parce qu'une blacklist de caractères ou de payloads est fragile.

La bonne stratégie est :

```text
Validation
     +
Requêtes préparées
```

### Deux types de validation

**Validation syntaxique :**

> La donnée respecte-t-elle le format attendu ?

Exemple :

```text
ID → entier
email → format e-mail
date → format de date
```

**Validation métier :**

> La valeur est-elle acceptable dans le contexte de l'application ?

Exemple :

```text
quantité > 0
âge dans une plage raisonnable
ID correspondant à une ressource existante
```

---

# 4. Utiliser un compte SQL avec des privilèges minimaux

Même si une SQL Injection existe, il faut limiter **ce que le compte utilisé par l'application peut faire**.

Supposons que Juice Shop utilise un compte SQL ayant tous les privilèges :

```text
SELECT
INSERT
UPDATE
DELETE
DROP
ALTER
...
```

Une SQL Injection potentielle pourrait avoir des conséquences beaucoup plus importantes.

---

## Principe du moindre privilège

Le compte utilisé par l'application doit uniquement disposer des droits nécessaires à son fonctionnement.

Par exemple :

```text
Application
     ↓
Compte SQL applicatif
     ↓
Uniquement les droits nécessaires
```

et non :

```text
Application
     ↓
Compte SQL administrateur
     ↓
Tous les privilèges
```

---

## Exemple conceptuel

Une application qui doit seulement lire certaines données pourrait utiliser un compte disposant essentiellement de :

```sql
SELECT
```

sur les tables nécessaires.

Elle ne devrait pas avoir besoin de :

```sql
DROP DATABASE
ALTER
CREATE USER
GRANT
```

etc.

---

# 5. Pourquoi cette mesure est importante ?

Les privilèges minimaux ne **corrigent pas** la SQL Injection.

Ils réduisent son impact.

On peut donc distinguer :

```text
Mesure                     Fonction
------------------------------------------------
Requêtes préparées         Empêcher la SQLi
Paramètres liés            Séparer données / SQL
Validation                 Contrôler les entrées
Moindre privilège          Limiter l'impact
```

C'est une distinction importante pour les étudiants.

---

# 6. Défense en profondeur

On peut représenter la protection ainsi :

```text
                 UTILISATEUR
                      │
                      ↓
              Validation entrée
                      │
                      ↓
             Requête préparée
                      │
                      ↓
              Paramètres liés
                      │
                      ↓
                    SGBD
                      │
                      ↓
             Compte SQL limité
                      │
                      ↓
                  Données
```

Chaque couche joue un rôle différent.

---

# 7. Exemple complet

### Code vulnérable

```javascript
const query =
    "SELECT * FROM Users WHERE email = '" +
    email +
    "'";
```

Problème :

```text
entrée utilisateur
       ↓
concaténation
       ↓
SQL
       ↓
SGBD
```

---

### Code corrigé conceptuellement

```javascript
const query =
    "SELECT * FROM Users WHERE email = ?";

db.query(query, [email]);
```

On ajoute ensuite :

```text
Validation de email
        +
Paramètre lié
        +
Compte SQL limité
```

---

# 8. Point important concernant les mots de passe

Pour le challenge **Login Admin**, les étudiants peuvent être tentés de conclure :

> « Il suffit de corriger la requête SQL. »

Il faut également expliquer qu'une authentification moderne ne devrait pas comparer naïvement un mot de passe en clair dans une requête.

Une architecture correcte utilise notamment :

```text
Mot de passe utilisateur
        ↓
Hash avec fonction adaptée
        ↓
Stockage du hash
        ↓
Vérification sécurisée
```

avec une fonction de hachage adaptée aux mots de passe, par exemple **Argon2id**, **scrypt** ou **bcrypt**, selon les contraintes de l'application.

---

# 9. Ce qu'il ne faut PAS faire

### ❌ Blacklist

```javascript
input.replace("'", "");
```

### ❌ Construire une requête avec concaténation

```javascript
"SELECT ... WHERE id = " + id
```

### ❌ Faire confiance uniquement à la validation côté client

```text
Navigateur
   ↓
Validation JavaScript
   ↓
Serveur
```

L'utilisateur peut contourner le JavaScript.

La validation importante doit être réalisée **côté serveur**.

---

# 10. Synthèse pour la vulnérabilité **Login Admin / SQL Injection**

> **Remédiation :** supprimer la construction dynamique des requêtes SQL par concaténation de données utilisateur. Utiliser des requêtes préparées avec paramètres liés afin de séparer strictement les données de la syntaxe SQL. Les entrées doivent également être validées côté serveur selon le format et les contraintes métier attendus. Enfin, le compte SQL utilisé par l'application doit respecter le principe du moindre privilège afin de limiter l'impact d'une éventuelle compromission.

### À retenir

> **Les requêtes préparées empêchent que les données utilisateur deviennent de la syntaxe SQL ; la validation contrôle la qualité des données ; le moindre privilège limite les dégâts si une autre faiblesse permet malgré tout d'atteindre la base.**
