# Conclusiones y referencias

## Conclusiones

### 1. Segmentación de red
La segmentación en zonas LAN, SERVIDORES y DMZ demostró ser efectiva para
aislar los servicios según su nivel de exposición y confianza. pfSense permitió
controlar el tráfico entre zonas de forma granular mediante reglas de firewall,
cumpliendo el principio de mínimo privilegio en el acceso a recursos de red.

### 2. Control de acceso centralizado
Active Directory con GPOs permitió implementar políticas de seguridad diferenciadas
por rol de usuario de forma centralizada. La separación entre usuarios normales
y usuarios de soporte técnico garantiza que cada empleado tenga acceso únicamente
a los recursos necesarios para su función.

### 3. Seguridad perimetral
Las reglas de firewall en pfSense, combinadas con el proxy Squid y SquidGuard,
proporcionan una capa de seguridad perimetral efectiva. El filtrado de contenido
web protege a los usuarios de acceder a sitios no autorizados, y las reglas de
firewall previenen accesos no autorizados entre zonas.

### 4. Disponibilidad del servidor web
El servidor web corporativo en la DMZ demostró ser accesible desde la LAN
tanto por HTTP como por HTTPS. La ubicación en la DMZ garantiza el aislamiento
del servicio público del resto de la infraestructura interna.

### 5. Virtualización como herramienta de aprendizaje
La virtualización con VirtualBox permitió simular una infraestructura empresarial
completa sin necesidad de hardware físico. Esta aproximación facilita el aprendizaje
práctico y permite experimentar con configuraciones sin riesgo para equipos reales.

### 6. Importancia de la documentación
El proceso de documentación permitió identificar y analizar los retos presentados
durante el proyecto. La Wiki técnica sirve como referencia para futuras
implementaciones y como evidencia del trabajo realizado.

## Referencias

[1] Netgate. (2023). pfSense Documentation. 
https://docs.netgate.com/pfsense/en/latest/

[2] Microsoft. (2023). Active Directory Domain Services Overview. 
https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview

[3] Apache Software Foundation. (2023). Apache HTTP Server Documentation. 
https://httpd.apache.org/docs/

[4] Squid-cache.org. (2023). Squid Proxy Server Documentation. 
http://www.squid-cache.org/Doc/

[5] Ubuntu. (2023). Ubuntu Server Guide - Networking. 
https://ubuntu.com/server/docs/network-configuration

[6] Tanenbaum, A. S., & Wetherall, D. J. (2011). Computer Networks (5th ed.). 
Pearson Education.

[7] Stallings, W. (2017). Network Security Essentials: Applications and Standards 
(6th ed.). Pearson Education.

[8] Anthropic. (2024). Claude AI Assistant. https://claude.ai