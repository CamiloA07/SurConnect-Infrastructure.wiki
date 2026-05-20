# Respuestas a preguntas guía

## Diseño de red

### ¿Por qué se eligió pfSense como firewall?
pfSense es una solución open source basada en FreeBSD que permite 
segmentar redes, aplicar reglas de firewall, instalar proxy transparente 
y administrar interfaces desde una GUI web. Se eligió porque cumple 
todos los requerimientos del proyecto sin costo de licencia y es 
compatible con VirtualBox.

### ¿Qué es VLSM y por qué se aplicó?
VLSM (Variable Length Subnet Masking) permite dividir un bloque de 
direcciones IP en subredes de tamaño variable según la cantidad de 
hosts requeridos. Se aplicó sobre el bloque 192.168.0.0/16 para no 
desperdiciar direcciones, asignando exactamente el tamaño necesario 
a cada zona de seguridad.

### ¿Por qué se separaron las zonas LAN, INTERNA y DMZ?
Para aplicar el principio de mínimo privilegio: los empleados en LAN 
no acceden directamente a los servidores internos ni al servidor web. 
pfSense controla todo el tráfico entre zonas mediante reglas explícitas, 
limitando el tráfico lateral entre segmentos y reduciendo la superficie 
de ataque.

### ¿Qué protocolo garantiza la confidencialidad del tráfico web?
HTTPS (HTTP sobre TLS/SSL) garantiza la confidencialidad mediante 
cifrado del tráfico entre el cliente y el servidor. Se implementó 
en Apache con un certificado autofirmado para el entorno de laboratorio. 
En producción se usaría un certificado de una CA reconocida.

### ¿Por qué se bloquean los puertos 1-21 en el firewall?
Los puertos del 1 al 21 incluyen servicios potencialmente peligrosos 
como FTP y Telnet que transmiten datos en texto plano sin cifrado. 
Bloquearlos reduce la superficie de ataque y previene accesos 
no autorizados.

### ¿Por qué se permite SSH y RDP solo hacia la red de servidores?
SSH y RDP son protocolos de administración remota. Restringirlos 
únicamente hacia la red de servidores garantiza que solo los 
administradores puedan acceder remotamente, evitando que usuarios 
de la LAN los usen hacia otras zonas.

### ¿Qué ventajas ofrece Active Directory sobre la gestión local?
Active Directory permite gestión centralizada de usuarios, contraseñas 
y políticas desde un único servidor. Las GPOs permiten aplicar 
restricciones diferenciadas por rol sin configurar cada equipo 
individualmente, facilitando la escalabilidad.

### ¿Por qué se crean OUs separadas para Empleados y Soporte?
Las OUs permiten aplicar GPOs diferentes a cada grupo. La OU Empleados 
recibe restricciones más estrictas, mientras que la OU SoporteTecnico 
tiene permisos más amplios para realizar tareas de mantenimiento 
y desbloqueo de cuentas.

### ¿Dónde debe ubicarse el servidor SMB y por qué?
En la zona de servidores internos, no en la DMZ. El software autorizado 
es un recurso interno que no debe ser accesible desde Internet. 
Ubicarlo en la zona interna garantiza que solo los usuarios 
autenticados en el dominio puedan acceder a él.

### ¿Qué es Squid y para qué se usa?
Squid es un servidor proxy que actúa como intermediario entre los 
usuarios y el Internet. En este proyecto se usa junto con SquidGuard 
para filtrar contenido web no autorizado, bloqueando categorías 
de sitios como contenido adulto, cumpliendo la política de uso 
aceptable de la empresa.