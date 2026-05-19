# Respuestas a preguntas guía

## Diseño de red

### ¿Por qué se segmenta la red en zonas LAN, SERVIDORES y DMZ?
La segmentación en zonas permite aplicar políticas de seguridad diferenciadas según
el nivel de confianza de cada zona. La LAN aloja usuarios internos, los SERVIDORES
contienen servicios críticos internos como Active Directory, y la DMZ expone servicios
públicos como el servidor web de forma controlada. Si un atacante compromete la DMZ,
no tiene acceso directo a la LAN ni a los servidores internos.

### ¿Por qué se eligió pfSense como dispositivo de control de acceso?
pfSense es una solución open source robusta que integra firewall, router, proxy y VPN
en una sola plataforma. Es ampliamente usado en entornos empresariales y educativos,
tiene una comunidad activa y permite configuración granular de reglas de acceso entre zonas.

### ¿Qué criterios se usaron para el subneteo?
Se usó subneteo VLSM (Variable Length Subnet Mask) para asignar el tamaño exacto
necesario a cada zona:
- LAN /17: soporta hasta 32.766 hosts para los 9.000 empleados con crecimiento del 30%
- SERVIDORES /28: 14 hosts suficientes para los servidores internos
- DMZ /29: 6 hosts mínimos para reducir la superficie de ataque en la zona expuesta

## Seguridad

### ¿Qué protocolo garantiza la confidencialidad del tráfico web?
HTTPS (HTTP sobre TLS/SSL) garantiza la confidencialidad mediante cifrado del tráfico
entre el cliente y el servidor. Se implementó en Apache con un certificado autofirmado
para el entorno de laboratorio. En producción se usaría un certificado de una CA reconocida.

### ¿Por qué se bloquean los puertos 1-21 en el firewall?
Los puertos del 1 al 21 incluyen servicios potencialmente peligrosos como FTP (21),
Telnet (23), y otros protocolos legacy que transmiten datos en texto plano sin cifrado.
Bloquearlos reduce la superficie de ataque y previene accesos no autorizados.

### ¿Por qué se permite SSH (22) y RDP (3389) solo hacia la red de servidores?
SSH y RDP son protocolos de administración remota. Restringirlos únicamente hacia
la red SERVIDORES garantiza que solo los administradores puedan acceder remotamente
a los servidores, evitando que usuarios de la LAN usen estos protocolos hacia otras zonas.

## Active Directory

### ¿Qué ventajas ofrece Active Directory sobre la gestión local de usuarios?
Active Directory permite gestión centralizada de usuarios, contraseñas y políticas
desde un único servidor. Las GPOs permiten aplicar restricciones diferenciadas por
rol sin configurar cada equipo individualmente. Facilita la escalabilidad cuando
la empresa crece.

### ¿Por qué se crean OUs separadas para Usuarios y Soporte?
Las OUs permiten aplicar GPOs diferentes a cada grupo. La OU Usuarios recibe
restricciones más estrictas (CMD bloqueado, Panel de Control bloqueado, sin instalación
de software), mientras que la OU Soporte tiene permisos más amplios para realizar
tareas de mantenimiento.

## Servicios

### ¿Por qué se ubica el servidor web en la DMZ y no en la LAN?
La DMZ es una zona intermedia entre Internet y la red interna. Ubicar el servidor web
ahí permite que sea accesible desde la LAN de forma controlada, sin exponer directamente
la red interna. Si el servidor web fuera comprometido, el atacante no tendría acceso
directo a los equipos de la LAN ni a los servidores internos.

### ¿Qué es Squid y para qué se usa en este proyecto?
Squid es un servidor proxy que actúa como intermediario entre los usuarios y el Internet.
En este proyecto se usa junto con SquidGuard para filtrar contenido web no autorizado,
bloqueando categorías de sitios como contenido adulto. Esto cumple la política de uso
aceptable de la empresa.