# Esquema de direccionamiento IP

## Tabla de subneteo

| Zona | Red | Máscara | Prefijo | Gateway | Broadcast | Hosts disponibles |
|---|---|---|---|---|---|---|
| LAN | 172.16.0.0 | 255.255.128.0 | /17 | 172.16.0.1 | 172.16.127.255 | 32766 |
| SERVIDORES | 172.16.128.0 | 255.255.255.240 | /28 | 172.16.128.1 | 172.16.128.15 | 14 |
| DMZ | 172.16.128.16 | 255.255.255.248 | /29 | 172.16.128.17 | 172.16.128.23 | 6 |

## Tabla de direccionamiento de dispositivos

| Dispositivo | Sistema Operativo | IP | Zona | Servicio |
|---|---|---|---|---|
| pfSense WAN | pfSense 2.7.2 | DHCP (10.0.2.15) | WAN | Firewall/Router |
| pfSense LAN | pfSense 2.7.2 | 172.16.0.1 | LAN | Gateway LAN |
| pfSense SERVIDORES | pfSense 2.7.2 | 172.16.128.1 | SERVIDORES | Gateway Servidores |
| pfSense DMZ | pfSense 2.7.2 | 172.16.128.17 | DMZ | Gateway DMZ |
| Windows Server (AD-DNS) | Windows Server 2019 | 172.16.128.2 | SERVIDORES | Active Directory, DNS, SMB |
| Ubuntu Web | Ubuntu Server | 172.16.128.18 | DMZ | Apache HTTP/HTTPS |
| PC-Usuario | Windows 10 Pro | 172.16.0.x | LAN | Equipo cliente |

## Justificación del subneteo

- **LAN /17**: Se eligió esta máscara para soportar hasta 32.766 hosts, cubriendo los 9.000 empleados actuales con margen de crecimiento del 30% proyectado.
- **SERVIDORES /28**: Red pequeña de 14 hosts para los servidores internos. No requiere muchos hosts y la restricción mejora la seguridad.
- **DMZ /29**: Red mínima de 6 hosts para el servidor web expuesto. Minimiza la superficie de ataque en la zona más expuesta.
