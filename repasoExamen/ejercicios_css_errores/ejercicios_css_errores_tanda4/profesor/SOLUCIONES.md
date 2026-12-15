# Soluciones – Ejercicios de buscar errores en CSS
Cada ejercicio tiene **12 errores**. Los números de línea corresponden al archivo `style.css` entregado al alumnado.
Tipos de error: *Nombre de propiedad*, *Valor no válido*, *Sintaxis*, *Selector*, *Lógica* (la propiedad es válida pero no hace lo que se pretende), *Cascada/especificidad* y *Unidades*.

---

## Ejercicio 13: Academia CodeCoruña

*Contenidos:* Unidades (rem, %), herencia, float y clear, pseudoclases (:active, :only-child) y display

### Error 1. `color: inheret` (valor mal escrito)
- **Dónde:** línea 28
- **Tipo:** Valor no válido · **Concepto:** Herencia (inherit)

```css
/* ❌ con error */
    color: inheret;

/* ✅ correcto */
    color: inherit;
```

El valor es `inherit`. Los enlaces no heredan el color de su padre por defecto, y con el valor mal escrito la declaración es inválida: los enlaces del menú se ven en azul/morado en lugar de blanco.

### Error 2. `width: 33%` más los márgenes supera el 100%
- **Dónde:** línea 55
- **Tipo:** Lógica · **Concepto:** Modelo de caja (ancho real) / %

```css
/* ❌ con error */
    width: 33%;

/* ✅ correcto */
    width: 32%;
```

El ancho real de cada columna es `width` + márgenes laterales: 33% + 0,5% + 0,5% = 34%, y tres columnas suman 102%. La tercera no cabe y salta a la línea siguiente. Con `32%` suman 99% y caben.

### Error 3. Coma decimal en `1,5rem`
- **Dónde:** línea 57
- **Tipo:** Sintaxis · **Concepto:** Unidades (decimales)

```css
/* ❌ con error */
    padding: 1,5rem;

/* ✅ correcto */
    padding: 1.5rem;
```

En CSS los decimales se escriben con **punto** (`1.5rem`), no con coma. Con la coma el valor es inválido y las tarjetas se quedan sin relleno interior.

### Error 4. Falta `display: block` en la imagen
- **Dónde:** en la regla de la línea 43 (`.portada img {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Display / margin: auto

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    display: block;
```

Una imagen es un elemento **en línea**, y `margin: auto` solo centra elementos de bloque. Sin `display: block` la imagen no se centra.

### Error 5. `:activo` en lugar de `:active`
- **Dónde:** línea 77
- **Tipo:** Selector · **Concepto:** Pseudoclases (:active)

```css
/* ❌ con error */
.boton:activo {

/* ✅ correcto */
.boton:active {
```

Las pseudoclases se escriben en **inglés**: `:active` es el estado mientras se mantiene pulsado el elemento. `:activo` no existe y el selector es inválido (pulsa el botón sin soltar para comprobarlo).

### Error 6. `:only-of-child` no existe
- **Dónde:** línea 98
- **Tipo:** Selector · **Concepto:** Pseudoclases (:only-child)

```css
/* ❌ con error */
.lista li:only-of-child {

/* ✅ correcto */
.lista li:only-child {
```

La pseudoclase correcta es `:only-child`: selecciona un elemento que es el **único hijo** de su padre (el «Proyecto final» de la segunda lista).

### Error 7. `atuo` en lugar de `auto`
- **Dónde:** línea 39
- **Tipo:** Valor no válido · **Concepto:** Modelo de caja (margin: auto)

```css
/* ❌ con error */
    margin: 0 atuo;

/* ✅ correcto */
    margin: 0 auto;
```

Un error de letras en la palabra `auto` invalida el atajo `margin` completo y el contenedor deja de centrarse en pantallas anchas.

### Error 8. `#limpiar` (id) en lugar de `.limpiar` (clase)
- **Dónde:** línea 81
- **Tipo:** Selector · **Concepto:** Selectores (id y clase) / clear

```css
/* ❌ con error */
#limpiar {

/* ✅ correcto */
.limpiar {
```

En el HTML `limpiar` es una **clase** (`class="limpiar"`), que se selecciona con punto. Con `#` el `clear: both` no se aplica y, como las columnas flotan, la sección de temas se mete a su lado.

### Error 9. `5opx` (una «o» en lugar del cero)
- **Dónde:** línea 46
- **Tipo:** Sintaxis · **Concepto:** Unidades

```css
/* ❌ con error */
    border-radius: 5opx;

/* ✅ correcto */
    border-radius: 12px;
```

El valor `5opx` lleva la letra «o» en lugar del número 0 (`50px`). No es una longitud válida y las esquinas de la imagen quedan sin redondear.

### Error 10. `display: block` en el botón
- **Dónde:** línea 68
- **Tipo:** Lógica · **Concepto:** Display

```css
/* ❌ con error */
    display: block;

/* ✅ correcto */
    display: inline-block;
```

Un elemento `block` ocupa **todo el ancho** disponible, así que el botón se estira. Para que se ajuste a su contenido y admita padding y margen hay que usar `inline-block`.

### Error 11. `.col, h3` con coma en lugar de espacio
- **Dónde:** línea 63
- **Tipo:** Selector · **Concepto:** Selectores (agrupación y descendientes)

```css
/* ❌ con error */
.col, h3 {

/* ✅ correcto */
.col h3 {
```

La coma significa «**y**»: aplica la regla a `.col` y también a todos los `h3`. Para seleccionar solo los `h3` que están dentro de una columna se usa el espacio (`.col h3`). El `margin-bottom` aplicado a las columnas altera su separación.

### Error 12. `:hover` colocado después de `:active`
- **Dónde:** línea 85
- **Tipo:** Cascada · **Concepto:** Pseudoclases (orden LVHA)

```css
/* ❌ con error */
/* `:hover` escrito después de `:active` */

/* ✅ correcto */
/* orden `:link`, `:hover`, `:active` */
```

El orden correcto es `:link`, `:visited`, `:hover`, `:active`. Si `:hover` va después de `:active` (misma especificidad), gana siempre y el color de «pulsado» no se ve mientras el cursor está encima.

---

## Ejercicio 14: Tienda Atlántica

*Contenidos:* Position (relative, absolute, fixed), z-index, menú desplegable, flex, pseudoelementos y selector de atributo

### Error 1. Falta `position: relative` en el elemento padre del submenú
- **Dónde:** falta la regla `.desplegable { position: relative; }` (debía estar justo antes de la línea 38)
- **Tipo:** Lógica · **Concepto:** Position (absolute)

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
.desplegable {
    position: relative;
}
```

El submenú es `absolute` y se coloca respecto al primer ancestro posicionado. Sin `position: relative` en `.desplegable`, lo hace respecto a la cabecera: aparece en el extremo izquierdo en lugar de justo debajo de «Mujer».

### Error 2. `z-index: 1` queda por debajo de las fotos
- **Dónde:** línea 43
- **Tipo:** Lógica · **Concepto:** z-index

```css
/* ❌ con error */
    z-index: 1;

/* ✅ correcto */
    z-index: 5;
```

Las fotos (`.foto`) están posicionadas con `z-index: 2`. El submenú, con `z-index: 1`, queda **debajo** de ellas y se tapa al desplegarse sobre el catálogo. Debe tener un valor mayor.

### Error 3. `relative` en lugar de `absolute` en la etiqueta
- **Dónde:** línea 76
- **Tipo:** Valor incorrecto · **Concepto:** Position (relative / absolute)

```css
/* ❌ con error */
    position: relative;

/* ✅ correcto */
    position: absolute;
```

Con `relative` el elemento sigue ocupando su sitio en el flujo (encima de la foto) y `top`/`right` solo lo desplazan un poco. Para superponerlo a la esquina de la foto hace falta `position: absolute`.

### Error 4. Falta `left: 0` en el aviso de cookies
- **Dónde:** en la regla de la línea 106 (`.cookies {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Position (fixed)

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    left: 0;
```

Un elemento posicionado con `left: 0` y `right: 0` a la vez se estira a todo el ancho. Con solo `right: 0` el aviso se encoge al tamaño de su texto y queda pegado a la derecha.

### Error 5. Falta `content` en el `::after`
- **Dónde:** en la regla de la línea 89 (`.precio::after {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Pseudoelementos (content)

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    content: " IVA incl.";
```

Los pseudoelementos solo se generan si tienen `content`, aunque sea vacío. Sin él no aparece el texto « IVA incl.» tras cada precio.

### Error 6. `[nuevo]` en lugar de `[data-nuevo]`
- **Dónde:** línea 93
- **Tipo:** Selector · **Concepto:** Selectores de atributo

```css
/* ❌ con error */
.prenda[nuevo] h3::after {

/* ✅ correcto */
.prenda[data-nuevo] h3::after {
```

El nombre del atributo en el HTML es `data-nuevo`; el selector `[atributo]` debe usar el nombre **completo**. Con `[nuevo]` no coincide con ninguna prenda y desaparece el «· Nuevo».

### Error 7. `display: flex` aplicado a `.menu` en lugar de a su `ul`
- **Dónde:** línea 22
- **Tipo:** Selector · **Concepto:** Flexbox (contenedor)

```css
/* ❌ con error */
.menu {

/* ✅ correcto */
.menu > ul {
```

Los elementos que forman la fila son los `<li>`, y su padre directo es el `<ul>`. Aplicar `display: flex` al `<nav>` solo convierte al `<ul>` en hijo flex: los elementos del menú siguen apilados y con viñetas.

### Error 8. `align-items: centre` (ortografía británica)
- **Dónde:** línea 16
- **Tipo:** Valor no válido · **Concepto:** Flexbox (align-items)

```css
/* ❌ con error */
    align-items: centre;

/* ✅ correcto */
    align-items: center;
```

Las propiedades CSS usan la ortografía americana: `center`. Con `centre` el valor es inválido y el logo y el menú quedan pegados arriba.

### Error 9. Falta `display: block` en la imagen
- **Dónde:** en la regla de la línea 71 (`.foto img {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Display

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    display: block;
```

Las imágenes son `inline` y se alinean con la línea de base del texto, lo que deja un pequeño hueco debajo. Con `display: block` desaparece y la foto encaja con su contenedor.

### Error 10. `width: 25%` no deja sitio para el `gap`
- **Dónde:** línea 61
- **Tipo:** Lógica · **Concepto:** Flexbox / % y gap

```css
/* ❌ con error */
    width: 25%;

/* ✅ correcto */
    width: 23%;
```

Cuatro tarjetas de 25% ya ocupan el 100% y los huecos de 20px no caben: la última salta a la línea siguiente. Con `23%` quedan 8% libres para los huecos.

### Error 11. `bottom: 100%` en lugar de `top: 100%`
- **Dónde:** línea 41
- **Tipo:** Valor incorrecto · **Concepto:** Position (absolute)

```css
/* ❌ con error */
    bottom: 100%;

/* ✅ correcto */
    top: 100%;
```

`top: 100%` coloca el submenú justo **debajo** de su padre; `bottom: 100%` lo coloca **encima**, fuera de la cabecera, donde no se ve.

### Error 12. Cinco valores en `margin`
- **Dónde:** línea 86
- **Tipo:** Sintaxis · **Concepto:** Modelo de caja (atajo margin)

```css
/* ❌ con error */
    margin: 10px 0 4px 0 0;

/* ✅ correcto */
    margin: 10px 0 4px;
```

El atajo `margin` admite **1, 2, 3 o 4** valores. Con cinco la declaración es inválida y los títulos se quedan sin margen.

---

## Ejercicio 15: Taberna O Cantiño

*Contenidos:* Grid y flexbox combinados, pseudoelementos, pseudoclases, selector de atributo y modelo de caja

### Error 1. Falta `flex: 1` en los puntos guía
- **Dónde:** en la regla de la línea 69 (`.puntos {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Flexbox (flex: 1)

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    flex: 1;
```

El `<span class="puntos">` está vacío: solo ocupa espacio si se le pide que **crezca** (`flex: 1`) para rellenar el hueco entre el nombre y el precio. Sin ello mide 0 de ancho y no se ve la línea de puntos.

### Error 2. `[data-vegano="si"]` cuando el atributo no tiene valor
- **Dónde:** línea 74
- **Tipo:** Selector · **Concepto:** Selectores de atributo

```css
/* ❌ con error */
.plato[data-vegano="si"] .nombre::after {

/* ✅ correcto */
.plato[data-vegano] .nombre::after {
```

En el HTML el atributo es `data-vegano` **sin valor**. El selector `[data-vegano]` comprueba solo que exista; `[data-vegano="si"]` exige además que valga «si», y no coincide con ningún plato.

### Error 3. `::last-child` (dos puntos) en lugar de `:last-child`
- **Dónde:** línea 65
- **Tipo:** Selector · **Concepto:** Pseudoclases

```css
/* ❌ con error */
.plato::last-child {

/* ✅ correcto */
.plato:last-child {
```

`:last-child` es una **pseudoclase** y lleva un solo `:`. Con dos puntos el selector es inválido y el último plato de cada sección conserva su línea inferior.

### Error 4. `1 fr` con un espacio
- **Dónde:** línea 32
- **Tipo:** Sintaxis · **Concepto:** Grid (fr)

```css
/* ❌ con error */
    grid-template-columns: repeat(3, 1 fr);

/* ✅ correcto */
    grid-template-columns: repeat(3, 1fr);
```

El número y la unidad `fr` van pegados (`1fr`). Con el espacio la declaración es inválida y la carta se muestra en una sola columna.

### Error 5. `span 4` en una rejilla de 3 columnas
- **Dónde:** línea 80
- **Tipo:** Lógica · **Concepto:** Grid (columnas implícitas)

```css
/* ❌ con error */
    grid-column: 1 / span 4;

/* ✅ correcto */
    grid-column: 1 / span 3;
```

Si un elemento abarca más columnas de las que existen, el navegador crea una **cuarta columna implícita** y rompe el reparto. Para ocupar todo el ancho basta `span 3` (o `1 / -1`).

### Error 6. `align-content` en lugar de `justify-content`
- **Dónde:** línea 94
- **Tipo:** Propiedad equivocada · **Concepto:** Flexbox (justify-content)

```css
/* ❌ con error */
    align-content: space-between;

/* ✅ correcto */
    justify-content: space-between;
```

Para repartir los elementos a lo largo del eje principal (en horizontal) se usa `justify-content`. `align-content` actúa sobre el eje cruzado y solo cuando hay varias líneas, así que los pasos quedan juntos a la izquierda.

### Error 7. `border-botom` (falta una «t»)
- **Dónde:** línea 47
- **Tipo:** Nombre de propiedad · **Concepto:** Modelo de caja (border)

```css
/* ❌ con error */
    border-botom: 2px solid #7b2d26;

/* ✅ correcto */
    border-bottom: 2px solid #7b2d26;
```

La propiedad es `border-bottom`. Con el nombre mal escrito no existe y los títulos de sección se quedan sin la línea inferior.

### Error 8. `30` sin unidad en el atajo `margin`
- **Dónde:** línea 85
- **Tipo:** Sintaxis · **Concepto:** Modelo de caja (margin) / unidades

```css
/* ❌ con error */
    margin: 0 auto 30;

/* ✅ correcto */
    margin: 0 auto 30px;
```

Las longitudes distintas de 0 necesitan unidad (`30px`). Con el `30` suelto el atajo completo es inválido y el menú del día pierde también el centrado automático.

### Error 9. `center` en `margin`
- **Dónde:** línea 26
- **Tipo:** Valor no válido · **Concepto:** Modelo de caja (margin: auto)

```css
/* ❌ con error */
    margin: 8px center 0;

/* ✅ correcto */
    margin: 8px auto 0;
```

`margin` no admite `center`; para centrar un bloque se usa `auto`. Con el valor inválido toda la declaración se descarta y la rayita decorativa del título queda pegada a la izquierda.

### Error 10. `#reservas` en lugar de `#reservar`
- **Dónde:** línea 108
- **Tipo:** Selector · **Concepto:** Selectores (id)

```css
/* ❌ con error */
#reservas {

/* ✅ correcto */
#reservar {
```

El `id` del enlace es `reservar` (con «r» final). Un id distinto no coincide con ningún elemento y el botón de reserva pierde su aspecto.

### Error 11. `20xp` en lugar de `20px`
- **Dónde:** línea 33
- **Tipo:** Sintaxis · **Concepto:** Grid (gap) / unidades

```css
/* ❌ con error */
    gap: 20xp;

/* ✅ correcto */
    gap: 20px;
```

La unidad correcta es `px`; con las letras cambiadas el valor es inválido y desaparece el espacio entre las secciones.

### Error 12. Falta `flex-direction: column` en la cabecera
- **Dónde:** en la regla de la línea 12 (`.cabecera {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Flexbox (flex-direction)

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    flex-direction: column;
```

Por defecto la dirección es `row`, así que el título y el subtítulo se colocan uno al lado del otro. Para apilarlos hay que indicar `flex-direction: column`.

---

## Ejercicio 16: Correo Coruña – Bandeja de entrada

*Contenidos:* CSS Grid de aplicación (vh, filas, columnas), overflow, selectores de atributo y pseudoelementos

### Error 1. `100%` en lugar de `1fr` en la segunda fila
- **Dónde:** línea 14
- **Tipo:** Lógica · **Concepto:** Grid (fr vs %)

```css
/* ❌ con error */
    grid-template-rows: 60px 100%;

/* ✅ correcto */
    grid-template-rows: 60px 1fr;
```

`100%` es el 100% de la altura **total** de la rejilla, que se suma a los 60px de la cabecera: el conjunto se pasa del alto de la ventana y aparece scroll en la página. `1fr` reparte solo el espacio que queda.

### Error 2. `100hv` en lugar de `100vh`
- **Dónde:** línea 15
- **Tipo:** Sintaxis · **Concepto:** Unidades (viewport)

```css
/* ❌ con error */
    height: 100hv;

/* ✅ correcto */
    height: 100vh;
```

La unidad es `vh` (*viewport height*). Con las letras cambiadas la declaración es inválida y la aplicación ya no ocupa toda la altura de la ventana.

### Error 3. `grid-column: 1 / 3` solo cubre dos columnas
- **Dónde:** línea 19
- **Tipo:** Lógica · **Concepto:** Grid (líneas)

```css
/* ❌ con error */
    grid-column: 1 / 3;

/* ✅ correcto */
    grid-column: 1 / 4;
```

Con 3 columnas hay 4 líneas verticales, así que la cabecera debe llegar a la línea 4. Con `1 / 3` ocupa solo dos columnas y la tercera celda de la primera fila se la queda otro elemento.

### Error 4. Falta `overflow-y: auto` en la lista de mensajes
- **Dónde:** en la regla de la línea 53 (`.mensajes {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Overflow

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    overflow-y: auto;
```

Sin `overflow-y: auto`, la lista no puede desplazarse por dentro: la fila crece hasta contener los 14 mensajes y es toda la página la que hace scroll, en lugar de solo la lista.

### Error 5. `[data-leido]` en lugar de `[data-leido="no"]`
- **Dónde:** línea 69
- **Tipo:** Selector · **Concepto:** Selectores de atributo

```css
/* ❌ con error */
.mensaje[data-leido] {

/* ✅ correcto */
.mensaje[data-leido="no"] {
```

`[atributo]` selecciona todos los elementos que **tienen** el atributo, sea cual sea su valor. Como todos los mensajes lo tienen, todos aparecen resaltados. Para distinguir los no leídos hay que comparar el valor: `[data-leido="no"]`.

### Error 6. Falta `content` en el `::before`
- **Dónde:** en la regla de la línea 74 (`.mensaje[data-leido="no"]::before {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Pseudoelementos (content)

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    content: "";
```

Sin la propiedad `content` el pseudoelemento no se genera, así que no aparece el puntito azul de los mensajes sin leer.

### Error 7. `:hoover` (con doble «o»)
- **Dónde:** línea 65
- **Tipo:** Selector · **Concepto:** Pseudoclases (:hover)

```css
/* ❌ con error */
.mensaje:hoover {

/* ✅ correcto */
.mensaje:hover {
```

La pseudoclase es `:hover`. Con el error el selector es inválido y los mensajes no cambian de color al pasar el ratón.

### Error 8. `align-self` en el contenedor en lugar de `align-items`
- **Dónde:** línea 59
- **Tipo:** Propiedad equivocada · **Concepto:** Flexbox (align-items / align-self)

```css
/* ❌ con error */
    align-self: center;

/* ✅ correcto */
    align-items: center;
```

`align-self` es una propiedad de los **hijos** y no tiene efecto sobre el contenedor. Para centrar verticalmente todos los elementos del mensaje hay que usar `align-items: center` en el padre.

### Error 9. `align-items: centre`
- **Dónde:** línea 22
- **Tipo:** Valor no válido · **Concepto:** Flexbox (align-items)

```css
/* ❌ con error */
    align-items: centre;

/* ✅ correcto */
    align-items: center;
```

El valor se escribe `center` (ortografía americana). Con `centre` es inválido y el título y el buscador se pegan al borde superior de la barra.

### Error 10. `grid-column: 4` en una rejilla de 3 columnas
- **Dónde:** línea 95
- **Tipo:** Lógica · **Concepto:** Grid (columnas implícitas)

```css
/* ❌ con error */
    grid-column: 4;

/* ✅ correcto */
    grid-column: 3;
```

La rejilla solo define 3 columnas. Al pedir la columna 4, el navegador crea una **columna implícita** (de ancho automático) y el panel de detalle se sale del reparto previsto.

### Error 11. Coma sobrante al final de la lista de selectores
- **Dónde:** línea 49
- **Tipo:** Sintaxis · **Concepto:** Selectores (agrupación)

```css
/* ❌ con error */
.carpetas li:hover, {

/* ✅ correcto */
.carpetas li:hover {
```

En una lista de selectores no puede haber una coma al final antes de la llave. Con ella **todo el selector es inválido** y la regla se descarta: la carpeta activa y el efecto al pasar el ratón desaparecen.

### Error 12. `display: gird` (letras cambiadas)
- **Dónde:** línea 12
- **Tipo:** Valor no válido · **Concepto:** Grid (display: grid)

```css
/* ❌ con error */
    display: gird;

/* ✅ correcto */
    display: grid;
```

El valor correcto es `grid`. Con el error tipográfico, el contenedor no es una rejilla y todas las propiedades `grid-*` quedan sin efecto: los bloques se apilan.
