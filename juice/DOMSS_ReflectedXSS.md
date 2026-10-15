# Différence entre DOM XSS et REflected XSS

## 1. DOM XSS — POC détaillé

### Principe de la DOM XSS

```text
Utilisateur
    │
    │ saisit payload
    ▼
Navigateur
    │
    │ JavaScript de l'application
    ▼
DOM
    │
    │ injection dans un sink dangereux
    ▼
JavaScript exécuté
```

La donnée **n'a pas besoin d'être renvoyée par le serveur**.

### Étape 1 — Entrée côté navigateur

Dans le champ de recherche :

```html
<img src=x onerror=alert(document.domain)>
```

### Étape 2 — Requête générée par le navigateur

Le navigateur peut envoyer quelque chose comme :

```http
GET /rest/products/search?q=<payload>
```

Mais ce n'est pas nécessairement cette réponse HTTP qui contient directement le HTML malveillant.

### Étape 3 — Traitement JavaScript côté client

Le JavaScript côté client récupère la valeur :

```javascript
const query = ...
```

puis la transmet à une fonction qui manipule le DOM.

Conceptuellement :

```javascript
element.innerHTML = query;
```

Le navigateur interprète alors :

```html
<img src=x onerror=alert(document.domain)>
```

Comme `x` n'est pas une URL valide, `onerror` est déclenché :

```javascript
alert(document.domain)
```

### Ce qu'on observe

Dans DevTools :

```text
Network
   ↓
requête
   ↓
réponse
   ↓
JavaScript client
   ↓
DOM
```

Le point important est que **le serveur n'a pas besoin de renvoyer le payload dans une page HTML**.

---

## 2. Reflected XSS — POC détaillé

### Principe de la Reflected XSS

Ici, le chemin est différent :

```text
Utilisateur
    │
    │ payload
    ▼
Serveur
    │
    │ réinjecte la valeur
    ▼
Réponse HTTP
    │
    │ HTML contenant le payload
    ▼
Navigateur
    │
    ▼
JavaScript exécuté
```

### Étape 1 — Payload envoyé au serveur

On utilise par exemple :

```html
<img src=x onerror=alert(document.domain)>
```

### Étape 2 — Requête HTTP vers le serveur

Le payload est transmis au serveur :

```http
GET /search?q=<img src=x onerror=alert(document.domain)>
```

En pratique, il sera généralement URL-encodé :

```http
GET /search?q=%3Cimg%20src%3Dx%20onerror%3Dalert(document.domain)%3E
```

### Étape 3 — Réinjection par le serveur

Le serveur récupère :

```text
q = <img src=x onerror=alert(document.domain)>
```

et l'insère dans la réponse sans l'échapper correctement.

Conceptuellement :

```html
<html>
<body>

Résultats pour :
<img src=x onerror=alert(document.domain)>

</body>
</html>
```

### Étape 4 — Interprétation par le navigateur

Le navigateur reçoit cette réponse et analyse le HTML.

Il rencontre :

```html
<img src=x onerror=alert(document.domain)>
```

Le chargement de `x` échoue :

```text
<img src=x ...>
        │
        └── erreur
              ↓
        onerror
              ↓
        alert(document.domain)
```

Le JavaScript est donc exécuté.

---

## 3. La différence fondamentale

La meilleure façon de l'expliquer aux étudiants est de comparer **la réponse HTTP**.

### DOM XSS dans Burp Suite

Le payload peut ne pas apparaître dans la réponse HTML :

```text
HTTP Response
      │
      └── données normales
              ↓
       JavaScript client
              ↓
       innerHTML / sink
              ↓
          XSS
```

### Reflected XSS dans Burp Suite

Le payload revient dans la réponse :

```text
HTTP Request
      │
      │ payload
      ▼
    Serveur
      │
      │ payload réinjecté
      ▼
HTTP Response
      │
      ▼
     HTML
      │
      ▼
     XSS
```

C'est le **mot "reflected"** qui est important :

> l'entrée fournie par l'attaquant est **réfléchie par le serveur dans la réponse**.

---

## 4. Démonstration avec Burp Suite

Pour ton cours, Burp permet de rendre la distinction beaucoup plus visible.

### DOM XSS

Dans **Proxy → HTTP history** :

```http
GET /...
```

Regarde la **Response**.

Si tu ne retrouves pas ton payload dans le HTML retourné mais que le navigateur l'exécute quand même, tu as un indice fort en faveur d'une **DOM XSS**.

---

### Reflected XSS

Dans Burp :

```http
GET /...?q=%3Cimg%20src%3Dx%20onerror%3Dalert(1)%3E
```

Puis regarde **Response**.

Si tu retrouves :

```html
<img src=x onerror=alert(1)>
```

dans la réponse HTTP, tu peux montrer :

```text
Request
   │
   │ q=<payload>
   ▼
Server
   │
   │ <payload>
   ▼
Response
   │
   ▼
Browser
   │
   ▼
Execution
```

C'est une excellente démonstration de **Reflected XSS**.

---

## 5. Attention à une nuance importante pour Juice Shop

Dans une application moderne comme Juice Shop, la frontière peut être moins évidente qu'avec une application web classique. Une application Angular est fortement pilotée par JavaScript côté client.

Donc, pour ton TP, je conseillerais de ne pas dire simplement :

> « DOM XSS = GET et Reflected XSS = POST »

ou :

> « DOM XSS = navigateur et Reflected XSS = serveur ».

Ce serait trop simplificateur.

La distinction correcte est :

|                                   | DOM XSS                                      | Reflected XSS                           |
| --------------------------------- | -------------------------------------------- | --------------------------------------- |
| Source                            | Entrée contrôlée                             | Entrée contrôlée                        |
| Serveur                           | Pas nécessairement impliqué dans l'injection | Réinjecte la donnée                     |
| Payload présent dans réponse HTML | Généralement non                             | Oui                                     |
| Transformation dangereuse         | JavaScript côté client                       | Génération de réponse côté serveur      |
| Sink typique                      | `innerHTML`, `document.write`, etc.          | HTML généré par serveur                 |
| Exécution                         | DOM/browser                                  | Parsing de la réponse par le navigateur |

### Formulation pédagogique

**DOM XSS :**

> « Mon entrée devient du HTML dangereux parce que le JavaScript du navigateur la place dans le DOM de manière non sécurisée. »

**Reflected XSS :**

> « Mon entrée est envoyée au serveur, le serveur me la renvoie dans sa réponse sans l'échapper correctement, et le navigateur l'interprète comme du code. »

C'est cette différence de **flux de données** qu'il faut identifier
