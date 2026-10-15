# RDP Lateral Movement Analysis — Write-up

<https://tryhackme.com/room/rdplateralmovementanalysis>

Première partie : voir <https://josepraveen.medium.com/rdp-lateral-movement-analysis-investigation-challenge-38ac4702fe53>

## 1. Objectifs du room

L'objectif de ce laboratoire est de reconstruire une attaque utilisant **RDP (Remote Desktop Protocol)** comme mécanisme de mouvement latéral, puis d'identifier les traces laissées sur les différents systèmes.

Le scénario permet notamment de :

* identifier une connexion RDP inhabituelle ;
* déterminer l'adresse IP source ;
* identifier le compte utilisé ;
* reconstruire la chaîne de déplacement de l'opérateur ;
* identifier le serveur final ;
* retrouver un binaire exécuté depuis `C:\Windows\Temp\` ;
* identifier une tâche planifiée utilisée pour la persistance ;
* comprendre les principaux contrôles permettant de réduire les risques de mouvement latéral par RDP.

---

# 2. Environnement du challenge

La collecte de triage se trouve sur la VM analyste :

```text
D:\Challenge\
```

Les outils sont disponibles dans :

```text
C:\Users\DFIRUser\DFIR Tools\
```

Les quatre systèmes concernés sont :

| Système       | Rôle                  |
| ------------- | --------------------- |
| `THM-DEV-WS`  | Developer workstation |
| `THM-SHR-SRV` | File server           |
| `THM-SQL-SRV` | SQL server            |
| `THM-DC`      | Domain Controller     |

L'investigation repose principalement sur les journaux Windows et les artefacts d'exécution.

---

# 3. Identifier la première connexion RDP

## Question

**An unusual RDP session landed on a file server from a non-standard subnet. What is the source workstation IP?**

Le serveur concerné est :

```text
THM-SHR-SRV
```

Le journal à rechercher est :

```text
Microsoft-Windows-TerminalServices-LocalSessionManager%4Operational.evtx
```

Il se trouve généralement dans la partie correspondant à :

```text
C:\Windows\System32\winevt\Logs\
```

de la collecte.

Une recherche PowerShell permet de le localiser :

```powershell
Get-ChildItem "D:\Challenge" -Recurse `
  -Filter "Microsoft-Windows-TerminalServices-LocalSessionManager%4Operational.evtx" `
  -ErrorAction SilentlyContinue
```

Le journal est ensuite ouvert avec Event Viewer.

```text
eventvwr.msc
```

On recherche :

```text
Event ID 21
```

L'Event ID 21 du canal :

```text
Microsoft-Windows-TerminalServices-LocalSessionManager/Operational
```

fournit les informations relatives à l'ouverture de la session RDP.

Le champ important pour cette question est :

```text
Source Network Address
```

Il permet d'identifier l'adresse IP de la machine ayant initié la connexion RDP.

### Point DFIR

La présence d'une connexion RDP depuis un sous-réseau inhabituel constitue un indicateur important de mouvement latéral.

Il faut cependant toujours comparer cette information avec la topologie réseau et la baseline d'administration : une adresse inhabituelle n'est pas nécessairement malveillante.

---

# 4. Identifier le compte utilisé

## Question

**What account was used to authenticate that session?**

On utilise le même journal :

```text
Microsoft-Windows-TerminalServices-LocalSessionManager%4Operational.evtx
```

et le même :

```text
Event ID 21
```

Dans le détail de l'événement, rechercher le champ :

```text
User
```

ou :

```text
User Name
```

Ce champ permet d'identifier le compte ayant ouvert la session.

### Méthode

La combinaison suivante est particulièrement intéressante :

```text
Event ID 21
        |
        +-- User
        |
        +-- Session ID
        |
        +-- Source Network Address
```

Elle permet de relier :

```text
compte + adresse IP source + session RDP
```

---

# 5. Reconstituer le mouvement latéral

## Question

**Continuing the trail, what is the second host the operator landed on after the file server?**

Une fois la première connexion identifiée sur :

```text
THM-SHR-SRV
```

il faut rechercher les connexions RDP suivantes.

Les systèmes à examiner sont notamment :

```text
THM-SQL-SRV
THM-DC
```

Le même journal peut être recherché :

```text
Microsoft-Windows-TerminalServices-LocalSessionManager%4Operational.evtx
```

et filtré sur :

```text
Event ID 21
```

L'objectif est de comparer :

* l'heure ;
* le compte ;
* l'adresse IP source ;
* la machine de destination.

La logique d'analyse est :

```text
Source
   |
   | RDP
   v
THM-SHR-SRV
   |
   | RDP
   v
THM-SQL-SRV
   |
   | RDP
   v
THM-DC
```

La chaîne reconstruite conduit au **Domain Controller `THM-DC` comme destination finale**.

> Cette chronologie doit être validée par les timestamps et les événements présents dans la collecte plutôt que déduite uniquement des noms des machines.

---

# 6. Identifier le binaire exécuté sur le serveur final

## Question

**On the final destination, the operator executed a binary from `C:\Windows\Temp\`. What is the filename?**

La destination finale identifiée est :

```text
THM-DC
```

Il faut donc examiner :

```text
D:\Challenge\THM-DC\
```

La recherche porte sur les traces d'exécution depuis :

```text
C:\Windows\Temp\
```

Plusieurs artefacts sont intéressants :

### Sysmon

Journal :

```text
Microsoft-Windows-Sysmon%4Operational.evtx
```

Événement :

```text
Event ID 1 — Process Create
```

On recherche notamment :

```text
C:\Windows\Temp\
```

ou :

```text
schtasks.exe
```

### Security

Le journal Security peut également contenir :

```text
Event ID 4688 — A new process has been created
```

si l'audit de création de processus est activé.

### Prefetch

On peut également examiner :

```text
C:\Windows\Prefetch\
```

pour rechercher les traces d'exécution du programme.

---

# 7. Persistance par tâche planifiée

## Question

**What scheduled task did the operator create to persist the binary?**

L'événement Sysmon permet d'identifier la commande utilisée pour créer la tâche.

La commande retrouvée est :

```text
schtasks /create /tn "Updater" /tr "C:\Windows\Temp\locker.exe" /sc onstart /ru SYSTEM
```

Cette commande fournit plusieurs informations importantes.

| Paramètre                          | Signification                   |
| ---------------------------------- | ------------------------------- |
| `/create`                          | Création d'une tâche            |
| `/tn "Updater"`                    | Nom de la tâche                 |
| `/tr "C:\Windows\Temp\locker.exe"` | Programme exécuté               |
| `/sc onstart`                      | Exécution au démarrage          |
| `/ru SYSTEM`                       | Exécution sous le compte SYSTEM |

### Réponse

```text
Updater
```

### Binaire

Le programme utilisé pour la persistance est :

```text
C:\Windows\Temp\locker.exe
```

### Mécanisme

```text
THM-DC
   |
   +-- C:\Windows\Temp\locker.exe
   |
   +-- Scheduled Task : Updater
   |
   +-- Trigger : ONSTART
   |
   +-- Account : SYSTEM
```

Cette technique permet à l'opérateur de conserver une capacité d'exécution après redémarrage du système.

---

# 8. Pourquoi les événements Sysmon sont importants

L'événement Sysmon :

```text
Event ID 1
```

est particulièrement utile pour cette investigation car il permet de relier :

```text
processus
+
ligne de commande
+
processus parent
+
utilisateur
+
horodatage
```

Dans notre cas, la ligne de commande :

```text
schtasks /create /tn "Updater" /tr "C:\Windows\Temp\locker.exe" /sc onstart /ru SYSTEM
```

est beaucoup plus informative qu'une simple trace indiquant que `schtasks.exe` a été exécuté.

Sans la collecte de la **CommandLine**, il serait beaucoup plus difficile de déterminer quelle tâche a été créée et quel programme elle devait exécuter.

---

# 9. Prévention — Audit Policy

Une première mesure importante consiste à activer les politiques d'audit nécessaires.

## Audit Logon

La politique :

```text
Audit Logon
```

permet notamment de générer :

```text
4624 — Successful logon
4625 — Failed logon
```

Pour une connexion RDP, l'information importante dans l'Event ID 4624 est :

```text
Logon Type: 10
```

Le type 10 correspond à :

```text
RemoteInteractive
```

et permet donc d'identifier les connexions interactives distantes, notamment RDP.

---

# 10. Audit Process Creation

La politique :

```text
Audit Process Creation
```

permet de générer :

```text
Event ID 4688
```

Il faut également activer la collecte de la ligne de commande pour obtenir les informations détaillées du processus.

Cette information est particulièrement importante dans notre scénario car elle permettrait de détecter une commande telle que :

```text
schtasks /create /tn "Updater" ...
```

La configuration doit idéalement être réalisée par **GPO**, et non uniquement avec :

```text
auditpol
```

Une modification locale peut en effet être écrasée par la stratégie de groupe.

---

# 11. Les journaux Terminal Services

Trois canaux sont particulièrement intéressants dans une investigation RDP.

## Local Session Manager

```text
Microsoft-Windows-TerminalServices-LocalSessionManager/Operational
```

Il permet notamment d'analyser les événements liés aux sessions RDP sur la machine cible.

## Remote Connection Manager

```text
Microsoft-Windows-TerminalServices-RemoteConnectionManager/Operational
```

Il fournit des informations complémentaires sur les connexions RDP.

## RDP Client

```text
Microsoft-Windows-TerminalServices-RDPClient/Operational
```

Celui-ci est particulièrement intéressant car il se trouve **sur la machine source**.

Il permet donc de rechercher :

```text
Machine source
      |
      +-- RDP Client log
      |
      +-- destination RDP
```

Il faut vérifier que le canal est activé :

```cmd
wevtutil gl Microsoft-Windows-TerminalServices-RDPClient/Operational
```

Activation :

```cmd
wevtutil sl Microsoft-Windows-TerminalServices-RDPClient/Operational /e:true
```

### Recommandation

Les trois canaux devraient idéalement être collectés et envoyés au SIEM :

```text
LSM
RCM
RDPClient
```

Le RDPClient est particulièrement important lorsqu'on cherche à reconstruire l'origine d'une connexion.

---

# 12. Rétention et centralisation

Les journaux Terminal Services peuvent avoir une rotation relativement rapide.

Une stratégie défensive doit donc prévoir :

* une taille suffisante des journaux ;
* une centralisation SIEM ;
* une conservation adaptée ;
* la collecte des journaux des postes clients ;
* la collecte des journaux des serveurs.

La collecte uniquement du Security log est insuffisante pour une investigation RDP complète.

---

# 13. Contrôles réseau

Le RDP ne doit pas être considéré comme un protocole devant être simplement « autorisé partout » ou « bloqué partout ».

Une approche plus réaliste consiste à contrôler les flux.

## Segmentation

Limiter les connexions TCP :

```text
3389
```

entre :

```text
User VLAN
      X
Server VLAN
```

sauf pour les flux explicitement autorisés.

Un poste utilisateur compromis ne devrait pas pouvoir se connecter librement en RDP à tous les serveurs.

## Remote Desktop Gateway

Pour les connexions inter-réseaux, un :

```text
Remote Desktop Gateway
```

peut centraliser l'accès RDP et permettre notamment l'utilisation de MFA.

## RDP depuis Internet

Le port :

```text
TCP/3389
```

ne devrait pas être directement exposé à Internet.

---

# 14. Network Level Authentication

La stratégie GPO permettant d'imposer NLA est :

```text
Require user authentication for remote connections
by using Network Level Authentication
```

Chemin :

```text
Computer Configuration
└── Administrative Templates
    └── Windows Components
        └── Remote Desktop Services
            └── Remote Desktop Session Host
                └── Security
                    └── Require user authentication for remote connections
                       by using Network Level Authentication
```

### Réponse TryHackMe

```text
Require user authentication for remote connections by using Network Level Authentication
```

NLA réduit notamment l'exposition de la phase de connexion RDP et doit être activé sur les systèmes acceptant des connexions RDP.

---

# 15. Tiered Administration

Une autre mesure fondamentale est la séparation des niveaux d'administration.

Exemple :

```text
Tier 0
DC / Active Directory
      ↑
      |
Tier 1
Serveurs
      ↑
      |
Tier 2
Postes utilisateurs
```

Un compte administrateur Tier 0 ne devrait pas être utilisé pour administrer un poste utilisateur.

De même, un compte d'administration serveur ne devrait pas être utilisé pour se connecter interactivement à des postes utilisateurs.

L'objectif est d'empêcher qu'une compromission d'un poste permette de récupérer ou réutiliser facilement des identifiants privilégiés.

---

# 16. LAPS

LAPS permet de disposer de mots de passe administrateur locaux différents pour chaque machine.

Sans cette protection :

```text
PC-01
   |
   +-- Administrator / Password123
   |
   +-- même mot de passe
           |
PC-02 -----+
PC-03 -----+
PC-04 -----+
```

Une compromission peut alors permettre un mouvement latéral massif.

Avec LAPS :

```text
PC-01 → Password A
PC-02 → Password B
PC-03 → Password C
PC-04 → Password D
```

La compromission d'une machine ne donne donc pas automatiquement le mot de passe administrateur local des autres machines.

---

# 17. Restriction du groupe Remote Desktop Users

Il faut également contrôler les membres du groupe :

```text
Remote Desktop Users
```

Éviter notamment de donner un accès RDP généralisé à :

```text
Domain Users
```

Les droits RDP doivent être accordés uniquement aux comptes et groupes qui en ont réellement besoin.

---

# 18. Session timeout

Les sessions RDP déconnectées peuvent rester présentes pendant une durée importante.

Une politique de délai d'inactivité permet de limiter la durée de conservation de ces sessions.

Exemple :

```text
30 minutes
```

pour une session déconnectée, selon les contraintes opérationnelles.

L'objectif est notamment de réduire la durée pendant laquelle des informations d'authentification privilégiées peuvent rester disponibles sur le serveur.

---

# 19. Remote Credential Guard

Remote Credential Guard permet de limiter l'exposition des identifiants lors des connexions RDP.

Le principe est de conserver les opérations d'authentification côté client plutôt que de transmettre les informations d'identification au serveur distant.

Il nécessite notamment :

* Kerberos ;
* des machines jointes au domaine ;
* une connectivité avec le contrôleur de domaine.

La configuration implique les stratégies de délégation d'identifiants appropriées.

---

# 20. Détection du mouvement latéral RDP

Plusieurs règles de détection sont particulièrement intéressantes.

## Cas 1 — RDP vers un Tier 0 depuis un réseau inhabituel

```text
4624
Logon Type = 10
Source subnet = non-management
Destination = Tier 0
```

Niveau :

```text
HIGH
```

## Cas 2 — Même IP vers plusieurs serveurs

Exemple :

```text
10.10.20.50
     |
     +-- RDP → Server 1
     +-- RDP → Server 2
     +-- RDP → Server 3
```

dans un délai court.

Cela peut constituer une signature de **RDP chaining**.

## Cas 3 — Même compte, plusieurs postes sources

Exemple :

```text
Administrator
    |
    +-- 10.10.10.20
    |
    +-- 10.10.10.35
```

sur une période courte.

Le compte est peut-être légitime, mais son utilisation depuis une nouvelle machine doit être investiguée.

## Cas 4 — mstsc.exe sur un poste utilisateur

```text
mstsc.exe
```

est normal sur les postes d'administration mais beaucoup moins attendu sur les postes bureautiques standards.

## Cas 5 — RDP hors heures habituelles

Ce signal est moins fiable seul.

Il doit donc avoir une priorité plus faible et être corrélé avec :

* le compte ;
* la machine source ;
* la destination ;
* les horaires habituels de l'utilisateur ;
* les autres événements de sécurité.

---

# 21. Chaîne d'attaque reconstruite

La chaîne du scénario peut être représentée ainsi :

```text
                  RDP
THM-DEV-WS ──────────────────► THM-SHR-SRV
                                  |
                                  | RDP
                                  v
                             THM-SQL-SRV
                                  |
                                  | RDP
                                  v
                               THM-DC
                                  |
                                  | Process creation
                                  v
                    C:\Windows\Temp\locker.exe
                                  |
                                  | Persistence
                                  v
                         Scheduled Task
                            "Updater"
                                  |
                                  | Trigger
                                  v
                               ONSTART
                                  |
                                  v
                              SYSTEM
```

Cette représentation met en évidence le passage de :

```text
Accès initial
      ↓
Mouvement latéral
      ↓
Accès au serveur final
      ↓
Exécution
      ↓
Persistance
```

---

# 22. Principaux artefacts DFIR

| Artefact                                               | Utilité                                 |
| ------------------------------------------------------ | --------------------------------------- |
| `TerminalServices-LocalSessionManager/Operational`     | Sessions RDP                            |
| `TerminalServices-RemoteConnectionManager/Operational` | Connexions RDP                          |
| `TerminalServices-RDPClient/Operational`               | RDP côté source                         |
| Security 4624                                          | Authentification réussie                |
| Security 4625                                          | Authentification échouée                |
| Security 4688                                          | Création de processus                   |
| Sysmon Event ID 1                                      | Création de processus + CommandLine     |
| Prefetch                                               | Trace d'exécution d'un programme        |
| Amcache                                                | Informations sur les exécutables        |
| TaskScheduler Operational                              | Création/exécution de tâches planifiées |

---

# 23. MITRE ATT&CK — mesures de mitigation

| Mesure                           | Objectif                                           | MITRE         |
| -------------------------------- | -------------------------------------------------- | ------------- |
| NLA                              | Réduire l'exposition RDP                           | M1028         |
| Segmentation réseau / RD Gateway | Limiter le RDP latéral                             | M1030         |
| Just-In-Time administration      | Réduire les privilèges permanents                  | M1026         |
| Session timeout                  | Réduire les sessions persistantes                  | M1028         |
| Restriction Remote Desktop Users | Réduire les comptes autorisés                      | M1018         |
| Tiered Administration            | Empêcher les connexions inter-tiers                | M1018 / M1026 |
| LAPS                             | Empêcher la réutilisation des mots de passe locaux | M1027         |
| Remote Credential Guard          | Réduire le risque de vol d'identifiants            | M1043         |

---

# 24. Méthodologie à retenir

Pour une investigation RDP, une approche efficace consiste à procéder dans cet ordre :

```text
1. Identifier la machine cible
          ↓
2. Examiner TerminalServices-LSM
          ↓
3. Identifier Event ID 21
          ↓
4. Relever compte + IP source + timestamp
          ↓
5. Rechercher la même identité/IP sur les autres systèmes
          ↓
6. Reconstruire la chaîne RDP
          ↓
7. Examiner le serveur final
          ↓
8. Rechercher les créations de processus
          ↓
9. Examiner Sysmon ID 1 / Security 4688
          ↓
10. Identifier le binaire exécuté
          ↓
11. Rechercher la persistance
          ↓
12. Examiner Scheduled Tasks / schtasks
          ↓
13. Corréler les timestamps
          ↓
14. Déterminer l'étendue de la compromission
```

## Conclusion

Le point essentiel du laboratoire est qu'une connexion RDP ne doit pas être analysée comme un événement isolé.

La corrélation :

```text
IP source
+
compte
+
timestamp
+
destination
+
Event ID 21
+
processus
+
ligne de commande
+
persistance
```

permet de transformer plusieurs événements Windows apparemment indépendants en une **chaîne d'attaque cohérente**.

Dans le scénario étudié, le mouvement latéral conduit jusqu'au contrôleur de domaine, où l'opérateur exécute :

```text
C:\Windows\Temp\locker.exe
```

et crée une tâche planifiée :

```text
Updater
```

exécutée au démarrage sous :

```text
SYSTEM
```

La défense efficace repose donc sur trois axes complémentaires :

1. **produire et conserver les bons logs** ;
2. **limiter les possibilités de mouvement latéral** ;
3. **détecter les comportements RDP anormaux par corrélation**.
