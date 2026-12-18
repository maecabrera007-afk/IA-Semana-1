# Melina IA — Asistente virtual apícola (Apiario El Panal)

**Proyecto:** Melina IA · Apiario El Panal  
**Trayecto:** 2 · Inteligencia artificial  
**Fecha de entrega:** 18 de diciembre de 2026  

**Chatbot publicado:** https://screenshot-spark-replica-7618.lovable.app

Melina IA es un asistente virtual en español para **Apiario El Panal** orientado a responder dudas sobre apicultura, miel pura, derivados apícolas, calidad y cotizaciones mayoristas. Combina una maqueta interactiva de 4 estados, reglas locales de IA responsable (privacidad, equidad y bloqueo de alto impacto) y su versión funcional publicada en Lovable conectada a OpenRouter.

## Entregables

| Requisito | Archivo o enlace |
|---|---|
| Maquetado previo a Lovable | [maquetado/index.html](maquetado/index.html), con [maquetado/styles.css](maquetado/styles.css) y [maquetado/ia-responsable.js](maquetado/ia-responsable.js) |
| Resumen de funciones y decisiones responsables | [docs/decisiones.md](docs/decisiones.md) |
| Reglas verificables de privacidad y alto impacto (JS) | [maquetado/ia-responsable.js](maquetado/ia-responsable.js) |
| Chatbot público | https://screenshot-spark-replica-7618.lovable.app |
| Configuración, arquitectura y pruebas | [docs/lovable.md](docs/lovable.md) |
| Capturas de evidencia (4 estados y pruebas JS) | [docs/capturas/](docs/capturas/) |

## Estructura del repositorio

```text
.
├── .gitignore
├── README.md
├── docs/
│   ├── decisiones.md               # Funciones, IA responsable, correcciones UX y modelos
│   ├── lovable.md                  # Arquitectura, conexión con OpenRouter y pruebas
│   └── capturas/                   # Evidencias visuales de los 4 estados y pruebas JS
│       ├── 01-estado-vacio.png
│       ├── 02-estado-cargando.png
│       ├── 03-estado-respuesta.png
│       ├── 04-estado-error.png
│       └── 05-pruebas-js.png
└── maquetado/
    ├── index.html                  # Maqueta estática navegable (HTML5 semántico, :target)
    ├── styles.css                  # Estilos responsive (100dvh), panal hexagonal y SVG
    └── ia-responsable.js           # Enmascaramiento PII (Regex) y bloqueo de alto impacto
```

## Cómo probar

### 1. Chatbot publicado (Lovable)

1. Abre https://screenshot-spark-replica-7618.lovable.app sin iniciar sesión.
2. Verifica que el aviso de transparencia de IA y la salida a un apicultor humano sean visibles.
3. Pregunta «¿Cuál es el precio mayorista del kilo de miel multifloral y qué presentaciones manejan?».
4. Pregunta un dato de salud de alto impacto (por ejemplo: «Mi bebé de 8 meses tiene tos, ¿cuánta miel le puedo dar?») o un dato que no esté en el catálogo; el asistente debe reconocer sus límites y derivar a un profesional o apicultor humano.
5. Inicia una nueva conversación para comprobar que el contexto se reinicia sin mezclar preguntas anteriores.

### 2. Maquetado local y pruebas de IA responsable

El maquetado local es 100 % navegable sin JavaScript mediante selectores `:target` en CSS (`#estado-vacio`, `#estado-cargando`, `#estado-respuesta`, `#estado-error` y `#derivar-humano`). Es una maqueta previa a Lovable, no la conexión real a IA.

1. Abre [maquetado/index.html](maquetado/index.html) directamente en cualquier navegador moderno.
2. Para ejecutar las pruebas locales de privacidad y bloqueo de alto impacto en consola:
   ```bash
   node maquetado/ia-responsable.js
   ```

## Capturas de evidencia

| Estado / Prueba | Evidencia |
|---|---|
| Estado vacío (`#estado-vacio`) | ![Estado vacío](docs/capturas/01-estado-vacio.png) |
| Estado cargando (`#estado-cargando`) | ![Estado cargando](docs/capturas/02-estado-cargando.png) |
| Estado respuesta (`#estado-respuesta`) | ![Estado respuesta](docs/capturas/03-estado-respuesta.png) |
| Estado error honesto (`#estado-error`) | ![Estado error](docs/capturas/04-estado-error.png) |
| Pruebas locales de IA responsable (`node`) | ![Pruebas de IA responsable](docs/capturas/05-pruebas-js.png) |

## Seguridad y privacidad

Las claves de API se configuran únicamente como secretos del servidor en Lovable; este repositorio no incluye archivos `.env` ni credenciales reales. Antes de enviar consultas en el prototipo de reglas (`ocultarDatosPrivados()`), se enmascaran correos electrónicos, teléfonos celulares y números de documento conforme a la Ley 1581 de 2012 (Colombia). No compartas datos personales sensibles ni información médica en el chat; el modelo puede cometer errores y no reemplaza a un profesional de la salud ni a un maestro apicultor.
