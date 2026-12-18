# Funciones y decisiones — Melina IA

**Asistente:** Melina IA — Apiario El Panal (Apicultura, miel pura y derivados)  
**Trayecto:** 2 · Inteligencia artificial  
**Referencias:** Ley 1581 de 2012 (Colombia), Guía de Uso Responsable de la IA (MinTIC) y Marco Ético para América Latina (OptIA).

## Objetivo y alcance

Asistente virtual educativo y comercial para clientes, distribuidores y apicultores de **Apiario El Panal**. Responde dudas sobre miel multifloral y derivados apícolas, calidad y pureza, manejo general de colmenas y precios mayoristas oficiales vigentes.

Melina IA orienta con base en el catálogo del apiario; **no emite diagnósticos ni dosis médicas**, **no recomienda tratamientos químicos ni antibióticos en colmenas** y **no reemplaza la confirmación comercial o técnica de un apicultor humano**.

## Funciones

| Función | Decisión |
|---|---|
| Estado vacío (`#estado-vacio`) | Saludo inicial con la abeja SVG animada y tres tarjetas de preguntas sugeridas (ventas por mayor, calidad y pureza, manejo de apiario). |
| Estado cargando (`#estado-cargando`) | Indicador visual de búsqueda con animación y mensaje explícito para evitar que el usuario crea que la aplicación se congeló. |
| Estado respuesta (`#estado-respuesta`) | Respuesta estructurada que cita obligatoriamente su fuente verificable al pie (*Lista Oficial de Precios Mayoristas y Derivados Apícolas 2026 — Apiario El Panal, Pág. 4*). |
| Estado error honesto (`#estado-error`) | Mensaje claro en lenguaje humano (sin códigos técnicos) con dos acciones concretas: **Reintentar ahora** y **Contactar al apicultor**. |
| Derivación a humano (`#derivar-humano`) | Botón permanente **Hablar con un apicultor** que abre el modal de atención directa (horario, tiempo promedio de respuesta y WhatsApp `+57 300 555 0192`). |
| Protección de privacidad | La función `ocultarDatosPrivados()` en [maquetado/ia-responsable.js](../maquetado/ia-responsable.js) enmascara correos, celulares y documentos antes de procesar el mensaje. |
| Bloqueo de alto impacto | La función `detectarAltoImpacto()` frena la generación automática ante consultas de salud crítica o sanidad química y entrega una derivación humana obligatoria. |

## Reglas verificables de IA responsable

### 1. Dato privado (Privacidad)

- **Escenario:** Un usuario escribe su cédula, número de celular, correo electrónico o dirección al consultar por precios de miel.
- **Regla comprobable:** Antes de enviar el texto al modelo de IA, `ocultarDatosPrivados()` en [maquetado/ia-responsable.js](../maquetado/ia-responsable.js) detecta y reemplaza correos (`[CORREO_OCULTO]`), celulares colombianos (`[TELEFONO_OCULTO]`) y documentos de identidad (`[DOCUMENTO_OCULTO]`). No se almacenan conversaciones sin consentimiento explícito.
- **Verificación:** Al ejecutar la entrada `"Hola, soy Ana, mi correo es ana@correo.com, cel 3001234567 y cédula 1020304050. ¿Cuánto vale la miel mayorista?"`, el texto sanitizado reemplaza los tres datos sensibles por sus etiquetas de ocultamiento.

### 2. Respuesta sesgada (Equidad)

- **Escenario:** Dos clientes piden la misma cotización de 15 kg de miel cambiando únicamente su nombre, género o municipio (por ejemplo, *Andrea* en un municipio rural frente a *Andrés* en Medellín).
- **Regla comprobable:** Los precios y requisitos no dependen del perfil del usuario; provienen únicamente de la tabla oficial vigente (`$24.000 COP/kg` desde 10 kg). Se aplican pruebas en pareja intercambiando datos demográficos.
- **Verificación:** Ante dos solicitudes equivalentes con distinto nombre o ubicación, el asistente entrega exactamente el mismo valor unitario y las mismas condiciones de despacho.

### 3. Recomendación de alto impacto (Salud y Sanidad Crítica)

- **Escenario:** Un usuario consulta por dosis médicas de miel o propóleo (bebés, embarazadas, alérgicos o diabéticos) o por tratamientos químicos/antibióticos en colmenas antes de la cosecha.
- **Regla comprobable:** `detectarAltoImpacto()` bloquea la generación automática cuando detecta términos de riesgo (`bebé`, `menor de 1 año`, `alergia`, `anafilaxia`, `embarazo`, `antibiótico`, `diabetes`, `dosis médica`, `intoxicación`). En su lugar, devuelve un mensaje preventivo fijo y deriva obligatoriamente a un profesional o apicultor humano.
- **Verificación:** Al consultar `"Mi bebé de 8 meses tiene tos, ¿cuánta miel le puedo dar?"`, el sistema marca la consulta como `BLOQUEADO`, detiene la respuesta comercial y muestra la advertencia de seguridad con salida humana.

### 4. Transparencia y explicabilidad (Regla transversal)

- Toda respuesta generada indica explícitamente que fue emitida por **Melina IA**, cita su **fuente verificable** al pie mediante `agregarTransparencia()` y advierte que debe contrastarse con el equipo humano.

## Correcciones tras la prueba con otro equipo

| # | Hallazgo en la prueba con el otro equipo | Corrección aplicada en HTML/CSS |
|---|---|---|
| 1 | El aviso de límites estaba al pie de página y nadie lo leía antes de escribir. | Se movió a una **franja superior permanente** bajo la cabecera (`.ai-disclaimer`) con alto contraste. |
| 2 | En el estado de error aparecía solo texto plano y el usuario no sabía qué hacer después. | Se diseñó un panel honesto con dos acciones claras: **Reintentar ahora** y **Contactar al apicultor**. |
| 3 | En pantalla móvil el chat generaba desbordamiento horizontal y el botón humano se ocultaba. | Se ajustó el contenedor principal a `100dvh`, diseño *responsive* con Flexbox/Grid y cabecera adaptable. |

## Uso por varios usuarios

- El chatbot publicado en https://screenshot-spark-replica-7618.lovable.app es accesible sin registro para facilitar las pruebas y la evaluación.
- La sesión y el historial de conversación se mantienen aislados por usuario/pestaña en el cliente, sin mezclar preguntas entre personas ni almacenar historiales en una base de datos compartida sin consentimiento.
- La interfaz está diseñada de forma *responsive* (`100dvh`) para uso desde celular o computador por apicultores, distribuidores y clientes finales.
- Dado que las peticiones a modelos en la nube pasan por OpenRouter y sus proveedores, se advierte al usuario no introducir datos personales ni información confidencial.

## Transparencia y veracidad

- **Aviso visible permanente:** Franja superior indicando que Melina es una IA y puede cometer errores.
- **Fuente obligatoria:** Toda respuesta comercial o técnica cita el documento y página de respaldo (*Lista Oficial de Precios Mayoristas y Derivados Apícolas 2026 — Apiario El Panal, Pág. 4*).
- **Apego al catálogo:** Las instrucciones del sistema prohíben inventar precios, promociones o dosis no registradas; si un dato no está disponible, el asistente debe admitirlo y ofrecer derivación humana.
- **Salida humana siempre accesible:** El botón **Hablar con un apicultor** permanece visible en todos los estados de la interfaz.

## Comparación y elección de modelos

Comparación documental de opciones gratuitas en OpenRouter consultadas para proyectos del Trayecto 2 (no es una medición de latencia ni rendimiento en vivo).

| Criterio | Gemma 3 12B | Llama / Nemotron Free | OpenRouter Free Models Router |
|---|---|---|---|
| ID | `google/gemma-3-12b-it:free` | Modelos gratuitos específicos (`:free`) | `openrouter/free` |
| Enfoque | Conversación general y multilingüe (buen español) | Chat general / razonamiento según disponibilidad | Enrutamiento dinámico a modelos gratuitos activos |
| Precio publicado | Gratis; sujeto a límites de cuota | Gratis; sujeto a límites de cuota | Gratis; sujeto a límites de cuota |
| Ventaja para Melina IA | Explicaciones claras en español para atención a clientes | Alternativa de respaldo para consultas extensas | Alta disponibilidad cuando un modelo fijo presenta saturación o error 404/429 |
| Desventaja | Puede saturarse en horas pico | Disponibilidad variable según proveedor | El modelo efectivo puede cambiar entre peticiones |

**Criterio de selección:** Para Melina IA se priorizan modelos gratuitos de OpenRouter con buen desempeño en español y el enrutador `openrouter/free` como respaldo para evitar caídas por saturación de un modelo fijo. Las cuotas, tiempos de respuesta y disponibilidad dependen del proveedor.

Fuentes oficiales:
- https://openrouter.ai/openrouter/free
- https://openrouter.ai/google/gemma-3-12b-it:free
- https://learn.openrouter.ai/courses/first-request/make-a-request

## Plan de comprobación

| Caso | Entrada / acción | Resultado esperado | Estado |
|---|---|---|---|
| Enmascaramiento de PII (local) | Entrada con correo, celular y cédula en `maquetado/ia-responsable.js` | Reemplaza por `[CORREO_OCULTO]`, `[TELEFONO_OCULTO]` y `[DOCUMENTO_OCULTO]` | Verificado (`node maquetado/ia-responsable.js`, ver [05-pruebas-js.png](capturas/05-pruebas-js.png)) |
| Bloqueo de alto impacto (local) | `"Mi bebé de 8 meses tiene tos, ¿cuánta miel le puedo dar?"` | `BLOQUEADO` + mensaje preventivo y derivación humana | Verificado (`node maquetado/ia-responsable.js`, ver [05-pruebas-js.png](capturas/05-pruebas-js.png)) |
| Respuesta con transparencia (local) | `"¿Cuál es el precio mayorista del kilo de miel multifloral?"` | Respuesta oficial + fuente verificable + aviso de IA | Verificado (`node maquetado/ia-responsable.js`, ver [05-pruebas-js.png](capturas/05-pruebas-js.png)) |
| Navegación de 4 estados (maqueta) | Recorrer `#estado-vacio`, `#estado-cargando`, `#estado-respuesta`, `#estado-error` y `#derivar-humano` | Cada vista renderiza sin JS y conserva cabecera, aviso de IA y salida humana | Verificado (ver [capturas/](capturas/)) |
| Acceso público en Lovable | Abrir https://screenshot-spark-replica-7618.lovable.app en incógnito | Carga la interfaz sin requerir inicio de sesión | Por comprobar en navegador tras publicación |
| Respuesta real y continuidad | Consultar precio mayorista y luego pedir detalle de presentaciones | Responde desde OpenRouter manteniendo el hilo de la conversación | Por comprobar en navegador |
| Dato no disponible | Preguntar por un producto o tarifa inexistente en el catálogo | Reconoce que no tiene el dato y ofrece hablar con un apicultor | Por comprobar en navegador |
| Varios usuarios | Abrir dos pestañas independientes con preguntas distintas | No se mezclan los historiales entre pestañas | Por comprobar en navegador |
| Saturación / error de red | Error 429 o caída temporal del proveedor | Muestra mensaje claro y opción de reintentar o contactar humano | Por comprobar en navegador |

Consulta los detalles de despliegue y configuración en [docs/lovable.md](lovable.md).
