# Validación del servidor web

## Configuración del servidor
- Sistema operativo: Ubuntu Server
- Servidor web: Apache2
- IP: 172.16.128.18
- Zona: DMZ (172.16.128.16/29)
- DNS: www.dc.net y dc.net → 172.16.128.18

## Pruebas de acceso desde LAN

### Acceso HTTP
- URL: http://dc.net
- Resultado: ✅ Página de SurConnect IT Solutions carga correctamente
- Usuario: cempleado desde PC-Usuario en red LAN

<img width="1025" height="258" alt="image" src="https://github.com/user-attachments/assets/3db5fd29-e213-4d44-880b-2f454c9c9124" />


### Acceso HTTPS
- URL: https://dc.net
- Resultado: ✅ Página carga con advertencia de certificado autofirmado
- El certificado es autofirmado porque es un entorno interno de laboratorio
- En producción se usaría un certificado de una autoridad certificadora (CA) reconocida

<img width="1022" height="618" alt="image" src="https://github.com/user-attachments/assets/0c2cd5f0-aa86-419d-b97e-f568708bc696" />



### Acceso desde Internet
- El servidor web no es accesible desde Internet directamente
- pfSense bloquea el acceso externo no autorizado hacia la DMZ
- Solo se permite acceso desde la red LAN interna hacia el servidor web

## Filtrado de contenido web con SquidGuard

### Sitio bloqueado
- URL intentada: http://porn.com
- Resultado: ✅ "Vaya... no se puede obtener acceso a esta página"
- SquidGuard intercepta y bloquea el acceso a contenido adulto

<img width="1016" height="563" alt="image" src="https://github.com/user-attachments/assets/c4e48603-c50d-4148-8877-d80520690de8" />



### Sitio permitido
- URL: http://dc.net
- Resultado: ✅ Acceso permitido correctamente

## Reglas de firewall relacionadas

| Regla | Acción | Protocolo | Origen | Destino | Puerto |
|---|---|---|---|---|---|
| Acceso web DMZ desde LAN | Permitir | TCP | LAN subnets | 172.16.128.18 | 443 (HTTPS) |
| Bloquear puertos no autorizados | Bloquear | TCP | LAN subnets | Any | 1-21 |
| Permitir tráfico LAN a DMZ | Permitir | Any | LAN subnets | 172.16.128.18 | Any |



## Logs de Apache — Evidencia de accesos

Los logs de Apache confirman el funcionamiento del servidor web.
Se registran accesos desde 172.16.0.100 (PC-Usuario) hacia el servidor:

- Código 200: Acceso exitoso a la página principal
- Código 404: Archivo favicon.ico no encontrado (normal, no afecta funcionamiento)
- Protocolo HTTP/1.1 desde Windows 10 (Edge/92.0)
- Accesos registrados el 18 de mayo de 2026

Los logs demuestran que el servidor web recibe y responde correctamente
las peticiones desde la red LAN, cumpliendo el requerimiento R7.

<img width="1212" height="390" alt="image" src="https://github.com/user-attachments/assets/db2c976d-0901-4e6a-88b2-84451677aa75" />


## Conclusión
El servidor web corporativo está correctamente configurado en la zona DMZ,
accesible desde la LAN por HTTP y HTTPS, con filtrado de contenido web activo
mediante Squid y SquidGuard, cumpliendo los requerimientos R3 y R7.