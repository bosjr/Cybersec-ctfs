# nikto

### Lecture des résultats

Les éléments les plus importants sont :

| Résultat                                              | Intérêt pour le TP                                                             |
| ----------------------------------------------------- | ------------------------------------------------------------------------------ |
| `access-control-allow-origin: *`                      | À examiner : CORS très permissif                                               |
| `x-recruiting: /#/jobs`                               | Fuite d'information / piste de reconnaissance                                  |
| `/robots.txt`                                         | À consulter manuellement                                                       |
| `/ftp/`                                               | **Très intéressant dans Juice Shop**                                           |
| `/public/`                                            | **À explorer**                                                                 |
| `/.htpasswd`                                          | À vérifier, mais probablement un faux positif / réponse applicative            |
| `/.bash_history`, `/.mysql_history`, etc.             | Très intéressant si réellement accessibles                                     |
| `/userdata.json`, `/login.json`, `/master.json`, etc. | **Pistes majeures** pour l'exercice                                            |
| `/JAMonAdmin.jsp`                                     | Probablement un **faux positif** de Nikto lié à son dictionnaire de signatures |
| Headers de sécurité absents                           | Bon exercice de hardening, mais secondaire pour le TP                          |

### 1. Première chose : vérifier les découvertes

Je ferais faire aux étudiants :

```bash
curl -i http://127.0.0.1:42000/robots.txt
```

Puis :

```bash
curl -i http://127.0.0.1:42000/ftp/
```

et :

```bash
curl -i http://127.0.0.1:42000/public/
```

Pour les fichiers signalés :

```bash
curl -i http://127.0.0.1:42000/users.json
curl -i http://127.0.0.1:42000/accounts.json
curl -i http://127.0.0.1:42000/login.json
curl -i http://127.0.0.1:42000/master.json
```

L'objectif pédagogique est important : **Nikto fournit des pistes, il ne fournit pas nécessairement des vulnérabilités confirmées.**

---

### 2. Le résultat `/ftp/` est particulièrement intéressant

Pour Juice Shop, je demanderais aux étudiants de ne pas simplement noter :

> « Nikto a trouvé `/ftp/` »

mais de poursuivre :

```bash
curl http://127.0.0.1:42000/ftp/
```

Puis éventuellement :

```bash
curl http://127.0.0.1:42000/ftp/robots.txt
```

et d'examiner les fichiers accessibles.

Cela permet d'enchaîner naturellement :

**Reconnaissance → découverte de contenu → analyse → identification d'un challenge.**

---

### 3. `robots.txt`

Nikto indique :

```text
/robots.txt: contains 1 entry which should be manually viewed
```

Donc :

```bash
curl http://127.0.0.1:42000/robots.txt
```

C'est exactement le genre de démarche que je mettrais dans la fiche étudiant :

> **Question :** Pourquoi un fichier `robots.txt` peut-il être intéressant lors d'une phase de reconnaissance ?

Puis :

> **Action :** Identifier les chemins indiqués par `robots.txt` et vérifier leur accessibilité.

---

### 4. Les headers

Nikto signale :

```text
strict-transport-security
referrer-policy
content-security-policy
permissions-policy
x-content-type-options
```

Pour un **TP de 3 h sur Juice Shop**, je ne consacrerais pas beaucoup de temps à cette partie.

C'est plutôt une bonne question de synthèse :

> Quels mécanismes de sécurité côté HTTP semblent absents ?
> Quel type d'attaque chacun pourrait-il contribuer à limiter ?

Cela permet notamment de faire le lien avec **XSS** et le rôle de CSP.

---

### 5. Attention aux résultats `/master.json`, `/PasswordsData.json`, etc.

C'est justement un bon exercice de **validation**.

Nikto annonce :

```text
/master.json: This might be interesting.
```

Cela ne signifie pas :

> « Le fichier contient des mots de passe. »

Il signifie essentiellement :

> « Cette ressource correspond à un motif que Nikto considère comme potentiellement intéressant. »

Il faut donc tester :

```bash
curl -i http://127.0.0.1:42000/master.json
```

et observer :

* code HTTP ;
* `Content-Type` ;
* taille ;
* contenu ;
* éventuelle redirection ;
* éventuelle réponse générique de l'application.

---

### 6. Le `/JAMonAdmin.jsp`

Celui-ci est à traiter comme **faux positif probable**.

Nikto annonce :

```text
/JAMonAdmin.jsp: JAMon - Java Application Monitor Admin interface identified
```

Or Juice Shop est une application **Node.js**, pas une application Java/JSP.

C'est donc excellent pédagogiquement :

> **Un outil automatisé peut-il se tromper ?**

Réponse : oui.

Cela permet d'introduire la distinction :

```text
Scanner
   ↓
Finding
   ↓
Validation manuelle
   ↓
Vulnérabilité confirmée
```

---
Complément TP

### Étape — Scanner l'application

```bash
nikto http://127.0.0.1:42000
```

**Travail demandé :**

1. Relever les ressources intéressantes.
2. Identifier les informations potentiellement sensibles.
3. Vérifier manuellement au moins **3 résultats**.
4. Distinguer :

   * information intéressante ;
   * vulnérabilité potentielle ;
   * faux positif.
5. Identifier au moins **une piste permettant de poursuivre l'investigation de Juice Shop**.
