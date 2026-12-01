# 📝 Write-Up : Critical Condition (TryHackMe) <https://tryhackme.com/room/criticalcondition>

**Rôle :** Detection Engineer  
**Cible :** Réseau de santé Cedar Hollow Health Network (CHHN)  
**Acteur de Menace :** WARD SPIDER  
**Objectif de la salle :** Prendre les règles Sigma brutes et fragiles fournies par l'équipe CSIRT (Jordan Blake) et les transformer en détections robustes ("Detection Engineering") capables de bloquer l'attaque et ses variantes (Red Team Bypass) sans générer de faux positifs dans l'infrastructure de l'hôpital.

---

## 📊 Réponses aux Questions de la Salle

* **Question 1 : What is the name of the script downloaded by the attacker using the VPN executable?**  
  👉 `st2.ps1` *(Extrait du code PowerShell encodé en Base64 dans le rapport d'incident : `http://192.168.99`)*

* **Question 2 : Which account ran the DCSync attack?**  
  👉 `svc_netgate`

* **Question 3 : When did the SMBexec execution happen?**  
  👉 `02/03/2026 03:47:33.000` *(Trouvé dans Splunk via la requête `index=* EventCode=7045 ServiceName=TVXR8F3K` et transposé au format strict DD/MM/YYYY HH:mm:ss.000)*

* **Question 4 : What is the parent command line that was responsible for deleting the shadow copies in the host?**  
  👉 `cmd.exe /Q /c echo <cmd> ^> \\127.0.0.1\ADMIN$\__1706930112.558359 2^>^&1 > C:\Windows\Temp\execute.bat` *(Wrapper de commande caractéristique d'Impacket SMBexec récupéré dans le champ ParentCommandLine sur Splunk)*

* **Question 5 : What is the first hostname on which persistence was installed?**  
  👉 `CHHN-PC03` *(Trouvé en triant par ordre chronologique le plus ancien les logs de création de service pointant vers le dossier Temp dans Splunk)*

---

## 🛡️ Les 5 Règles Sigma Finales (Validées à 100%)

### 📁 Pull Request #1 : Initial Access (VPN Exploitation)

* **Technique MITRE :** T1190 - Exploit Public-Facing Application
* **Logique :** Détecte si le processus de l'appliance VPN NetGate (`NetGateWorker.exe` ou ses agents compagnons du dossier `\NetGate\`) lance des interpréteurs de commandes ou des binaires d'installation.

```yaml
title: VPN Appliance Worker Process Spawns Suspicious Child Process
id: 4eb5804a-4827-4309-9e31-21ce8f52e873
status: experimental
description: Detects the NetGate Secure Access VPN appliance processes launching a command interpreter, living off the lot binary, or installer, consistent with post exploitation following an authentication bypass and remote code execution chain.
author: jordan-blake
logsource:
  product: windows
  category: process_creation
detection:
  selection:
    ParentImage|contains: '\NetGate\'
    Image|endswith:
      - '\cmd.exe'
      - '\powershell.exe'
      - '\pwsh.exe'
      - '\certutil.exe'
      - '\bitsadmin.exe'
      - '\msiexec.exe'
  condition: selection
```

---

### 📁 Pull Request #2 : Credential Access (DCSync)

* **Technique MITRE :** T1003.006 - DCSync
* **Logique :** Intercepte l'appel aux droits de réplication AD (EventID 4662, Masque `0x100`) par un compte autre que les contrôleurs de domaine légitimes (`DC-CHHN01$`, `DC-CHHN02$`) et le compte de synchronisation cloud de l'hôpital (`svc_dirsync`). Cela bloque l'abus sur `svc_netgate` ainsi que les usurpations via des comptes machines de stations de travail compromises.

```yaml
title: Directory Replication Rights Abused for DCSync Credential Theft
id: 14b2e79e-8b34-4e36-a097-900fef85f839
status: experimental
description: Detects a non domain controller principal invoking the Directory Replication Service Remote Protocol with both replication extended rights, consistent with a DCSync credential theft attack.
author: jordan-blake
logsource:
  product: windows
  service: security
detection:
  selection:
    EventID: 4662
    AccessMask: '0x100'
    Properties|contains:
      - '1131f6aa-9c07-11d1-f79f-00c04fc2dcd2' # DS-Replication-Get-Changes
      - '1131f6ad-9c07-11d1-f79f-00c04fc2dcd2' # DS-Replication-Get-Changes-All
  filter_legitimate_replication:
    SubjectUserName:
      - 'DC-CHHN01\$'
      - 'DC-CHHN02\$'
      - 'svc_dirsync'
  condition: selection and not filter_legitimate_replication
```

---

### 📁 Pull Request #3 : Lateral Movement (SMBexec Execution)

* **Technique MITRE :** T1021.002 - SMB Admin Shares / T1569.002 - Service Execution
* **Logique :** Isole la signature réseau locale unique d'Impacket/SMBexec (`127.0.0.1\ADMIN$`) lors de la création d'un service (EventID 7045 dans le journal *System*). Elle exclut l'outil interne de l'hôpital `ITOpsRemoteExec` uniquement s'il s'exécute sous son compte de confiance dédié `svc_itops_exec`.

```yaml
title: SMBExec Style Remote Service Execution Against Privileged Infrastructure
id: 4385ce2c-46a8-40ed-a32f-61ae9a3c7ec0
status: experimental
description: Detects the distinctive command wrapper and share reference pattern Impacket style SMBExec tooling uses when creating a temporary Windows service for remote command execution.
author: jordan-blake
logsource:
  product: windows
  service: system
detection:
  selection_service:
    EventID: 7045
  selection_wrapper:
    ServiceFileName|contains:
      - 'cmd.exe /Q /c'
      - '127.0.0.1\ADMIN\$'
  filter_legitimate_tool:
    AccountName: 'svc_itops_exec'
  condition: selection_service and selection_wrapper and not filter_legitimate_tool
```

---

### 📁 Pull Request #4 : Defense Evasion (Inhibit System Recovery)

* **Technique MITRE :** T1490 - Inhibit System Recovery
* **Logique :** Utilise le champ `OriginalFileName` pour bloquer la destruction des sauvegardes, empêchant l'attaquant de contourner la règle en renommant les utilitaires Windows (`vssadmin.exe`, `wmic.exe`, `wbadmin.exe`, `bcdedit.exe`). Elle intègre également `diskshadow.exe` et les scripts PowerShell ciblant la classe WMI `Win32_ShadowCopy`. L'agent légitime de l'hôpital (`CHHNBackupAgent.exe`) n'est toléré que s'il cible un volume précis via `/for=`.

```yaml
title: Backup Server Recovery Capability Deliberately Disabled
id: 5dbbc762-f0c3-4425-a570-23a59883d55b
status: experimental
description: Detects native tools, renamed binaries, or their PowerShell WMI equivalent being used to delete shadow copies, delete the backup catalog, or disable boot time recovery.
author: jordan-blake
logsource:
  product: windows
  category: process_creation
detection:
  selection_vssadmin:
    OriginalFileName: 'VSSADMIN.EXE'
    CommandLine|contains: 'delete shadows'
  selection_diskshadow:
    OriginalFileName: 'diskshadow.exe'
  selection_wmic:
    OriginalFileName: 'wmic.exe'
    CommandLine|contains: 'shadowcopy delete'
  selection_wbadmin:
    OriginalFileName: 'WBADMIN.EXE'
    CommandLine|contains: 'delete catalog'
  selection_bcdedit:
    OriginalFileName: 'bcdedit.exe'
    CommandLine|contains: 'recoveryenabled'
  selection_powershell_wmi:
    OriginalFileName:
      - 'PowerShell.EXE'
      - 'pwsh.dll'
    CommandLine|contains: 'Win32_ShadowCopy'
  filter_legitimate_agent:
    ParentImage|endswith: '\CHHNBackupAgent.exe'
    CommandLine|contains: '/for='
  condition: (1 of selection_*) and not filter_legitimate_agent
```

---

### 📁 Pull Request #5 : Mass Deployment Staging (Ransomware Prep)

* **Technique MITRE :** T1569.002 - Service Execution
* **Logique :** Surveille l'installation de services (EventID 7045) pointant vers des répertoires temporaires (`Temp`, `Public`) ou usurpant des processus critiques (`svchost.exe`, `spoolsv.exe`) hors de leur emplacement légitime (`System32`). 
* **Le pivot Splunk :** L'analyse des logs Splunk a mis en lumière 6 faux positifs générés par l'outil d'administration légitime `ITOpsRemoteExec` qui écrivait ses scripts temporaires dans `C:\Windows\Temp\`. L'extraction du log a montré qu'il communiquait exclusivement avec le serveur de stockage centralisé **`FS-ITOPS01`**, ce qui a permis d'écrire l'exclusion parfaite.

```yaml
title: Ransomware Payload Staged Fleet Wide via Remote Service Creation
id: 618ffb6f-c271-415a-b7fe-e8a8e28aee5a
status: experimental
description: Detects a payload masquerading as a core Windows process, or any binary staged from a classic living off the land directory, being installed as a remote service.
author: jordan-blake
logsource:
  product: windows
  service: system
detection:
  selection_event:
    EventID: 7045
  selection_paths:
    ServiceFileName|contains:
      - '\Windows\Temp\'
      - '\Users\Public\'
      - '\AppData\Local\Temp\'
  selection_masquerade:
    ServiceFileName|contains:
      - 'svchost.exe'
      - 'spoolsv.exe'
  filter_legitimate_system32:
    ServiceFileName|contains:
      - 'C:\Windows\System32\svchost.exe'
      - 'C:\Windows\System32\spoolsv.exe'
      - '"C:\Windows\System32\svchost.exe'
      - '"C:\Windows\System32\spoolsv.exe'
  filter_legitimate_itops:
    ServiceFileName|contains: 'FS-ITOPS01'
  filter_legitimate_patch:
    ServiceFileName|contains: 'C:\ProgramData\ITOpsPatch\'
    AccountName: 'svc_patchmgmt'
  condition: selection_event and (selection_paths or (selection_masquerade and not filter_legitimate_system32)) and not filter_legitimate_itops and not filter_legitimate_patch
```
