# Arquitectura y justificación

## Topología propuesta
La arquitectura implementada es una topología en estrella con segmentación en tres zonas de seguridad, 
controladas por pfSense como dispositivo central de control de acceso.

## Diagrama de zonas

       [ INTERNET ]
            │
            ▼
      ┌───────────┐
      │  pfSense  │ (Firewall / Router)
      └─────┬─────┘
            │
    ┌───────┼───────┐
    │       │       │
    ▼       ▼       ▼
  [LAN]  [SERVIDORES] [DMZ]

==============================================



Detalle de las Subredes
A continuación se desglosa la distribución de la red de forma ordenada:

[LAN] (Usuarios)
Segmento: 172.16.0.0/17
Host: PC-Usuario (Windows 10 Pro)

[SERVIDORES] (Infraestructura Interna)
Segmento: 172.16.128.0/28
Host: Windows Server (AD-DNS)

[DMZ] (Zona Desmilitarizada)

Segmento: 172.16.128.16/29

Host: Ubuntu Web Server

## Justificación de componentes

### pfSense como dispositivo de control de acceso
- Solución open source robusta y ampliamente usada en entornos empresariales
- Permite gestionar firewall, routing, proxy y VPN desde una sola plataforma
- Soporta múltiples interfaces para segmentar zonas de seguridad

### Windows Server 2019 para Active Directory y DNS
- Estándar de la industria para gestión centralizada de usuarios y políticas
- Permite aplicar GPOs diferenciadas por rol (empleado vs soporte)
- Integra DNS interno para resolución de nombres corporativos

### Ubuntu Server para servidor web
- Sistema operativo liviano y estable para servicios web
- Apache es el servidor web más usado a nivel mundial
- Ubicado en DMZ para aislar el servicio público del resto de la red

## Respuesta a requerimientos del Gerente de TI

| Requerimiento | Solución implementada |
|---|---|
| R1 - Segmentación de red | Tres zonas: LAN, SERVIDORES, DMZ con pfSense |
| R2 - Control de acceso perimetral | Reglas de firewall en pfSense por puerto y protocolo |
| R3 - Filtrado de contenido web | Squid + SquidGuard con lista negra de categorías |
| R5 - Autenticación centralizada | Active Directory con GPOs por rol de usuario |
| R6 - Distribución de software | Servidor SMB con carpeta Software restringida a Soporte |
| R7 - Servidor web corporativo | Apache en Ubuntu en zona DMZ con HTTP y HTTPS |