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


<img width="948" height="572" alt="image" src="https://github.com/user-attachments/assets/afdecb32-b5d0-48fa-9395-25cbd39c4378" />


## Configuración de Active Directory

### Dominio
- Nombre: dc.net
- Controlador de dominio: WIN-SEQ68JME237.dc.net

### Unidades organizativas
- SurConnect
  - Usuarios
  - Soporte

### Usuarios creados
| Usuario | Nombre | OU | Contraseña |
|---|---|---|---|
| cempleado@dc.net | Camilo Empleado | Usuarios | Password2024! |
| csoporte@dc.net | Carlos Soporte | Soporte | Password2024! |

### GPOs configuradas
| GPO | Configuración | Aplica a |
|---|---|---|
| GPO-Usuarios | CMD bloqueado, Panel de Control bloqueado | OU Usuarios |
| Default Domain Policy | Contraseña mínimo 10 caracteres, complejidad habilitada, bloqueo tras 3 intentos | Todo el dominio |
| Restriccion-Software | Instalación de software restringida | cempleado (Allow), csoporte (Deny) |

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