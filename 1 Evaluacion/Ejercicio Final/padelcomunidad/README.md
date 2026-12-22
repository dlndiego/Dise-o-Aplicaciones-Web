# PádelComunidad 2.0 · Plantilla de partida

Proyecto integrador de **Diseño de Interfaces Web (0615) · 2.º DAW**.
Todo el alumnado parte de esta plantilla, use o no Figma.

## Puesta en marcha (2 minutos)

Requisitos: **Node.js 12.22 o superior** y **VS Code**. Compruébalo con `node -v` y `npm -v`.

Las dependencias (Sass y Stylelint) ya vienen dentro de la carpeta `node_modules`: **no hace falta ejecutar `npm install`** ni tener conexión a internet.

```bash
npm run dev        # compila scss/ → css/estilos.css y vigila cambios
```

Abre `guia.html` con **Live Preview** (clic derecho → *Show Preview*) o con tu navegador.
Al abrir la carpeta, VS Code te propondrá las extensiones recomendadas: acéptalas.

| Script | Qué hace |
| --- | --- |
| `npm run dev` | Compila en modo vigilancia mientras trabajas |
| `npm run build` | Compila una vez |
| `npm run lint` | Revisa el SCSS con las reglas del proyecto |
| `npm run check` | `build` + `lint`. **Debe terminar sin errores antes de cada commit** |

## Estructura

```text
scss/
├── main.scss          Hoja maestra: solo @use, en orden
├── _capas.scss        Orden de la cascada con @layer
├── abstracts/         No genera CSS: tokens, funciones, mixins, verificador de contraste
│   └── _tokens.scss   ← ÚNICA fuente de verdad del diseño. Empiezas aquí.
├── tokens/            Convierte los tokens Sass en Custom Properties (:root) y gestiona el tema
├── base/              Reset y estilos de etiquetas HTML (sin clases)
├── layout/            Estructura de página (contenedor, rejillas)
├── components/        Bloques BEM: botón (resuelto), turno (por hacer), guía
└── utilities/         Clases de utilidad; única capa donde se permite !important
css/estilos.css        Hoja compilada: la única que enlazan los HTML. No la edites a mano.
guia.html              Guía de estilo viva
docs/                  Ficha de caso, decisiones de diseño, registro de licencias
```

## Reglas que comprueba la plantilla

- **Contraste**: Sass detiene la compilación si un par de `$pares-contraste` no llega al mínimo, en tema claro u oscuro.
- **Stylelint**: hexadecimales solo en `_tokens.scss`, especificidad máxima (0,2,0), nada de IDs ni `!important`, BEM, anidado ≤ 3, prohibido `@import`.

## Ruta A · Vengo de Figma

1. En Figma, abre el panel de **Variables** (*Local variables*).
2. Copia cada color a `$primitivos` y cada alias a `$tema` en `scss/abstracts/_tokens.scss`.
3. Copia tamaños de texto, espaciados y radios **en px**: la plantilla los convierte a rem.
4. No copies código de plugins de Figma: genera posiciones absolutas y medidas fijas.

## Commits

Un commit al final de cada sesión: `S01: tokens de color del caso 07`.

## Mediciones de `<main>`

| Página | Viewport | Porcentaje | Captura |
|---|---|---|---|
| Turnos | 390 × 844 | 50 % | [Ver](docs/medidas/index-390.png) |
| Turnos | 768 × 1024 | 67 % | [Ver](docs/medidas/index-768.png) |
| Turnos | 1440 × 900 | 80 % | [Ver](docs/medidas/index-1440.png) |
| Confirmar reserva | 390 × 844 | 82 % | [Ver](docs/medidas/reserva-390.png) |
| Confirmar reserva | 768 × 1024 | 87% | [Ver](docs/medidas/reserva-768.png) |
| Confirmar reserva | 1440 × 900 |  93% | [Ver](docs/medidas/reserva-1440.png) |

### Nota crítica sobre la barra inferior

La medición original de main no tiene en cuenta
la superposición del menú inferior fijo.

Al descontar la superficie cubierta por el menú
a 390 × 844, obtenemos:

- Turnos: 100 % original y 77 % realmente visible.
- Confirmar reserva: 100 % original y 77 % realmente visible.

Esto demuestra que la superficie calculada por
el script original puede ser superior a la
superficie que realmente ve el usuario.

## Conflictos de cascada

### Conflicto n.º 1: Fase 3

### Conflicto n.º 2: Módulo condicional de invitados

#### Cálculo de la especificidad

Selector sin `:where()`:

`.reserva__formulario:has([name="invitados"][value="0"]:checked) .aviso`

- `.reserva__formulario`: (0,1,0).
- `[name="invitados"]`: (0,1,0).
- `[value="0"]`: (0,1,0).
- `:checked`: (0,1,0).
- `.aviso`: (0,1,0).

Especificidad total: **(0,5,0)**.

Selector con `:where()`:

`.reserva__formulario:has(:where([name="invitados"][value="0"]:checked)) .aviso`

- `.reserva__formulario`: (0,1,0).
- `:has(:where(...))`: (0,0,0).
- `.aviso`: (0,1,0).

Especificidad total: **(0,2,0)**.

Stylelint rechazaría el primer selector porque supera la especificidad máxima permitida de (0,2,0). El segundo selector cumple el límite porque `:where()` tiene especificidad cero.

#### Conflicto entre capas

| Selector | Especificidad | Capa | Declaración |
|---|---|---|---|
| `.aviso` | (0,1,0) | components | `display: grid` |
| `.reserva__formulario:has(:where([name="invitados"][value="0"]:checked)) .aviso` | (0,2,0) | layout | `display: none` |

Al mover la regla condicional a la capa layout, el aviso sigue visible aunque no haya invitados. Esto ocurre porque la capa components tiene mayor prioridad que layout, independientemente de la especificidad de los selectores.

La solución consiste en mantener ambas reglas dentro de la capa components, donde gana el selector condicional por tener mayor especificidad.

#### Conflicto por orden de aparición

| Selector | Especificidad | Capa |
|---|---|---|
| `.reserva__formulario .aviso__total` | (0,2,0) | components |
| `.reserva__formulario:has(:where([name="invitados"][value="2"]:checked)) .aviso__total--2` | (0,2,0) | components |

Si se coloca el bucle `@for` antes de la regla que oculta los importes, el importe seleccionado no aparece.

Como ambas reglas tienen la misma especificidad y pertenecen a la misma capa, gana la última regla escrita.

La solución consiste en colocar el bucle `@for` después de la regla que oculta todos los importes.

#### Conflicto n.º 3: impresión frente al tema oscuro

Selectores enfrentados:
- :where(:root:has([name="tema"][value="oscuro"]:checked))
- :root
Especificidad:
- El primer selector tiene una especificidad de (0,0,0), porque todo su contenido está dentro de :where().
- El segundo selector tiene una especificidad de (0,1,0), porque :root es una pseudoclase.
Capas:
- El primer selector pertenece a la capa tokens.
- El segundo selector pertenece a la capa impresion.
Resolución del conflicto:

Cuando se imprime el justificante con el tema oscuro seleccionado, gana la regla de la capa impresion, porque está declarada después de tokens en _capas.scss.

La prioridad de las capas se evalúa antes que la especificidad. Por tanto, el justificante se imprime en negro sobre blanco aunque el usuario tenga seleccionado el tema oscuro.

Además, mediante un bucle @each se redefinen los tokens de color utilizando el mapa $impresion, sin necesidad de duplicar los estilos de los componentes.

## Estilos en línea

El único estilo en línea permitido en las páginas del proyecto es `style="--ocupacion: 75%"`, utilizado en el componente de ocupación de Mis turnos.

Esta propiedad personalizada permite pasar un dato que cambia en cada reserva desde el HTML hasta la hoja de estilos.

El diseño de la barra, sus colores, su altura y sus bordes se definen en `_ocupacion.scss`, utilizando los tokens del proyecto.

Si utilizáramos directamente `style="width: 75%; background: ...;"`, estaríamos mezclando el contenido con la presentación, dificultando el mantenimiento, la reutilización del componente y la adaptación a los temas claro y oscuro.

Además, el componente utiliza `var(--ocupacion, 0%)` para mostrar una barra vacía cuando no se proporciona el porcentaje, manteniendo visible el texto de ocupación.