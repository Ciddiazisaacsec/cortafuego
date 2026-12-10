# Modelo de Amenazas — Cortafuego (nombre provisional)

> **Estado:** Borrador inicial (Hito 0) — pendiente de revisión del equipo.

Este documento identifica los activos críticos, las amenazas relevantes, las mitigaciones previstas y el riesgo residual del proyecto. El diseño completo parte de una premisa central: **en una emergencia de fraude financiero en Chile, un dato de contacto falso o un procedimiento desactualizado causa daño directo a la víctima**.

---

## Activos principales

1. **Integridad de los datos de contacto y procedimientos** (teléfonos de bloqueo, canales oficiales de bancos, emisores, policías y organismos reguladores en Chile).
2. **Autenticidad del dominio y del sitio publicado** (confianza de que el usuario está viendo el sitio legítimo y no un clon).
3. **Código fuente, esquemas, dependencias y pipeline de compilación/despliegue (CI/CD)**.
4. **Cuentas e infraestructura de operación** (GitHub, registrador NIC Chile / registradores de respaldo, DNS, proveedor de hosting estático).
5. **Privacidad y disponibilidad para la persona usuaria en crisis** (acceso rápido, sin rastreo y sin exigir datos personales).

---

## Matriz de amenazas

### 1. Suplantación del sitio (typosquatting o clon con números falsos) — _RIESGO PRINCIPAL_

- **Activo afectado:** Autenticidad del sitio publicado, integridad de los teléfonos mostrados y confianza de la víctima.
- **Amenaza:** Atacantes registran dominios parecidos (_typosquatting_, variantes con guion, plural o TLD alternativos como `.com`/`.net`/`.org`/`.app`) o clonan el sitio estático abierto para reemplazar los números de emergencia de bancos o instituciones por líneas fraudulentas (_vishing_ secundario) o enlaces de _phishing_.
- **Mitigación:**
  - Registro preventivo de variantes críticas de dominio (`.cl`, plural, con guion, `.org`/`.app` según presupuesto y disponibilidad) y redirección estricta al dominio canónico.
  - Verificación pública y reproducible: el repositorio abierto permite auditar exactamente qué artefacto se publica, junto con mecanismos visibles de verificación de dominio canónico (HTTPS/HSTS, aviso claro del dominio oficial y orientación al usuario para contrastar con el reverso de su tarjeta o canales oficiales).
  - Tarjeta imprimible o modo sin conexión guardado previamente por el usuario para reducir la dependencia de búsquedas apresuradas en buscadores o anuncios patrocinados en momentos de pánico.
  - Monitoreo periódico básico (búsquedas y certificados CT / _Certificate Transparency_) de dominios similares.
- **Riesgo residual:** **Alto.** En web abierta no es posible impedir técnicamente que terceros registren dominios parecidos en todos los TLDs ni que compren anuncios en buscadores o copien HTML público. La mitigación reduce la probabilidad y facilita la detección y verificación, pero no elimina el riesgo de suplantación externa.

### 2. Manipulación de datos de contacto en el repositorio

- **Activo afectado:** Integridad de los archivos de contenido (`content/`) y esquemas (`src/schemas/`).
- **Amenaza:** Una contribución maliciosa (PR externo), una cuenta de mantenedor comprometida o un cambio sutil en un pull request modifica un número telefónico, código corto o URL oficial sin que sea advertido en la revisión.
- **Mitigación:**
  - Protección estricta de la rama principal (`main`): prohibidos los `push` directos; todo cambio entra únicamente mediante Pull Request revisado.
  - Firma criptográfica obligatoria de commits (SSH/GPG) verificada en GitHub.
  - Separación de `content/` validado por esquema estricto en CI y trazabilidad de fuentes oficiales (cada entidad deberá citar fuente oficial verificable en el esquema de contenido del Hito 1).
  - Revisión obligatoria de cambios en `content/` (por ejemplo mediante `CODEOWNERS` y checks automatizados de formato/dominio permitido).
- **Riesgo residual:** **Medio-Bajo.** Si la cuenta del único mantenedor con permisos de aprobación fuese comprometida junto con su llave de firma, podría aprobarse un cambio malicioso; por ello la protección de cuentas (2FA robusto) y la auditoría pública de commits mitigan la persistencia no detectada.

### 3. Compromiso de dependencias y del pipeline de CI/CD

- **Activo afectado:** Código fuente, proceso de compilación, artefactos estáticos generados y secretos de despliegue.
- **Amenaza:** Inyección de código malicioso vía paquetes npm comprometidos (_supply chain_), ejecución automática de scripts `postinstall`, uso de acciones de GitHub mutables por etiqueta (`@v4`) que pueden ser secuestradas, permisos excesivos en `GITHUB_TOKEN` o filtración de secretos/tokens de despliegue.
- **Mitigación:**
  - Uso exclusivo de `pnpm` con `pnpm-lock.yaml` congelado (`--frozen-lockfile`) en CI y versión fijada mediante Corepack (`packageManager`).
  - Política de antigüedad mínima de paquetes (`minimumReleaseAge: 10080`, es decir, 7 días en modo estricto) en `pnpm-workspace.yaml` para frenar paquetes recién publicados o secuestrados.
  - Bloqueo por defecto de scripts de instalación de dependencias (`pnpm` bloquea builds de dependencias salvo aprobación explícita uno por uno en `allowBuilds`).
  - Todas las GitHub Actions fijadas al hash SHA completo de su commit, nunca a tags mutables.
  - Principio de mínimo privilegio en workflows (`permissions: contents: read` por defecto) y sin secretos innecesarios en PRs de forks.
- **Riesgo residual:** **Bajo-Medio.** Un ataque sofisticado a una dependencia madura que supere la ventana de 7 días o una vulnerabilidad en el propio runner de CI sigue siendo posible, aunque el impacto se limita al entorno de compilación estática sin acceso a datos de usuarios.

### 4. Compromiso de cuentas de infraestructura (registrador, DNS y hosting)

- **Activo afectado:** Control del dominio (NIC Chile / otros registradores), registros DNS y plataforma de hosting estático.
- **Amenaza:** Robo de credenciales o secuestro de sesión de una cuenta administrativa permite apuntar el dominio a un servidor atacante, emitir certificados TLS válidos para el dominio oficial y servir números falsos a todas las visitas.
- **Mitigación:**
  - Exigir autenticación multifactor (2FA) robusta en todas las cuentas críticas (llave de seguridad física FIDO2/WebAuthn como prioridad o app TOTP; prohibido SMS como único factor).
  - Contar con al menos dos personas de confianza con acceso o procedimiento documentado de recuperación ante pérdida de acceso o incidente (cuando la gobernanza del proyecto lo permita).
  - Bloqueo de transferencia del dominio (_registrar lock_), DNSSEC cuando esté soportado y registros CAA restringiendo qué autoridades certificadoras pueden emitir para el dominio.
  - Correo dedicado con 2FA fuerte para administración de infraestructura, separado del correo de uso cotidiano.
- **Riesgo residual:** **Medio-Bajo.** Depende de la higiene operativa de las personas administradoras y de los mecanismos de recuperación del proveedor (soporte del registrador o hosting).

### 5. Desactualización de fuentes oficiales

- **Activo afectado:** Exactitud y vigencia de teléfonos, horarios, plazos legales y pasos de bloqueo (por ejemplo cambios en Ley de Fraudes / Ley 20.009 y actualizaciones bancarias).
- **Amenaza:** Un banco cambia su número de emergencias o una institución modifica un plazo o canal oficial; el sitio sigue mostrando información obsoleta, generando falsa confianza y pérdida de tiempo crítico para la víctima.
- **Mitigación:**
  - Metadatos obligatorios de fecha de última verificación y URL de fuente oficial por cada ficha (a definir en el esquema de contenido del Hito 1).
  - Alertas o chequeos periódicos automatizados (en scripts/CI) para marcar fichas vencidas o enlaces oficiales caídos.
  - Canal visible y simple para reportar datos desactualizados respaldados con fuente oficial.
- **Riesgo residual:** **Medio.** Los bancos e instituciones pueden cambiar teléfonos o procedimientos sin aviso previo; siempre existirá una ventana temporal entre el cambio oficial y la actualización del sitio.

### 6. Ataques web clásicos (XSS, clickjacking, inyección vía contenido)

- **Activo afectado:** Navegador del usuario y presentación fiel de la información en pantalla.
- **Amenaza:** Inserción de scripts arbitrarios (XSS) mediante contenido malformado o renderizado inseguro de HTML/Markdown, o incrustación del sitio dentro de un `<iframe>` atacante (_clickjacking_ o superposición visual para cambiar un teléfono visible).
- **Mitigación:**
  - Contenido estructurado y validado por esquema estricto (sin HTML crudo arbitrario ni `set:html` con entradas no confiables).
  - Política de Seguridad de Contenidos (CSP) estricta sin `unsafe-inline` innecesario, `frame-ancestors 'none'` (y `X-Frame-Options: DENY`) para impedir el embebido en iframes.
  - Sin procesamiento de parámetros de URL para inyectar texto en el DOM ni almacenamiento persistente peligroso.
- **Riesgo residual:** **Bajo.** Al ser un sitio estático sin autenticación ni entradas de usuario enviadas al servidor, el riesgo de XSS queda acotado a errores propios de plantilla o dependencias frontend mínimas.

### 7. Privacidad en el cliente

- **Activo afectado:** Privacidad, historial de navegación y metadatos de la persona que consulta el sitio durante un posible incidente.
- **Amenaza:** Scripts de terceros, analíticas invasivas, fuentes externas, solicitudes de red inesperadas o cabeceras `Referer` filtran a terceros que una persona estuvo buscando ayuda por fraude bancario o qué institución financiera usa; también exposición local si queda estado sensible en el navegador.
- **Mitigación:**
  - Cero analíticas de terceros, cero píxeles de seguimiento, cero recursos cargados desde CDNs externos en tiempo de ejecución (fuentes y activos autoalojados).
  - Arquitectura estática sin backend ni recepción de datos personales (ver [ADR 0001](file:///c:/Users/Fantasmino/Documents/Cortafuego/docs/adr/0001-sitio-estatico-sin-backend.md)).
  - Cabecera `Referrer-Policy: no-referrer` (o `strict-origin` mínimo, preferiblemente `no-referrer`) al salir hacia enlaces externos oficiales.
  - Minimizar o evitar persistencia en `localStorage`/`IndexedDB` de selecciones sensibles (por ejemplo, qué banco seleccionó la víctima), salvo caché técnica estrictamente anónima para el modo sin conexión.
- **Riesgo residual:** **Bajo.** El proveedor de hosting/CDN inevitablemente ve la dirección IP de conexión a nivel HTTP, y el historial propio del navegador del usuario registra la visita salvo que use navegación privada.

### 8. Disponibilidad en crisis

- **Activo afectado:** Acceso continuo a los teléfonos de bloqueo y pasos de primeros minutos cuando el usuario los necesita con urgencia.
- **Amenaza:** Caída del proveedor de hosting, saturación por picos de tráfico (p. ej. campaña masiva de _smishing_ en Chile), bloqueo temporal de red o mala conectividad móvil justo cuando la víctima intenta bloquear sus tarjetas.
- **Mitigación:**
  - Sitio 100% estático servible desde CDN global de alta disponibilidad con peso mínimo de página (HTML/CSS liviano, sin frameworks pesados).
  - Modo sin conexión (Service Worker / caché local de activos esenciales) para quienes ya visitaron el sitio.
  - Versión o tarjeta imprimible/exportable pensada para tener los números críticos disponibles sin internet ni batería en el dispositivo principal.
- **Riesgo residual:** **Medio-Bajo.** Si el usuario no visitó ni guardó el sitio antes de quedarse sin conexión o si la caída afecta al DNS/CDN simultáneamente, no podrá acceder al recurso en línea.

### 9. Riesgo legal y de expectativas

- **Activo afectado:** Responsabilidad del proyecto, expectativas de las víctimas y claridad sobre el alcance informativo.
- **Amenaza:** Una persona interpreta la guía como asesoría legal formal, representación jurídica o garantía de que el banco le reembolsará los montos defraudados bajo la Ley 20.009, y toma decisiones basadas en esa expectativa errónea.
- **Mitigación:**
  - Aviso claro y visible en lenguaje sencillo: el sitio entrega orientación informativa preliminar basada en fuentes públicas oficiales, **no constituye asesoría legal ni garantiza resultados o reembolsos**.
  - Derivación explícita a canales oficiales de cada entidad, SERNAC, CMF, Carabineros, PDI o asesoría jurídica profesional según corresponda.
- **Riesgo residual:** **Bajo-Medio.** Incluso con avisos visibles, en situaciones de estrés extremo algunas personas pueden malinterpretar el alcance; el lenguaje directo y sin promesas reduce el riesgo.

### 10. Uso malicioso de la herramienta (riesgo bajo)

- **Activo afectado:** Eficacia de los mecanismos antifraude y prevención de abuso informativo.
- **Amenaza:** Actores maliciosos revisan la guía pública para entender qué pasos siguen las víctimas durante los primeros minutos tras un fraude e intentar anticipar sus acciones (p. ej. simular ser el canal de bloqueo o presionar para evitar el bloqueo oportuno).
- **Mitigación:**
  - No publicar secretos operativos, debilidades internas de bancos ni detalles que no sean ya públicos en canales oficiales de instituciones financieras y autoridades chilenas.
  - Enfatizar en las guías señales de alerta contra estafas secundarias (recordar que ningún ejecutivo real pide claves, coordenadas ni códigos de verificación por teléfono para "revertir" un fraude).
- **Riesgo residual:** **Bajo.** Toda la información reunida es de dominio público; el beneficio defensivo para las víctimas supera ampliamente la utilidad que un atacante pueda obtener al leer un resumen ordenado.

---

## Fuera de alcance

Este modelo de amenazas **no cubre** ni puede mitigar directamente:

- La seguridad física o lógica del teléfono, computador, SIM o correo personal del usuario (p. ej. _malware_, _SIM swapping_ o acceso físico de terceros).
- La seguridad interna de los bancos, emisores de tarjetas, plataformas de pago o instituciones públicas enlazadas.
- Engaños previos al ingreso al sitio (llamadas falsas, SMS fraudulentos o mensajes de WhatsApp recibidos por la víctima).
- Veracidad de reportes enviados por usuarios si no cuentan con respaldo oficial verificable (no existe procesamiento automático de reportes sin revisión).
- Autenticación, cuentas de usuario o almacenamiento de denuncias, dado que el sistema no tiene backend.

---

## Supuestos

1. **Arquitectura estática sin backend:** El proyecto genera únicamente archivos estáticos en tiempo de compilación y no recolecta ni almacena datos personales (ver [ADR 0001](file:///c:/Users/Fantasmino/Documents/Cortafuego/docs/adr/0001-sitio-estatico-sin-backend.md)).
2. **Fuentes oficiales públicas:** Los números de emergencia, enlaces y procedimientos incluidos provienen de canales públicos oficiales verificables de instituciones en Chile.
3. **Modelo de código abierto auditado:** La transparencia del repositorio y de las compilaciones ayuda a detectar alteraciones en los datos, por lo que no existen credenciales privadas embebidas en el código.
4. **Entorno de ejecución estándar del usuario:** Se asume un navegador web moderno con soporte estándar de TLS/HTTPS y políticas de seguridad básicas.
