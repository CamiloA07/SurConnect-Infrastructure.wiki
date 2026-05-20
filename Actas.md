# Actas de reunión de trabajo

---

## Acta 001 — Reunión de planificación y diseño
**Fecha:** 11 de mayo de 2026
**Hora:** 9:00 AM — 12:00 PM
**Lugar:** Virtual
**Integrantes:** Andrés Daza, Santiago Ávila, Duvan Camilo Ayala León

### Objetivo de la reunión
Definir la arquitectura de red, seleccionar el bloque de direcciones IP
y planificar los servicios a implementar para SurConnect IT Solutions.

### Asistencia
| Integrante | Rol | Asistencia |
|---|---|---|
| Andrés Daza | Líder técnico y diseño de red | ✅ |
| Santiago Ávila | Configuración de Active Directory y GPOs | ✅ |
| Duvan Camilo Ayala León | Servidor web, SMB y documentación | ✅ |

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
Se seleccionó el bloque 192.168.0.0/16 y se aplicó subneteo VLSM:
- LAN: 192.168.0.0/18 — soporta 16.382 hosts
- SERVIDORES: 192.168.64.0/29 — 6 hosts
- DMZ: 192.168.64.8/29 — 6 hosts

#### 4. Distribución de roles del equipo
- Andrés Daza: Diseño de red, pfSense, firewall y filtrado web
- Santiago Ávila: Active Directory, GPOs y políticas de seguridad
- Duvan Camilo Ayala León: Servidor web Apache, SMB y documentación Wiki

### Acuerdos y compromisos
| Actividad | Responsable | Fecha límite |
|---|---|---|
| Descargar ISOs de los sistemas operativos | Todos | 16 mayo |
| Diseñar diagrama de topología | Andrés | 16 mayo |
| Planificar estructura de AD y GPOs | Santiago | 16 mayo |
| Planificar configuración de Apache y SMB | Duvan | 16 mayo |

### Avances registrados
- Topología de red diseñada y documentada
- Esquema de direccionamiento IP definido con subneteo VLSM
- Roles y responsabilidades distribuidos entre los integrantes

---

## Acta 002 — Reunión de montaje y preparación del entorno
**Fecha:** 16 de mayo de 2026
**Hora:** 2:00 PM — 8:00 PM
**Lugar:** Virtual
**Integrantes:** Andrés Daza, Santiago Ávila, Duvan Camilo Ayala León

### Objetivo de la reunión
Preparar el entorno virtualizado descargando los archivos ISO necesarios
y creando las máquinas virtuales en VirtualBox.

### Asistencia
| Integrante | Rol | Asistencia |
|---|---|---|
| Andrés Daza | Líder técnico y diseño de red | ✅ |
| Santiago Ávila | Configuración de Active Directory y GPOs | ✅ |
| Duvan Camilo Ayala León | Servidor web, SMB y documentación | ✅ |

### Temas tratados

#### 1. Descarga de ISOs
Se descargaron los archivos de instalación:
- pfSense 2.7.2 Community Edition
- Windows Server 2019
- Ubuntu Server LTS
- Windows 10 Pro

#### 2. Creación de máquinas virtuales
Se crearon 4 máquinas virtuales en Oracle VirtualBox:
- pfSense con 4 adaptadores de red
- Windows Server con adaptador en red de servidores
- Ubuntu con adaptador en red DMZ
- Windows 10 Pro con adaptador en red LAN

#### 3. Distribución de trabajo
- Andrés inició configuración de pfSense e interfaces
- Santiago preparó instalación de Windows Server
- Duvan preparó instalación de Ubuntu Server

### Acuerdos y compromisos
| Actividad | Responsable | Fecha límite |
|---|---|---|
| Configurar pfSense con interfaces y firewall | Andrés | 17 mayo |
| Instalar Windows Server y configurar AD | Santiago | 17 mayo |
| Instalar Ubuntu y configurar Apache y SMB | Duvan | 17 mayo |

### Avances registrados
- 4 máquinas virtuales creadas y listas para instalación
- ISOs descargados y montados en cada VM
- Redes internas configuradas correctamente en VirtualBox

---

## Acta 003 — Reunión de configuración de servicios
**Fecha:** 17 de mayo de 2026
**Hora:** 8:00 AM — 11:00 PM
**Lugar:** Virtual
**Integrantes:** Andrés Daza, Santiago Ávila, Duvan Camilo Ayala León

### Objetivo de la reunión
Configurar todos los servicios principales de la infraestructura
y validar la conectividad entre zonas.

### Asistencia
| Integrante | Rol | Asistencia |
|---|---|---|
| Andrés Daza | Líder técnico y diseño de red | ✅ |
| Santiago Ávila | Configuración de Active Directory y GPOs | ✅ |
| Duvan Camilo Ayala León | Servidor web, SMB y documentación | ✅ |

### Temas tratados

#### Andrés Daza
- Instalación y configuración de pfSense 2.7.2
- Asignación de interfaces WAN, LAN, SERVIDORES y DMZ
- Configuración de reglas de firewall
- Instalación de Squid y SquidGuard para filtrado web
- Bloqueo de TeamViewer (5938) y AnyDesk (7070)

#### Santiago Ávila
- Instalación de Windows Server 2019
- Configuración de Active Directory con dominio surconnect.local
- Creación de OUs: Empleados y SoporteTecnico
- Creación de usuarios de prueba
- Configuración de GPOs: CMD, Panel de Control, instalación de software,
  contraseña, bloqueo de cuenta e invitado

#### Duvan Camilo Ayala León
- Instalación de Ubuntu Server
- Configuración de Apache con HTTP y HTTPS
- Creación del portal corporativo SurConnect IT Solutions
- Configuración del servidor SMB restringido al grupo SoporteTecnico
- Configuración de DNS para resolución de adsa.net

### Acuerdos y compromisos
| Actividad | Responsable | Fecha límite |
|---|---|---|
| Validar GPOs con usuarios de prueba | Santiago | 18 mayo |
| Validar acceso web desde LAN | Duvan | 18 mayo |
| Validar filtrado web con SquidGuard | Andrés | 18 mayo |
| Elaborar Wiki en GitHub | Duvan | 18 mayo |
| Preparar guión del video | Andrés | 18 mayo |

### Avances registrados
- pfSense configurado con interfaces y reglas de firewall
- Active Directory operativo con dominio y usuarios
- Apache funcionando con HTTP y HTTPS
- Servidor SMB restringido correctamente

---

## Acta 004 — Reunión de finalización y entrega
**Fecha:** 18 de mayo de 2026
**Hora:** 10:00 AM — 11:00 PM
**Lugar:** Virtual
**Integrantes:** Andrés Daza, Santiago Ávila, Duvan Camilo Ayala León

### Objetivo de la reunión
Validar el funcionamiento completo de la infraestructura,
elaborar la documentación técnica y preparar el video de entrega.

### Asistencia
| Integrante | Rol | Asistencia |
|---|---|---|
| Andrés Daza | Líder técnico y diseño de red | ✅ |
| Santiago Ávila | Configuración de Active Directory y GPOs | ✅ |
| Duvan Camilo Ayala León | Servidor web, SMB y documentación | ✅ |

### Temas tratados

#### 1. Validación final de todos los servicios
- pfSense: interfaces, reglas de firewall y filtrado web verificados
- Active Directory: GPOs aplicadas correctamente por rol
- Servidor web: accesible por HTTP y HTTPS desde LAN
- Servidor SMB: acceso permitido a soporte, denegado a empleados
- Squid: contenido adulto bloqueado correctamente

#### 2. Simulación de escenario de falla
- Se detuvo el servicio DNS en Windows Server
- Los clientes perdieron acceso al portal y a las políticas de grupo
- Se identificó el DNS como punto único de falla
- Se propuso implementar DNS secundario como mejora

#### 3. Elaboración de documentación
- Duvan elaboró la Wiki completa en GitHub con todas las secciones
- Andrés preparó el guión del video demostrativo
- Santiago revisó y validó la documentación técnica

#### 4. Grabación del video
- Cada integrante grabó su parte según el guión asignado
- Andrés: introducción, diseño IP y seguridad perimetral
- Santiago: Active Directory y GPOs
- Duvan: servidor SMB, servidor web y escenario de falla

### Acuerdos y compromisos
| Actividad | Responsable | Estado |
|---|---|---|
| Editar y montar video final | Andrés | Completado |
| Entrega final del proyecto | Todos | 18 mayo 23:00 |

### Avances registrados
- Infraestructura 100% operativa y validada
- Wiki técnica completa con capturas y referencias IEEE
- Video demostrativo grabado y editado
- Todos los requerimientos R1-R7 cumplidos y documentados