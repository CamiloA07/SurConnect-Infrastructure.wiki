# Esquema de direccionamiento IP

## Distribución de zonas de red

La infraestructura fue segmentada en cuatro zonas principales: **WAN, LAN, INTERNA y DMZ**, utilizando el bloque privado `172.16.0.0/16` conforme a la RFC 1918.

La segmentación permite separar los equipos de usuario, servidores internos y servicios expuestos a Internet, mejorando la seguridad, administración y escalabilidad de la red.

---

## Tabla de subneteo

| Zona | Red | Máscara | Prefijo | Gateway | Hosts disponibles | Uso |
|---|---|---|---|---|---|---|
| LAN | 172.16.0.0 | 255.255.192.0 | /18 | 172.16.0.1 | 16.382 | Equipos cliente |
| INTERNA | 172.16.64.0 | 255.255.255.0 | /24 | 172.16.64.1 | 254 | Servidores internos |
| DMZ | 172.16.65.0 | 255.255.255.0 | /24 | 172.16.65.1 | 254 | Servicios expuestos |
| WAN | 10.0.2.0 | 255.255.255.0 | /24 | 10.0.2.1 | DHCP VirtualBox | Conexión a Internet |

---

# Tabla de direccionamiento de dispositivos

| Dispositivo | Sistema Operativo | Dirección IP | Zona | Función |
|---|---|---|---|---|
| pfSense WAN | pfSense 2.7.2 | DHCP (10.0.2.15) | WAN | Firewall y salida a Internet |
| pfSense LAN | pfSense 2.7.2 | 172.16.0.1 | LAN | Gateway de clientes |
| pfSense INTERNA | pfSense 2.7.2 | 172.16.64.1 | INTERNA | Gateway servidores internos |
| pfSense DMZ | pfSense 2.7.2 | 172.16.65.1 | DMZ | Gateway DMZ |
| Cliente Windows | Windows 10 | 172.16.0.100 | LAN | Equipo cliente |
| Cliente Ubuntu | Ubuntu Desktop | 172.16.0.101 | LAN | Equipo cliente |
| Servidor AD/DNS | Windows Server | 172.16.64.10 | INTERNA | Active Directory y DNS |
| Servidor FTP/SMB | Ubuntu Server | 172.16.64.20 | INTERNA | Compartición de archivos |
| Servidor Web | Ubuntu Server | 172.16.65.10 | DMZ | Servicio HTTP/HTTPS |

---

# Justificación del subneteo

- **LAN /18:**  
  Se asignó una red `/18` para soportar aproximadamente 11.700 hosts, considerando los 9.000 empleados actuales más un crecimiento proyectado del 30%. Esta configuración ofrece suficiente capacidad sin desperdiciar demasiado espacio de direccionamiento.

- **INTERNA /24:**  
  La red de servidores internos utiliza una subred `/24`, suficiente para alojar controladores de dominio, servicios DNS, almacenamiento y futuros servidores internos manteniendo una segmentación independiente.

- **DMZ /24:**  
  La DMZ se separó en una red dedicada para alojar servicios expuestos públicamente, como el servidor web HTTPS. Esta separación reduce riesgos y limita el acceso directo hacia la red interna.

- **WAN /24:**  
  La interfaz WAN utiliza direccionamiento entregado automáticamente por VirtualBox mediante DHCP, simulando la conexión hacia un proveedor de Internet.