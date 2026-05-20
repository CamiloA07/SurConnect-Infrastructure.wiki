# Arquitectura y justificación

## Topología propuesta

La arquitectura implementada corresponde a una topología en estrella segmentada en múltiples zonas de seguridad, utilizando **pfSense** como dispositivo central de control, enrutamiento y filtrado de tráfico.

La infraestructura se diseñó bajo un enfoque de segmentación lógica, separando usuarios, servidores internos y servicios públicos con el fin de mejorar la seguridad, administración y escalabilidad de la red.

---

## Diagrama de zonas

```text
                    [ INTERNET / ISP ]
                            │
                            ▼
                   ┌────────────────┐
                   │    pfSense     │
                   │ Firewall/Router│
                   └───────┬────────┘
                           │
         ┌─────────────────┼─────────────────┐
         │                 │                 │
         ▼                 ▼                 ▼
      [ LAN ]         [ INTERNA ]         [ DMZ ]
```

---

## Distribución de subredes

A continuación se presenta la distribución lógica de las zonas implementadas dentro de la infraestructura:

### [LAN] – Red de usuarios

- Segmento: `172.16.0.0/18`
- Gateway: `172.16.0.1`
- Capacidad: `16.382 hosts`
- Equipos:
  - Cliente Windows
  - Cliente Ubuntu

Esta red está destinada a los usuarios finales de la organización y fue dimensionada para soportar aproximadamente 11.700 dispositivos considerando el crecimiento proyectado de la empresa.

---

### [INTERNA] – Infraestructura de servidores

- Segmento: `172.16.64.0/24`
- Gateway: `172.16.64.1`
- Capacidad: `254 hosts`
- Servidores:
  - Servidor AD/DNS
  - Servidor FTP/SMB

La zona INTERNA contiene los servicios corporativos críticos y no es accesible directamente desde Internet.

---

### [DMZ] – Zona desmilitarizada

- Segmento: `172.16.65.0/24`
- Gateway: `172.16.65.1`
- Capacidad: `254 hosts`
- Servidores:
  - Servidor Web HTTPS

La DMZ aloja los servicios públicos expuestos a Internet, manteniendo aislamiento respecto a la red interna para reducir riesgos de seguridad.

---

### [WAN] – Conexión externa

- Segmento: `10.0.2.0/24`
- Método de asignación: `DHCP`
- Función:
  - Simulación de conexión hacia Internet mediante VirtualBox

---

# Justificación de componentes

## pfSense como dispositivo de control perimetral

- Solución open source robusta y ampliamente utilizada en entornos empresariales y académicos.
- Centraliza funciones de firewall, routing, NAT, proxy y VPN.
- Permite segmentar múltiples zonas de seguridad mediante interfaces independientes.
- Facilita la creación de reglas de acceso específicas por protocolo, puerto y origen.

---

## Windows Server para Active Directory y DNS

- Proporciona autenticación centralizada de usuarios y administración de políticas corporativas.
- Permite implementar GPOs diferenciadas según roles o departamentos.
- Integra el servicio DNS interno para resolución de nombres dentro de la organización.
- Facilita la administración centralizada de recursos compartidos y permisos.

---

## Ubuntu Server para servicios internos

- Sistema operativo estable, ligero y ampliamente utilizado en entornos empresariales.
- Permite desplegar servicios de almacenamiento y compartición de archivos mediante SMB y FTP.
- Reduce consumo de recursos y facilita administración remota.

---

## Servidor Web en DMZ

- El servidor web se ubica en una zona aislada para evitar acceso directo hacia la infraestructura interna.
- Implementa servicios HTTP y HTTPS para publicación corporativa.
- La segmentación mediante DMZ minimiza el impacto ante posibles ataques externos.

---

# Respuesta a requerimientos del Gerente de TI

| Requerimiento | Solución implementada |
|---|---|
| R1 - Segmentación de red | Separación en zonas LAN, INTERNA y DMZ mediante pfSense |
| R2 - Control de acceso perimetral | Reglas de firewall por interfaz, protocolo y puerto |
| R3 - Filtrado de contenido web | Implementación de Squid y SquidGuard |
| R4 - Seguridad de servicios públicos | Publicación del servidor web en zona DMZ |
| R5 - Autenticación centralizada | Active Directory con administración de usuarios y políticas |
| R6 - Distribución de software y archivos | Servidor SMB/FTP interno con control de acceso |
| R7 - Servidor web corporativo | Servicio HTTP/HTTPS desplegado en Ubuntu Server |