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

[1] A. S. Tanenbaum y D. J. Wetherall, *Computer Networks*, 5th ed. 
Upper Saddle River, NJ, USA: Pearson Education, 2011.

[2] W. Stallings, *Network Security Essentials: Applications and Standards*, 
6th ed. Hoboken, NJ, USA: Pearson Education, 2017.

[3] Netgate, "pfSense Documentation," Netgate, 2023. [En línea]. 
Disponible en: https://docs.netgate.com/pfsense/en/latest/ 
[Accedido: 18 may. 2026].

[4] Microsoft, "Active Directory Domain Services Overview," Microsoft Learn, 
2023. [En línea]. 
Disponible en: https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview 
[Accedido: 18 may. 2026].

[5] Apache Software Foundation, "Apache HTTP Server Documentation," 
Apache, 2023. [En línea]. 
Disponible en: https://httpd.apache.org/docs/ 
[Accedido: 18 may. 2026].

[6] Squid-cache.org, "Squid Proxy Server Documentation," Squid, 2023. 
[En línea]. Disponible en: http://www.squid-cache.org/Doc/ 
[Accedido: 18 may. 2026].

[7] Canonical Ltd., "Ubuntu Server Guide - Network Configuration," 
Ubuntu, 2023. [En línea]. 
Disponible en: https://ubuntu.com/server/docs/network-configuration 
[Accedido: 18 may. 2026].

[8] Anthropic, "Claude AI Assistant," Anthropic, 2024. [En línea]. 
Disponible en: https://claude.ai 
[Accedido: 18 may. 2026].

[9] Oracle, "Oracle VM VirtualBox User Manual," Oracle, 2023. [En línea]. 
Disponible en: https://www.virtualbox.org/manual/ 
[Accedido: 18 may. 2026].

[10] Microsoft, "Group Policy Overview," Microsoft Learn, 2023. [En línea]. 
Disponible en: https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview 
[Accedido: 18 may. 2026].