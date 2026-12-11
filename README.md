<div align="center">

# 🟢 Hack The Box — Writeups by Arabot

**Resoluciones paso a paso · En español · Para principiantes**

[![Máquinas resueltas](https://img.shields.io/badge/Máquinas%20resueltas-38-00ff88?style=flat-square&logo=hackthebox&logoColor=white)](#)
[![Fácil](https://img.shields.io/badge/Fácil-33-00cc66?style=flat-square)](#-fácil)
[![Medio](https://img.shields.io/badge/Medio-5-ffb703?style=flat-square)](#-medio)
[![Autor](https://img.shields.io/badge/Autor-Arabot-ff6b35?style=flat-square&logo=github&logoColor=white)](https://github.com/Caan31)

> *"La mejor forma de aprender hacking es hackeando — y documentándolo."*

</div>

---

## ¿Qué encontrarás aquí?

Writeups de máquinas **retiradas** de [Hack The Box](https://www.hackthebox.com/) resueltas desde cero. Cada resolución sigue la misma estructura:

**Reconocimiento → Enumeración → Explotación → Escalada de privilegios → Lección aprendida**

Todas las máquinas incluyen **capturas de pantalla reales** de cada paso. El objetivo es que entiendas **por qué** funciona cada técnica, no solo el qué.

> ⚠️ Solo se publican writeups de máquinas **retiradas** de HTB, respetando las normas de la plataforma.

---

## 🗂️ Estructura del repositorio

```
HackTheBox-Writeups-by-Arabot/
├── README.md
└── facil/
    ├── ACCESS/    → Access_Writeup.md  + Imagenes/
    ├── ACTIVE/    → Active_Writeup.md  + Imagenes/
    ├── BABY/      → Baby_Writeup.md    + Imagenes/
    ├── BASH/      → Bashed_Writeup.md  + Imagenes/
    ├── BASTION/   → Bastion_Writeup.md + Imagenes/
    ├── CAP/       → Cap_Writeup.md     + Imagenes/
    ├── CICADA/    → Cicada_Writeup.md  + Imagenes/
    ├── DELIVERY/  → Delivery_Writeup.md + Imagenes/
    ├── DRIVER/    → Driver_Writeup.md  + Imagenes/
    ├── ESCAPETWO/ → EscapeTwo_Writeup.md + Imagenes/
    ├── FLUFFY/    → Fluffy_Writeup.md  + Imagenes/
    ├── GRANDPA/   → Grandpa_Writeup.md + Imagenes/
    ├── IRKED/     → Irked_Writeup.md   + Imagenes/
    ├── JERRY/     → Jerry_Writeup.md   + Imagenes/
    ├── KEEPER/    → Keeper_Writeup.md  + Imagenes/
    ├── KNIFE/     → Knife_Writeup.md   + Imagenes/
    ├── LAME/      → Lame_Writeup.md    + Imagenes/
    ├── LEGACY/    → Legacy_Writeup.md  + Imagenes/
    ├── LOVE/      → Love_Writeup.md    + Imagenes/
    ├── MIRAI/     → Mirai_Writeup.md   + Imagenes/
    ├── NETMON/    → Netmon_Writeup.md  + Imagenes/
    ├── NIBBLES/   → Nibbles_Writeup.md + Imagenes/
    ├── PREVISE/   → Previse_Writeup.md + Imagenes/
    ├── REMOTE/       → Remote_Writeup.md       + Imagenes/
    ├── RETURN/       → Return_Writeup.md       + Imagenes/
    ├── SAUNA/        → Sauna_Writeup.md        + Imagenes/
    ├── SCRIPTKIDDIE/ → ScriptKiddie_Writeup.md + Imagenes/
    ├── SHOCKER/      → Shocker_Writeup.md      + Imagenes/
    ├── SPECTRA/      → Spectra_Writeup.md      + Imagenes/
    ├── TIMELAPSE/    → Timelapse_Writeup.md    + Imagenes/
    ├── TOOLBOX/      → Toolbox_Writeup.md      + Imagenes/
    ├── TRICK/        → Trick_Writeup.md        + Imagenes/
    └── VALIDATION/   → Validation_Writeup.md   + Imagenes/
└── medio/
    ├── ADMINISTRATOR/ → Administrator_Writeup.md + Imagenes/
    ├── APOCALYST/     → Apocalyst_Writeup.md     + Imagenes/
    ├── BOLT/          → Bolt_Writeup.md          + Imagenes/
    ├── CHAOS/         → Chaos_Writeup.md         + Imagenes/
    └── CRAFT/         → Craft_Writeup.md         + Imagenes/
```

---

## 🟢 Fácil

> Máquinas ideales para empezar en HTB. Técnicas fundamentales de pentesting.

| # | Máquina | SO | Técnicas principales | Writeup |
|:-:|---------|:--:|---------------------|:-------:|
| 1 | **Access** | 🪟 | Nmap · FTP anónimo · Base de datos Access (`.mdb` con `mdbtools`) · ZIP con contraseña reutilizada · PST de Outlook (`readpst`) · Telnet · Credenciales cacheadas de `runas /savecred` → Administrator | [📄 Ver](./facil/ACCESS/Access_Writeup.md) |
| 2 | **Active** | 🪟 | Nmap · `enum4linux` · SMB anónimo (share `Replication`) · **GPP cpassword** (`Groups.xml` + `gpp-decrypt`) · **Kerberoasting** (`GetUserSPNs`) sobre el SPN de Administrator · John · Pass-the-password (`psexec`) → SYSTEM | [📄 Ver](./facil/ACTIVE/Active_Writeup.md) |
| 3 | **Baby** | 🪟 | Nmap · Enumeración LDAP anónima · Contraseña inicial filtrada en `description` de grupo · Password spraying (`crackmapexec`) · Reset de contraseña caducada · Abuso de **`SeBackupPrivilege`** (Backup Operators) · **Shadow Copy** (`diskshadow`) → `ntds.dit` · `secretsdump` → SYSTEM | [📄 Ver](./facil/BABY/Baby_Writeup.md) |
| 4 | **Bashed** | 🐧 | Nmap · Gobuster · Webshell `phpbash.php` · Sudo `scriptmanager` · CRON job hijacking → root | [📄 Ver](./facil/BASH/Bashed_Writeup.md) |
| 5 | **Bastion** | 🪟 | Nmap · SMB `guest` (recurso `Backups` R/W) · Montaje remoto de `.vhd` con 7-Zip sin descargarlo · `secretsdump` (SAM/SYSTEM) · Hashcat → SSH · mRemoteNG (credenciales cifradas) · `mremoteng_decrypt` → Administrator | [📄 Ver](./facil/BASTION/Bastion_Writeup.md) |
| 6 | **Cap** | 🐧 | Nmap · **IDOR** en `/data/<id>` · Análisis de PCAP en Wireshark · Credenciales FTP en claro · `cap_setuid` sobre Python → root | [📄 Ver](./facil/CAP/Cap_Writeup.md) |
| 7 | **Cicada** | 🪟 | Nmap · Active Directory (`cicada.htb`) · SMB anónimo con contraseña por defecto filtrada · `--rid-brute` · Password spraying · Contraseña filtrada en `description` (rpcclient) · Script de backup con credencial en claro · Abuso de **`SeBackupPrivilege`** → `secretsdump` → Administrator | [📄 Ver](./facil/CICADA/Cicada_Writeup.md) |
| 8 | **Delivery** | 🐧 | Nmap · osTicket + Mattermost (verificación de email vía buzón de ticket) · Credenciales filtradas en chat interno · LinPEAS · `config.json` de Mattermost · MySQL · Hashcat (`best66`) + John → root | [📄 Ver](./facil/DELIVERY/Delivery_Writeup.md) |
| 9 | **Driver** | 🪟 | Nmap · Credenciales por defecto (`admin:admin`) · Fichero `.scf` → captura de hash NTLMv2 con **Responder** · John · Evil-WinRM · WinPEAS · **PrintNightmare (CVE-2021-1675)** → Administrator | [📄 Ver](./facil/DRIVER/Driver_Writeup.md) |
| 10 | **EscapeTwo** | 🪟 | Nmap · Active Directory (`sequel.htb`) · Credenciales filtradas en hojas de cálculo (`Accounting Department`) · MSSQL (`sa`) · `xp_cmdshell` → reverse shell · Fichero `sql-Configuration.INI` filtrado · Password spraying · BloodHound (`WriteOwner`) · PowerView (`ResetPassword`) · **ADCS ESC4** (`certipy-ad`) → Administrator | [📄 Ver](./facil/ESCAPETWO/EscapeTwo_Writeup.md) |
| 11 | **Fluffy** | 🪟 | Nmap · Active Directory (`fluffy.htb`) · **CVE-2025-24071** (fuga NTLM vía `.library-ms`) · Responder · Hashcat (NetNTLMv2) · Abuso de ACLs (`bloodyAD`) · **Shadow Credentials** (`certipy-ad`) · Evil-WinRM · **ESC16** (ADCS) → Administrator | [📄 Ver](./facil/FLUFFY/Fluffy_Writeup.md) |
| 12 | **Grandpa** | 🪟 | Nmap · IIS 6.0 · WebDAV · **CVE-2017-7269** (`ScStoragePathFromUrl`) · `SeImpersonatePrivilege` · `churrasco.exe` → SYSTEM | [📄 Ver](./facil/GRANDPA/Grandpa_Writeup.md) |
| 13 | **Irked** | 🐧 | Nmap · UnrealIRCd 3.2.8.1 backdoor · Esteganografía con `steghide` · SUID binario `viewuser` → root | [📄 Ver](./facil/IRKED/Irked_Writeup.md) |
| 14 | **Jerry** | 🪟 | Nmap · Apache Tomcat · Credenciales por defecto · Despliegue WAR · Reverse shell JSP → SYSTEM | [📄 Ver](./facil/JERRY/Jerry_Writeup.md) |
| 15 | **Keeper** | 🐧 | Nmap · Request Tracker (credenciales por defecto) · **CVE-2023-32784** (KeePass memory dump) · Clave PuTTY `.ppk` → root | [📄 Ver](./facil/KEEPER/Keeper_Writeup.md) |
| 16 | **Knife** | 🐧 | Nmap · `whatweb` · **PHP 8.1.0-dev backdoor** (`User-Agentt: zerodium…`) · Sudo `knife exec` (GTFOBins) → root | [📄 Ver](./facil/KNIFE/Knife_Writeup.md) |
| 17 | **Lame** | 🐧 | Nmap · Samba 3.0.20 · **CVE-2007-2447** (Username Map Script) · Explotación manual desde `smbclient` → root directo | [📄 Ver](./facil/LAME/Lame_Writeup.md) |
| 18 | **Legacy** | 🪟 | Nmap · SMB · Windows XP · **MS08-067** (CVE-2008-4250, NetAPI Buffer Overflow) · Metasploit → SYSTEM directo | [📄 Ver](./facil/LEGACY/Legacy_Writeup.md) |
| 19 | **Love** | 🪟 | Nmap · Certificado SSL (virtual host) · wfuzz · **SSRF** · Voting System 1.0 RCE · **`AlwaysInstallElevated`** · msfvenom MSI → SYSTEM | [📄 Ver](./facil/LOVE/Love_Writeup.md) |
| 20 | **Mirai** | 🐧 | Nmap · Raspberry Pi · Pi-hole · **Credenciales por defecto** (`pi:raspberry`) · `sudo NOPASSWD: ALL` · Recuperación forense con `strings` → root | [📄 Ver](./facil/MIRAI/Mirai_Writeup.md) |
| 21 | **Netmon** | 🪟 | Nmap · FTP anónimo · Backup de PRTG (`PRTG Configuration.old.bak`) · Credenciales en claro · **CVE-2018-9276** (command injection) · `psexec` → SYSTEM | [📄 Ver](./facil/NETMON/Netmon_Writeup.md) |
| 22 | **Nibbles** | 🐧 | Nmap · Gobuster · Nibbleblog 4.0.3 · Credenciales por defecto (`admin:nibbles`) · **Arbitrary File Upload** (plugin *My image*) · Reverse shell · `sudo NOPASSWD` sobre ruta inexistente → root | [📄 Ver](./facil/NIBBLES/Nibbles_Writeup.md) |
| 23 | **Previse** | 🐧 | Nmap · Gobuster · Burp Suite · **Forced Browsing** (bypass 302) · Creación de cuenta vía `accounts.php` · `siteBackup.zip` · **Command Injection** en `logs.php` · Hashcat (`$1$` MD5 crypt) · `sudo` + **PATH Hijacking** → root | [📄 Ver](./facil/PREVISE/Previse_Writeup.md) |
| 24 | **Remote** | 🪟 | Nmap · **NFS anónimo** (`/site_backups`) · Base de datos **Umbraco CMS** (`Umbraco.sdf`) filtrada · John sobre hash SHA1 · **Umbraco 7.12.4 Authenticated RCE** (XSLT/C#) · Reverse shell (Nishang) · **TeamViewer** — descifrado AES con clave hardcodeada → Administrator | [📄 Ver](./facil/REMOTE/Remote_Writeup.md) |
| 25 | **Return** | 🪟 | Nmap · Active Directory (`return.local`) · Panel web de impresora · **Rogue LDAP Server** (captura de credenciales en claro) · `crackmapexec` + `evil-winrm` · Grupo **Server Operators** · `sc.exe config binPath` (service hijacking) → SYSTEM | [📄 Ver](./facil/RETURN/Return_Writeup.md) |
| 26 | **Sauna** | 🪟 | Nmap · Active Directory (`EGOTISTICAL-BANK.LOCAL`) · Enumeración LDAP anónima · OSINT web (plantilla de empleados) · `kerbrute` · **AS-REP Roasting** (`GetNPUsers`) · AutoLogon (WinPEAS) · BloodHound · **DCSync** (`secretsdump`) → SYSTEM | [📄 Ver](./facil/SAUNA/Sauna_Writeup.md) |
| 27 | **ScriptKiddie** | 🐧 | Nmap · Flask/Werkzeug (5000) · **CVE-2020-7384** (msfvenom APK template injection) · Reverse shell · Pivot vía inyección en log (`scanlosers.sh`) · `sudo NOPASSWD` + `msfconsole` → root | [📄 Ver](./facil/SCRIPTKIDDIE/ScriptKiddie_Writeup.md) |
| 28 | **Shocker** | 🐧 | Nmap · Wfuzz (dir + ext) · Apache `mod_cgi` · **Shellshock (CVE-2014-6271)** vía `User-Agent` en `/cgi-bin/user.sh` · Reverse shell · `sudo NOPASSWD` sobre `perl` (GTFOBins) → root | [📄 Ver](./facil/SHOCKER/Shocker_Writeup.md) |
| 29 | **Spectra** | 🐧 | Nmap · Virtual host `spectra.htb` · Directory listing · `wp-config.php.save` filtrado · Reutilización de credenciales en WordPress admin · Editor de plugins (RCE) · Reverse shell · ChromeOS/Upstart · Job `initctl` escribible (`chmod u+s`) → root | [📄 Ver](./facil/SPECTRA/Spectra_Writeup.md) |
| 30 | **Timelapse** | 🪟 | Nmap · Active Directory (`timelapse.htb`) · SMB anónimo (`guest`) · ZIP + certificado `.pfx` crackeados en cadena (John) · Autenticación por certificado en WinRM · Historial de PowerShell filtrado · BloodHound (`ReadLAPSPassword`) · **LAPS** → Administrator | [📄 Ver](./facil/TIMELAPSE/Timelapse_Writeup.md) |
| 31 | **Toolbox** | 🪟 | Nmap · Virtual host `admin.megalogistic.com` · **PostgreSQL SQL Injection** (stacked queries) · RCE vía `COPY FROM PROGRAM` · Reverse shell · Pivot a Boot2Docker (`docker:tcuser`) · Carpeta compartida `/c` de Docker Toolbox · Robo de clave SSH de Administrator → Administrator | [📄 Ver](./facil/TOOLBOX/Toolbox_Writeup.md) |
| 32 | **Trick** | 🐧 | Nmap · Transferencia de zona DNS (AXFR) · **SQL Injection** en login · Credencial expuesta vía DevTools · Fuzzing de subdominios (`wfuzz`) · **LFI** (traversal `....//`) → clave SSH · Abuso de `sudo` sobre `fail2ban` (`actionban`) → root | [📄 Ver](./facil/TRICK/Trick_Writeup.md) |
| 33 | **Validation** | 🐧 | Nmap · **SQL Injection** en formulario de registro (`country`) · Error-based (ruta absoluta filtrada) · RCE vía `UNION SELECT ... INTO OUTFILE` (webshell) · Reverse shell · Credenciales de `config.php` reutilizadas en `su root` → root | [📄 Ver](./facil/VALIDATION/Validation_Writeup.md) |

---

## 🟡 Medio

> Máquinas que exigen encadenar varias técnicas y ser más metódico en la enumeración.

| # | Máquina | SO | Técnicas principales | Writeup |
|:-:|---------|:--:|---------------------|:-------:|
| 1 | **Administrator** | 🪟 | Nmap · `kerbrute` · BloodHound (abuso de ACLs encadenado: `GenericAll`/`ForceChangePassword`/`GenericWrite`) · FTP → base de datos **Password Safe** crackeada · **Kerberoasting dirigido** (`targetedKerberoast.py`) · **DCSync** (`secretsdump`) → SYSTEM | [📄 Ver](./medio/ADMINISTRATOR/Administrator_Writeup.md) |
| 2 | **Apocalyst** | 🐧 | Nmap · Gobuster · CeWL (diccionario propio) · Wfuzz (página oculta) · Esteganografía `steghide` (diccionario de contraseñas oculto) · WPScan (enumeración + fuerza bruta) · WordPress Theme Editor RCE · `/etc/passwd` escribible → root | [📄 Ver](./medio/APOCALYST/Apocalyst_Writeup.md) |
| 3 | **Bolt** | 🐧 | Nmap · Gobuster (vhosts) · Análisis manual de imagen Docker (capas) · SQLite · Invite code hardcodeado en el código fuente · **SSTI ciego en Jinja2** → RCE · Passbolt (secretos PGP) · Clave privada PGP filtrada en extensión de Chrome · John/`gpg2john` → root | [📄 Ver](./medio/BOLT/Bolt_Writeup.md) |
| 4 | **Chaos** | 🐧 | Nmap · Vhost fuzzing · WordPress (post protegido con credenciales filtradas) · Cliente IMAP (Claws Mail) · Cifrado AES casero + Base64 · **LaTeX Injection** (`\write18`) → RCE · Escape de `rbash` (GTFOBins `tar`) · PATH hijacking · Robo de perfil Firefox + `firefox_decrypt` → root | [📄 Ver](./medio/CHAOS/Chaos_Writeup.md) |
| 5 | **Craft** | 🐧 | Nmap · Subdominios (`api`/`gogs.craft.htb`) · Minería de historial de commits en **Gogs** → credenciales filtradas + **inyección `eval()`** en API REST · Pivote a MySQL vía script transferido en base64 · Clave SSH filtrada en repo privado · **HashiCorp Vault** (rol SSH OTP `root_otp`) → root | [📄 Ver](./medio/CRAFT/Craft_Writeup.md) |

---

## 🎯 Por técnica

Si te interesa una vulnerabilidad concreta, aquí tienes el atajo:

| Categoría | Máquina(s) |
|-----------|------------|
| **CVEs clásicas** | [Grandpa](./facil/GRANDPA/Grandpa_Writeup.md) (CVE-2017-7269) · [Irked](./facil/IRKED/Irked_Writeup.md) / [Lame](./facil/LAME/Lame_Writeup.md) (CVE-2007-2447) · [Legacy](./facil/LEGACY/Legacy_Writeup.md) (MS08-067) · [Keeper](./facil/KEEPER/Keeper_Writeup.md) (CVE-2023-32784) · [Netmon](./facil/NETMON/Netmon_Writeup.md) (CVE-2018-9276) · [ScriptKiddie](./facil/SCRIPTKIDDIE/ScriptKiddie_Writeup.md) (CVE-2020-7384) · [Shocker](./facil/SHOCKER/Shocker_Writeup.md) (CVE-2014-6271 / Shellshock) · [Driver](./facil/DRIVER/Driver_Writeup.md) (CVE-2021-1675 / PrintNightmare) · [Fluffy](./facil/FLUFFY/Fluffy_Writeup.md) (CVE-2025-24071, fuga NTLM vía `.library-ms`) |
| **Active Directory** | [Return](./facil/RETURN/Return_Writeup.md) (rogue LDAP + Server Operators) · [Fluffy](./facil/FLUFFY/Fluffy_Writeup.md) (abuso de ACLs con `bloodyAD`, Shadow Credentials) · [Sauna](./facil/SAUNA/Sauna_Writeup.md) (AS-REP Roasting, AutoLogon, DCSync) · [Active](./facil/ACTIVE/Active_Writeup.md) (GPP cpassword, Kerberoasting) · [Baby](./facil/BABY/Baby_Writeup.md) (SeBackupPrivilege, Shadow Copy, NTDS.dit) · [Cicada](./facil/CICADA/Cicada_Writeup.md) (RID brute-forcing, `description` filtrado, SeBackupPrivilege) · [EscapeTwo](./facil/ESCAPETWO/EscapeTwo_Writeup.md) (abuso de ACLs `WriteOwner`, ADCS ESC4) · [Timelapse](./facil/TIMELAPSE/Timelapse_Writeup.md) (certificado `.pfx`, LAPS) · [Administrator](./medio/ADMINISTRATOR/Administrator_Writeup.md) (cadena de abuso de ACLs vía BloodHound, Kerberoasting dirigido, DCSync) |
| **ADCS / ESC attacks** | [Fluffy](./facil/FLUFFY/Fluffy_Writeup.md) (**ESC16** — extensión de seguridad deshabilitada en la CA) · [EscapeTwo](./facil/ESCAPETWO/EscapeTwo_Writeup.md) (**ESC4** — control total sobre la plantilla `DunderMifflinAuthentication`) |
| **Credenciales por defecto / débiles** | [Jerry](./facil/JERRY/Jerry_Writeup.md) (Tomcat) · [Keeper](./facil/KEEPER/Keeper_Writeup.md) (Request Tracker) · [Mirai](./facil/MIRAI/Mirai_Writeup.md) (Raspberry Pi) · [Netmon](./facil/NETMON/Netmon_Writeup.md) (patrón `Base+Año`) · [Nibbles](./facil/NIBBLES/Nibbles_Writeup.md) (`admin:nibbles`) · [Toolbox](./facil/TOOLBOX/Toolbox_Writeup.md) (Boot2Docker `docker:tcuser`) · [Driver](./facil/DRIVER/Driver_Writeup.md) (`admin:admin`) · [Baby](./facil/BABY/Baby_Writeup.md) (contraseña inicial filtrada en LDAP) · [Cicada](./facil/CICADA/Cicada_Writeup.md) (contraseña por defecto filtrada en nota de RR.HH. vía SMB anónimo) |
| **Backdoors en software** | [Irked](./facil/IRKED/Irked_Writeup.md) (UnrealIRCd) · [Knife](./facil/KNIFE/Knife_Writeup.md) (PHP 8.1.0-dev) |
| **Web exploitation** | [Bashed](./facil/BASH/Bashed_Writeup.md) (phpbash) · [Jerry](./facil/JERRY/Jerry_Writeup.md) (Tomcat WAR) · [Grandpa](./facil/GRANDPA/Grandpa_Writeup.md) (WebDAV) · [Cap](./facil/CAP/Cap_Writeup.md) (IDOR) · [Love](./facil/LOVE/Love_Writeup.md) (SSRF + RCE) · [Netmon](./facil/NETMON/Netmon_Writeup.md) (PRTG command injection) · [Nibbles](./facil/NIBBLES/Nibbles_Writeup.md) (Nibbleblog file upload) · [Previse](./facil/PREVISE/Previse_Writeup.md) (forced browsing + command injection) · [Return](./facil/RETURN/Return_Writeup.md) (rogue LDAP + service hijack) · [ScriptKiddie](./facil/SCRIPTKIDDIE/ScriptKiddie_Writeup.md) (Flask wrapper + msfvenom) · [Shocker](./facil/SHOCKER/Shocker_Writeup.md) (Shellshock CGI) · [Toolbox](./facil/TOOLBOX/Toolbox_Writeup.md) (PostgreSQL SQLi) · [Validation](./facil/VALIDATION/Validation_Writeup.md) (MySQL SQLi → webshell) · [Delivery](./facil/DELIVERY/Delivery_Writeup.md) (osTicket + Mattermost, verificación de email cruzada) · [Driver](./facil/DRIVER/Driver_Writeup.md) (subida de fichero malicioso) · [Trick](./facil/TRICK/Trick_Writeup.md) (SQLi + LFI) · [Remote](./facil/REMOTE/Remote_Writeup.md) (Umbraco CMS Authenticated RCE vía XSLT/C#) · [EscapeTwo](./facil/ESCAPETWO/EscapeTwo_Writeup.md) (MSSQL `xp_cmdshell` vía credencial `sa`) · [Apocalyst](./medio/APOCALYST/Apocalyst_Writeup.md) (WordPress Theme Editor RCE) · [Bolt](./medio/BOLT/Bolt_Writeup.md) (SSTI Jinja2 → RCE) · [Chaos](./medio/CHAOS/Chaos_Writeup.md) (LaTeX Injection → RCE) · [Craft](./medio/CRAFT/Craft_Writeup.md) (inyección `eval()` en API REST) |
| **SQL Injection** | [Toolbox](./facil/TOOLBOX/Toolbox_Writeup.md) (PostgreSQL stacked queries + `COPY FROM PROGRAM` → RCE) · [Validation](./facil/VALIDATION/Validation_Writeup.md) (MySQL `UNION SELECT ... INTO OUTFILE` → RCE) · [Trick](./facil/TRICK/Trick_Writeup.md) (bypass de login `' or 1=1-- -`) |
| **SSRF (Server-Side Request Forgery)** | [Love](./facil/LOVE/Love_Writeup.md) (File Scanner → servicio interno) |
| **Sudo abuse / GTFOBins** | [Bashed](./facil/BASH/Bashed_Writeup.md) (scriptmanager) · [Knife](./facil/KNIFE/Knife_Writeup.md) (`knife exec`) · [Mirai](./facil/MIRAI/Mirai_Writeup.md) (`NOPASSWD: ALL`) · [Nibbles](./facil/NIBBLES/Nibbles_Writeup.md) (`NOPASSWD` + path creation) · [Previse](./facil/PREVISE/Previse_Writeup.md) (`sudo` + PATH hijacking) · [ScriptKiddie](./facil/SCRIPTKIDDIE/ScriptKiddie_Writeup.md) (`sudo msfconsole` → `!bash`) · [Shocker](./facil/SHOCKER/Shocker_Writeup.md) (`sudo perl -e 'exec ...'`) · [Trick](./facil/TRICK/Trick_Writeup.md) (`sudo` sobre `fail2ban`) · [Chaos](./medio/CHAOS/Chaos_Writeup.md) (escape de `rbash` con `tar`) |
| **SUID / Linux Capabilities** | [Irked](./facil/IRKED/Irked_Writeup.md) (`viewuser`) · [Cap](./facil/CAP/Cap_Writeup.md) (`cap_setuid` en Python) · [Trick](./facil/TRICK/Trick_Writeup.md) (`chmod u+s /bin/bash` vía `fail2ban`) |
| **Privilege escalation Windows** | [Grandpa](./facil/GRANDPA/Grandpa_Writeup.md) (churrasco / SeImpersonate) · [Love](./facil/LOVE/Love_Writeup.md) (`AlwaysInstallElevated`) · [Netmon](./facil/NETMON/Netmon_Writeup.md) (servicio PRTG como SYSTEM) · [Return](./facil/RETURN/Return_Writeup.md) (Server Operators + `sc.exe binPath`) · [Access](./facil/ACCESS/Access_Writeup.md) (`runas /savecred` cacheado) · [Driver](./facil/DRIVER/Driver_Writeup.md) (PrintNightmare) · [Baby](./facil/BABY/Baby_Writeup.md) (`SeBackupPrivilege`/Backup Operators) · [Cicada](./facil/CICADA/Cicada_Writeup.md) (`SeBackupPrivilege`/Backup Operators → `reg save` + `secretsdump`) |
| **Análisis de red / PCAP** | [Cap](./facil/CAP/Cap_Writeup.md) (Wireshark + IDOR) |
| **Backups de sistema mal protegidos (recursos SMB)** | [Bastion](./facil/BASTION/Bastion_Writeup.md) (recurso `Backups` con escritura anónima, `.vhd` montado remotamente con 7-Zip) |
| **Esteganografía** | [Irked](./facil/IRKED/Irked_Writeup.md) (`steghide`) · [Apocalyst](./medio/APOCALYST/Apocalyst_Writeup.md) (`steghide`, diccionario de contraseñas oculto) |
| **Análisis forense / recuperación de datos** | [Mirai](./facil/MIRAI/Mirai_Writeup.md) (`strings` sobre `/dev/sdb`) · [Access](./facil/ACCESS/Access_Writeup.md) (`.mdb` con `mdbtools`, `.pst` con `readpst`) |
| **CRON job hijacking** | [Bashed](./facil/BASH/Bashed_Writeup.md) |
| **SMB enumeration & exploitation** | [Lame](./facil/LAME/Lame_Writeup.md) · [Legacy](./facil/LEGACY/Legacy_Writeup.md) · [Active](./facil/ACTIVE/Active_Writeup.md) (share `Replication` anónimo) · [Cicada](./facil/CICADA/Cicada_Writeup.md) (acceso `guest`, share `DEV` con script de backup) |
| **Permisos de ficheros del sistema mal configurados** | [Apocalyst](./medio/APOCALYST/Apocalyst_Writeup.md) (`/etc/passwd` con permisos 666 → root) |
| **SSTI (Server-Side Template Injection)** | [Bolt](./medio/BOLT/Bolt_Writeup.md) (Jinja2 ciego → RCE) |
| **LaTeX Injection** | [Chaos](./medio/CHAOS/Chaos_Writeup.md) (`\write18` → RCE) |
| **Análisis de imágenes Docker** | [Bolt](./medio/BOLT/Bolt_Writeup.md) (capas, código fuente y base de datos filtrados) |
| **Gestores de contraseñas / secretos** | [Keeper](./facil/KEEPER/Keeper_Writeup.md) (KeePass + clave PuTTY) · [Bolt](./medio/BOLT/Bolt_Writeup.md) (Passbolt, secretos PGP) · [Chaos](./medio/CHAOS/Chaos_Writeup.md) (gestor de contraseñas de Firefox) · [Craft](./medio/CRAFT/Craft_Writeup.md) (HashiCorp Vault, rol SSH OTP) · [Administrator](./medio/ADMINISTRATOR/Administrator_Writeup.md) (base de datos Password Safe `.psafe3`) · [Bastion](./facil/BASTION/Bastion_Writeup.md) (mRemoteNG, `mremoteng_decrypt`) |
| **LAPS (Local Administrator Password Solution)** | [Timelapse](./facil/TIMELAPSE/Timelapse_Writeup.md) (`ReadLAPSPassword` vía BloodHound → `netexec ldap -M laps`) |
| **Certificados cliente (.pfx) y autenticación WinRM por certificado** | [Timelapse](./facil/TIMELAPSE/Timelapse_Writeup.md) (`pfx2john` + John → `evil-winrm -c/-k`) |
| **Cracking en cadena de contenedores protegidos (ZIP/PFX)** | [Timelapse](./facil/TIMELAPSE/Timelapse_Writeup.md) (`zip2john` → `pfx2john`, ambos con rockyou) |
| **PATH hijacking** | [Previse](./facil/PREVISE/Previse_Writeup.md) (sudo + PATH) · [Chaos](./medio/CHAOS/Chaos_Writeup.md) (`rbash` con `PATH` restringido) |
| **FTP anónimo** | [Netmon](./facil/NETMON/Netmon_Writeup.md) · [Access](./facil/ACCESS/Access_Writeup.md) (backup `.mdb` + ZIP protegido) |
| **Cracking de hashes (John / Hashcat)** | [Previse](./facil/PREVISE/Previse_Writeup.md) (Hashcat `$1$` MD5 crypt) · [Delivery](./facil/DELIVERY/Delivery_Writeup.md) (Hashcat regla `best66` + John sobre bcrypt) · [Driver](./facil/DRIVER/Driver_Writeup.md) (John sobre hash NTLMv2) · [Active](./facil/ACTIVE/Active_Writeup.md) (John sobre hash TGS) · [Administrator](./medio/ADMINISTRATOR/Administrator_Writeup.md) (John sobre `.psafe3`, Hashcat modo 13100 sobre TGS) · [Remote](./facil/REMOTE/Remote_Writeup.md) (John sobre hash SHA1 de Umbraco) · [Bastion](./facil/BASTION/Bastion_Writeup.md) (Hashcat modo 1000 sobre hash NTLM extraído de SAM) |
| **Captura de hashes NTLM (Responder / `.scf`)** | [Driver](./facil/DRIVER/Driver_Writeup.md) (fichero `.scf` malicioso → Responder) · [Fluffy](./facil/FLUFFY/Fluffy_Writeup.md) (`.library-ms` malicioso → Responder, CVE-2025-24071) |
| **Shadow Credentials / abuso de certificados** | [Fluffy](./facil/FLUFFY/Fluffy_Writeup.md) (`msDS-KeyCredentialLink` vía `certipy-ad`, ESC16) |
| **Kerberoasting / AS-REP Roasting** | [Sauna](./facil/SAUNA/Sauna_Writeup.md) (`GetNPUsers`, hashcat modo 18200) · [Active](./facil/ACTIVE/Active_Writeup.md) (`GetUserSPNs` sobre el SPN de Administrator) · [Administrator](./medio/ADMINISTRATOR/Administrator_Writeup.md) (Kerberoasting dirigido vía `GenericWrite`) |
| **DCSync / abuso de replicación de AD** | [Sauna](./facil/SAUNA/Sauna_Writeup.md) (`GetChangesAll`/`GetChanges` → `secretsdump`) · [Administrator](./medio/ADMINISTRATOR/Administrator_Writeup.md) (`GetChanges`/`GetChangesAll` sobre una cuenta estándar) |
| **OSINT / enumeración de usuarios AD** | [Sauna](./facil/SAUNA/Sauna_Writeup.md) (LDAP anónimo + página web del equipo → diccionario de usuarios, `kerbrute`) · [Baby](./facil/BABY/Baby_Writeup.md) (LDAP anónimo → usuarios + política de contraseña) |
| **Transferencia de zona DNS (AXFR)** | [Trick](./facil/TRICK/Trick_Writeup.md) (filtra subdominio `preprod-payroll`) |
| **LFI (Local File Inclusion)** | [Trick](./facil/TRICK/Trick_Writeup.md) (bypass de filtro de traversal con `....//`) |
| **fail2ban privilege escalation** | [Trick](./facil/TRICK/Trick_Writeup.md) (`sudo` + escritura de grupo sobre `action.d` → `actionban` arbitrario) |
| **GPP cpassword** | [Active](./facil/ACTIVE/Active_Writeup.md) (`Groups.xml` + `gpp-decrypt`) |
| **Minería de historial de Git / control de versiones** | [Craft](./medio/CRAFT/Craft_Writeup.md) (credenciales y vulnerabilidad introducida en commits de Gogs) |
| **`eval()` / `exec()` injection** | [Craft](./medio/CRAFT/Craft_Writeup.md) (campo `abv` evaluado directamente como código Python) |
| **Pivoting contenedor → host real** | [Craft](./medio/CRAFT/Craft_Writeup.md) (credenciales de DB y clave SSH filtradas en el repo de infraestructura) |
| **Password spraying** | [Baby](./facil/BABY/Baby_Writeup.md) (contraseña inicial filtrada por LDAP contra toda la lista de usuarios) · [Cicada](./facil/CICADA/Cicada_Writeup.md) (contraseña por defecto rociada contra usuarios obtenidos por RID brute) |
| **SeBackupPrivilege / Backup Operators** | [Baby](./facil/BABY/Baby_Writeup.md) (`reg save` + Shadow Copy → `ntds.dit`) · [Cicada](./facil/CICADA/Cicada_Writeup.md) (`reg save hklm\sam hklm\system` → `secretsdump -sam -system LOCAL`) |
| **RID brute-forcing / enumeración de usuarios sin diccionario** | [Cicada](./facil/CICADA/Cicada_Writeup.md) (`netexec --rid-brute` + `kerbrute userenum`) |
| **Filtración de credenciales en atributos de AD** | [Cicada](./facil/CICADA/Cicada_Writeup.md) (contraseña en el campo `description` vía `rpcclient querydispinfo`) |
| **MSSQL abuse (`xp_cmdshell`, credenciales)** | [EscapeTwo](./facil/ESCAPETWO/EscapeTwo_Writeup.md) (`sa` filtrado en `.xlsx` → `xp_cmdshell` → reverse shell) |
| **Credenciales filtradas en documentos de Office (`.xlsx`/`.docx` como ZIP)** | [EscapeTwo](./facil/ESCAPETWO/EscapeTwo_Writeup.md) (`unzip` + `sharedStrings.xml` sin contraseña de apertura) |
| **Abuso de ACLs de AD (`WriteOwner`/`ResetPassword` con PowerView)** | [EscapeTwo](./facil/ESCAPETWO/EscapeTwo_Writeup.md) (`Set-DomainObjectOwner` + `Add-DomainObjectAcl` sobre `ca_svc`) |
| **Volume Shadow Copy (VSS) / `ntds.dit` extraction** | [Baby](./facil/BABY/Baby_Writeup.md) (`diskshadow` para sortear el bloqueo del fichero en uso) |
| **Abuso de ACLs de AD encadenado (BloodHound)** | [Administrator](./medio/ADMINISTRATOR/Administrator_Writeup.md) (`GenericAll`/`ForceChangePassword`/`GenericWrite` en cadena) |
| **NFS enumeration & exploitation** | [Remote](./facil/REMOTE/Remote_Writeup.md) (export `/site_backups` accesible para `everyone` → filtra la raíz web completa) |
| **Descifrado de credenciales con clave hardcodeada** | [Remote](./facil/REMOTE/Remote_Writeup.md) (TeamViewer 7, `SecurityPasswordAES` con clave/IV fijos y públicos) |

---

## 🔜 Próximamente

| Máquina | SO | Dificultad | Estado |
|---------|:--:|:----------:|:------:|
| Blue | 🪟 | Fácil | 📋 Pendiente |
| Devel | 🪟 | Fácil | 📋 Pendiente |

---

## 🗺️ ¿Por dónde empiezo?

Si vienes de DockerLabs y quieres dar el salto a HTB:

```
1. Crea tu cuenta en hackthebox.com (es gratis)
2. Conéctate a la VPN de HTB (Starting Point te guía)
3. Empieza con Legacy o Lame — son las más accesibles (un único exploit)
4. Sigue con Bashed, Jerry o Cap — añaden enumeración manual
5. Lee el writeup DESPUÉS de intentarlo tú solo
6. Ve subiendo de dificultad a tu ritmo
```

La diferencia principal con DockerLabs es que en HTB las máquinas son más realistas y necesitas conectarte por VPN. Pero si ya resuelves máquinas fáciles de DockerLabs, estás preparado.

---

## 📚 Más writeups

| Plataforma | Repositorio | Máquinas |
|-----------|-------------|:--------:|
| 🐋 DockerLabs | [Ver repositorio](https://github.com/Caan31/-DockerLabs-Writeups-by-Arabot) | 64 |
| 🟢 Hack The Box | Estás aquí | 38 |

---

<div align="center">

**¿Te ha ayudado algún writeup?** Dale una ⭐ — ayuda a que más gente lo encuentre.

[![GitHub](https://img.shields.io/badge/Más%20contenido-github.com/Caan31-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Caan31)
[![Blog](https://img.shields.io/badge/Blog-arabot.org-21759B?style=flat-square&logo=wordpress&logoColor=white)](https://arabot.org)

*Arabot · Aprendiendo en público · Ciberseguridad en español* 🇪🇸

</div>
