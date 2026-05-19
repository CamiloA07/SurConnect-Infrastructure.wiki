# Validación de políticas de acceso por rol

## Usuarios del dominio

| Usuario | Rol | OU |
|---|---|---|
| cempleado@dc.net | Empleado normal | Usuarios |
| csoporte@dc.net | Soporte técnico | Soporte |

## Validación de GPOs

### CMD bloqueado (cempleado)
Al intentar abrir el símbolo del sistema con cempleado, aparece el mensaje:
"El administrador ha deshabilitado el símbolo del sistema"
La GPO funciona correctamente impidiendo el acceso a herramientas de administración.


<img width="990" height="521" alt="image" src="https://github.com/user-attachments/assets/a28d8f97-a1b6-4195-9a07-be35d2b3b054" />



### Panel de Control bloqueado (cempleado)
Al intentar abrir el Panel de Control con cempleado, aparece el mensaje:
"Esta operación ha sido cancelada debido a las restricciones especificadas para este equipo. 
Póngase en contacto con el administrador del sistema."
La GPO funciona correctamente impidiendo modificaciones al sistema.


<img width="595" height="146" alt="image" src="https://github.com/user-attachments/assets/64cd9871-b36c-4018-8356-c9ffcab11982" />



### Restricción de instalación de software
- cempleado: GPO Restriccion-Software aplicada con Allow en Apply Group Policy
- csoporte: GPO Restriccion-Software con Deny en Apply Group Policy, quedando exento

### Acceso al servidor SMB de software

| Usuario | Acceso a \\172.16.128.2\Software | Resultado |
|---|---|---|
| cempleado | ❌ Denegado | "Windows no puede obtener acceso. No tiene permiso." |
| csoporte | ✅ Permitido | Visualiza archivo software-prueba.txt |

<img width="1015" height="933" alt="image" src="https://github.com/user-attachments/assets/da961dc8-05c4-489f-9773-66d9aaec72da" />


## Políticas de contraseña (Default Domain Policy)

| Política | Configuración |
|---|---|
| Longitud mínima | 10 caracteres |
| Complejidad | Habilitada |
| Bloqueo de cuenta | Tras 3 intentos fallidos |
| Cuenta invitado | Deshabilitada |

## Desbloqueo de cuentas - Solo grupo Soporte

Para garantizar que únicamente el grupo de soporte técnico pueda 
desbloquear cuentas bloqueadas, se configuraron permisos delegados 
en Active Directory:

1. En Active Directory Users and Computers se activó Advanced Features
2. Se abrieron las propiedades de la OU Usuarios
3. En la pestaña Security → Advanced se agregó el usuario csoporte con:
   - Allow: Reset password
   - Allow: Read lockoutTime
   - Allow: Write lockoutTime
   - Applies to: Descendant User objects

Esto garantiza que cuando un usuario sea bloqueado tras 3 intentos 
fallidos, únicamente csoporte (soporte técnico) podrá desbloquear 
la cuenta, cumpliendo completamente el requerimiento R5.

## Conclusión
Las políticas de acceso por rol funcionan correctamente diferenciando los permisos 
entre usuarios normales y usuarios de soporte técnico, cumpliendo el requerimiento R5.
