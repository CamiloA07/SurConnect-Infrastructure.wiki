# Montaje y configuración

## Entorno virtualizado
Se utilizó Oracle VirtualBox para crear y gestionar las máquinas virtuales. 
Cada VM fue conectada a redes internas independientes para simular la segmentación de zonas.

## Máquinas virtuales creadas

| VM | Sistema Operativo | Red VirtualBox | IP asignada |
|---|---|---|---|
| pfSense | pfSense 2.7.2 | NAT + red-lan + red-servidores + red-dmz | Múltiples |
| AD-DNS | Windows Server 2019 | red-servidores | 172.16.128.2 |
| Ubuntu-Web | Ubuntu Server | red-dmz | 172.16.128.18 |
| PC-Usuario | Windows 10 Pro | red-lan | DHCP |

<img width="598" height="487" alt="image" src="https://github.com/user-attachments/assets/0f678c64-c5ae-4ab2-a59e-4906cd1472bd" />


## Configuración de pfSense

### Interfaces configuradas
- em0 → WAN (NAT, DHCP)
- em1 → LAN (172.16.0.1/17)
- em2 → SERVIDORES (172.16.128.1/28)
- em3 → DMZ (172.16.128.17/29)

<img width="727" height="416" alt="image" src="https://github.com/user-attachments/assets/a11ca7e3-a569-4ec8-a498-43e3fd2ad506" />


### Reglas de firewall en LAN
- Permitir HTTPS (443) desde LAN hacia 172.16.128.18
- Bloquear puertos 1-21
- Permitir SSH (22) hacia red SERVIDORES
- Permitir RDP (3389) hacia red SERVIDORES
- Permitir tráfico LAN hacia servidor web DMZ
- Bloquear TeamViewer (5938)
- Bloquear AnyDesk (7070)


<img width="938" height="631" alt="image" src="https://github.com/user-attachments/assets/4f5e037f-6295-4ff2-a8cd-4f70d1b1cfe4" />



## Descripción de reglas de firewall

**Anti-Lockout Rule:** Regla automática de pfSense que garantiza que el 
administrador nunca pierda acceso al panel web (puertos 443 y 80). 
No se puede eliminar.

**Permitir LAN a servidor web DMZ:** Permite cualquier tráfico desde la 
red LAN hacia el servidor web Ubuntu (172.16.128.18). Necesaria para que 
los usuarios accedan al servidor web corporativo.

**Default allow LAN to any rule:** Regla por defecto de pfSense que permite 
todo el tráfico IPv4 desde la LAN hacia cualquier destino. 
Garantiza conectividad general de los usuarios.

**Default allow LAN IPv6 to any rule:** Igual que la anterior pero para 
tráfico IPv6.

**Permitir acceso web DMZ desde LAN:** Permite específicamente el puerto 443 
(HTTPS) desde la LAN hacia el servidor web. Documenta explícitamente 
el acceso seguro al servidor corporativo.

**Bloquear puertos no autorizados (1-21):** Bloquea todos los puertos del 1 
al 21 desde la LAN. Previene el uso de protocolos inseguros como FTP y Telnet 
que transmiten datos en texto plano sin cifrado.

**Permitir SSH a servidores:** Permite el puerto 22 (SSH) desde la LAN hacia 
la red de servidores (172.16.128.0/28). Solo administradores pueden conectarse 
remotamente por línea de comandos.

**Permitir RDP a servidores:** Permite el puerto 3389 (RDP) desde la LAN hacia 
la red de servidores. Permite administración remota gráfica del Windows Server.

**Bloquear TeamViewer (5938):** Bloquea el puerto 5938 usado por TeamViewer
desde cualquier origen hacia cualquier destino. Garantiza que ningún usuario
pueda usar TeamViewer como herramienta de acceso remoto no autorizado,
cumpliendo la política de R2.

**Bloquear AnyDesk (7070):** Bloquea el puerto 7070 usado por AnyDesk
desde cualquier origen hacia cualquier destino. Garantiza que ningún usuario
pueda usar AnyDesk como herramienta de acceso remoto no autorizado,
cumpliendo la política de R2.

## Configuración de Active Directory

### Dominio
- Nombre: dc.net
- Controlador de dominio: WIN-SEQ68JME237.dc.net

### Unidades organizativas
- SurConnect
  - Usuarios
  - Soporte

<img width="748" height="533" alt="image" src="https://github.com/user-attachments/assets/45d76f23-065a-40c8-98c9-f8eed8345f26" />


### Usuarios creados
| Usuario | Nombre | OU | Contraseña |
|---|---|---|---|
| cempleado@dc.net | Camilo Empleado | Usuarios | Password2024! |
| csoporte@dc.net | Carlos Soporte | Soporte | Password2024! |

<img width="750" height="275" alt="image" src="https://github.com/user-attachments/assets/fba37fed-2c33-4bca-86b8-3fb3870ccd39" />
<img width="750" height="461" alt="image" src="https://github.com/user-attachments/assets/72e3c1c5-6291-4c93-84ec-751ddd978a89" />


### GPOs configuradas
| GPO | Configuración | Aplica a |
|---|---|---|
| GPO-Usuarios | CMD bloqueado, Panel de Control bloqueado | OU Usuarios |
| Default Domain Policy | Contraseña mínimo 10 caracteres, complejidad habilitada, bloqueo tras 3 intentos | Todo el dominio |
| Restriccion-Software | Instalación de software restringida | cempleado (Allow), csoporte (Deny) |

<img width="917" height="617" alt="image" src="https://github.com/user-attachments/assets/b3ec51fd-bf8c-4457-8b5d-28d666b92099" />


## Configuración del servidor web Ubuntu

- Apache2 instalado y activo
- Módulo SSL habilitado con certificado autofirmado
- Virtual host configurado para dc.net
- Puerto 80 (HTTP) y 443 (HTTPS) habilitados en UFW

## Configuración del servidor SMB

- File Server instalado en Windows Server
- Carpeta compartida: \\172.16.128.2\Software
- Permisos: Solo csoporte tiene acceso de lectura
- cempleado recibe error de acceso denegado

## Configuración de Squid y SquidGuard

- Squid instalado como proxy en pfSense
- SquidGuard configurado con categoría "adultos"
- Dominios bloqueados: porn.com, xxx.com, adult.com
- Acceso denegado con mensaje de error corporativo