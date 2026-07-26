# Retos y soluciones

## Reto 1 — Windows 10 Home no permite unirse al dominio
**Problema:** La máquina virtual PC-Usuario tenía Windows 10 Home, 
el cual no soporta unirse a dominios de Active Directory.

**Solución:** Se utilizó el comando changepk.exe para actualizar 
la edición a Windows 10 Pro usando una clave genérica KMS:
changepk.exe /ProductKey VK7JG-NPHTM-C97JM-9MPGT-3V66T
Después de reiniciar, se pudo unir al dominio dc.net correctamente.

## Reto 2 — Error de nomenclatura en redes virtuales de VirtualBox
**Problema:** El servidor Ubuntu estaba conectado a la red interna "red_dmz" 
(con guión bajo) mientras pfSense usaba "red-dmz" (con guión). 
Esto causó que estuvieran en redes virtuales completamente aisladas,
impidiendo cualquier comunicación.

**Solución:** Se identificó la discrepancia revisando la configuración 
de adaptadores de red en VirtualBox. Se corrigió el nombre de la red 
del adaptador de Ubuntu a "red-dmz" y se reinició la VM.

## Reto 3 — Ubuntu sin gateway configurado
**Problema:** Después de corregir la red virtual, el Ubuntu no tenía 
gateway configurado en netplan, causando que la red fuera inaccesible.

**Solución:** Se creó el archivo /etc/netplan/01-netcfg.yaml con la 
configuración correcta de IP estática, gateway y DNS:
- IP: 172.16.128.18/29
- Gateway: 172.16.128.17
- DNS: 172.16.128.2
Se aplicó con sudo netplan apply.

## Reto 4 — Squid bloqueando el acceso al servidor web interno
**Problema:** Al activar Squid como proxy transparente, interceptaba 
el tráfico HTTPS hacia el servidor web interno y lo bloqueaba por 
el certificado autofirmado.

**Solución:** Se desactivó el modo transparente de Squid y se configuró 
SquidGuard solo para filtrado de categorías específicas, permitiendo 
el acceso normal al servidor web interno.

## Reto 5 — Credenciales incorrectas al unirse al dominio
**Problema:** Al intentar unir PC-Usuario al dominio dc.net, aparecía 
error de credenciales incorrectas.

**Solución:** Se utilizó el formato correcto de usuario: dc\Administrator 
en lugar de solo Administrator. El prefijo del dominio es necesario 
para autenticación en el proceso de unión al dominio.

## Reto 6 — GPO no encontraba el grupo Usuarios
**Problema:** Al configurar el Security Filtering de la GPO Restriccion-Software,
al buscar "Usuarios" no encontraba el objeto porque ese es el nombre de la OU,
no de un grupo de seguridad.

**Solución:** Se agregaron directamente los usuarios cempleado y csoporte 
al Security Filtering con permisos diferenciados:
- cempleado: Allow en Apply Group Policy
- csoporte: Deny en Apply Group Policy