# Integrantes y contribuciones

## Duvan Camilo Ayala Leon
**Rol:** Ingeniero de infraestructura — Único integrante del equipo

### Actividades realizadas

#### Fase de diseño
- Análisis de requerimientos del Gerente de TI de SurConnect IT Solutions
- Diseño del esquema de direccionamiento IP con subneteo VLSM
- Definición de arquitectura de tres zonas: LAN, SERVIDORES y DMZ
- Selección de sistemas operativos y servicios para cada servidor

#### Fase de montaje
- Creación y configuración de 4 máquinas virtuales en Oracle VirtualBox
- Configuración de redes internas separadas por zona (red-lan, red-servidores, red-dmz)
- Instalación de pfSense 2.7.2, Windows Server 2019, Ubuntu Server y Windows 10 Pro

#### Fase de configuración
- Configuración de pfSense con 4 interfaces y reglas de firewall por zona
- Instalación y configuración de Active Directory con dominio dc.net
- Creación de OUs, usuarios y GPOs diferenciadas por rol
- Unión de PC-Usuario Windows 10 Pro al dominio dc.net
- Configuración de servidor web Apache con HTTP y HTTPS en Ubuntu
- Configuración de registros DNS para dc.net y www.dc.net
- Instalación y configuración de Squid y SquidGuard para filtrado web
- Configuración de servidor SMB con permisos por rol de usuario

#### Fase de verificación
- Validación de GPOs con usuario cempleado y csoporte
- Verificación de acceso HTTP y HTTPS al servidor web desde LAN
- Pruebas de filtrado web con SquidGuard
- Diagnóstico y resolución de fallo de conectividad entre LAN y DMZ
- Documentación completa en Wiki de GitHub

#### Documentación
- Elaboración de Wiki técnica completa en GitHub
- Redacción de metodología, resultados, análisis y conclusiones
- Grabación de video demostrativo de 10 minutos