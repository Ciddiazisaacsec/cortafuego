# ADR 0001: Sitio estático sin backend y sin recolección de datos personales

- **Estado:** Aceptado
- **Fecha:** 2026-12-09
- **Contexto del proyecto:** Hito 0 — Base de arquitectura y seguridad

## Contexto

El proyecto orienta a personas en Chile que están sufriendo o acaban de sufrir un fraude financiero o robo de dispositivos y necesitan actuar rápido (bloquear tarjetas, cortar canales comprometidos y contactar instituciones oficiales).

Quienes visitan el sitio se encuentran en una situación de vulnerabilidad y estrés alto. Si el sitio ofreciera formularios para ingresar RUT, número de tarjeta, cuenta bancaria, montos, relatos del incidente o correos de seguimiento, esos datos convertirían a la plataforma en un objetivo de alto valor para atacantes y acarrearían obligaciones estrictas de custodia, protección de datos personales (Ley N.º 19.628 y su actualización mediante Ley N.º 21.719 en Chile) y operación continua de servidores seguros.

## Decisión

El sitio se construirá **exclusivamente como un sitio web estático** generado en tiempo de compilación (con Astro), **sin backend propio, sin base de datos y sin recepción, transmisión ni almacenamiento de datos personales** de las personas usuarias.

En concreto:

1. No habrá formularios que envíen información personal, financiera ni relatos de incidentes a servidores del proyecto.
2. No habrá cuentas de usuario, sesiones, cookies de seguimiento ni analíticas de terceros que perfilen a la víctima.
3. Todo el contenido informativo (fichas de entidades, teléfonos oficiales verificados y guías de acción) vivirá versionado en el repositorio y se compilará a HTML, CSS y JavaScript estáticos mínimos.

## Consecuencias

### Positivas

- **Superficie de ataque mínima:** Sin backend ni base de datos no hay inyección SQL, robo de bases de datos de víctimas, ni filtración de datos personales almacenados.
- **Privacidad por diseño:** El proyecto nunca toca información sensible del usuario (RUT, claves, tarjetas, denuncias), evitando riesgos legales y éticos innecesarios en una etapa temprana.
- **Alta disponibilidad y bajo costo:** Los archivos estáticos pueden servirse desde CDN con latencia mínima, resistir picos de demanda durante campañas masivas de fraude y adaptarse fácilmente a caché sin conexión y tarjeta imprimible.
- **Auditabilidad total:** Cualquier persona puede inspeccionar el repositorio abierto y comprobar exactamente qué se publica, sin lógica oculta en servidores privados.

### Negativas y compensaciones

- **Sin seguimiento personalizado de casos:** El sitio no puede guardar el progreso de una denuncia ni enviar recordatorios o reportes por correo. Se mitiga diseñando flujos claros en el cliente (y material imprimible) que deriven a los canales oficiales correspondientes.
- **Actualizaciones dependientes del ciclo de publicación:** Actualizar un número de emergencia requiere un cambio revisado por Pull Request y redespliegue estático, aunque los pipelines automáticos permiten publicar en pocos minutos manteniendo control de cambios y firma de commits.

## Referencias

- [Modelo de Amenazas](file:///c:/Users/Fantasmino/Documents/Cortafuego/docs/THREAT_MODEL.md)
- [Política de Seguridad](file:///c:/Users/Fantasmino/Documents/Cortafuego/SECURITY.md)
