markdown

# 🔍 TryHackMe — The Silverline Disclosure (Write-up)

![TryHackMe](https://tryhackme.com/room/thesilverlinedisclosure)


> **Résumé :** Investigation numérique (DFIR) sur une menace interne (*Insider Threat*) impliquant l'exfiltration de contrats confidentiels par l'analyste financier `j.mercer` le jour de son départ, à partir d'un export **KAPE** (`FIN-WKS-014.zip`).

---

## 📑 Table des matières

- [1. Contexte de l'incident](#-1-contexte-de-lincident)
- [2. Arsenal & Préparation des artefacts](#arsenal-preparation-des-artefacts)
- [3. Résolution pas à pas](#-3-résolution-pas-à-pas)
  - [Q1 — Accès au répertoire interdit](#q1--à-quelle-heure-jmercer-a-t-il-accédé-au-répertoire-interdit-en-utc-)
  - [Q2 — Premier fichier consulté hors périmètre](#q2--quel-est-le-premier-fichier-consulté-en-dehors-de-son-champ-de-compétences-)
  - [Q3 & Q4 — Nom et emplacement de l'archive](#q3--q4--quel-est-le-nom-de-larchive-créée-et-dans-quel-répertoire-a-t-elle-été-stockée-)
  - [Q5 — Dernière recherche Google](#q5--quelle-est-la-dernière-recherche-google-effectuée-le-jour-de-lincident-)
  - [Q6 & Q7 — Service d'exfiltration et horodatage](#q6--q7--quel-service-de-transfert-en-ligne-a-été-utilisé-et-à-quelle-heure-le-transfert-a-t-il-été-effectué-en-utc-)
  - [Q8 — Dernière recherche dans l'Explorateur Windows](#q8--quel-était-le-dernier-terme-de-recherche-utilisé-dans-lexplorateur-de-fichiers-)
  - [Q9 — Effacement des éléments récents](#q9--à-quelle-heure-jmercer-a-t-il-effacé-sa-liste-des-éléments-récents-en-utc-)
  - [Q10 & Q11 — Récupération de l'archive et contenu](#q10--q11--récupération-de-larchive-exfiltrée-taille-en-octets-et-identification-du-principal-concurrent)
- [4. Chronologie récapitulative (Timeline UTC)](#-4-chronologie-récapitulative-timeline-utc)

---

## 📋 1. Contexte de l'incident

Une alerte DLP (*Data Loss Prevention*) a détecté un transfert de fichiers sortant vers un service cloud depuis le serveur partagé du département financier **`FIN-WKS-014`**, le dernier jour de travail de l'analyste financier **`j.mercer`**.

L'alerte n'ayant été traitée qu'une semaine plus tard (après la révocation des accès de l'employé), l'enquête repose uniquement sur l'analyse forensique d'une collecte **KAPE** afin de :
1. Identifier les documents consultés en dehors de son périmètre métier (le dossier restreint `Contracts`).
2. Reconstituer la chronologie exacte des événements en **UTC**.
3. Déterminer comment les données ont été compressées puis exfiltrées.
4. Repérer les actions de nettoyage (*anti-forensics*) et restaurer les fichiers exfiltrés.

---

<a id="arsenal-preparation-des-artefacts"></a>
## 🛠️ 2. Arsenal & Préparation des artefacts

### Outils utilisés
* **Eric Zimmerman's Tools (EZ Tools) :** `MFTECmd.exe`, `SBECmd.exe`, `LECmd.exe`, `JLECmd.exe`, `RBCmd.exe`, `EZViewer.exe`
* **Analyse de registre & SQLite :** `Registry Explorer`, `DB Browser for SQLite`
* **Scripting & Filtrage :** `PowerShell`

### Commandes de parsing initial

Après extraction de `FIN-WKS-014.zip` sur le Bureau, les artefacts binaires Windows sont convertis en fichiers **CSV** exploitables :

```powershell
mkdir C:\Users\DFIRUser\Desktop\Parsed
cd "C:\Users\DFIRUser\DFIR Tools\EZ Tools"

# 1. Système de fichiers NTFS ($MFT et $J)
.\MFTECmd.exe -f "C:\Users\DFIRUser\Desktop\FIN-WKS-014\C\`$MFT" --csv C:\Users\DFIRUser\Desktop\Parsed --csvf mft.csv
.\MFTECmd.exe -f "C:\Users\DFIRUser\Desktop\FIN-WKS-014\C\`$Extend\`$J" --csv C:\Users\DFIRUser\Desktop\Parsed --csvf usnjrnl.csv

# 2. Activité utilisateur (ShellBags, LNK, Jump Lists)
.\SBECmd.exe -d "C:\Users\DFIRUser\Desktop\FIN-WKS-014\C\Users\j.mercer" --csv C:\Users\DFIRUser\Desktop\Parsed
.\LECmd.exe -d "C:\Users\DFIRUser\Desktop\FIN-WKS-014\C\Users\j.mercer" --csv C:\Users\DFIRUser\Desktop\Parsed --csvf lnk.csv
.\JLECmd.exe -d "C:\Users\DFIRUser\Desktop\FIN-WKS-014\C\Users\j.mercer" --csv C:\Users\DFIRUser\Desktop\Parsed --csvf jumplists.csv

# 3. Corbeille ($Recycle.Bin)
.\RBCmd.exe -d "C:\Users\DFIRUser\Desktop\FIN-WKS-014\C\`$Recycle.Bin" --csv C:\Users\DFIRUser\Desktop\Parsed --csvf recyclebin.csv
```

### Explication des outils et paramètres

| Outil | Rôle forensique | Paramètres & Subtilités |
| :--- | :--- | :--- |
| **`MFTECmd.exe`** | Parse la **$MFT** (*Master File Table*, catalogue complet des fichiers du volume) et le journal **$J** (*UsnJrnl*, historique chronologique des créations, renommages et suppressions). | • `-f <fichier>` : Cible un fichier unique précis (`$MFT` ou `$J`).<br>• `--csv <dossier>` : Définit le dossier de sortie.<br>• `--csvf <nom>` : Force le nom du fichier CSV généré.<br>• *Subtilité PowerShell :* Le caractère `` `$ `` est échappé avec un backtick (`` ` ``) pour empêcher PowerShell de l'interpréter comme une variable. |
| **`SBECmd.exe`** | Parse les **ShellBags** dans `UsrClass.dat` et `NTUSER.DAT`. Prouve la navigation dans un dossier via l'Explorateur Windows. | • `-d <dossier>` : Analyse récursivement le profil utilisateur.<br>• `--csv <dossier>` : Génère automatiquement `<user>_UsrClass_shellbags.csv` et `<user>_NTUSER_shellbags.csv` (ignore `--csvf`). |
| **`LECmd.exe`** | Parse les raccourcis **`.lnk`** créés par Windows lors de l'ouverture d'un fichier. | • `-d <dossier>` : Parcourt tout le profil de `j.mercer` pour extraire les `.lnk` (notamment dans `Recent`). |
| **`JLECmd.exe`** | Parse les **Jump Lists** (`AutomaticDestinations` et `CustomDestinations`), listant les fichiers ouverts par application. | • `-d <dossier>` : Décode toutes les Jump Lists du profil et génère deux fichiers CSV distincts. |
| **`RBCmd.exe`** | Parse les fichiers de métadonnées **`$I...`** dans `$Recycle.Bin` (chemin d'origine, taille initiale, date de suppression). | • `-d <dossier>` : Parcourt tous les sous-dossiers SID de la Corbeille. |

---

## 🔎 3. Résolution pas à pas

### Q1 — À quelle heure `j.mercer` a-t-il accédé au répertoire interdit (en UTC) ?

L'analyse des **ShellBags** extraits de `UsrClass.dat` montre que `j.mercer` a parcouru le dossier restreint `C:\Finance\Shared\Contracts` dans l'Explorateur Windows :

```powershell
Import-Csv "C:\Users\DFIRUser\Desktop\Parsed\j.mercer_UsrClass_shellbags.csv" | Where-Object { $_.AbsolutePath -like "*Contracts*" } | Select-Object AbsolutePath, FirstInteracted, LastInteracted
```

* **Options PowerShell :**
  * `Import-Csv` : Charge le CSV sous forme d'objets filtrables par colonne.
  * `Where-Object { $_.AbsolutePath -like "*Contracts*" }` (alias `?`) : Filtre les chemins contenant `Contracts` (`*` = joker).
  * `Select-Object` (alias `select`) : Limite l'affichage aux colonnes pertinentes pour éviter la troncature.

**Sortie :**
```text
AbsolutePath                                             FirstInteracted     LastInteracted
------------                                             ---------------     --------------
Desktop\My Computer\C:\Finance\Shared\Contracts                              2026-08-21 14:15:08
Desktop\My Computer\C:\Finance\Shared\Contracts\Archived 2026-08-21 14:15:45 2026-08-21 14:15:45
```

> ✅ **Réponse :** `2026-08-21 XXXXXXX`

---

### Q2 — Quel est le premier fichier consulté en dehors de son champ de compétences ?

L'inspection des **Jump Lists** (`jumplists_AutomaticDestinations.csv`) permet de reconstituer l'ordre chronologique exact d'ouverture des documents confidentiels :

```powershell
Import-Csv ..\..\Desktop\Parsed\jumplists_AutomaticDestinations.csv | ? Path -like "*Contracts*" | select LastModified, Path
```

* **Options PowerShell :**
  * `..\..\Desktop\Parsed\...` : Chemin relatif remontant de deux niveaux depuis `DFIR Tools\EZ Tools`.
  * `LastModified` : Horodatage UTC de mise à jour de l'entrée dans la Jump List lors de l'ouverture du document.

| Horodatage (UTC) | Fichier consulté |
| :--- | :--- |
| **`2026-08-21 14:15:13`** | **`C:\Finance\Shared\Contracts\Talon_SOW_signed.pdf`** |
| `2026-08-21 14:16:26` | `C:\Finance\Shared\Contracts\Archived\Contract_Award_Notice_2025.docx` |
| `2026-08-21 14:16:29` | `C:\Finance\Shared\Contracts\Archived\FY24_Pricing_OLD.xlsx` |
| `2026-08-21 14:18:40` | `C:\Finance\Shared\Contracts\FY26_Cost_Proposal_Draft.docx` |
| `2026-08-21 14:19:15` | `C:\Finance\Shared\Contracts\Talon_Program_Pricing_v3.xlsx` |

> ✅ **Réponse :** `Talon_XXXXXXXXX`

---

### Q3 & Q4 — Quel est le nom de l'archive créée et dans quel répertoire a-t-elle été stockée ?

En interrogeant le journal **UsnJrnl** (`usnjrnl.csv`) sur le créneau horaire de l'incident, on repère la création d'une archive 7-Zip juste après la lecture des documents :

```powershell
# 1. Identifier la création de l'archive dans UsnJrnl
Import-Csv ..\..\Desktop\Parsed\usnjrnl.csv | ? { $_.UpdateTimestamp -like "2026-08-21 14:*" -and $_.Name -match "\.(zip|7z|rar|tar|gz)$" } | select UpdateTimestamp, Name, UpdateReasons

# 2. Résoudre le dossier parent via ParentEntryNumber dans la $MFT
$id = (Import-Csv ..\..\Desktop\Parsed\usnjrnl.csv | ? Name -eq "Q3_Docs.7z" | select -First 1).ParentEntryNumber
Import-Csv ..\..\Desktop\Parsed\mft.csv | ? EntryNumber -eq $id | select ParentPath, FileName
```

* **Options & Mécanisme :**
  * `-match "\.(zip|7z|rar|tar|gz)$"` : Expression régulière (*Regex*) ciblant les extensions d'archives courantes en fin de nom (`$`).
Utilisez le code avec précaution.
• ParentEntryNumber / EntryNumber : MFTECmd ayant été exécuté sur $J sans l'option --mft, la colonne ParentPath de usnjrnl.csv était vide. Le croisement entre ParentEntryNumber (dans $J) et EntryNumber (dans $MFT) permet d'identifier avec certitude le répertoire parent.
✅ Nom de l'archive : Q3_XXXXXXX
✅ Répertoire : C:\Users\j.mercer\XXXXXX

Q5 — Quelle est la dernière recherche Google effectuée le jour de l'incident ?

1. Localisation des bases SQLite du navigateur dans le profil de j.mercer :
   powershell Get-ChildItem "C:\Users\DFIRUser\Desktop\FIN-WKS-014\C\Users\j.mercer\AppData" -Recurse -Include "History","Cookies" -ErrorAction SilentlyContinue | Select-Object FullName    
	• -Recurse : Recherche dans tous les sous-dossiers.
	• -Include : Filtre uniquement les fichiers nommés History ou Cookies.
	• -ErrorAction SilentlyContinue : Ignore silencieusement les dossiers protégés/inaccessibles.
2. Ouverture de ...\AppData\Local\Google\Chrome\User Data\Default\History dans DB Browser for SQLite (en sélectionnant le filtre All files (*) car le fichier n'a pas d'extension) -> onglet Browse Data -> table urls.
✅ Réponse : how XXXXXXXXXXXXXXXXXX

Q6 & Q7 — Quel service de transfert en ligne a été utilisé et à quelle heure le transfert a-t-il été effectué (en UTC) ?

1. Service utilisé : L'historique Chrome juste après la recherche Google indique une visite sur WeTransfer (via un lien sponsorisé Google Ads).
2. Horodatage exact : L'inspection de la base SQLite ...\Chrome\User Data\Default\Network\Cookies dans DB Browser for SQLite (table cookies) révèle le cookie confirmant l'envoi du transfert avec le timestamp WebKit 13431795787526994.
Conversion en UTC via PowerShell :
```powershell
[DateTime]::FromFileTimeUtc(13431795787526994 * 10).ToString("yyyy-MM-dd HH:mm:ss")

Output : 2026-08-21 XXXXXXXXXXXXX

```
• Explication technique :
	• Chrome/WebKit stocke ses timestamps en microsecondes depuis le 1601-01-01 00:00:00 UTC.
	• Windows FILETIME (FromFileTimeUtc) utilise des intervalles de 100 nanosecondes depuis cette même date.
	• Multiplier par 10 convertit directement les microsecondes en unités de 100 nanosecondes.
✅ Service : WeXXXXXXX
✅ Heure du transfert : 2026-08-21 XXXXXXX

Q8 — Quel était le dernier terme de recherche utilisé dans l'Explorateur de fichiers ?

• Chargement de la ruche NTUSER.DAT de j.mercer dans Registry Explorer (File -> Load hive) et navigation vers :
Software\Microsoft\Windows\CurrentVersion\Explorer\WordWheelQuery
• Explication de l'artefact : La clé WordWheelQuery mémorise les recherches saisies dans la barre de recherche de l'Explorateur Windows. La valeur binaire MRUListEx (Most Recently Used) classe les termes du plus récent (Mru Position 0) au plus ancien.
✅ Réponse : XXXXXX

Q9 — À quelle heure j.mercer a-t-il effacé sa liste des éléments récents (en UTC) ?

Dans le journal UsnJrnl, on observe la suppression simultanée (FileDelete|Close) de tous les raccourcis .lnk du dossier Recent quelques secondes après l'upload sur WeTransfer :
powershell Import-Csv ..\..\Desktop\Parsed\usnjrnl.csv | ? { $_.UpdateTimestamp -like "2026-08-21 14:*" -and $_.UpdateReasons -like "*FileDelete*" -and $_.Name -match "\.(lnk|automaticDestinations-ms|customDestinations-ms)$" } | select UpdateTimestamp, Name, UpdateReasons 
• Explication : L'action Effacer l'historique de l'Explorateur de fichiers dans Windows supprime d'un seul coup les raccourcis .lnk et les Jump Lists du profil utilisateur.
✅ Réponse : 2026-08-21 XXXXXXXX

Q10 & Q11 — Récupération de l'archive exfiltrée (taille en octets) et identification du principal concurrent

Dans usnjrnl.csv, à 14:24:43, Q3_Docs.7z a été déplacée vers la Corbeille et renommée en $RSCNEDU.7z. j.mercer ayant oublié de vider la Corbeille, le fichier original est intact :
```powershell

1. Lister les fichiers cachés dans $Recycle.Bin et afficher leur taille (Length)

Get-ChildItem "C:\Users\DFIRUser\Desktop\FIN-WKS-014\C`$Recycle.Bin" -Recurse -Force | Select-Object FullName, Length

2. Copier et restaurer l'archive sur le Bureau de l'analyste

Copy-Item "C:\Users\DFIRUser\Desktop\FIN-WKS-014\C`$Recycle.Bin\S-1-5-21-1966530601-3185510712-10604624-1008`$RSCNEDU.7z" "C:\Users\DFIRUser\Desktop\Q3_Docs.7z"
```
• Explication :
	• Dans $Recycle.Bin\<SID>\, Windows sépare tout fichier supprimé en deux éléments : $I... (métadonnées : chemin d'origine et date de suppression) et $R... ($RSCNEDU.7z, contenu réel intact).
	• L'option -Force est requise pour lister les fichiers ayant les attributs Hidden et System.
	• Après extraction de Q3_Docs.7z via 7-Zip, la lecture du document FY26_Cost_Proposal_Draft.docx permet d'identifier le principal concurrent de Silverline sur le programme Talon.
✅ Taille de l'archive : XXXXX octets
✅ Principal concurrent : (Nom figurant dans FY26_Cost_Proposal_Draft.docx)

⏱️ 4. Chronologie récapitulative (Timeline UTC)


Heure (UTC)	Action reconstituée	Artefact preuve
14:15:08	Accès au dossier interdit C:\Finance\Shared\Contracts	ShellBags (UsrClass.dat)
14:15:13	Ouverture du premier document : Talon_SOW_signed.pdf	Jump Lists (AutomaticDestinations)
14:16:26 – 14:19:15	Consultation de 4 autres contrats et grilles tarifaires	Jump Lists (AutomaticDestinations)
14:19:39 – 14:20:07	Création de l'archive Q3_Docs.7z sur le Bureau	$J (UsnJrnl) & $MFT
~14:21	Recherche Google : "how to send a large file"	Chrome History
14:23:07	Exfiltration de Q3_Docs.7z via WeTransfer	Chrome Cookies (creation_utc)
14:23:23	Effacement de l'historique des éléments récents (.lnk)	$J (UsnJrnl)
14:24:43	Suppression de Q3_Docs.7z vers la Corbeille ($RSCNEDU.7z)	$J (UsnJrnl) & $Recycle.Bin

