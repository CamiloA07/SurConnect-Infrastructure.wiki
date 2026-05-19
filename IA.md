# Uso de Inteligencia Artificial

## Herramienta utilizada
Se utilizó Claude (claude.ai), asistente de inteligencia artificial desarrollado 
por Anthropic, como apoyo durante el desarrollo del proyecto.

## Forma de uso
La IA fue utilizada como herramienta de consulta y guía técnica, no como 
reemplazo del trabajo del equipo. El estudiante ejecutó cada paso manualmente
en las máquinas virtuales y tomó las decisiones de diseño.

## Casos de uso específicos

### 1. Resolución de errores técnicos
Cuando se presentaban errores durante la configuración, se consultaba a Claude
describiendo el error y el contexto. Claude sugería posibles causas y soluciones
que el estudiante evaluaba y aplicaba.

Ejemplo: Error al unirse al dominio → Claude sugirió verificar el DNS apuntando
al servidor AD antes de intentar la unión al dominio.

### 2. Guía paso a paso en configuraciones complejas
Para configuraciones como Squid, SquidGuard y netplan en Ubuntu, Claude proporcionó
los comandos y pasos a seguir que el estudiante ejecutó y verificó en su entorno.

### 3. Estructura de la documentación
Claude ayudó a estructurar y redactar la presente Wiki técnica, basándose en
la información real de la configuración implementada por el estudiante.

### 4. Diagnóstico de problemas de conectividad
Cuando el servidor web no era accesible, Claude guió el proceso de diagnóstico
sistemático: verificar Apache, verificar conectividad con ping, revisar rutas,
identificar el problema de nomenclatura en VirtualBox.

## Limitaciones identificadas
- Claude no tiene acceso directo a las máquinas virtuales, por lo que toda
  verificación debía hacerse manualmente por el estudiante
- Algunas sugerencias requerían adaptación al entorno específico del proyecto
- El estudiante debía validar cada paso antes de aplicarlo

## Conclusión sobre el uso de IA
El uso de IA como herramienta de apoyo aceleró significativamente el proceso
de resolución de problemas y documentación. Sin embargo, el conocimiento técnico
y la ejecución práctica fueron responsabilidad del estudiante. La IA funcionó
como un tutor disponible en tiempo real para consultas técnicas específicas.