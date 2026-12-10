# Política de Seguridad

Gracias por ayudar a mantener seguro este proyecto. Dado que nuestro objetivo es entregar información confiable a personas en situaciones urgentes de fraude en Chile, la integridad de los datos publicados y del sitio es prioritaria.

## Cómo reportar una vulnerabilidad

Por el momento, el único canal habilitado para reportes de seguridad es **GitHub Private Vulnerability Reporting** desde la pestaña **Security → Advisories → Report a vulnerability** de este repositorio.

- **No abras un issue público** para reportar una vulnerabilidad explotable o un riesgo de seguridad activo.
- **No envíes reportes a correos personales.** Cuando el proyecto cuente con un dominio propio confirmado, se habilitará un alias dedicado de seguridad y el archivo `/.well-known/security.txt`.

### Qué incluir en tu reporte

Para poder evaluar el problema rápidamente, incluye en lo posible:

- Descripción clara de la vulnerabilidad o riesgo de integridad.
- Pasos reproducibles, prueba de concepto o URL/archivo afectado.
- Impacto potencial (por ejemplo, alteración de teléfonos de contacto, XSS, compromiso de CI/dependencias).

### Tiempos de respuesta

Este es un proyecto mantenido de forma independiente; **no garantizamos tiempos de respuesta ni plazos fijos (SLA)**. Revisaremos y responderemos cada reporte **en la medida de lo posible**, priorizando cualquier fallo que afecte la veracidad de los números de emergencia o la seguridad del sitio publicado.

## Alcance

### En alcance

- Código fuente, esquemas y plantillas del sitio web en este repositorio.
- Datos de contacto y procedimientos publicados en el repositorio (por ejemplo, detección de enlaces rotos, secuestrados o números manipulados).
- Flujos de integración continua (`.github/workflows/`), configuración de dependencias y políticas de publicación.
- Cabeceras de seguridad y configuración del sitio estático cuando esté desplegado.

### Fuera de alcance

- Problemas en sitios web, líneas telefónicas o sistemas externos de bancos, emisores o instituciones enlazadas (repórtalos directamente a la entidad respectiva).
- Ingeniería social, campañas de _phishing_ o _smishing_ ajenas a la infraestructura de este proyecto (aunque puedes abrir un reporte informativo si detectas suplantación directa del sitio).
- Hallazgos puramente teóricos sin impacto demostrable, o reportes generados automáticamente sin verificación.
- Pruebas de denegación de servicio (DoS/DDoS) o escaneo automatizado agresivo contra la infraestructura de alojamiento.
