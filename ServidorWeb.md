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

### Acceso HTTPS
- URL: https://dc.net
- Resultado: ✅ Página carga con advertencia de certificado autofirmado
- El certificado es autofirmado porque es un entorno interno de laboratorio
- En producción se usaría un certificado de una autoridad certificadora (CA) reconocida

### Acceso desde Internet
- El servidor web no es accesible desde Internet directamente
- pfSense bloquea el acceso externo no autorizado hacia la DMZ
- Solo se permite acceso desde la red LAN interna hacia el servidor web

## Filtrado de contenido web con SquidGuard

### Sitio bloqueado
- URL intentada: http://porn.com
- Resultado: ✅ "Vaya... no se puede obtener acceso a esta página"
- SquidGuard intercepta y bloquea el acceso a contenido adulto

### Sitio permitido
- URL: http://dc.net
- Resultado: ✅ Acceso permitido correctamente

## Reglas de firewall relacionadas

| Regla | Acción | Protocolo | Origen | Destino | Puerto |
|---|---|---|---|---|---|
| Acceso web DMZ desde LAN | Permitir | TCP | LAN subnets | 172.16.128.18 | 443 (HTTPS) |
| Bloquear puertos no autorizados | Bloquear | TCP | LAN subnets | Any | 1-21 |
| Permitir tráfico LAN a DMZ | Permitir | Any | LAN subnets | 172.16.128.18 | Any |

## Conclusión
El servidor web corporativo está correctamente configurado en la zona DMZ,
accesible desde la LAN por HTTP y HTTPS, con filtrado de contenido web activo
mediante Squid y SquidGuard, cumpliendo los requerimientos R3 y R7.