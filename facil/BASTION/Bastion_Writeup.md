# Bastion — Hack The Box (Writeup)

**Plataforma:** Hack The Box
**Dificultad:** Fácil
**SO:** Windows
**Autor de la máquina:** No confirmado en las capturas
**Fecha de resolución:** 11/12/2026
**Técnicas:** SMB anónimo · recursos compartidos de backup · montaje remoto de un VHD con 7-Zip · extracción de SAM/SYSTEM sin descargar el backup completo · `secretsdump` · cracking de NTLM con Hashcat · SSH · mRemoteNG (credenciales cifradas) · `mremoteng_decrypt` · WinRM

---

## 1. Reconocimiento

Ping inicial para confirmar conectividad y TTL:

![ping](./Imagenes/01-ping.png)

TTL 127 → objetivo Windows.

Escaneo completo de puertos con Nmap:

```
nmap -sS -Pn -vvv --min-rate 5000 --open -n -p- -oN AllPorts 10.129.136.29
```

![nmap todos los puertos](./Imagenes/02-nmap-allports.png)

13 puertos abiertos: 22, 135, 139, 445, 5985, 47001 y un rango de puertos RPC altos (49664-49670).

💡 Un **puerto 22/SSH abierto en un host Windows** es poco habitual y suele indicar un servicio OpenSSH para Windows instalado manualmente — una vía de acceso adicional a tener en cuenta además de SMB/WinRM.

Script propio de enumeración (`enum-nmap`) para resumir el resultado:

![enum-nmap](./Imagenes/03-enum-nmap-script.png)

---

## 2. Enumeración

Escaneo de versión y scripts sobre los puertos detectados:

```
nmap -sS -Pn -sCV -T5 -n -p22,135,139,445,5985,47001,49664,49665,49666,49667,49668,49669,49670 -oN Ports 10.129.136.29
```

![nmap sCV](./Imagenes/04-nmap-sCV.png)

Datos clave:
- **Windows Server 2016 Standard 14393**, nombre de equipo **BASTION**, grupo de trabajo `WORKGROUP` (no hay dominio Active Directory).
- `smb-security-mode`: **cuenta `guest` habilitada** y **firma de mensajes SMBv1 deshabilitada** (configuración insegura, aunque por defecto en versiones antiguas).

Comprobación de acceso anónimo/`guest` a los recursos compartidos con NetExec:

```
netexec smb 10.129.136.29 -u 'guest' -p '' --shares
```

![netexec shares](./Imagenes/05-netexec-smb-guest-shares.png)

El recurso **`Backups`** es accesible con permisos de **lectura y escritura** sin autenticación real.

Conexión al recurso con `smbclient`:

```
smbclient '//10.129.136.29/Backups' -U 'guest'
```

![smbclient backups](./Imagenes/06-smbclient-backups-share.png)

Dentro hay un `note.txt` y una carpeta `WindowsImageBackup`. Se descarga y se lee la nota:

![note.txt](./Imagenes/07-note-txt.png)

> *"Sysadmins: please don't transfer the entire backup file locally, the VPN to the subsidiary office is too slow."*

💡 Esta nota es la pista central de la máquina: el backup completo pesa varios GB y **no se debe descargar entero** — hay que trabajar sobre él de forma remota.

Explorando la estructura del backup se llega a dos archivos `.vhd` (discos virtuales) dentro de `WindowsImageBackup\L4mpje-PC\Backup 2019-02-22 124351\`:

![contenido WindowsImageBackup](./Imagenes/08-windowsimagebackup-contents.png)

Uno de los VHD pesa ~5 GB (una imagen completa del disco del sistema).

---

## 3. Acceso inicial

Conectado a la VPN de HTB:

![OpenVPN conectado](./Imagenes/09-openvpn-connected.png)

En vez de copiar el `.vhd` de 5 GB localmente (como pedía la nota que **no** se hiciera), se accede directamente al recurso compartido por la ruta UNC desde el explorador de Windows:

![explorador en el recurso Backups](./Imagenes/10-explorer-backup-share.png)

Se abre el archivo `.vhd` más grande **directamente con 7-Zip sobre la ruta de red**, sin copiarlo, tratándolo como un contenedor de archivos:

![7-Zip abriendo el VHD](./Imagenes/11-7zip-opening-vhd.png)

7-Zip monta el sistema de archivos NTFS interno del VHD y permite navegar por su contenido como si fuera un disco normal:

![raíz del VHD en 7-Zip](./Imagenes/12-7zip-vhd-root.png)

Se navega hasta `Windows\System32\config`, donde están las colmenas del registro:

![System32/config en 7-Zip](./Imagenes/13-7zip-system32-config.png)

🛠️ **¿Por qué funciona esto?** Un `.vhd` es solo un contenedor de bloques con un sistema de archivos NTFS dentro. 7-Zip sabe leer VHD/VHDX como si fueran archivos ZIP, así que puede listar y **extraer archivos individuales** (como `SAM` y `SYSTEM`, de apenas unos MB) sin necesidad de descargar ni montar el VHD completo de 5 GB. Esto resuelve exactamente la restricción impuesta por la nota de los sysadmins.

Se extraen únicamente `SAM` y `SYSTEM` y se sirven desde una máquina Windows auxiliar con un servidor HTTP en Python, descargándolos después por `wget`:

![wget SAM y SYSTEM](./Imagenes/14-wget-sam-system.png)

Con ambos archivos de registro en local, se extraen los hashes con Impacket:

```
secretsdump.py -sam SAM -system SYSTEM LOCAL
```

![secretsdump hashes locales](./Imagenes/15-secretsdump-local-hashes.png)

Se obtienen los hashes NTLM locales de `Administrator`, `Guest` y del usuario **`L4mpje`**.

🛠️ `secretsdump.py` (Impacket), con las opciones `-sam`/`-system` y el flag `LOCAL`, reconstruye y descifra la base de datos SAM usando la bootKey derivada de la colmena SYSTEM, sin necesidad de ejecutarlo contra la máquina en vivo.

Se intenta crackear el hash de `L4mpje` con Hashcat (modo 1000 = NTLM) contra `rockyou.txt`:

![hashcat iniciando](./Imagenes/16-hashcat-start.png)

![hashcat contraseña obtenida](./Imagenes/17-hashcat-cracked-password.png)

Contraseña en claro recuperada para `L4mpje`.

Con esa contraseña, se conecta por **SSH** (recordando que el puerto 22 estaba abierto):

```
ssh L4mpje@10.129.136.29
```

![ssh L4mpje](./Imagenes/18-ssh-l4mpje.png)

![shell como L4mpje](./Imagenes/19-shell-l4mpje.png)

Acceso confirmado como `L4mpje` en `BASTION`.

### Flag de usuario

![user.txt](./Imagenes/20-user-flag.png)

---

## 4. Escalada de privilegios

Enumerando el software instalado se localiza **mRemoteNG** en `Program Files (x86)`:

![mRemoteNG instalado](./Imagenes/21-mremoteng-installed.png)

mRemoteNG es un gestor de conexiones remotas (RDP/VNC/SSH…) que guarda sus credenciales cifradas en un archivo de configuración propio. Se consulta HackTricks para el procedimiento exacto:

![HackTricks mRemoteNG](./Imagenes/22-hacktricks-mremoteng.png)

Se localiza el archivo de configuración del usuario `L4mpje`:

![ubicación de confCons.xml](./Imagenes/23-confcons-xml-location.png)

```
C:\Users\L4mpje\AppData\Roaming\mRemoteNG\confCons.xml
```

Se vuelca su contenido:

![contenido de confCons.xml](./Imagenes/24-confcons-xml-content.png)

El XML contiene una conexión guardada con `Username="Administrator"` y un campo `Password` **cifrado**.

🛠️ **¿Por qué funciona esto?** mRemoteNG cifra las contraseñas guardadas con AES usando una clave derivada de una contraseña maestra (por defecto, una cadena fija conocida si el usuario no configuró ninguna propia). Existen herramientas públicas (`mremoteng_decrypt.py`) que replican ese esquema de cifrado para descifrar el campo `Password` del XML sin necesidad de conocer ninguna contraseña maestra personalizada.

Se descifra la contraseña con `mremoteng_decrypt.py`:

```
python3 mremoteng_decrypt.py -s <blob_cifrado_de_Password>
```

![mremoteng_decrypt](./Imagenes/25-mremoteng-decrypt.png)

Contraseña en claro obtenida para la cuenta `Administrator`.

Se valida la credencial contra WinRM con NetExec:

```
netexec winrm 10.129.136.29 -u 'administrator' -p '<contraseña_descifrada>'
```

![netexec winrm Pwn3d](./Imagenes/26-netexec-winrm-admin-pwned.png)

**`Pwn3d!`** — la credencial es válida y WinRM está disponible.

Shell interactiva con `evil-winrm`:

```
evil-winrm -u 'administrator' -p '<contraseña_descifrada>' -i 10.129.136.29
```

![evil-winrm Administrator](./Imagenes/27-evil-winrm-administrator-shell.png)

Acceso confirmado como `Administrator`.

---

## 5. Post-explotación y flags

- **user.txt**: obtenida en el escritorio de `L4mpje` tras el acceso por SSH.
- **root.txt**: obtenida en el escritorio de `Administrator` tras el acceso por `evil-winrm`.

![root.txt](./Imagenes/28-root-txt.png)

---

## 6. Lección aprendida y recomendaciones defensivas

Esta máquina demuestra cómo un recurso compartido de backup mal protegido puede exponer completamente un sistema, incluso sin poder (o querer) transferir los archivos de backup completos.

**Recomendaciones:**
- Nunca exponer recursos SMB con acceso anónimo/`guest` de lectura **y escritura**, especialmente si contienen backups completos del sistema.
- Restringir el acceso a los recursos de backup únicamente a cuentas de servicio autenticadas y con el mínimo privilegio necesario.
- No reutilizar contraseñas entre cuentas de servicio/backup y cuentas de usuario reales.
- Evitar almacenar credenciales en gestores de conexiones remotas (mRemoteNG, RDCMan) sin una contraseña maestra robusta y personalizada; mejor aún, usar un gestor de credenciales dedicado con cifrado fuerte.
- Forzar la firma de mensajes SMB y deshabilitar SMBv1 en todos los hosts.
- Aplicar políticas de contraseñas robustas: la contraseña de `L4mpje` cayó ante un diccionario público (`rockyou.txt`).

---

## 7. Flujo de ataque

```mermaid
flowchart TD
    A[Enumerar SMB con sesión guest/anónima] --> B{¿Recurso Backups<br/>accesible con lectura/escritura?}
    B -- No --> B1[Buscar otro vector]
    B -- Sí --> C[Leer note.txt:<br/>no descargar el backup completo]
    C --> D[Localizar archivos .vhd dentro de WindowsImageBackup]
    D --> E[Abrir el .vhd directamente con 7-Zip<br/>sobre la ruta UNC, sin copiarlo]
    E --> F[Extraer solo SAM y SYSTEM desde<br/>Windows/System32/config]
    F --> G[secretsdump.py -sam -system LOCAL<br/>→ hashes NTLM locales]
    G --> H[Hashcat -m 1000 + rockyou<br/>→ contraseña de L4mpje]
    H --> I[SSH como L4mpje → user.txt]
    I --> J{¿mRemoteNG instalado?}
    J -- No --> J1[Buscar otra vía de escalada]
    J -- Sí --> K[Leer confCons.xml:<br/>credencial cifrada de Administrator]
    K --> L[mremoteng_decrypt.py<br/>→ contraseña en claro]
    L --> M[netexec/evil-winrm como Administrator]
    M --> N[root.txt — Compromiso total]
```

---

*Writeup por [Arabot](https://github.com/Caan31) · Hack The Box · 2026*

*¿Te ha ayudado? Dale una ⭐ al repositorio.*
