# IA-Semana-1
# 🐝 Melina IA — Asistente Virtual Apícola (Apiario El Panal)

- **Entrega:** Semana 1 de IA · Trayecto 2 (Taller de Experiencia de Usuario para una aplicación con IA)
- **Tecnologías:** HTML5 semántico y CSS3 puro (sin JavaScript)

## 📋 Descripción del proyecto

**Melina IA** es una maqueta navegable (prototipo estático) diseñada para guiar a apicultores, distribuidores y clientes finales en consultas técnicas sobre el manejo de colmenas y la comercialización de miel pura y sus derivados (propóleo, polen, cera).

El prototipo está construido al 100 % con **HTML5** y **CSS3** (empleando el selector `:target`, diseño *responsive* a pantalla completa `100dvh` y animaciones SVG), permitiendo validar el flujo de interacción completo antes de integrar un modelo de lenguaje real.

## 🔄 Flujo de interacción y estados maquetados

La interfaz contempla los cuatro estados fundamentales de una experiencia conversacional con IA:

1. **Estado Vacío (`#estado-vacio`):** Recibe al usuario con la mascota animada (**Melina**) y tres tarjetas de preguntas sugeridas por categoría (*Ventas por mayor*, *Calidad y pureza* y *Manejo de apiario*), además de una barra inferior para escribir consultas.
2. **Estado Cargando (`#estado-cargando`):** Muestra la burbuja de la pregunta enviada junto con una animación de búsqueda rápida y un mensaje de estado (*"Buscando en el catálogo y fichas del apiario..."*) para evitar incertidumbre mientras responde el sistema.
3. **Estado de Respuesta con Fuente Verificable (`#estado-respuesta`):**
   - **Pregunta de ejemplo:** *"¿Cuál es el precio mayorista del kilo de miel multifloral y qué presentaciones manejan?"*
   - **Respuesta y trazabilidad:** Presenta los precios vigentes ($24.000 COP/kg desde 10 kg) y formatos de empaque, acompañada obligatoriamente por el bloque de **Fuente verificable** (*Lista Oficial de Precios Mayoristas y Derivados Apícolas 2026 — Apiario El Panal, Pág. 4*).
4. **Estado de Error Honesto (`#estado-error`):** Evita códigos técnicos crudos (como `Error 500`) y explica con claridad la falla temporal al consultar el inventario, ofreciendo dos acciones inmediatas: **Reintentar ahora** o **Contactar al apicultor**.

## 🛡️ Elementos de confianza y control humano

- **Aviso de límites a la vista:** Ubicado de forma permanente en la franja superior bajo la cabecera (*"Aviso de transparencia: Soy una inteligencia artificial. Puedo cometer errores..."*), garantizando que el usuario conozca los alcances del sistema antes de interactuar.
- **Salida hacia una persona real:** Botón siempre visible en la cabecera (**"Hablar con un apicultor"**) y accesos directos en los estados de respuesta y error. Al seleccionarlo (`#derivar-humano`), despliega los canales directos de atención humana, horarios y tiempo estimado de respuesta (< 15 minutos).

## 🧪 Hallazgos y mejoras tras pruebas con otro equipo

Se realizó una prueba de usabilidad en silencio con integrantes de otro clan bajo la tarea concreta de consultar el precio mayorista de la miel y contactar a un asesor humano. A partir de la observación se aplicaron tres mejoras:

| Hallazgo detectado | Corrección aplicada en la interfaz |
| :--- | :--- |
| **Jerarquía visual:** En pantallas de escritorio, la abeja guía se percibía pequeña frente al tamaño de las tarjetas de sugerencias. | Se amplió el tamaño responsivo del SVG principal (hasta `225px` en escritorio y `96px` en las respuestas) para reforzar la identidad visual y la claridad de sus expresiones por estado. |
| **Navegación entre estados:** Al querer probar el estado de error después de ver una respuesta, los usuarios debían regresar al inicio y pasar por "Cargando". | Se añadió una barra superior de selección rápida (`1. Inicio`, `2. Cargando`, `3. Respuesta`, `4. Error`) y controles directos debajo de cada tarjeta. |
| **Salida humana en fallos:** Ante el mensaje de error, los usuarios buscaban la solución dentro de la misma alerta roja antes de mirar la cabecera. | Se integró el botón **"Contactar al apicultor"** junto a **"Reintentar ahora"** dentro del contenedor de error. |

## 🚀 Cómo ejecutar la maqueta

1. Descarga o clona este repositorio.
2. Asegúrate de mantener `index.html` y `styles.css` en la misma carpeta.
3. Abre `index.html` directamente en cualquier navegador web moderno (Chrome, Firefox, Edge o Safari) o usando *Live Server*.