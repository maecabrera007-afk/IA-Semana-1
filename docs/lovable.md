# Conexión con OpenRouter y publicación — Melina IA

**Aplicación pública:** https://screenshot-spark-replica-7618.lovable.app

## Arquitectura

Navegador (interfaz web de Melina IA publicada en Lovable) → endpoint de servidor en Lovable → API de OpenRouter (`https://openrouter.ai/api/v1/chat/completions`) → modelo gratuito → respuesta JSON → navegador.

La lógica de la interfaz mantiene el historial de cada conversación aislado en la pestaña del usuario, sin compartir conversaciones entre usuarios ni exponer la clave de OpenRouter en el código del navegador.

Archivos incluidos en este repositorio:
- `maquetado/index.html`: maqueta previa a Lovable con los 4 estados obligatorios y modal de derivación humana en HTML5/CSS (`:target`).
- `maquetado/styles.css`: diseño *responsive* (`100dvh`), paleta apícola, fondo de panal hexagonal y animaciones SVG de la abeja Melina.
- `maquetado/ia-responsable.js`: funciones verificables de ocultamiento de datos personales (`ocultarDatosPrivados`), bloqueo de consultas de alto impacto (`detectarAltoImpacto`) y pie de transparencia (`agregarTransparencia`).
- `docs/decisiones.md`: documento consolidado de funciones, reglas responsables, correcciones de usabilidad, comparación de modelos y plan de comprobación.
- `docs/capturas/`: evidencias visuales de los 4 estados de la maqueta y la ejecución de pruebas JS.

> **Nota sobre el código exportado de Lovable:** Este repositorio contiene el maquetado previo, las reglas de IA responsable, la documentación y el enlace a la aplicación publicada. Si más adelante exportas el proyecto desde Lovable (o conectas GitHub Sync), puedes colocar el código exportado en una carpeta `app/` manteniendo `.env` fuera del repositorio (ya cubierto por `.gitignore`).

## Configuración

1. El prototipo visual y los flujos de Melina IA se diseñaron primero en `maquetado/index.html` y `maquetado/styles.css`.
2. La aplicación funcional se implementó y publicó en Lovable: https://screenshot-spark-replica-7618.lovable.app.
3. La clave de API de OpenRouter (`OPENROUTER_API_KEY`) se administra únicamente como secreto del lado del servidor en Lovable y nunca se incluye en el repositorio ni en el código del cliente.
4. Las solicitudes se envían a `https://openrouter.ai/api/v1/chat/completions` utilizando modelos gratuitos de OpenRouter (por ejemplo `openrouter/free` o un modelo `:free` configurado en el servidor).
5. La aplicación se configuró con acceso público para permitir la evaluación sin inicio de sesión.

## Evidencia de pruebas

### Evidencia verificada localmente

| Caso | Archivo / comando | Observación |
|---|---|---|
| Estado vacío | `maquetado/index.html#estado-vacio` | Aviso superior permanente, abeja SVG animada y 3 tarjetas de preguntas sugeridas ([01-estado-vacio.png](capturas/01-estado-vacio.png)). |
| Estado cargando | `maquetado/index.html#estado-cargando` | Indicador visual de consulta en curso con controles de flujo ([02-estado-cargando.png](capturas/02-estado-cargando.png)). |
| Estado respuesta | `maquetado/index.html#estado-respuesta` | Respuesta sobre precio mayorista (`$24.000 COP/kg`) con fuente verificable al pie ([03-estado-respuesta.png](capturas/03-estado-respuesta.png)). |
| Estado error honesto | `maquetado/index.html#estado-error` | Mensaje claro sin códigos técnicos con botones **Reintentar ahora** y **Contactar al apicultor** ([04-estado-error.png](capturas/04-estado-error.png)). |
| Privacidad y alto impacto (JS) | `node maquetado/ia-responsable.js` | Prueba 1 enmascara correo, celular y cédula; Prueba 2 bloquea consulta de miel para bebé de 8 meses y deriva a humano; Prueba 3 devuelve respuesta con fuente y aviso de IA ([05-pruebas-js.png](capturas/05-pruebas-js.png)). |

### Lista de comprobación en producción (Lovable)

Completa y actualiza esta tabla al validar la URL publicada https://screenshot-spark-replica-7618.lovable.app en una ventana de incógnito:

| Fecha | Caso | Observación |
|---|---|---|
| 18/12/2026 | Publicación | Aplicación publicada en https://screenshot-spark-replica-7618.lovable.app. |
| Pendiente de registro | Acceso público desde incógnito | Confirmar apertura sin login y visibilidad del aviso de IA. |
| Pendiente de registro | Respuesta real con OpenRouter | Registrar pregunta de prueba y modelo real devuelto por OpenRouter. |
| Pendiente de registro | Límite / alto impacto | Confirmar rechazo seguro ante pregunta de salud infantil o dato fuera de catálogo. |
