# Metodología

## Enfoque general
El proyecto siguió una metodología estructurada en cuatro fases: diseño, montaje, configuración y verificación. Se utilizó virtualización con Oracle VirtualBox para simular una infraestructura empresarial real sin necesidad de hardware físico.

## Fase 1 — Diseño
- Análisis de los requerimientos del Gerente de TI de SurConnect IT Solutions
- Diseño del esquema de direccionamiento IP con subneteo estructurado
- Definición de zonas de seguridad: LAN, SERVIDORES y DMZ
- Selección de sistemas operativos y servicios para cada servidor

## Fase 2 — Montaje
- Creación de máquinas virtuales en VirtualBox
- Configuración de redes internas para cada zona
- Instalación de sistemas operativos: pfSense, Windows Server 2019, Ubuntu Server, Windows 10 Pro

## Fase 3 — Configuración
- Configuración de pfSense como firewall y router entre zonas
- Configuración de Active Directory, DNS y GPOs en Windows Server
- Instalación y configuración de Apache en Ubuntu para el servidor web
- Configuración de Squid y SquidGuard para filtrado de contenido web
- Configuración de servidor SMB para distribución de software

## Fase 4 — Verificación
- Pruebas de conectividad entre zonas
- Validación de GPOs con usuarios cempleado y csoporte
- Verificación de acceso al servidor web por HTTP y HTTPS
- Pruebas de filtrado web con SquidGuard
- Simulación de escenario de falla y análisis de recuperación