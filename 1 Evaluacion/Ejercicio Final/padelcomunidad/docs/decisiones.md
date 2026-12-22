# Documento de decisiones de diseño

> Cada decisión: **qué** elegiste, **por qué**, y **qué alternativa descartaste**.
> Se evalúa la justificación, no la longitud. Máximo 2 páginas en la Fase 1.

## Ruta de trabajo

- [ ] Ruta A · Figma (enlace con permiso de lectura: …)
- [x] Ruta B · VS Code (diseño directamente en `guia.html`)

## 1. Color (RA1 · CE b)

- Tono de acento de la ficha y cómo has obtenido la escala (50 … 950):
- Por qué el acento de texto/fondo es el 700 en claro y el 400 en oscuro (o el que elijas):
- Tokens semánticos añadidos y para qué:
- Pares de contraste añadidos a `$pares-contraste`:

#### `Respuesta: `

Simplemente hemos dejado fijo el grado de color y he ido tocando la saturacion en `(TOKENS.SCSS)`, ademas de ir compilandolo y ir comprobando que el contraste de los colores fuese correcto, para ello he usado la herramienta de *contrast-ratio.com* y he ido probando hasta que me ha dado un resultado correcto.

## 2. Tipografía (RA1 · CE b)

- Familia elegida y por qué (rendimiento, legibilidad, licencia):
- Base y razón en móvil y escritorio. Por qué esas:
- Medida de línea (`max-inline-size` del párrafo en `ch`):

#### `Respuesta: `

Lo dejamos en el 16 y 18 px ya que es la nativa de un movil y un pc en `(TOKENS.SCSS)'.
*MOVIL*
1 rem = 16 px, por lo que la base de 1 rem es 16 px. La razón de línea la dejamos en 1.5 ya que es la recomendada para lectura en pantalla y el max-inline-size lo dejamos en 75 ch ya que es la recomendada para lectura en pantalla.
*PC*
1.125 rem = 18 px, por lo que la base de 1.125 rem es 18 px. La razón de línea la dejamos en 1.5 ya que es la recomendada para lectura en pantalla y el max-inline-size lo dejamos en 75 ch ya que es la recomendada para lectura en pantalla.

## 3. Espaciado y forma

- Escala de espaciado y radios. Si cambias algo respecto a la plantilla, por qué:


## 4. Componentes (RA1 · CE f)

| Componente | Estados | Cómo se resuelve cada estado en CSS |
| --- | --- | --- |
| Botón | normal, hover, foco, desactivado, secundario | |
| Turno | disponible, seleccionado, ocupado, foco | |
| Contador de invitados | | |
| Aviso de pago | | |

## 5. Comparativa de tecnologías (RA1 · CE e · RA2 · CE i)

| Criterio | Figma | Penpot | Diseño en código |
| --- | --- | --- | --- |
| Coste / licencia | | | |
| Traslado a código (handoff) | | | |
| Mantenimiento del sistema | | | |

| Criterio | Sass + CSS propio | CSS nativo sin preprocesador | Bootstrap / Tailwind |
| --- | --- | --- | --- |
| Tokens y temas | | | |
| Peso del CSS final | | | |
| Control de la cascada | | | |

---

**Decisión y motivo:**
## Decisiones por dispositivo

### Navegación adaptable

En el portal DOMOTIK se ha situado el menú principal en la parte inferior de la pantalla en dispositivos móviles para facilitar el acceso con el pulgar a sus cuatro secciones principales: Turnos, Mis turnos, Normas e Incidencias.

Desde el breakpoint md, el menú vuelve a la cabecera, aprovechando el mayor espacio horizontal disponible.

Se utiliza un único elemento `nav` por página, cuya posición cambia mediante CSS. Esto facilita el mantenimiento y evita duplicar los enlaces de navegación.

Se ha eliminado la altura fija de la cabecera para permitir que el nombre completo de la comunidad se adapte al espacio disponible sin provocar desbordamientos.

El orden del foco mediante teclado sigue siendo el orden del HTML. En móvil, el foco pasa desde la marca de la cabecera al menú inferior y después al contenido. Aunque se produce un salto visual, se conserva un orden lógico. El indicador de foco debe permanecer visible para evitar problemas de orientación.

### Confirmar reserva

En móvil, el resumen del turno aparece encima del formulario para que el usuario pueda comprobar la fecha, la pista y el horario antes de introducir los datos de su reserva.

Desde lg, se utiliza una rejilla de dos columnas. El formulario ocupa la columna izquierda y el resumen la derecha.

El resumen utiliza `position: sticky` para mantenerse visible mientras el usuario completa el formulario.

La reorganización se realiza mediante CSS Grid sin modificar el orden semántico del HTML.

### Rejilla de turnos

Las tarjetas de turnos se distribuyen mediante CSS Grid utilizando `repeat(auto-fill, minmax(min(100%, 14rem), 1fr))`.

Esta técnica permite adaptar automáticamente el número de columnas al espacio disponible sin utilizar breakpoints.

La función `min()` evita que el ancho mínimo de una tarjeta supere el ancho disponible del contenedor cuando la pantalla es estrecha o el usuario aumenta el tamaño del texto.

### Páginas de lectura

En móvil, las páginas de Normas, Aviso legal y Privacidad muestran el índice encima del contenido.

Desde lg, el índice pasa a una columna lateral izquierda y permanece visible durante el desplazamiento mediante `position: sticky`.

Desde xl, la columna del índice aumenta de 14rem a 18rem para aprovechar el espacio disponible.

### Alternativa descartada

Se ha descartado mantener el menú superior en dispositivos móviles.

El nombre completo de la Comunidad de Propietarios Conjunto Residencial la Alameda es largo y debe compartir espacio con cuatro enlaces de navegación. En pantallas estrechas, esta distribución puede provocar que los enlaces se compriman o se superpongan.

La barra inferior permite separar la marca de la navegación, mejora el acceso con el pulgar y mantiene visibles los cuatro enlaces principales.

Además, al reutilizar el mismo elemento `nav`, se evita duplicar código y se facilita el mantenimiento del portal.

### Tipografía fluida

Se ha aplicado la función `clamp()` al título de Confirmar reserva para adaptar progresivamente su tamaño a la anchura de la pantalla.

Se establece un tamaño mínimo de 1.75rem, un valor flexible de 1.25rem + 2vw y un máximo de 2.75rem.

Esta técnica permite adaptar la jerarquía visual sin introducir nuevos breakpoints y mantiene una coherencia con la escala tipográfica fluida que ya utiliza el proyecto.

### ¿Qué heurística de Nielsen se resiente?

Al cambiar de página, el tema seleccionado no se conserva porque el proyecto utiliza únicamente HTML y CSS, sin un mecanismo de almacenamiento de preferencias.

Esto afecta a la heurística de consistencia y estándares de Nielsen, ya que el usuario espera que su preferencia visual se mantenga durante la navegación por el portal.

Sistema es la opción predeterminada más adecuada porque respeta las preferencias del dispositivo del usuario sin obligarle a seleccionar manualmente un tema en cada página.

## Hojas alternativas

### Temas claro y oscuro

El tema utiliza tokens semánticos de color para adaptar la interfaz a las preferencias del usuario.

Los componentes utilizan propiedades personalizadas como `--color-fondo`, `--color-texto` y `--color-acento`, en lugar de colores escritos directamente.

De esta manera, no es necesario duplicar los estilos de cada componente para los diferentes temas. Se facilita el mantenimiento y se mantiene la coherencia visual de todo el portal.

### Persistencia del tema

Al cambiar de página, el tema seleccionado vuelve a Sistema, ya que el proyecto utiliza únicamente HTML y CSS, sin JavaScript ni almacenamiento de preferencias.

Esto afecta a la heurística de consistencia y estándares de Nielsen, porque el usuario espera que su elección se mantenga durante la navegación.

Sistema es la opción predeterminada más adecuada porque respeta las preferencias del dispositivo del usuario.

### Hoja de impresión

Se ha creado una hoja alternativa mediante `@media print` dentro de la capa `impresion`.

Para imprimir el justificante se eliminan el menú, el selector de tema, los botones, el enlace de salto y los enlaces del pie de página, porque no tienen utilidad interactiva en papel.

También se eliminan los fondos de color para ahorrar tinta y se fuerza el tema claro mediante el mapa `$impresion`.

Los enlaces visibles muestran su dirección mediante `attr(href)` y se evita dividir los bloques de información entre diferentes páginas mediante `break-inside: avoid`.

El objetivo es obtener un justificante legible, en negro sobre blanco y en una única hoja A4, independientemente del tema seleccionado en pantalla.