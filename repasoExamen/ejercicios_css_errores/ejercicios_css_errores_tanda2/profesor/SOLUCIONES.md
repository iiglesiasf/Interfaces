# Soluciones – Ejercicios de buscar errores en CSS
Cada ejercicio tiene **12 errores**. Los números de línea corresponden al archivo `style.css` entregado al alumnado.
Tipos de error: *Nombre de propiedad*, *Valor no válido*, *Sintaxis*, *Selector*, *Lógica* (la propiedad es válida pero no hace lo que se pretende), *Cascada/especificidad* y *Unidades*.

---

## Ejercicio 5: Librería Entre Páginas

*Contenidos:* Modelo de caja, herencia, display, listas, pseudoclases y pseudoelementos

### Error 1. `display: inline` ignora `width`
- **Dónde:** línea 33
- **Tipo:** Lógica · **Concepto:** Display

```css
/* ❌ con error */
    display: inline;

/* ✅ correcto */
    display: inline-block;
```

Los elementos `inline` no admiten `width` ni `height` (apuntes de display). Para que cada enlace del menú mida 110px hay que usar `display: inline-block`.

### Error 2. Orden incorrecto de las pseudoclases del enlace
- **Dónde:** línea 75
- **Tipo:** Cascada · **Concepto:** Pseudoclases de enlaces

```css
/* ❌ con error */
/* `.boton:hover` escrito antes de `.boton:link` */

/* ✅ correcto */
/* `.boton:link` primero y `.boton:hover` después */
```

Las pseudoclases de los enlaces deben ir en el orden `:link`, `:visited`, `:hover`, `:active`. Si `:hover` va **antes** de `:link`, como ambas tienen la misma especificidad, gana la que está después y el efecto al pasar el ratón nunca se ve.

### Error 3. Orden de los valores en `margin` con tres valores
- **Dónde:** línea 54
- **Tipo:** Valor incorrecto · **Concepto:** Modelo de caja (atajo margin)

```css
/* ❌ con error */
    margin: 0 24px auto;

/* ✅ correcto */
    margin: 0 auto 24px;
```

Con tres valores, `margin` se lee como *arriba | izquierda-derecha | abajo*. `0 24px auto` deja 24px a los lados (la tarjeta no se centra) y 0 abajo. Lo que se quería era `0 auto 24px`.

### Error 4. `padding` no puede ser negativo
- **Dónde:** línea 98
- **Tipo:** Valor no válido · **Concepto:** Modelo de caja (padding / margin negativos)

```css
/* ❌ con error */
    padding-left: -10px;

/* ✅ correcto */
    margin-left: -10px;
```

Según los apuntes, el `padding` no admite valores negativos pero el `margin` sí. Para que la cita sobresalga hacia la izquierda hay que usar `margin-left: -10px`; con `padding-left: -10px` la declaración se ignora.

### Error 5. Falta `color: inherit` en los enlaces
- **Dónde:** en la regla de la línea 32 (`.menu a {`)
- **Tipo:** Herencia · **Concepto:** Herencia (color en enlaces)

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    color: inherit;
```

Los enlaces no heredan el color de su padre (apuntes de herencia): usan el suyo por defecto (azul/morado). Con `color: inherit` se fuerza a que tomen el color blanco de la cabecera.

### Error 6. Falta `content` en el `::before`
- **Dónde:** en la regla de la línea 121 (`.ranking li::before {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Pseudoelementos

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    content: "★ ";
```

Los pseudoelementos `::before` y `::after` **solo se generan si tienen la propiedad `content`**. Sin ella no aparece ninguna estrella.

### Error 7. `:marker` con un solo `:`
- **Dónde:** línea 125
- **Tipo:** Selector · **Concepto:** Pseudoelementos

```css
/* ❌ con error */
.ranking li:marker {

/* ✅ correcto */
.ranking li::marker {
```

`::marker` es un pseudoelemento y lleva dos puntos. Con uno solo el selector es inválido y los números de la lista no cambian de color.

### Error 8. `list-style-position: inner` no existe
- **Dónde:** línea 114
- **Tipo:** Valor no válido · **Concepto:** Listas

```css
/* ❌ con error */
    list-style-position: inner;

/* ✅ correcto */
    list-style-position: inside;
```

Los valores válidos son `inside` y `outside`. Con el valor inválido se usa `outside` y los números quedan fuera de la caja, desalineados con las estrellas.

### Error 9. `min-width` en lugar de `max-width`
- **Dónde:** línea 47
- **Tipo:** Propiedad equivocada · **Concepto:** Unidades / max-width

```css
/* ❌ con error */
    min-width: 700px;

/* ✅ correcto */
    max-width: 700px;
```

Los apuntes insisten en que `max-width` es el importante: limita el ancho en pantallas grandes. Con `min-width: 700px` el contenedor nunca se limita y ocupa todo el ancho de la ventana.

### Error 10. `>` en lugar de `+`
- **Dónde:** línea 65
- **Tipo:** Selector · **Concepto:** Combinadores

```css
/* ❌ con error */
.autor > .resumen {

/* ✅ correcto */
.autor + .resumen {
```

`.resumen` no es hijo de `.autor`, sino su **hermano siguiente**. Hay que usar el combinador `+` (hermano adyacente). Con `>` la regla no se aplica y se pierde la separación.

### Error 11. `.citas` (clase) para un elemento con `id="citas"`
- **Dónde:** línea 89
- **Tipo:** Selector · **Concepto:** Selectores (id y clase)

```css
/* ❌ con error */
.citas {

/* ✅ correcto */
#citas {
```

En el HTML `citas` es un **id**, que en CSS se selecciona con `#`. Con `.citas` (clase) la regla no coincide y la caja pierde su fondo, su ancho y su margen.

### Error 12. `cursor: pointed` (el valor es `pointer`)
- **Dónde:** línea 143
- **Tipo:** Valor no válido · **Concepto:** Pseudoclases / botones

```css
/* ❌ con error */
    cursor: pointed;

/* ✅ correcto */
    cursor: pointer;
```

El valor correcto es `pointer` (la manita). Con `pointed` es inválido y el botón mantiene el cursor normal. Se comprueba pasando el ratón sobre el botón del pie.

---

## Ejercicio 6: Club Náutico Riazor

*Contenidos:* Flexbox: propiedades del contenedor y de los hijos flexibles

### Error 1. `space between` sin el guion
- **Dónde:** línea 14
- **Tipo:** Valor no válido · **Concepto:** Flexbox (justify-content)

```css
/* ❌ con error */
    justify-content: space between;

/* ✅ correcto */
    justify-content: space-between;
```

El valor se escribe `space-between`, con guion (en los apuntes el comentario lo escribe sin guion, pero en el código hay que ponerlo). Con el espacio el valor es inválido y los tres elementos de la cabecera se quedan pegados a la izquierda.

### Error 2. `flex-wrap` puesto en los hijos en lugar de en el contenedor
- **Dónde:** `flex-wrap` está en la regla `.tarjeta` (línea 58) y falta en `.tarjetas`
- **Tipo:** Lógica · **Concepto:** Flexbox (propiedades del padre)

```css
/* ❌ con error */
/* `flex-wrap: wrap;` dentro de `.tarjeta` (los hijos) */

/* ✅ correcto */
/* `flex-wrap: wrap;` dentro de `.tarjetas` (el contenedor) */
```

`flex-wrap`, `flex-direction`, `justify-content`, `align-items`, `gap`… son propiedades del **padre** (apuntes de flex). En los hijos no hacen nada: las tarjetas no bajan de fila y se aprietan todas en una sola línea.

### Error 3. Falta la altura del contenedor
- **Dónde:** en la regla `.franja` (línea 67) falta `height: 200px`
- **Tipo:** Propiedad olvidada · **Concepto:** Flexbox (align-self / altura)

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    height: 200px;
```

`align-items` y `align-self` solo se aprecian si el contenedor tiene una altura (`height`) mayor que sus hijos (lo dicen los apuntes: «solo funciona si hay una altura definida»). Sin `height: 200px` la franja se encoge y todas las cajas quedan a la misma altura.

### Error 4. `order: first` en lugar de un número
- **Dónde:** línea 32
- **Tipo:** Valor no válido · **Concepto:** Flexbox (order)

```css
/* ❌ con error */
    order: first;

/* ✅ correcto */
    order: -1;
```

`order` solo admite números (los apuntes: «se indica con un número»). El menor va primero, así que `order: -1` pone el logo el primero. Con `first` la declaración es inválida y el logo se queda en el centro.

### Error 5. `flex-shrink` en lugar de `flex-grow`
- **Dónde:** línea 108
- **Tipo:** Propiedad equivocada · **Concepto:** Flexbox (flex-grow / flex-shrink)

```css
/* ❌ con error */
    flex-shrink: 2;

/* ✅ correcto */
    flex-grow: 2;
```

`flex-grow` indica cuánto puede **crecer** un hijo para repartirse el espacio libre; `flex-shrink` cuánto puede **reducirse** cuando falta espacio. Para que «Piragüismo» ocupe el doble hace falta `flex-grow: 2`.

### Error 6. `justify-self` no funciona en flexbox
- **Dónde:** línea 91
- **Tipo:** Propiedad equivocada · **Concepto:** Flexbox vs Grid

```css
/* ❌ con error */
    justify-self: flex-end;

/* ✅ correcto */
    margin-left: auto;
```

`justify-self` es una propiedad de **grid**; en un contenedor flex se ignora. Para empujar un hijo flex hacia el final del eje principal se usa `margin-left: auto`.

### Error 7. `justify-content` en lugar de `align-items` con `column`
- **Dónde:** línea 114
- **Tipo:** Lógica · **Concepto:** Flexbox (ejes)

```css
/* ❌ con error */
    justify-content: center;

/* ✅ correcto */
    align-items: center;
```

Con `flex-direction: column` el eje principal es el **vertical**, así que `justify-content` reparte en vertical y `align-items` en horizontal. Para centrar los avisos horizontalmente hay que usar `align-items: center`.

### Error 8. `column-gap` en un contenedor en columna
- **Dónde:** línea 115
- **Tipo:** Propiedad equivocada · **Concepto:** Flexbox (gap)

```css
/* ❌ con error */
    column-gap: 12px;

/* ✅ correcto */
    gap: 12px;
```

`column-gap` separa las **columnas** (espacio horizontal) y `row-gap` las **filas**. Los avisos se apilan en vertical, así que se necesita `row-gap` o el atajo `gap`.

### Error 9. `flex-direction: row wrap`
- **Dónde:** línea 128
- **Tipo:** Propiedad equivocada · **Concepto:** Flexbox (flex-flow)

```css
/* ❌ con error */
    flex-direction: row wrap;

/* ✅ correcto */
    flex-flow: row wrap;
```

`flex-direction` solo acepta la dirección (`row`, `column`…). La abreviatura que combina dirección y salto de línea es `flex-flow`. Con el valor inválido las 4 columnas del pie se quedan en una sola fila.

### Error 10. `.destacada` está antes de `.tarjeta`
- **Dónde:** línea 47
- **Tipo:** Cascada · **Concepto:** Cascada (prevalece el último estilo)

```css
/* ❌ con error */
/* `.destacada` escrita antes de `.tarjeta` */

/* ✅ correcto */
/* `.destacada` escrita después de `.tarjeta` */
```

Las dos reglas tienen la misma especificidad, así que prevalece la que aparece **después**. Como `.tarjeta { flex-grow: 1 }` va detrás, anula el `flex-grow: 2` de `.destacada` y la tarjeta destacada no se ensancha.

### Error 11. `gap: 15` sin unidad
- **Dónde:** línea 70
- **Tipo:** Sintaxis · **Concepto:** Unidades

```css
/* ❌ con error */
    gap: 15;

/* ✅ correcto */
    gap: 15px;
```

Los valores de longitud distintos de 0 necesitan unidad (`15px`). Sin ella la declaración es inválida y las cajas de la franja quedan pegadas.

### Error 12. `flex-warp` (letras cambiadas)
- **Dónde:** línea 142
- **Tipo:** Nombre de propiedad · **Concepto:** Flexbox (flex-wrap)

```css
/* ❌ con error */
    flex-warp: wrap;

/* ✅ correcto */
    flex-wrap: wrap;
```

La propiedad es `flex-wrap` («wrap» = envolver). Al no existir `flex-warp`, los iconos de redes no saltan de línea y se encogen en una sola fila.

---

## Ejercicio 7: El Diario Atlántico

*Contenidos:* CSS Grid (columnas, filas, huecos, posicionamiento, alineación) y selectores de atributo

### Error 1. Falta la coma en `repeat(3 1fr)`
- **Dónde:** línea 45
- **Tipo:** Sintaxis · **Concepto:** Grid (repeat)

```css
/* ❌ con error */
    grid-template-columns: repeat(3 1fr);

/* ✅ correcto */
    grid-template-columns: repeat(3, 1fr);
```

`repeat()` lleva dos argumentos separados por coma: `repeat(3, 1fr)`. Sin la coma el valor es inválido, no se definen columnas y las noticias se apilan en una sola.

### Error 2. `grid-column-end: 3` solo abarca dos columnas
- **Dónde:** línea 59
- **Tipo:** Lógica · **Concepto:** Grid (líneas)

```css
/* ❌ con error */
    grid-column-end: 3;

/* ✅ correcto */
    grid-column-end: 4;
```

`grid-column-end` indica la **línea** donde termina el elemento, no la columna. Con 3 columnas hay 4 líneas, así que para ocupar las tres hay que terminar en la línea 4. Con `3` la noticia principal ocupa solo dos columnas.

### Error 3. `columns-gap` (en plural)
- **Dónde:** línea 46
- **Tipo:** Nombre de propiedad · **Concepto:** Grid (gap)

```css
/* ❌ con error */
    columns-gap: 15px;

/* ✅ correcto */
    column-gap: 15px;
```

La propiedad es `column-gap` (en singular; en los apuntes aparece mal escrita en un comentario). Con `columns-gap` no se aplica separación horizontal entre las noticias.

### Error 4. Falta una fila en `grid-template-rows`
- **Dónde:** línea 15
- **Tipo:** Lógica · **Concepto:** Grid (grid-template-rows)

```css
/* ❌ con error */
    grid-template-rows: 90px 50px 90px;

/* ✅ correcto */
    grid-template-rows: 90px 50px auto 90px;
```

El portal tiene **cuatro** filas: cabecera, menú, contenido y pie. Al declarar solo tres, la tercera (el contenido) pasa a medir 90px y las noticias se salen por encima del pie. Hay que añadir `auto` para el contenido.

### Error 5. `justify-items` aplicado a los hijos
- **Dónde:** `justify-items` está en la regla `.pie p` (línea 132) y falta en `.pie`
- **Tipo:** Lógica · **Concepto:** Grid (propiedades del padre)

```css
/* ❌ con error */
.pie p {
    justify-items: center;
}

/* ✅ correcto */
    justify-items: center;
```

`justify-items` (como `align-items`, `justify-content`…) es una propiedad del **contenedor grid** (los apuntes: «todas estas son propiedades del padre»). Puesta en el `<p>` no hace nada y los textos del pie quedan alineados a la izquierda de cada celda.

### Error 6. `a.target` (clase) en lugar de `a[target]`
- **Dónde:** línea 93
- **Tipo:** Selector · **Concepto:** Selectores de atributo

```css
/* ❌ con error */
a.target {

/* ✅ correcto */
a[target] {
```

`.target` busca una **clase** llamada «target». Para seleccionar los enlaces que tienen el **atributo** `target` se usan corchetes: `a[target]`.

### Error 7. El valor del atributo no coincide (mayúscula)
- **Dónde:** línea 97
- **Tipo:** Selector · **Concepto:** Selectores de atributo

```css
/* ❌ con error */
a[title="deportes"] {

/* ✅ correcto */
a[title="Deportes"] {
```

En `a[atributo="valor"]` el valor debe coincidir **exactamente**, incluidas mayúsculas y minúsculas. En el HTML es `title="Deportes"`, no `deportes`.

### Error 8. `grid-column: 1 - 3` en lugar de `1 / 3`
- **Dónde:** línea 21
- **Tipo:** Sintaxis · **Concepto:** Grid (grid-column)

```css
/* ❌ con error */
    grid-column: 1 - 3;

/* ✅ correcto */
    grid-column: 1 / 3;
```

En el atajo `grid-column` la línea inicial y la final se separan con una **barra** (`/`). Con el guion la declaración es inválida y la cabecera solo ocupa una columna, desordenando todo el portal.

### Error 9. `>` en lugar de `+`
- **Dónde:** línea 107
- **Tipo:** Selector · **Concepto:** Combinadores / display

```css
/* ❌ con error */
.lateral h3:hover > .detalle {

/* ✅ correcto */
.lateral h3:hover + .detalle {
```

El párrafo `.detalle` es el **hermano siguiente** del `h3`, no un hijo. Hay que usar `+` (como en el ejemplo de `h1:hover + img` de los apuntes). Con `>` el texto del tiempo nunca se muestra.

### Error 10. Falta `display: grid` en `.logos`
- **Dónde:** en la regla de la línea 111 (`.logos {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Grid (display: grid)

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    display: grid;
```

`grid-template-columns` y `gap` solo funcionan si el contenedor tiene `display: grid`. Sin él, los dos sellos se apilan como bloques normales.

### Error 11. `grid-row-end: 3` hace que solo ocupe una fila
- **Dónde:** línea 66
- **Tipo:** Lógica · **Concepto:** Grid (líneas)

```css
/* ❌ con error */
    grid-row-end: 3;

/* ✅ correcto */
    grid-row-end: 4;
```

La noticia alta debe ocupar las filas 2 y 3, es decir, empezar en la línea 2 y terminar en la línea **4**. Con `grid-row-end: 3` solo ocupa una fila y deja un hueco debajo.

### Error 12. `75% 25%` con `gap` desborda el contenedor
- **Dónde:** línea 14
- **Tipo:** Lógica · **Concepto:** Grid (fr vs %)

```css
/* ❌ con error */
    grid-template-columns: 75% 25%;

/* ✅ correcto */
    grid-template-columns: 3fr 1fr;
```

Los porcentajes suman el 100% **sin contar el gap**, así que las columnas más el hueco de 15px se salen del ancho y aparece scroll horizontal. Con `fr` el espacio se reparte después de descontar el hueco: `3fr 1fr`.

---

## Ejercicio 8: Cuaderno de viaje – Costa da Morte

*Contenidos:* Float y clear, position (relative, absolute, fixed, sticky), z-index, overflow y display

### Error 1. `float: center` no existe
- **Dónde:** línea 79
- **Tipo:** Valor no válido · **Concepto:** Float

```css
/* ❌ con error */
    float: center;

/* ✅ correcto */
    float: left;
```

`float` solo admite `left`, `right`, `none` e `inherit` (apuntes de float). Con `center` la declaración es inválida y la imagen no flota: el texto no la rodea.

### Error 2. `.limpia` en el CSS, `class="limpiar"` en el HTML
- **Dónde:** línea 37
- **Tipo:** Selector · **Concepto:** Float / clear

```css
/* ❌ con error */
.limpia {

/* ✅ correcto */
.limpiar {
```

El nombre de la clase no coincide (`limpia` frente a `limpiar`), así que el `clear: both` nunca se aplica. Como los `<li>` flotan, la barra de navegación colapsa a altura 0 y el hero se mete por debajo.

### Error 3. Falta `position: relative` en el padre del sello
- **Dónde:** en la regla de la línea 41 (`.hero {`)
- **Tipo:** Lógica · **Concepto:** Position (absolute)

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    position: relative;
```

Un elemento `absolute` se mueve respecto a su primer padre **posicionado** (apuntes de position). Si `.hero` no lo está, el sello se coloca respecto a la ventana y sale del hero.

### Error 4. `z-index` en un elemento sin `position`
- **Dónde:** en la regla de la línea 116 (`.texto-nota {`)
- **Tipo:** Lógica · **Concepto:** z-index

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    position: relative;
```

`z-index` solo tiene efecto en elementos **posicionados** (apuntes). Como `.texto-nota` es `static`, la mancha amarilla (absolute) se pinta encima y tapa el texto.

### Error 5. `position: static` ignora `top`
- **Dónde:** línea 71
- **Tipo:** Valor incorrecto · **Concepto:** Position (relative)

```css
/* ❌ con error */
    position: static;

/* ✅ correcto */
    position: relative;
```

`top`, `left`, `right` y `bottom` solo funcionan en elementos posicionados. Con `static` (valor por defecto) la etiqueta «Nuevo» no se desplaza hacia arriba. Hay que usar `position: relative`.

### Error 6. `absolute` en lugar de `fixed`
- **Dónde:** línea 165
- **Tipo:** Valor incorrecto · **Concepto:** Position (fixed)

```css
/* ❌ con error */
    position: absolute;

/* ✅ correcto */
    position: fixed;
```

`fixed` ancla el elemento a la **ventana**: se queda siempre visible aunque hagas scroll. `absolute` lo ancla al documento y desaparece al desplazarte (haz scroll para comprobarlo).

### Error 7. `overflow: hidden` oculta el contenido sobrante
- **Dónde:** línea 127
- **Tipo:** Valor incorrecto · **Concepto:** Overflow

```css
/* ❌ con error */
    overflow: hidden;

/* ✅ correcto */
    overflow: auto;
```

Con `hidden` lo que no cabe se corta sin barra de scroll y el diario queda ilegible. Para que aparezca la barra de desplazamiento cuando haga falta se usa `overflow: auto` (o `scroll`).

### Error 8. Falta la altura del padre
- **Dónde:** en la regla `.padre` (línea 132) falta `height: 180px`
- **Tipo:** Propiedad olvidada · **Concepto:** Unidades (%) / position

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    height: 180px;
```

El `.hijo` es `absolute` (sale del flujo) y mide un 50% de la altura de su padre, pero `.padre` ya no tiene altura definida: se colapsa a 0 y el hijo desaparece. Los porcentajes de altura necesitan un padre con altura.

### Error 9. `position: sticky` sin `top`
- **Dónde:** en la regla de la línea 12 (`.barra {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Position (sticky)

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    top: 0;
```

Un elemento sticky necesita indicar a qué distancia del borde debe quedarse pegado (`top: 0`). Sin ella se comporta como un elemento normal y el menú se va al hacer scroll.

### Error 10. `float: left` sobre el `ul` en lugar de sobre cada `li`
- **Dónde:** línea 22
- **Tipo:** Selector · **Concepto:** Float (menú en horizontal)

```css
/* ❌ con error */
.barra ul {

/* ✅ correcto */
.barra li {
```

Para poner un menú en horizontal con float, se flotan los **`li`** (`ul li { float: left }`). Si flota solo el `ul`, los elementos de la lista siguen apilándose en vertical.

### Error 11. `:first-child` en lugar de `:last-child`
- **Dónde:** línea 26
- **Tipo:** Selector · **Concepto:** Pseudoclases (:first-child / :last-child)

```css
/* ❌ con error */
.barra li:first-child {

/* ✅ correcto */
.barra li:last-child {
```

El enlace que debe ir a la derecha es el **último** («Contacto»). Con `:first-child` se manda a la derecha «Inicio», que es el primero.

### Error 12. `display: hidden` no existe
- **Dónde:** línea 149
- **Tipo:** Valor no válido · **Concepto:** Display

```css
/* ❌ con error */
    display: hidden;

/* ✅ correcto */
    display: none;
```

Para ocultar un elemento sin dejar hueco se usa `display: none` (el valor `hidden` pertenece a `visibility` y `overflow`). Con el valor inválido la lista de equipaje se ve siempre, en lugar de aparecer solo al pasar el ratón por el título.
