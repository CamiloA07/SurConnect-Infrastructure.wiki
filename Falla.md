# Escenario de falla simulada

## Descripción del escenario
Durante el desarrollo del proyecto se presentó un fallo real de conectividad
entre la PC-Usuario y el servidor web Ubuntu. Este escenario fue documentado
como evidencia de análisis de fallos en la infraestructura.

## Síntoma observado
- Desde PC-Usuario no se podía acceder a http://172.16.128.18
- El navegador mostraba: ERR_CONNECTION_TIMED_OUT
- pfSense tampoco podía hacer ping al Ubuntu (100% packet loss)
- El Ubuntu reportaba "La red es inaccesible" al intentar ping al gateway

<img width="1022" height="818" alt="image" src="https://github.com/user-attachments/assets/d9253733-9c28-415b-8f27-9ac6fde8fbd5" />



## Diagnóstico

### Paso 1 - Verificar Apache
Se ejecutó en Ubuntu:
sudo systemctl status apache2
Resultado: Apache activo y corriendo. El problema no era el servicio web.

### Paso 2 - Verificar conectividad básica
Se ejecutó ping desde pfSense hacia Ubuntu con Source DMZ:
Resultado: 100% packet loss. pfSense no alcanzaba el Ubuntu.

### Paso 3 - Identificar causa raíz
Se revisó la configuración de red en VirtualBox y se encontró que:
- pfSense tenía el adaptador DMZ conectado a la red interna "red-dmz"
- Ubuntu tenía el adaptador conectado a la red interna "red_dmz" (con guión bajo)
- Son redes virtuales completamente diferentes en VirtualBox

### Paso 4 - Corrección
Se cambió el nombre de la red del adaptador de Ubuntu de "red_dmz" a "red-dmz"
Se reinició Ubuntu y se aplicó la configuración de netplan:
sudo netplan apply
Resultado: Conectividad restaurada, 0% packet loss

### Paso 5 - Verificación final
pfSense Diagnostics Ping hacia 172.16.128.18 con Source DMZ:
3 packets transmitted, 3 packets received, 0.0% packet loss

## Causa raíz
Error de nomenclatura en la configuración de la red virtual de VirtualBox.
El nombre de la red interna no coincidía entre pfSense y Ubuntu,
causando que estuvieran en redes virtuales aisladas sin comunicación posible.


## Análisis por capas del modelo TCP/IP

| Capa | Problema identificado | Evidencia |
|---|---|---|
| Capa 1 - Acceso a red | Red virtual mal nombrada (red_dmz vs red-dmz) en VirtualBox. Sin conectividad física entre VMs | ping: Destination Host Unreachable |
| Capa 2 - Internet | Ubuntu sin gateway configurado. No había ruta por defecto hacia pfSense | ip route show: sin entradas |
| Capa 3 - Transporte | Apache escuchando correctamente en puertos 80 y 443, pero los paquetes no llegaban al host | systemctl status apache2: active running |
| Capa 4 - Aplicación | ERR_CONNECTION_TIMED_OUT en el navegador como síntoma visible del problema de capas inferiores | Captura de pantalla del error en Edge |

El problema se originó en la Capa 1 (nombre de red virtual incorrecto) y se manifestó
en todas las capas superiores. La solución en Capa 1 y Capa 2 (corregir nombre de red
y configurar gateway en netplan) resolvió automáticamente los problemas en capas superiores,
confirmando que los problemas de red deben diagnosticarse de abajo hacia arriba en el modelo TCP/IP.


## Mejoras propuestas
1. Implementar monitoreo con Nagios o Zabbix para detectar fallos automáticamente
2. Configurar alertas por correo cuando un servidor deje de responder
3. Documentar un estándar de nomenclatura para redes virtuales desde el inicio
4. Implementar redundancia en el servidor web con un segundo Ubuntu en la DMZ
5. Configurar logs centralizados en pfSense para auditoría de eventos de red