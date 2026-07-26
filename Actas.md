# Actas de reunión de trabajo

---

## Acta 001 — Reunión de planificación y diseño
**Fecha:** 11 de mayo de 2026
**Hora:** 9:00 AM — 12:00 PM
**Lugar:** Virtual / Estación de trabajo personal
**Integrante:** Duvan Camilo Ayala Leon
**Rol:** Ingeniero de infraestructura

### Objetivo de la reunión
Definir la arquitectura de red, seleccionar el bloque de direcciones IP
y planificar los servicios a implementar para SurConnect IT Solutions.

### Temas tratados

#### 1. Análisis de requerimientos
Se analizaron los 7 requerimientos del Gerente de TI:
- R1: Segmentación en zonas LAN, SERVIDORES y DMZ
- R2: Control de acceso SSH y RDP exclusivamente
- R3: Filtrado de contenido web por categorías
- R4: Plataforma de clientes y servidores
- R5: Autenticación centralizada con Active Directory
- R6: Servidor de distribución de software SMB
- R7: Servidor web corporativo en DMZ

#### 2. Diseño de la topología de red
Se definió la arquitectura con tres zonas de seguridad:
- pfSense como dispositivo de control de acceso central
- Windows Server 2019 para Active Directory y DNS en zona SERVIDORES
- Ubuntu Server para servidor web Apache en zona DMZ
- Windows 10 Pro como equipo cliente en zona LAN

#### 3. Selección del bloque de direccionamiento IP
Se seleccionó el bloque 172.16.0.0 y se aplicó subneteo VLSM:
- LAN: 172.16.0.0/17 — soporta 32.766 hosts
- SERVIDORES: 172.16.128.0/28 — 14 hosts
- DMZ: 172.16.128.16/29 — 6 hosts

#### 4. Selección de servicios por servidor
- pfSense: Firewall, Router, Proxy (Squid)
- Windows Server: Active Directory, DNS, File Server (SMB)
- Ubuntu: Apache HTTP/HTTPS
- Windows 10 Pro: Cliente del dominio dc.net

### Acuerdos y compromisos
| Actividad | Responsable | Fecha límite |
|---|---|---|
| Descargar ISOs de los sistemas operativos | Camilo | 16 mayo |
| Crear máquinas virtuales en VirtualBox | Camilo | 16 mayo |
| Configurar pfSense con las 4 interfaces | Camilo | 17 mayo |
| Instalar y configurar Windows Server | Camilo | 17 mayo |

### Avances registrados
- Topología de red diseñada y documentada
- Esquema de direccionamiento IP definido con subneteo VLSM
- Servicios asignados a cada servidor justificados

---

## Acta 002 — Reunión de montaje y preparación del entorno
**Fecha:** 16 de mayo de 2026
**Hora:** 2:00 PM — 8:00 PM
**Lugar:** Virtual / Estación de trabajo personal
**Integrante:** Duvan Camilo Ayal Leon
**Rol:** Ingeniero de infraestructura

### Objetivo de la reunión
Preparar el entorno virtualizado descargando los archivos ISO necesarios
y creando las máquinas virtuales en VirtualBox.

### Temas tratados

#### 1. Descarga de ISOs
Se descargaron los archivos de instalación:
- pfSense 2.7.2 Community Edition
- Windows Server 2019
- Ubuntu Server LTS
- Windows 10 Pro

#### 2. Creación de máquinas virtuales
Se crearon 4 máquinas virtuales en Oracle VirtualBox:
- pfSense con 4 adaptadores de red (NAT, red-lan, red-servidores, red-dmz)
- AD-DNS con adaptador en red-servidores
- Ubuntu con adaptador en red-dmz
- PC-Usuario con adaptador en red-lan

#### 3. Ajustes de configuración inicial
Se configuraron los recursos de cada VM:
- RAM y almacenamiento según los requisitos de cada sistema operativo
- Orden de arranque desde ISO para instalación
- Configuración de redes internas con nomenclatura estándar

### Acuerdos y compromisos
| Actividad | Responsable | Fecha límite |
|---|---|---|
| Instalar pfSense y configurar interfaces | Camilo | 17 mayo |
| Instalar Windows Server y configurar AD | Camilo | 17 mayo |
| Instalar Ubuntu y configurar Apache | Camilo | 17 mayo |
| Unir PC-Usuario al dominio dc.net | Camilo | 18 mayo |

### Avances registrados
- 4 máquinas virtuales creadas y listas para instalación
- ISOs descargados y montados en cada VM
- Redes internas configuradas correctamente en VirtualBox

---

## Acta 003 — Reunión de configuración de servicios (Parte 1)
**Fecha:** 17 de mayo de 2026
**Hora:** 8:00 AM — 11:00 PM
**Lugar:** Virtual / Estación de trabajo personal
**Integrante:** Duvan Camilo Ayala Leon
**Rol:** Ingeniero de infraestructura

### Objetivo de la reunión
Configurar todos los servicios principales de la infraestructura:
pfSense, Active Directory, DNS, Apache y reglas de firewall.

### Temas tratados

#### 1. Configuración de pfSense
- Instalación de pfSense 2.7.2
- Asignación de interfaces: WAN (em0), LAN (em1), SERVIDORES (em2), DMZ (em3)
- Configuración de IPs estáticas por zona
- Creación de reglas de firewall en interfaz LAN

#### 2. Configuración de Windows Server — Active Directory
- Instalación de AD DS y promoción a controlador de dominio
- Creación del dominio dc.net
- Creación de OUs: SurConnect → Usuarios y Soporte
- Creación de usuarios: cempleado@dc.net y csoporte@dc.net
- Configuración de GPOs: CMD bloqueado, Panel de Control bloqueado,
  cuenta invitado deshabilitada, políticas de contraseña y bloqueo

#### 3. Configuración de DNS
- Creación de zona dc.net en Windows Server DNS
- Registro A: dc.net → 172.16.128.18
- Registro A: www.dc.net → 172.16.128.18

#### 4. Configuración de Ubuntu — Servidor web
- Instalación de Apache2
- Creación de página corporativa SurConnect IT Solutions
- Habilitación de módulo SSL para HTTPS
- Configuración de UFW para puertos 80 y 443

### Acuerdos y compromisos
| Actividad | Responsable | Fecha límite |
|---|---|---|
| Instalar Squid y SquidGuard en pfSense | Camilo | 18 mayo |
| Configurar servidor SMB | Camilo | 18 mayo |
| Unir PC-Usuario al dominio | Camilo | 18 mayo |
| Validar todas las políticas y servicios | Camilo | 18 mayo |
| Elaborar Wiki en GitHub | Camilo | 18 mayo |
| Grabar video demostrativo | Camilo | 18 mayo |

### Avances registrados
- pfSense configurado con 4 interfaces y reglas de firewall
- Active Directory operativo con dominio dc.net, OUs y usuarios
- DNS resolviendo dc.net hacia 172.16.128.18
- Apache funcionando con HTTP y HTTPS en Ubuntu

---

## Acta 004 — Reunión de finalización y entrega
**Fecha:** 18 de mayo de 2026
**Hora:** 12:00 AM — 11:00 PM
**Lugar:** Virtual / Estación de trabajo personal
**Integrante:** Duvan Camilo Ayala Leon
**Rol:** Ingeniero de infraestructura

### Objetivo de la reunión
Completar la configuración de todos los servicios pendientes,
validar el funcionamiento de la infraestructura y elaborar
la documentación técnica para entrega.

### Temas tratados

#### 1. Unión de PC-Usuario al dominio
- Actualización de Windows 10 Home a Windows 10 Pro
- Configuración de DNS en PC-Usuario apuntando a 172.16.128.2
- Unión exitosa al dominio dc.net con credenciales Administrator

#### 2. Validación de GPOs
- Verificación de CMD bloqueado con cempleado
- Verificación de Panel de Control bloqueado con cempleado
- Configuración de GPO Restriccion-Software con Security Filtering diferenciado

#### 3. Configuración de servidor SMB
- Instalación de File Server en Windows Server
- Creación de carpeta compartida C:\Software
- Restricción de acceso exclusivamente a csoporte
- Verificación: csoporte accede, cempleado recibe acceso denegado

#### 4. Instalación de Squid y SquidGuard
- Instalación de Squid en pfSense vía Package Manager
- Instalación de SquidGuard para filtrado por categorías
- Creación de categoría "adultos" con dominios bloqueados
- Verificación: porn.com bloqueado correctamente

#### 5. Diagnóstico y resolución de falla de conectividad
- Identificación del problema: red_dmz vs red-dmz en VirtualBox
- Corrección de nomenclatura y configuración de netplan en Ubuntu
- Verificación: servidor web accesible desde PC-Usuario

#### 6. Bloqueo de herramientas de acceso remoto no autorizadas
- Regla de firewall bloqueando puerto 5938 (TeamViewer)
- Regla de firewall bloqueando puerto 7070 (AnyDesk)

#### 7. Delegación de permisos de desbloqueo a soporte
- Configuración en AD para que csoporte pueda desbloquear cuentas
- Permisos: Reset password, Read/Write lockoutTime en OU Usuarios

#### 8. Documentación técnica
- Elaboración de Wiki completa en GitHub con 11 páginas
- Capturas de pantalla de todos los servicios implementados
- Referencias en normas IEEE

### Acuerdos y compromisos
| Actividad | Responsable | Estado |
|---|---|---|
| Grabar video demostrativo 10 min | Camilo | Pendiente |
| Subir video al repositorio o enlace | Camilo | Pendiente |
| Entrega final del proyecto | Camilo | 18 mayo 23:00 |

### Avances registrados
- Infraestructura 100% operativa y validada
- Wiki técnica completa con capturas y referencias IEEE
- Todos los requerimientos R1-R7 cumplidos y documentados