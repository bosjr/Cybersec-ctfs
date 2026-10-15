# Remédiation DOMXSS

## 1. Éviter les sinks dangereux

Un **sink** est l'endroit où une donnée contrôlée par l'utilisateur est utilisée par l'application.

Certains sinks peuvent faire interpréter une chaîne comme du HTML ou du JavaScript.

### Exemple vulnérable

```javascript
const name = userInput;
element.innerHTML = name;
```

Si `userInput` contient du HTML, `innerHTML` demande au navigateur de l'interpréter comme du contenu HTML.

C'est donc potentiellement dangereux :

```javascript
element.innerHTML = userInput;
```

Autres API à surveiller selon le contexte :

```javascript
document.write(userInput);
element.outerHTML = userInput;
```

et certaines utilisations de :

```javascript
eval(userInput);
setTimeout(userInput, 1000);
setInterval(userInput, 1000);
```

### Principe à retenir

```text
DONNÉE UTILISATEUR
        ↓
   sink dangereux
        ↓
INTERPRÉTATION
        ↓
     XSS possible
```

### Remédiation

Ne pas envoyer directement une donnée non fiable vers un sink qui provoque une interprétation.

---

## 2. Préférer des API DOM sûres

Lorsque l'objectif est simplement **d'afficher du texte**, il ne faut pas demander au navigateur de l'interpréter comme du HTML.

### Mauvais choix

```javascript
element.innerHTML = userInput;
```

### Meilleur choix

```javascript
element.textContent = userInput;
```

Avec :

```text
userInput = <script>alert(1)</script>
```

`textContent` affiche littéralement :

```text
<script>alert(1)</script>
```

Il ne demande pas au navigateur de créer un élément `<script>`.

---

### Autre exemple

Pour définir une valeur :

```javascript
input.value = userInput;
```

plutôt que de construire du HTML autour de la donnée.

Pour créer des éléments :

```javascript
const p = document.createElement("p");
p.textContent = userInput;
container.appendChild(p);
```

C'est préférable à :

```javascript
container.innerHTML =
    "<p>" + userInput + "</p>";
```

### Comparaison pédagogique

```text
❌ innerHTML
"Interprète cette chaîne comme du HTML"

✅ textContent
"Affiche cette chaîne comme du texte"
```

C'est probablement **le point le plus important à faire retenir** aux étudiants.

---

## 3. Encoder les données selon le contexte

L'encodage consiste à transformer certains caractères afin qu'ils ne soient plus interprétés comme une syntaxe active.

Mais il n'existe pas **un encodage universel**.

Il faut connaître le **contexte dans lequel la donnée sera placée**.

### Exemple : contexte HTML

Une donnée :

```text
<script>alert(1)</script>
```

doit être traitée comme du texte et non comme du HTML.

Les caractères spéciaux HTML sont notamment représentés sous forme d'entités :

```text
<  →  &lt;
>  →  &gt;
&  →  &amp;
"  →  &quot;
```

Ainsi :

```html
&lt;script&gt;alert(1)&lt;/script&gt;
```

sera affiché comme du texte.

---

## Attention : le contexte est essentiel

Ces situations sont différentes :

```html
<div>DONNEE</div>
```

```html
<input value="DONNEE">
```

```javascript
const x = "DONNEE";
```

```html
<a href="DONNEE">
```

Les règles de protection ne sont pas identiques.

On parle donc d'**output encoding contextuel**.

### À faire retenir

```text
Contexte HTML       → encodage HTML
Contexte attribut   → encodage attribut
Contexte URL        → validation/encodage URL
Contexte JavaScript → éviter l'insertion dynamique
```

Et surtout :

> **Si possible, ne pas construire dynamiquement du JavaScript avec des données utilisateur.**

---

## 4. Utiliser une CSP appropriée

La **Content Security Policy (CSP)** est une défense supplémentaire.

Elle est généralement envoyée par le serveur via l'en-tête :

```http
Content-Security-Policy: ...
```

Elle permet de définir ce que le navigateur est autorisé à charger ou exécuter.

Par exemple, une politique restrictive peut commencer par :

```http
Content-Security-Policy: default-src 'self'
```

Cela signifie notamment que les ressources sont par défaut limitées à la même origine.

---

## Pourquoi cela aide contre XSS ?

Supposons qu'une XSS permette à un attaquant d'injecter du JavaScript.

Une CSP correctement configurée peut empêcher certaines formes d'exécution de scripts inline ou le chargement de scripts provenant de domaines non autorisés.

Par exemple :

```http
Content-Security-Policy: script-src 'self'
```

indique que les scripts doivent provenir de l'origine autorisée.

Cela peut bloquer certaines attaques utilisant :

```html
<script>alert(1)</script>
```

---

## Mais CSP ≠ correction de la XSS

C'est un point important pour les étudiants.

Il ne faut pas dire :

> « On a une CSP donc on n'a plus de XSS. »

La bonne approche est :

```text
                XSS
                 ↓
       ┌─────────┴─────────┐
       ↓                   ↓
 Correction primaire    Défense en profondeur
       ↓                   ↓
textContent           CSP
sanitization
validation
```

La vulnérabilité doit être corrigée **à sa source**.

La CSP constitue une **couche supplémentaire de défense**.

---

## 5. Application à Juice Shop

Pour ton exercice, je ferais faire le raisonnement suivant.

L'étudiant constate :

```text
<script>alert(1)</script>
```

ne fonctionne pas.

Mais :

```html
<iframe src="javascript:alert(`xss`)">
```

fonctionne.

Le formateur demande :

> « Est-ce que le fait que `<script>` soit bloqué signifie que l'application est correctement protégée ? »

Réponse :

**Non.**

Il faut rechercher **comment la donnée est traitée**, plutôt que simplement bloquer quelques chaînes connues.

---

## 6. Mauvaise protection : blacklist

Exemple conceptuel :

```javascript
input = input.replace("<script>", "");
```

C'est une mauvaise défense.

Pourquoi ?

Parce qu'une application ne peut pas raisonnablement essayer de prévoir toutes les syntaxes permettant de provoquer un comportement dangereux.

```text
Bloquer quelques payloads
        ↓
❌ approche fragile
```

contre :

```text
Ne pas interpréter les données utilisateur
        ↓
API sûres
        ↓
Encodage contextuel
        ↓
CSP
        ↓
✅ défense en profondeur
```

---

## 7. Synthèse

| Mesure                               | Objectif                                                         |
| ------------------------------------ | ---------------------------------------------------------------- |
| Éviter les sinks dangereux           | Réduire les endroits où une donnée peut être interprétée         |
| `textContent` plutôt que `innerHTML` | Traiter la donnée comme du texte                                 |
| Encodage contextuel                  | Empêcher une donnée d'être interprétée comme une syntaxe active  |
| Validation                           | Vérifier que les données correspondent au format attendu         |
| Sanitization HTML                    | Nécessaire uniquement lorsqu'on doit réellement accepter du HTML |
| CSP                                  | Limiter les possibilités d'exécution en cas de faille            |
| Tests de sécurité                    | Vérifier que les protections fonctionnent réellement             |

### Formule à faire retenir

> **La meilleure défense contre une XSS n'est pas de bloquer les payloads connus, mais d'empêcher les données non fiables d'être interprétées comme du code.**

Pour une **DOM XSS**,  :

```text
SOURCE
  ↓
Donnée contrôlée par l'utilisateur
  ↓
TRANSFORMATION
  ↓
JavaScript / DOM
  ↓
SINK
  ↓
Interprétation dangereuse
```

Le correctif consiste principalement à **sécuriser le chemin entre la source et le sink**.
