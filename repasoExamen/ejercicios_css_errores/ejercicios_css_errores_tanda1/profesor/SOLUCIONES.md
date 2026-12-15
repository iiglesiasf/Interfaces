# Soluciones – Ejercicios de buscar errores en CSS
Cada ejercicio tiene **12 errores**. Los números de línea corresponden al archivo `style.css` entregado al alumnado.
Tipos de error: *Nombre de propiedad*, *Valor no válido*, *Sintaxis*, *Selector*, *Lógica* (la propiedad es válida pero no hace lo que se pretende), *Cascada/especificidad* y *Unidades*.

---

## Ejercicio 1: Panadería O Forno

*Contenidos:* Flexbox, posicionamiento, especificidad y media queries

### Error 1. `display: flexbox` no existe
- **Dónde:** línea 109
- **Tipo:** Valor no válido · **Concepto:** Flexbox

```css
/* ❌ con error */
    display: flexbox;

/* ✅ correcto */
    display: flex;
```

El valor correcto es `display: flex`. Al no reconocerlo, el navegador ignora la declaración y las tarjetas se apilan una debajo de otra como bloques normales.

### Error 2. `align-items: middle` no existe
- **Dónde:** línea 23
- **Tipo:** Valor no válido · **Concepto:** Flexbox

```css
/* ❌ con error */
    align-items: middle;

/* ✅ correcto */
    align-items: center;
```

En flexbox el centrado en el eje cruzado se hace con `align-items: center`. `middle` no es un valor válido, así que se aplica el valor por defecto (`stretch`) y el título «Panadería O Forno» se queda pegado arriba en lugar de quedar alineado con el logo.

### Error 3. Espacio entre el número y la unidad (`10 px`)
- **Dónde:** línea 116
- **Tipo:** Sintaxis · **Concepto:** Unidades

```css
/* ❌ con error */
    margin: 10 px;

/* ✅ correcto */
    margin: 10px;
```

El número y la unidad deben ir juntos (`10px`). Con el espacio, la declaración completa es inválida y las tarjetas se quedan sin margen.

### Error 4. `height: 60%` sin que el padre tenga altura
- **Dónde:** línea 61
- **Tipo:** Lógica · **Concepto:** Unidades / altura

```css
/* ❌ con error */
    height: 60%;

/* ✅ correcto */
    min-height: 320px;
```

Un porcentaje de altura solo funciona si el elemento padre tiene una altura definida. Aquí el padre (`body`) tiene altura automática, así que el porcentaje se ignora y la sección se encoge al contenido. La solución es `min-height: 320px`.

### Error 5. `.hover` (clase) en lugar de `:hover` (pseudoclase)
- **Dónde:** línea 125
- **Tipo:** Selector · **Concepto:** Pseudoclases

```css
/* ❌ con error */
.tarjeta .hover {

/* ✅ correcto */
.tarjeta:hover {
```

`.tarjeta .hover` busca un elemento con `class="hover"` dentro de la tarjeta, que no existe. Para reaccionar al ratón hay que escribir `.tarjeta:hover`.

### Error 6. Falta `position: relative` en el contenedor
- **Dónde:** en la regla de la línea 60 (`.hero {`)
- **Tipo:** Lógica · **Concepto:** Position

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    position: relative;
```

La etiqueta tiene `position: absolute`, que se posiciona respecto al **ancestro posicionado más cercano**. Como `.hero` no lo es, la etiqueta se coloca respecto a toda la página (esquina superior derecha) en lugar de respecto al hero.

### Error 7. Falta `display: block` en el `::after`
- **Dónde:** en la regla de la línea 136 (`.tarjeta h3::after {`)
- **Tipo:** Lógica · **Concepto:** Pseudoelementos / display

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    display: block;
```

Un pseudoelemento es `inline` por defecto, y los elementos en línea ignoran `width`, `height` y los márgenes verticales. Sin `display: block` (o `inline-block`) la rayita decorativa bajo cada título no se ve.

### Error 8. Falta el `;` al final de `border`
- **Dónde:** línea 119
- **Tipo:** Sintaxis · **Concepto:** Sintaxis básica

```css
/* ❌ con error */
    border: 1px solid #e3cdb0

/* ✅ correcto */
    border: 1px solid #e3cdb0;
```

Sin el punto y coma, el navegador lee `border: 1px solid #e3cdb0 border-radius: 10px` como una sola declaración inválida y descarta **las dos**: la tarjeta pierde el borde y las esquinas redondeadas.

### Error 9. `.pie > a` solo selecciona hijos directos
- **Dónde:** línea 158
- **Tipo:** Selector · **Concepto:** Combinadores

```css
/* ❌ con error */
.pie > a {

/* ✅ correcto */
.pie a {
```

Los enlaces no son hijos directos de `.pie`, sino de `.columna`. El combinador `>` no los alcanza; hay que usar el combinador descendiente (`.pie a`). Resultado: enlaces subrayados y con el color por defecto.

### Error 10. `flex-direction: vertical` no existe
- **Dónde:** línea 154
- **Tipo:** Valor no válido · **Concepto:** Flexbox

```css
/* ❌ con error */
    flex-direction: vertical;

/* ✅ correcto */
    flex-direction: column;
```

Los valores válidos son `row`, `row-reverse`, `column` y `column-reverse`. Al ser inválido se usa `row` y los enlaces del pie se colocan en horizontal.

### Error 11. El selector `.reservar` pierde frente a `.menu a`
- **Dónde:** línea 55
- **Tipo:** Especificidad · **Concepto:** Cascada y especificidad

```css
/* ❌ con error */
.reservar {

/* ✅ correcto */
.menu .reservar {
```

`.menu a` (0-1-1) tiene más especificidad que `.reservar` (0-1-0), así que el fondo del botón «Hacer pedido» lo gana la regla genérica. Hay que aumentar la especificidad: `.menu .reservar` (0-2-0).

### Error 12. Faltan los `:` en la media query
- **Dónde:** línea 163
- **Tipo:** Sintaxis · **Concepto:** Media queries

```css
/* ❌ con error */
@media (max-width 700px) {

/* ✅ correcto */
@media (max-width: 700px) {
```

La condición debe escribirse `(max-width: 700px)`. Sin los dos puntos la media query es inválida y todo su bloque se ignora en pantallas pequeñas (hay que reducir la ventana para verlo).

---

## Ejercicio 2: Lente – Galería fotográfica

*Contenidos:* CSS Grid, selectores de atributo, cascada y modelo de caja

### Error 1. `grid-template-column` (falta la «s»)
- **Dónde:** línea 60
- **Tipo:** Nombre de propiedad · **Concepto:** Grid

```css
/* ❌ con error */
    grid-template-column: repeat(4, 1fr);

/* ✅ correcto */
    grid-template-columns: repeat(4, 1fr);
```

La propiedad se llama `grid-template-columns`, en plural. Al no existir `grid-template-column`, no se define ninguna columna y todas las fotos se apilan en una sola.

### Error 2. Coma entre los valores de `gap`
- **Dónde:** línea 62
- **Tipo:** Sintaxis · **Concepto:** Grid

```css
/* ❌ con error */
    gap: 15px, 15px;

/* ✅ correcto */
    gap: 15px;
```

Los valores de `gap` se separan con espacios (`gap: 15px 15px`) o se escribe uno solo (`gap: 15px`). Con la coma la declaración es inválida y desaparece el espacio entre las fotos.

### Error 3. `grid-row: 2` no hace que la foto ocupe dos filas
- **Dónde:** línea 95
- **Tipo:** Lógica · **Concepto:** Grid

```css
/* ❌ con error */
    grid-row: 2;

/* ✅ correcto */
    grid-row: span 2;
```

`grid-row: 2` solo indica *en qué fila empieza* el elemento. Para que ocupe dos filas hay que usar `span 2` (o `1 / 3`). Con el valor erróneo la foto vertical se coloca en la fila 2 y descuadra el resto de la rejilla.

### Error 4. Falta `object-fit: cover`
- **Dónde:** en la regla de la línea 70 (`.galeria img {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Imágenes

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    object-fit: cover;
```

Al forzar `width` y `height` al 100%, sin `object-fit: cover` la imagen se deforma para llenar la celda. Con `cover` se recorta manteniendo la proporción.

### Error 5. `position: sticky` sin `top`
- **Dónde:** en la regla de la línea 12 (`.cabecera {`)
- **Tipo:** Lógica · **Concepto:** Position

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    top: 0;
```

Un elemento sticky necesita al menos un desplazamiento (`top`, `bottom`…) que indique a qué distancia del borde debe «pegarse». Sin `top: 0` la cabecera se comporta como un elemento normal y desaparece al hacer scroll.

### Error 6. `[href=".pdf"]` en lugar de `[href$=".pdf"]`
- **Dónde:** línea 116
- **Tipo:** Selector · **Concepto:** Selectores de atributo

```css
/* ❌ con error */
.descargas a[href=".pdf"]::after {

/* ✅ correcto */
.descargas a[href$=".pdf"]::after {
```

`=` exige que el valor sea **exactamente** `.pdf`. Para seleccionar los enlaces cuyo `href` *termina en* `.pdf` hay que usar `$=`.

### Error 7. Valor `blank` sin el guion bajo
- **Dónde:** línea 120
- **Tipo:** Selector · **Concepto:** Selectores de atributo

```css
/* ❌ con error */
.descargas a[target="blank"]::after {

/* ✅ correcto */
.descargas a[target="_blank"]::after {
```

El valor del atributo en el HTML es `_blank`. Con `"blank"` el selector no coincide con ningún enlace y no aparece la flechita ↗.

### Error 8. `0.3` sin unidad de tiempo
- **Dónde:** línea 74
- **Tipo:** Unidades · **Concepto:** Transiciones

```css
/* ❌ con error */
    transition: transform 0.3 ease;

/* ✅ correcto */
    transition: transform 0.3s ease;
```

En una transición la duración necesita unidad (`0.3s` o `300ms`). Sin ella la declaración es inválida y el zoom de las fotos se aplica de golpe, sin animación (hay que pasar el ratón por una foto para notarlo).

### Error 9. `grid-template-rows` en lugar de `grid-auto-rows`
- **Dónde:** línea 61
- **Tipo:** Propiedad equivocada · **Concepto:** Grid

```css
/* ❌ con error */
    grid-template-rows: 180px;

/* ✅ correcto */
    grid-auto-rows: 180px;
```

`grid-template-rows: 180px` solo da altura a la **primera** fila. Las demás se crean automáticamente (filas implícitas) y para darles altura hay que usar `grid-auto-rows`.

### Error 10. La media query está antes de la regla que modifica
- **Dónde:** línea 44
- **Tipo:** Cascada · **Concepto:** Media queries

*Corrección:* mover el bloque `@media (max-width: 700px) { … }` al **final** del archivo CSS, después de `.alta`.

Con la misma especificidad, gana la regla que aparece **después** en el CSS. La media query está colocada antes de `.galeria`, así que la regla general la pisa y la rejilla nunca pasa a 2 columnas en pantallas pequeñas. Las media queries van al final.

### Error 11. Falta `overflow: hidden` en la figura
- **Dónde:** en la regla de la línea 65 (`.galeria figure {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Overflow

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    overflow: hidden;
```

Sin `overflow: hidden` la imagen sobresale de los bordes redondeados de la figura (las esquinas se ven cuadradas) y, al hacer zoom con `scale`, la foto se sale de su celda.

### Error 12. `box-sizing: border` no existe
- **Dónde:** línea 2
- **Tipo:** Valor no válido · **Concepto:** Modelo de caja

```css
/* ❌ con error */
    box-sizing: border;

/* ✅ correcto */
    box-sizing: border-box;
```

El valor correcto es `border-box`. Con el valor inválido se usa `content-box`, y `.galeria` (con `width: 100%` más `padding`) se hace más ancha que su contenedor y aparece scroll horizontal.

---

## Ejercicio 3: Festival Mar de Lume

*Contenidos:* Pseudoclases, combinadores, tablas, formularios y position

### Error 1. `rotate(45)` sin la unidad `deg`
- **Dónde:** línea 29
- **Tipo:** Unidades · **Concepto:** Transformaciones

```css
/* ❌ con error */
    transform: rotate(45);

/* ✅ correcto */
    transform: rotate(45deg);
```

Los ángulos necesitan unidad: `rotate(45deg)`. Sin ella la transformación es inválida y la cinta no se gira, de modo que se queda recta y recortada por el borde del encabezado.

### Error 2. `nav > li`: el hijo directo de `nav` es `ul`
- **Dónde:** línea 36
- **Tipo:** Selector · **Concepto:** Combinadores

```css
/* ❌ con error */
nav > li {

/* ✅ correcto */
nav > ul {
```

El `<li>` no es hijo directo de `<nav>`, lo es el `<ul>`. Como el selector no coincide con nada, el menú no se muestra en fila ni centrado (`display: flex` nunca se aplica al `<ul>`).

### Error 3. `ul:hover` sobre un elemento que está oculto
- **Dónde:** línea 68
- **Tipo:** Lógica · **Concepto:** Pseudoclases

```css
/* ❌ con error */
nav li ul:hover {

/* ✅ correcto */
nav li:hover > ul {
```

El submenú está con `display: none`, así que nunca se puede pasar el ratón por encima de él. El `:hover` debe ponerse en el `<li>` padre, que sí es visible: `nav li:hover > ul`.

### Error 4. `:nth-child(impar)`: los valores son en inglés
- **Dónde:** línea 102
- **Tipo:** Selector · **Concepto:** Pseudoclases

```css
/* ❌ con error */
.programa li:nth-child(impar) {

/* ✅ correcto */
.programa li:nth-child(odd) {
```

`:nth-child()` solo acepta `odd`, `even` o una fórmula como `2n+1`. Con `impar` el selector es inválido y se descarta toda la regla: no hay filas alternas.

### Error 5. `content` sin comillas
- **Dónde:** línea 116
- **Tipo:** Sintaxis · **Concepto:** Pseudoelementos

```css
/* ❌ con error */
    content: ★;

/* ✅ correcto */
    content: "★";
```

El valor de `content` es una cadena de texto y debe ir entre comillas (`"★"`). Sin ellas la declaración es inválida y no aparecen las estrellas.

### Error 6. `align-item` (falta la «s»)
- **Dónde:** línea 74
- **Tipo:** Nombre de propiedad · **Concepto:** Flexbox

```css
/* ❌ con error */
    align-item: flex-start;

/* ✅ correcto */
    align-items: flex-start;
```

La propiedad es `align-items`. Al no reconocerla se usa `stretch` y la caja del formulario se estira hasta tener la misma altura que la columna principal.

### Error 7. `margin: auto 0` no centra horizontalmente
- **Dónde:** línea 77
- **Tipo:** Valor incorrecto · **Concepto:** Modelo de caja

```css
/* ❌ con error */
    margin: auto 0;

/* ✅ correcto */
    margin: 30px auto;
```

En el atajo `margin`, el primer valor es el vertical y el segundo el horizontal. Con `auto 0` se pierde el margen superior y el contenedor queda pegado a la izquierda. Hay que escribir `margin: 30px auto`.

### Error 8. `border-collapse: collapsed`
- **Dónde:** línea 122
- **Tipo:** Valor no válido · **Concepto:** Tablas

```css
/* ❌ con error */
    border-collapse: collapsed;

/* ✅ correcto */
    border-collapse: collapse;
```

El valor correcto es `collapse` (sin «d»). Al ser inválido se mantienen los bordes separados y cada celda muestra su borde doble.

### Error 9. Borde sin estilo (`solid`)
- **Dónde:** línea 139
- **Tipo:** Propiedad incompleta · **Concepto:** Bordes

```css
/* ❌ con error */
    border: 2px #1d3557;

/* ✅ correcto */
    border: 2px solid #1d3557;
```

Para que un borde se vea hacen falta tres datos: grosor, **estilo** y color. Si falta el estilo, el valor por defecto es `none` y el borde no se dibuja.

### Error 10. `input` también selecciona la casilla
- **Dónde:** línea 148
- **Tipo:** Selector · **Concepto:** Pseudoclases / :not()

```css
/* ❌ con error */
.caja input {

/* ✅ correcto */
.caja input:not([type="checkbox"]) {
```

Al escribir `.caja input`, el `width: 100%` y el `padding` también se aplican al checkbox, que se hincha y deja sin sitio a su etiqueta. Hay que excluirlo con `:not([type="checkbox"])`.

### Error 11. `::focus` (pseudoelemento) en lugar de `:focus`
- **Dónde:** línea 154
- **Tipo:** Selector · **Concepto:** Pseudoclases

```css
/* ❌ con error */
.caja input::focus {

/* ✅ correcto */
.caja input:focus {
```

Las pseudoclases llevan **un** solo `:` y los pseudoelementos dos (`::`). `::focus` no existe, así que el selector es inválido y el campo no se resalta al hacer clic.

### Error 12. `>` en lugar de `+`
- **Dónde:** línea 169
- **Tipo:** Selector · **Concepto:** Combinadores

```css
/* ❌ con error */
.caja input[type="checkbox"]:checked > label {

/* ✅ correcto */
.caja input[type="checkbox"]:checked + label {
```

La etiqueta es **hermana** (siguiente) del checkbox, no hija. Se necesita el combinador de hermano adyacente `+`. Con `>` nunca coincide y la etiqueta no se subraya al marcar la casilla.

---

## Ejercicio 4: Camiño dos Faros – Ruta de senderismo

*Contenidos:* Float y clear, overflow, unidades, selectores de atributo y media queries

### Error 1. `text-align` en lugar de `float`
- **Dónde:** línea 37
- **Tipo:** Propiedad equivocada · **Concepto:** Float

```css
/* ❌ con error */
    text-align: right;

/* ✅ correcto */
    float: right;
```

`text-align` alinea el *contenido* de un bloque, no saca a una imagen del flujo. Para que el texto rodee la imagen hay que usar `float: right`.

### Error 2. `clear: left` no limpia un float a la derecha
- **Dónde:** línea 60
- **Tipo:** Valor incorrecto · **Concepto:** Float / clear

```css
/* ❌ con error */
    clear: left;

/* ✅ correcto */
    clear: both;
```

`clear` solo desactiva los floats del lado indicado. El mapa flota a la derecha, así que hay que usar `clear: right` o `clear: both`. Con `left`, el cuadro de datos se queda pegado al lado del mapa.

### Error 3. `min-height` en lugar de `max-height`
- **Dónde:** línea 61
- **Tipo:** Propiedad equivocada · **Concepto:** Overflow / altura

```css
/* ❌ con error */
    min-height: 160px;

/* ✅ correcto */
    max-height: 160px;
```

Para que aparezca la barra de scroll, el contenido tiene que *superar* un límite de altura: `max-height`. Con `min-height` la caja solo crece y `overflow-y: auto` nunca llega a actuar.

### Error 4. Falta `white-space: nowrap`
- **Dónde:** en la regla de la línea 74 (`.etapas li {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Overflow / texto

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    white-space: nowrap;
```

Para que `text-overflow: ellipsis` ponga los puntos suspensivos, el texto debe estar en **una sola línea**. Sin `white-space: nowrap` el texto simplemente salta de línea.

### Error 5. `:not(last-child)` sin los dos puntos
- **Dónde:** línea 80
- **Tipo:** Selector · **Concepto:** Pseudoclases / :not()

```css
/* ❌ con error */
.etapas li:not(last-child) {

/* ✅ correcto */
.etapas li:not(:last-child) {
```

Dentro de `:not()` hay que escribir la pseudoclase completa: `:not(:last-child)`. Sin los `:`, el navegador busca etiquetas `<last-child>`, que no existen, y por eso **todos** los `li` (también el último) reciben la línea.

### Error 6. `^=` (empieza por) en lugar de `*=` (contiene)
- **Dónde:** línea 43
- **Tipo:** Selector · **Concepto:** Selectores de atributo

```css
/* ❌ con error */
[class^="nivel-"] {

/* ✅ correcto */
[class*="nivel-"] {
```

El atributo es `class="nivel nivel-media"`, que **empieza por** `nivel ` y no por `nivel-`. Con `^=` no coincide; hay que usar `*=` (contiene) para que las etiquetas se vean como píldoras.

### Error 7. `visibility: hidden` en lugar de `display: none`
- **Dónde:** línea 85
- **Tipo:** Lógica · **Concepto:** Display / visibility

```css
/* ❌ con error */
    visibility: hidden;

/* ✅ correcto */
    display: none;
```

`visibility: hidden` oculta el elemento pero **sigue ocupando su espacio**, y además `:target` solo cambia `display`, así que el aviso nunca se mostrará al pulsar el enlace. Ocultarlo con `display: none` permite que `.aviso:target { display: block }` lo muestre.

### Error 8. `calc(100%-40px)` sin espacios
- **Dónde:** línea 24
- **Tipo:** Sintaxis · **Concepto:** Unidades / calc()

```css
/* ❌ con error */
    width: calc(100%-40px);

/* ✅ correcto */
    width: calc(100% - 40px);
```

Dentro de `calc()` los operadores `+` y `-` deben ir **rodeados de espacios**. Sin ellos la expresión es inválida, el ancho pasa a `auto` y el contenido ocupa toda la pantalla sin márgenes laterales.

### Error 9. `50vw` en lugar de `50vh`
- **Dónde:** línea 13
- **Tipo:** Unidades · **Concepto:** Unidades de viewport

```css
/* ❌ con error */
    height: 50vw;

/* ✅ correcto */
    height: 50vh;
```

`vh` es un porcentaje de la altura de la ventana y `vw` de su anchura. Para una altura relativa a la ventana hay que usar `vh`; con `vw` la portada cambia de altura al ensanchar o estrechar la ventana.

### Error 10. `buttom` en lugar de `bottom`
- **Dónde:** línea 106
- **Tipo:** Nombre de propiedad · **Concepto:** Position

```css
/* ❌ con error */
    buttom: 20px;

/* ✅ correcto */
    bottom: 20px;
```

Error muy típico por la confusión con *button*. Al no existir `buttom`, el botón fijo no se ancla al borde inferior de la ventana y aparece en su posición normal, al final de la página (mira la captura «final de página»).

### Error 11. `inline-flex` en lugar de `flex`
- **Dónde:** línea 14
- **Tipo:** Valor incorrecto · **Concepto:** Flexbox / display

```css
/* ❌ con error */
    display: inline-flex;

/* ✅ correcto */
    display: flex;
```

`inline-flex` crea un contenedor flex *en línea*: se ajusta al ancho de su contenido en vez de ocupar toda la línea. La portada deja de ser un banner a todo el ancho.

### Error 12. `min-width` en lugar de `max-width`
- **Dónde:** línea 115
- **Tipo:** Lógica · **Concepto:** Media queries

```css
/* ❌ con error */
@media (min-width: 600px) {

/* ✅ correcto */
@media (max-width: 600px) {
```

Las reglas pensadas para móvil deben ir en `(max-width: …)`. Con `min-width` se aplican en pantallas **grandes**: el mapa deja de flotar y ocupa todo el ancho en el escritorio, justo al revés de lo previsto.
