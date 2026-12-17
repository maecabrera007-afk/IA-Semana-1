# 🐝 Melina IA — Asistente Virtual Apícola (Apiario El Panal)

Entrega final del módulo de **Inteligencia Artificial (Trayecto 2)**.

- **Chatbot publicado (Lovable + OpenRouter):** [PEGA_AQUI_TU_ENLACE_DE_LOVABLE]
- **Fecha de entrega:** viernes 18 de diciembre de 2026

## 📂 Estructura del repositorio

```text
├── maqueta-html/
│   ├── index.html                  # Maqueta estática original (HTML5 semántico)
│   └── styles.css                  # Estilos responsive, panal hexagonal y animaciones SVG
├── capturas/                       # Evidencias visuales de los 4 estados y pruebas JS
│   ├── 01-estado-vacio.png
│   ├── 02-estado-cargando.png
│   ├── 03-estado-respuesta.png
│   ├── 04-estado-error.png
│   └── 05-pruebas-js.png
├── ia-responsable.js               # Funciones de privacidad (Regex) y bloqueo de alto impacto
├── DECISIONES_IA_RESPONSABLE.md    # Reglas verificables de la Semana 2
└── README.md                       # Resumen de funciones, decisiones y enlaces
```

## 🧪 Flujo de interacción y estados (Maqueta HTML/CSS)

La maqueta ubicada en `maqueta-html/index.html` es 100 % navegable sin JavaScript (mediante selectores `:target` en CSS) y permite recorrer los 4 estados obligatorios del asistente **Melina IA — Apiario El Panal**:

1. **Estado vacío (`#vacio`):** Saludo inicial con la abeja SVG animada y tarjetas de preguntas sugeridas.
2. **Estado cargando (`#cargando`):** Indicador visual de búsqueda para evitar que el usuario piense que la página se congeló.
3. **Estado respuesta (`#respuesta`):** Pregunta de ejemplo sobre precios mayoristas, respuesta clara con **fuente verificable** (*Lista Oficial de Precios Mayoristas 2026 — Apiario El Panal, Pág. 4*).
4. **Estado error honesto (`#error`):** Mensaje claro cuando no se encuentra un dato o falla el servicio, sin códigos técnicos, con botones **Reintentar** y **Hablar con un apicultor**.

En todos los estados permanecen visibles:
- El **aviso de límites** en la parte superior advirtiendo que Melina es una IA y puede cometer errores.
- El botón **Hablar con un apicultor** que abre el modal de contacto humano (`#modal-humano`).

## 🔧 Correcciones realizadas después de probar con otro equipo

| # | Hallazgo en la prueba con el otro equipo | Corrección aplicada en HTML/CSS |
| :--- | :--- | :--- |
| **1** | El aviso de límites estaba al pie de página y nadie lo leía antes de escribir. | Se movió a una **franja superior permanente** bajo la cabecera con contraste alto. |
| **2** | En el estado de error aparecía solo un texto plano y el usuario no sabía qué hacer después. | Se agregó un mensaje honesto con dos acciones claras: **Reintentar** y **Hablar con un apicultor**. |
| **3** | En pantalla de celular el chat generaba desbordamiento horizontal y el botón humano se escondía. | Se ajustó el contenedor principal a `100dvh`, diseño *responsive* con Flexbox/Grid y cabecera fija. |

## 🛡️ Resumen de funciones y decisiones de IA responsable

- **Uso por varios usuarios:**
  - La sesión y el historial de conversación se mantienen aislados en el cliente (por usuario/pestaña), sin mezclar datos ni guardar conversaciones en una base de datos compartida sin consentimiento.
  - Antes de enviar cualquier consulta al modelo, `ocultarDatosPrivados()` enmascara correos, celulares y documentos de identidad (Ley 1581 de 2012).
  - Interfaz *responsive* (`100dvh`) pensada para apicultores, distribuidores y clientes finales desde celular o computador.

- **Aviso de que se está usando IA:**
  - Franja superior permanente que advierte que **Melina IA** es una inteligencia artificial y puede cometer errores.
  - Cada respuesta identifica que fue generada por el asistente virtual y mantiene siempre visible el botón **Hablar con un apicultor** para derivar el caso a una persona real.

- **Medidas para evitar datos inventados (alucinaciones):**
  - **Fuente obligatoria:** Toda respuesta comercial o técnica cita el documento y página exacta de respaldo (*Lista Oficial de Precios Mayoristas 2026 — Apiario El Panal, Pág. 4*).
  - **Apego al catálogo:** El *system prompt* prohíbe inventar precios, promociones o dosis no registradas; si no hay información, el asistente lo admite honestamente y ofrece derivación humana.
  - **Bloqueo de alto impacto:** Ante consultas críticas (bebés, embarazo, alergias, diabetes, antibióticos), `detectarAltoImpacto()` frena la llamada al modelo y entrega un mensaje preventivo fijo con derivación humana.

## 📸 Capturas de evidencia

![Estado vacío](/img/01-estado-vacio.png)
![Estado cargando](/img/02-estado-cargando.png)
![Estado respuesta](/img/03-estado-respuesta.png)
![Estado error](/img/04-estado-error.png)
![Pruebas de IA responsable](/img/05-pruebas-js.png)

## 🚀 Cómo probar los archivos locales

1. Abre `maqueta-html/index.html` en cualquier navegador moderno.
2. Para probar las reglas de IA responsable en consola, ejecuta:
   ```bash
   node ia-responsable.js
   ```