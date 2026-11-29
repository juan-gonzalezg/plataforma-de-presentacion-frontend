# Tutoriales por pantalla

Documento de referencia de los recorridos guiados (`SpotlightTour`) disponibles en la plataforma. Incluye el texto exacto que ve el usuario en cada paso, cómo se abre cada guía y los atajos relacionados.

## Resumen

| Pantalla | Vista interna | Cómo se abre el tutorial | Pasos |
| --- | --- | --- | --- |
| Inicio | `home` | Botón **Guía de inicio** en la cabecera. Aparece automáticamente la primera vez. | 3 |
| Presentación | `presentation` | Botón **Tutorial** en la barra superior, tecla `?` o `H`. Aparece automáticamente la primera vez. | 3 |
| Modo de Estudio | `notebooklm` | Botón **Tutorial** en la cabecera, tecla `?` o `H`. Aparece automáticamente la primera vez. | 3 |

> Nota: en los comentarios del código se menciona «? Guía», pero en la interfaz los botones reales dicen **Guía de inicio** (Inicio) y **Tutorial** (Presentación y Modo de Estudio). En el Inicio no hay atajo de teclado propio para abrir la guía.

## Comportamiento común de las guías

- La guía se muestra **una sola vez por pantalla**: 500 ms después de entrar, si aún no se ha marcado como vista.
- El estado «ya vista» se guarda en `localStorage`, clave `presentacion-guide-seen`, con un valor por vista (`home`, `presentation`, `study`). No se exporta en los respaldos de sesión. Si `localStorage` falla, la guía puede volver a aparecer, sin afectar al resto de la aplicación.
- Al cerrar la guía (o al llegar al último paso y pulsar **Listo**) se marca como vista, pero el botón sigue disponible para volver a verla.
- Cada paso atenúa el resto de la pantalla y deja nítida solo la zona indicada por su selector `data-tour`.
- Controles de la tarjeta: **Saltar guía**, **Anterior** (desde el segundo paso), **Siguiente** y **Listo** en el último paso. También hay un botón **Salir** arriba a la derecha.
- Se puede cerrar con `Esc` o haciendo clic fuera de la tarjeta. Mientras la guía está abierta, los atajos globales no mueven la presentación.
- El lenguaje es deliberadamente sencillo: «preguntar sobre el tema», «leer el documento», «ver la lámina», «usar las flechas», sin tecnicismos internos.

## ¿Dónde descargar el PDF?

| Pantalla | Ubicación exacta | Acción |
| --- | --- | --- |
| Inicio | Al pie de cada tarjeta de módulo, botón **PDF** (junto a **PPTX** y **MD**) | Descarga el PDF oficial del módulo. |
| Presentación | Barra superior → **Notas Vivas** (`N`) → botón **Descargar material** en la cabecera del panel | Descarga el PDF oficial del módulo. |
| Modo de Estudio | No hay botón de descarga directa en la celda **Documento PDF**; solo permite leerlo y ampliarlo | Para guardarlo, usa el botón **PDF** del Inicio o **Descargar material** en Notas Vivas. |

Notas:

- El botón aparece solo si el módulo tiene archivo PDF configurado; si no, la tarjeta del Inicio muestra «Sin material».
- Si el visor integrado no puede renderizar el PDF, muestra el aviso «No se pudo renderizar el PDF en el visor. Puedes descargarlo directamente»; usa alguna de las dos ubicaciones de la tabla.
- **Exportar notas** descarga apuntes en Markdown, no el PDF.

---

## 1. Inicio (Home)

**Apertura:** botón **Guía de inicio** en la cabecera, junto a *Sincronizar*, *Preparar offline* y los controles de accesibilidad. También se muestra automáticamente en la primera visita.

### Paso 1 de 3 — Buscar módulos

- **Zona resaltada:** barra de búsqueda (`[data-tour="home-search"]`).
- **Texto:** «Escribe aquí el nombre del tema, la categoría o una etiqueta para encontrar el módulo que necesitas. No importa si omites acentos o escribes en mayúsculas.»

### Paso 2 de 3 — Tarjetas de módulos

- **Zona resaltada:** grilla de módulos (`[data-tour="home-modules"]`).
- **Texto:** «Cada tarjeta te deja entrar a Estudiar (IA) o a Presentación. Pulsa el botón PDF al pie de la tarjeta si quieres guardar el material.»

### Paso 3 de 3 — Estado y sincronización

- **Zona resaltada:** grupo de estado de la cabecera (`[data-tour="home-status"]`).
- **Texto:** «Aquí actualizas los materiales y revisas si están disponibles, sin interrumpir la elección del módulo.»

### Contexto de la pantalla (fuera del tutorial)

- La barra de búsqueda filtra la grilla por **título, subtítulo, categoría, resumen y etiquetas**, sin distinción de acentos ni mayúsculas (p. ej., «apostol» encuentra «Apóstol»). Muestra cuántos módulos coinciden y tiene un botón **Limpiar**; si no hay resultados, ofrece **Ver todos los módulos**.
- Cada tarjeta muestra título, resumen, etiquetas, número de láminas y duración estimada.
- Descargas disponibles según el módulo: **PDF**, **PPTX** y **MD** (notas Markdown). El botón **PDF** está al pie de la tarjeta, junto a los otros formatos.
- Entradas: **Estudiar (IA)** abre el Modo de Estudio; **Presentación** abre la exposición.
- **Sincronizar** descubre/actualiza los módulos disponibles; **Preparar offline** guarda los módulos en el navegador para consultarlos sin conexión (el chat y las descargas siguen requiriendo internet).
- El pie recuerda los atajos de la sesión: flechas, `N`, `Q` y `Esc`.

---

## 2. Presentación

**Apertura:** botón **Tutorial** en la barra superior; tecla `?` o `H`; o aparición automática en la primera visita.

### Paso 1 de 3 — Herramientas de la sesión

- **Zona resaltada:** barra de herramientas (`[data-tour="presentation-toolbar"]`).
- **Texto:** «Aquí tienes "Duda al Vuelo" (Q) para consultar con IA citando fuentes, "Notas Vivas" (N) para abrir el documento interactivo —donde puedes pulsar "Descargar material" para guardar el PDF—, el Modo de Estudio y el Robot asistente. Puedes volver a ver este tutorial cuando quieras con el botón "Tutorial" o la tecla "?".»

### Paso 2 de 3 — Diapositiva Interactiva

- **Zona resaltada:** lámina principal (`[data-tour="presentation-slide"]`).
- **Texto:** «La lámina se muestra en formato cinematográfico. Avanza con las flechas del teclado (← / →) o la barra espaciadora; las ideas clave y el contenido se adaptan dinámicamente.»

### Paso 3 de 3 — Navegación y Miniaturas

- **Zona resaltada:** barra inferior de navegación (`[data-tour="presentation-nav"]`).
- **Texto:** «Usa las flechas inferiores o haz clic en las miniaturas para saltar directamente a cualquier lámina. El contador muestra tu progreso en la sesión.»

### Atajos y controles de la pantalla

| Tecla / control | Acción |
| --- | --- |
| `→` o Espacio | Siguiente lámina |
| `←` | Lámina anterior |
| `Q` o `Ctrl+K` | Abrir «Duda al Vuelo» (Spotlight) |
| `N` | Abrir/cerrar «Notas Vivas» (en su cabecera, **Descargar material** guarda el PDF) |
| `R` | Cambiar presencia del robot: Completo → Discreto → Oculto (por defecto: Discreto) |
| `?` o `H` | Reabrir el tutorial |
| `Esc` | Cerrar paneles abiertos (Spotlight, Notas Vivas, bitácora) |
| Botón **Home** | Volver al selector de módulos |
| Botón **Modo de Estudio** | Abrir asistente + documento + lámina |

Los atajos no actúan mientras se escribe en un campo de texto ni mientras hay una guía abierta.

---

## 3. Modo de Estudio

**Apertura:** botón **Tutorial** en la cabecera; tecla `?` o `H`; o aparición automática en la primera visita.

### Paso 1 de 3 — Asistente de Estudio

- **Zona resaltada:** celda del asistente, arriba a la izquierda (`[data-tour="study-assistant"]`).
- **Texto:** «Aquí puedes hacer preguntas sobre el tema y leer las respuestas basadas en el material. Escribe abajo y pulsa Enter para enviar (o Shift + Enter para saltar de línea).»
- **Por qué ayuda (criterio UX):** ubica de inmediato dónde resolver dudas sin tener que explorar menús.

### Paso 2 de 3 — Documento PDF

- **Zona resaltada:** celda del documento, arriba a la derecha (`[data-tour="study-pdf"]`).
- **Texto:** «Aquí ves el documento original del módulo. Puedes cambiar de página, hacer scroll dentro del texto o pulsar Ampliar para leerlo con más espacio. Para descargarlo, usa "Descargar material" en Notas Vivas (presentación) o el botón PDF en el Inicio.»
- **Por qué ayuda (criterio UX):** conecta la lectura del documento fuente con las respuestas de la IA.

### Paso 3 de 3 — Lámina y teclado

- **Zona resaltada:** lámina a todo lo ancho, abajo (`[data-tour="study-slide"]`).
- **Texto:** «Abajo tienes la lámina a todo lo ancho para leerla con comodidad. Si haces clic o scroll en un bloque, podrás moverte con las flechas del teclado; y cuando quieras, pulsa Salir para cerrar esta guía.»
- **Por qué ayuda (criterio UX):** explica en una frase sencilla la amplitud de la diapositiva y la interacción por bloque sin abrumar con reglas técnicas.

### Comportamiento de teclado de la pantalla

- La «celda activa» se decide al hacer clic, enfocar o hacer scroll sobre el Asistente, el PDF o la Lámina. El teclado actúa sobre esa celda para evitar acciones en la zona equivocada.
- En el **Asistente**: `Enter` envía la pregunta; `Shift + Enter` inserta un salto de línea.
- Con la **Lámina** activa: `←` / `→` cambian de lámina.
- Con el **PDF** activo: `↑` / `↓` desplazan 120 px; `Re Pág` / `Av Pág` desplazan ~90 % de la altura; Espacio equivale a desplazarse hacia abajo.
- `?` o `H` reabren la guía desde cualquier celda (excepto mientras se escribe).
- La cabecera es **fija** (`sticky`, `z-30`): el título del módulo, el robot discreto y los botones siguen visibles al desplazarse hasta la lámina. Queda por debajo de la bitácora (`z-40`) y del tutorial (`z-100`).
- Botones de cabecera: **Inicio**, **Presentación**, accesibilidad y **Tutorial**.

---

## Fuentes

- Implementación de los pasos y textos:
  - `plataforma-de-presentacion-frontend/src/components/P01_Home.tsx`
  - `plataforma-de-presentacion-frontend/src/components/P02_Presentacion.tsx`
  - `plataforma-de-presentacion-frontend/src/components/P03_NotebookLM.tsx`
- Componente común del recorrido: `plataforma-de-presentacion-frontend/src/components/SpotlightTour.tsx`
- Persistencia de «guía vista»: `plataforma-de-presentacion-frontend/src/lib/guideSeen.ts`
- Atajos globales: `plataforma-de-presentacion-frontend/src/App.tsx`
- Criterios de diseño UX: `uiux/1. Reglas generales del spotlight t.txt`
