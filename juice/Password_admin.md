# Password admin

Oui. Là, le challenge est **Password Strength**. La chaîne :

```text
0 st4rs f0r 7h3 h0rr1bl3 s3cur17y
```

est un indice, mais **elle n'est pas la solution**.

Le challenge te donne trois pistes :

1. **Deviner le mot de passe**
2. Récupérer le **hash du mot de passe admin** et le casser
3. Faire du **brute force** avec une liste de mots de passe

Pour un TP, je commencerais par la méthode 1, car elle permet de comprendre le challenge.

## 1. Identifier le compte cible

Le challenge concerne le compte administrateur. Dans Juice Shop, l'adresse est généralement :

```text
admin@juice-sh.op
```

Tu peux vérifier avec la page **Login**.

## 2. Tester les mots de passe faibles

L'objectif est de trouver le mot de passe de l'administrateur.

Plutôt que de lancer immédiatement un brute force, commence par tester des mots de passe évidents :

```text
admin
password
123456
admin123
password123
```

Mais l'intérêt pédagogique du challenge est justement que le mot de passe réel est **faible malgré les exigences apparentes de complexité**.

## 3. Méthode hash

Si tu as déjà récupéré le hash du compte `admin`, tu peux l'attaquer hors ligne.

Avec Hashcat, par exemple :

```bash
hashcat -m <mode> hash.txt /usr/share/wordlists/rockyou.txt
```

Puis :

```bash
hashcat -m <mode> hash.txt /usr/share/wordlists/rockyou.txt --show
```

Le point important est de déterminer **le type de hash** avant de choisir `-m`.

## 4. Méthode brute force

Pour démontrer le principe avec Burp Suite :

```text
Login
  ↓
Interception de la requête
  ↓
Burp Intruder
  ↓
username = admin@juice-sh.op
password = §FUZZ§
  ↓
Wordlist
  ↓
Analyse des réponses
```

Tu peux utiliser une petite liste pédagogique avant `rockyou.txt`.

Par exemple :

```text
admin
password
123456
12345678
qwerty
letmein
welcome
```

### Ce que le challenge cherche à démontrer

Le problème de sécurité n'est pas seulement « le mot de passe est court ».

Il s'agit surtout de montrer qu'une politique de mot de passe peut être **contournée dans la pratique** si le secret choisi par l'utilisateur reste prévisible.

Pour ton TP, je présenterais les trois approches ainsi :

```text
             Password Strength
                    │
       ┌────────────┼────────────┐
       ▼            ▼            ▼
    Guessing       Hash       Brute force
       │            │            │
   mot de passe   hash      wordlist
   prévisible     volé       automatisée
       │            │            │
       └────────────┼────────────┘
                    ▼
             authentification
             compromise
```
