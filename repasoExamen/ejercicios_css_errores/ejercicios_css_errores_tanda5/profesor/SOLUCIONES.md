# Soluciones – Ejercicios de buscar errores en CSS
Cada ejercicio tiene **12 errores**. Los números de línea corresponden al archivo `style.css` entregado al alumnado.
Tipos de error: *Nombre de propiedad*, *Valor no válido*, *Sintaxis*, *Selector*, *Lógica* (la propiedad es válida pero no hace lo que se pretende), *Cascada/especificidad* y *Unidades*.

---

## Ejercicio 17: Sabor Atlántico – Blog de recetas

*Contenidos:* Especificidad y cascada, combinadores, pseudoclases y pseudoelementos, display y modelo de caja

### Error 1. `.activo` pierde frente a `#menu a`
- **Dónde:** línea 45
- **Tipo:** Especificidad · **Concepto:** Cascada y especificidad (id)

```css
/* ❌ con error */
.activo {

/* ✅ correcto */
#menu a.activo {
```

`#menu a` (1-0-1) tiene mucha más especificidad que `.activo` (0-1-0), así que el color y el fondo del enlace activo los anula la regla general. Hay que igualar o superar la especificidad: `#menu a.activo`.

### Error 2. El atajo `border` anula a `border-left` por ir después
- **Dónde:** línea 100
- **Tipo:** Cascada · **Concepto:** Cascada (orden dentro de una regla)

```css
/* ❌ con error */
    border-left: 5px solid #e76f51;

/* ✅ correcto */
    border-left: 5px solid #e76f51;
```

Dentro de una misma regla prevalece la **última** declaración. `border` es el atajo de los cuatro lados, así que si va después de `border-left` lo vuelve a poner igual que los demás. Primero va el general y luego la excepción.

### Error 3. `display: inline` ignora los márgenes verticales
- **Dónde:** línea 120
- **Tipo:** Lógica · **Concepto:** Display (inline)

```css
/* ❌ con error */
    display: inline;

/* ✅ correcto */
    display: inline-block;
```

En los elementos `inline` no se aplican `width`, `height` ni los márgenes arriba y abajo, y el padding vertical no empuja a los vecinos. Para etiquetas con separación en vertical se usa `inline-block`.

### Error 4. `height` fijo en una caja con texto
- **Dónde:** línea 129
- **Tipo:** Lógica · **Concepto:** Modelo de caja (altura)

```css
/* ❌ con error */
    height: 90px;

/* ✅ correcto */
    min-height: 90px;
```

Con `height: 90px` la caja no crece con su contenido y el texto se sale por debajo. Para fijar un mínimo sin cortar el contenido se usa `min-height`.

### Error 5. `text-align: center` en lugar de `margin: auto`
- **Dónde:** línea 21
- **Tipo:** Lógica · **Concepto:** Modelo de caja (margin: auto)

```css
/* ❌ con error */
    text-align: center;

/* ✅ correcto */
    margin: 20px auto 0;
```

`text-align` centra el **contenido en línea** (texto) dentro de la caja, pero no mueve la caja. Para centrar un bloque con ancho definido se usan márgenes laterales automáticos: `margin: 20px auto 0`.

### Error 6. `.receta > strong` no alcanza al `<strong>`
- **Dónde:** línea 104
- **Tipo:** Selector · **Concepto:** Combinadores (>)

```css
/* ❌ con error */
.receta > strong {

/* ✅ correcto */
.consejo strong {
```

El combinador `>` solo selecciona **hijos directos**. El `<strong>` es hijo del párrafo `.consejo`, no de `.receta`, así que la regla nunca se aplica. Basta el selector `.consejo strong`.

### Error 7. `.intro + .ingredientes`: no son hermanos consecutivos
- **Dónde:** línea 80
- **Tipo:** Selector · **Concepto:** Combinadores (+)

```css
/* ❌ con error */
.intro + .ingredientes {

/* ✅ correcto */
h3 + .ingredientes {
```

El combinador `+` solo selecciona el hermano **inmediatamente siguiente**. Entre `.intro` y la lista hay un `<h3>`, así que no coinciden. La lista va justo después de `h3`.

### Error 8. `.menu a:hover` pierde frente a `#menu a`
- **Dónde:** línea 41
- **Tipo:** Especificidad · **Concepto:** Cascada y especificidad (id)

```css
/* ❌ con error */
.menu a:hover {

/* ✅ correcto */
#menu a:hover {
```

`#menu a` (1-0-1) vence a `.menu a:hover` (0-2-1) aunque esta última tenga una pseudoclase, porque un id pesa más que cualquier número de clases. Para que el `:hover` funcione hay que usar también el id: `#menu a:hover`.

### Error 9. `h3:first-child`: el primer hijo es el `h2`
- **Dónde:** línea 66
- **Tipo:** Selector · **Concepto:** Pseudoclases (:first-child)

```css
/* ❌ con error */
.receta h3:first-child {

/* ✅ correcto */
.receta h2:first-child {
```

`:first-child` selecciona al elemento **solo si es el primer hijo** de su padre. En `.receta` el primer hijo es el `<h2>`; ningún `<h3>` lo es, así que la regla no se aplica y el título conserva su margen superior.

### Error 10. `::marker` en la lista y no en los elementos
- **Dónde:** línea 92
- **Tipo:** Selector · **Concepto:** Pseudoelementos (::marker)

```css
/* ❌ con error */
.pasos::marker {

/* ✅ correcto */
.pasos li::marker {
```

Cada **`<li>`** tiene su propio marcador (el número); la lista `<ol>` no tiene. Hay que escribir `.pasos li::marker` para colorear los números.

### Error 11. `::before` en la lista y no en cada elemento
- **Dónde:** línea 75
- **Tipo:** Selector · **Concepto:** Pseudoelementos (::before)

```css
/* ❌ con error */
.ingredientes::before {

/* ✅ correcto */
.ingredientes li::before {
```

`::before` se inserta **dentro del elemento al que se aplica, al principio**. Aplicado a `.ingredientes` crea un solo «✓» al inicio de la lista; para uno por ingrediente hay que aplicarlo a `li`.

### Error 12. Llave `}` de más
- **Dónde:** línea 106
- **Tipo:** Sintaxis · **Concepto:** Sintaxis básica (llaves)

```css
/* ❌ con error */
}

/* ✅ correcto */
None
```

Una llave de cierre sobrante provoca que el navegador lea la regla siguiente (`.nota`) como un selector inválido y **la descarte**. Cada regla se cierra con una sola llave.

---

## Ejercicio 18: Aurora Watch – Página de producto

*Contenidos:* Position (fixed, absolute, relative), z-index, centrado con márgenes negativos, overflow y flex

### Error 1. Falta el `padding-top` del `body`
- **Dónde:** en la regla de la línea 7 (`body {`)
- **Tipo:** Lógica · **Concepto:** Position (fixed)

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    padding-top: 60px;
```

Un elemento `fixed` sale del flujo y **no ocupa espacio**: el contenido sube y queda tapado por la barra. Hay que dejarle sitio con un `padding-top` (o `margin-top`) igual a su altura.

### Error 2. `margin-left` positivo en el centrado
- **Dónde:** línea 42
- **Tipo:** Valor incorrecto · **Concepto:** Position / márgenes negativos

```css
/* ❌ con error */
    margin-left: 130px;

/* ✅ correcto */
    margin-left: -130px;
```

Para centrar un elemento absoluto se coloca su esquina en el centro (`left: 50%`) y se **retrocede** la mitad de su ancho con un margen **negativo**. Con un margen positivo la caja se desplaza todavía más a la derecha.

### Error 3. Falta `margin-top` negativo en el centrado vertical
- **Dónde:** en la regla `.oferta` (línea 37) falta `margin-top: -70px`
- **Tipo:** Propiedad olvidada · **Concepto:** Position / márgenes negativos

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    margin-top: -70px;
```

`top: 50%` coloca el **borde superior** de la caja en la mitad de la altura. Para centrarla de verdad hay que subirla la mitad de su altura con `margin-top` negativo; sin él queda desplazada hacia abajo.

### Error 4. Falta `position: relative` en `.hero`
- **Dónde:** en la regla de la línea 31 (`.hero {`)
- **Tipo:** Lógica · **Concepto:** Position (absolute)

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    position: relative;
```

Los elementos `absolute` se colocan respecto a su primer ancestro **posicionado**. Sin `position: relative` en `.hero`, la oferta y la insignia se colocan respecto a la ventana y salen del hero.

### Error 5. `overflow: hidden` en `.hero` recorta la insignia
- **Dónde:** línea 33
- **Tipo:** Lógica · **Concepto:** Overflow

```css
/* ❌ con error */
    overflow: hidden;

/* ✅ correcto */
None
```

La insignia sobresale a propósito por la parte inferior del hero (`bottom: -30px`). Con `overflow: hidden` todo lo que queda fuera del contenedor se recorta y la insignia se ve cortada por la mitad.

### Error 6. `z-index: -1` manda la insignia detrás del hero
- **Dónde:** línea 66
- **Tipo:** Lógica · **Concepto:** z-index

```css
/* ❌ con error */
    z-index: -1;

/* ✅ correcto */
    z-index: 3;
```

Un `z-index` negativo coloca el elemento **por detrás** de los demás, incluido el fondo del hero. La insignia debe tener un valor positivo para quedar por encima.

### Error 7. Falta `display: block` en el icono
- **Dónde:** en la regla de la línea 97 (`.icono {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Display

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    display: block;
```

El icono es un `<span>` (en línea), y los elementos en línea **ignoran `width`, `height` y los márgenes automáticos**. Sin `display: block` no se forma el círculo ni se centra.

### Error 8. `align-items: center` impide que las tarjetas se igualen
- **Dónde:** línea 86
- **Tipo:** Lógica · **Concepto:** Flexbox (align-items)

```css
/* ❌ con error */
    align-items: center;

/* ✅ correcto */
None
```

Por defecto (`align-items: stretch`) todos los hijos de un contenedor flex tienen la **misma altura**. Con `center` cada tarjeta mide lo que ocupa su contenido y quedan desiguales.

### Error 9. `left: 20px` con `width: 100%`
- **Dónde:** línea 128
- **Tipo:** Lógica · **Concepto:** Position (absolute) / anchos

```css
/* ❌ con error */
    left: 20px;

/* ✅ correcto */
    left: 0;
```

Un elemento absoluto con `width: 100%` ya ocupa todo el ancho del contenedor; si además se desplaza 20px a la derecha, **se sale 20px por el borde** y el contenedor lo recorta. Debe empezar en `left: 0`.

### Error 10. Falta `z-index` en la barra fija
- **Dónde:** en la regla de la línea 12 (`.barra {`)
- **Tipo:** Lógica · **Concepto:** z-index

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    z-index: 10;
```

Sin `z-index`, los elementos posicionados que aparecen **después** en el HTML (el hero, la oferta…) se pintan por encima de la barra al hacer scroll. La barra necesita un `z-index` alto para quedar siempre delante.

### Error 11. El margen negativo no es la mitad del ancho
- **Dónde:** línea 41
- **Tipo:** Lógica · **Concepto:** Position / márgenes negativos

```css
/* ❌ con error */
    width: 300px;

/* ✅ correcto */
    width: 260px;
```

Para centrar con margen negativo, este debe ser **exactamente la mitad del ancho**. Con `width: 300px` el margen tendría que ser `-150px`; con `-130px` la caja queda descentrada 20px.

### Error 12. Falta `width: 100%` en la barra fija
- **Dónde:** en la regla de la línea 12 (`.barra {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Position (fixed) / anchos

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    width: 100%;
```

Un elemento `fixed` **no se estira** como un bloque normal: su ancho se ajusta al contenido. Para que ocupe toda la ventana hay que indicarle `width: 100%` (o `right: 0`).

---

## Ejercicio 19: Atlas – Panel de control

*Contenidos:* Flexbox y Grid conceptuales: alturas iguales, ejes, solapamientos, filas abarcadas, % de altura y tablas

### Error 1. `align-items: flex-start` rompe la igualdad de alturas
- **Dónde:** línea 66
- **Tipo:** Lógica · **Concepto:** Flexbox (align-items)

```css
/* ❌ con error */
    align-items: flex-start;

/* ✅ correcto */
None
```

Por defecto (`stretch`) los hijos de un contenedor flex se estiran hasta la misma altura. Con `flex-start` cada tarjeta mide solo lo que ocupa su contenido y la fila de indicadores queda desigual.

### Error 2. `width: 100%` en lugar de `flex: 1` en la columna principal
- **Dónde:** línea 42
- **Tipo:** Lógica · **Concepto:** Flexbox (flex vs width)

```css
/* ❌ con error */
    width: 100%;

/* ✅ correcto */
    flex: 1;
```

Con `width: 100%`, la columna pide todo el ancho y la barra lateral (200px) sigue necesitando su sitio: la suma supera el contenedor y flexbox **encoge ambos**, así que la barra lateral deja de medir 200px. Con `flex: 1` la columna toma solo el espacio restante.

### Error 3. Dos elementos colocados en la misma celda
- **Dónde:** línea 107
- **Tipo:** Lógica · **Concepto:** Grid (colocación explícita)

```css
/* ❌ con error */
    grid-column: 1;

/* ✅ correcto */
    grid-column: 2;
```

`.g3` se coloca en la columna 1, fila 2, que ya está ocupada por la zona grande (`grid-row: 1 / span 2`). En grid, dos elementos con la misma posición explícita **se superponen**.

### Error 4. Falta que el gráfico grande abarque dos filas
- **Dónde:** línea 98
- **Tipo:** Lógica · **Concepto:** Grid (span)

```css
/* ❌ con error */
    grid-row: 1;

/* ✅ correcto */
    grid-row: 1 / span 2;
```

Con `grid-row: 1` el gráfico solo ocupa la fila 1 y se queda con la altura de esa fila. Para que ocupe las dos filas laterales hace falta `1 / span 2` (o `1 / 3`).

### Error 5. `justify-items: center` encoge las tarjetas
- **Dónde:** línea 85
- **Tipo:** Lógica · **Concepto:** Grid (justify-items)

```css
/* ❌ con error */
    justify-items: center;

/* ✅ correcto */
None
```

Por defecto los elementos de una rejilla se estiran para llenar su celda. Con `justify-items: center` cada tarjeta se ajusta a su contenido y queda centrada, dejando huecos a los lados.

### Error 6. Falta la altura del contenedor de las barras
- **Dónde:** en la regla `.barras` (línea 111) falta `height: 160px`
- **Tipo:** Propiedad olvidada · **Concepto:** Unidades (% de altura)

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    height: 160px;
```

Las barras miden un porcentaje de la altura de su padre (`height: 40%`…). Si el padre no tiene altura definida, el porcentaje no se puede calcular y las barras desaparecen.

### Error 7. `justify-content` en lugar de `align-items` para alinear abajo
- **Dónde:** línea 113
- **Tipo:** Lógica · **Concepto:** Flexbox (ejes)

```css
/* ❌ con error */
    justify-content: flex-end;

/* ✅ correcto */
    align-items: flex-end;
```

Las barras están en una fila: el eje principal es **horizontal**, así que `justify-content: flex-end` las empuja a la derecha. Para pegarlas al fondo (eje vertical) hay que usar `align-items: flex-end`.

### Error 8. Falta `border-collapse: collapse`
- **Dónde:** en la regla de la línea 41 (`.principal {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Tablas (border-collapse)

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    border-collapse: collapse;
```

Por defecto las celdas conservan cada una su propio borde con un pequeño espacio entre ellas, lo que da un borde doble. `border-collapse: collapse` fusiona los bordes vecinos.

### Error 9. Filas alternas aplicadas a `thead` en vez de a `tbody`
- **Dónde:** línea 155
- **Tipo:** Selector · **Concepto:** Pseudoclases (nth-child) / tablas

```css
/* ❌ con error */
.tabla thead tr:nth-child(even) {

/* ✅ correcto */
.tabla tbody tr:nth-child(even) {
```

`thead` solo tiene una fila, así que `tr:nth-child(even)` no encuentra ninguna. Las filas de datos están dentro de `tbody`.

### Error 10. `margin-right: auto` en lugar de `margin-left: auto`
- **Dónde:** línea 53
- **Tipo:** Lógica · **Concepto:** Flexbox (márgenes automáticos)

```css
/* ❌ con error */
    margin-right: auto;

/* ✅ correcto */
    margin-left: auto;
```

Un margen automático absorbe todo el espacio libre de su lado. Para empujar los botones a la derecha, el margen automático debe estar en su lado **izquierdo**; con `margin-right: auto` se quedan pegados al título.

### Error 11. `height: 100vh` en lugar de `min-height: 100vh`
- **Dónde:** línea 14
- **Tipo:** Lógica · **Concepto:** Unidades (vh) / altura

```css
/* ❌ con error */
    height: 100vh;

/* ✅ correcto */
    min-height: 100vh;
```

Con una altura fija igual a la ventana, el panel no crece cuando el contenido es más alto y la barra lateral se queda corta. `min-height: 100vh` garantiza un mínimo pero permite crecer.

### Error 12. `height: 75` sin unidad
- **Dónde:** línea 128
- **Tipo:** Sintaxis · **Concepto:** Unidades (%)

```css
/* ❌ con error */
    height: 75;

/* ✅ correcto */
    height: 75%;
```

Las alturas distintas de 0 necesitan unidad: `75%` o `75px`. Sin ella la declaración es inválida y la segunda barra desaparece.

---

## Ejercicio 20: Agenda Coruña

*Contenidos:* Float y clear, display, herencia (inherit / initial), modelo de caja, selectores de atributo y grid sencillo

### Error 1. `clear` aplicado al elemento flotante en vez de al que va después
- **Dónde:** línea 92
- **Tipo:** Lógica · **Concepto:** Float / clear

```css
/* ❌ con error */
/* `clear: both` en la imagen flotante (`.foto`) */

/* ✅ correcto */
/* `clear: both` en `.limpiar`, el elemento que va DESPUÉS de los flotantes */
```

`clear` se pone en el elemento que **debe colocarse debajo** de los flotantes (aquí el `.limpiar` vacío), no en los propios flotantes. Con `clear` en la imagen, la tarjeta no contiene el float, colapsa y el siguiente evento se mete debajo del cartel.

### Error 2. Falta `float: left` en la columna de eventos
- **Dónde:** en la regla de la línea 45 (`.eventos {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Float

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    float: left;
```

Para colocar dos columnas una junto a otra, **las dos** deben flotar. Si solo flota el lateral, la columna de eventos es un bloque normal que ocupa toda la línea y el lateral se coloca debajo de ella.

### Error 3. Falta `width` en un elemento flotante
- **Dónde:** en la regla de la línea 45 (`.eventos {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Float (ancho)

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    width: 68%;
```

Un bloque flotante sin `width` **se ajusta al contenido** en lugar de ocupar el ancho disponible. Para una columna flotante hay que darle siempre un ancho.

### Error 4. `float: left` impide centrar el menú
- **Dónde:** línea 29
- **Tipo:** Lógica · **Concepto:** Float / text-align

```css
/* ❌ con error */
    float: left;

/* ✅ correcto */
    display: inline-block;
```

`text-align: center` centra el contenido **en línea**. Los elementos flotantes salen del flujo y se pegan a la izquierda, así que el menú ya no se centra. Con `display: inline-block` sí.

### Error 5. Falta `clear: both` en el pie
- **Dónde:** en la regla de la línea 141 (`.pie {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Float / clear

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    clear: both;
```

Las dos columnas flotan y no cuentan para la altura de su contenedor. Sin `clear: both`, el pie sube y se coloca junto a ellas, solapándose.

### Error 6. `[href="Gratis"]` en lugar de `[title="Gratis"]`
- **Dónde:** línea 87
- **Tipo:** Selector · **Concepto:** Selectores de atributo

```css
/* ❌ con error */
.mas[href="Gratis"] {

/* ✅ correcto */
a[title="Gratis"] {
```

El valor «Gratis» está en el atributo **`title`**, no en `href`. El selector debe usar el nombre del atributo correcto.

### Error 7. `initial` en lugar de `inherit` en el cartel
- **Dónde:** línea 65
- **Tipo:** Herencia · **Concepto:** Herencia (inherit / initial)

```css
/* ❌ con error */
    border-radius: initial;

/* ✅ correcto */
    border-radius: inherit;
```

`inherit` copia el valor del elemento padre (aquí las esquinas redondeadas de 10px de la tarjeta), mientras que `initial` restablece el valor por defecto de CSS (0, sin redondeo). El `border-radius` no se hereda por sí solo.

### Error 8. `box-sizing: content-box` en un elemento con `width` en %
- **Dónde:** línea 97
- **Tipo:** Lógica · **Concepto:** Modelo de caja (box-sizing)

```css
/* ❌ con error */
    box-sizing: content-box;

/* ✅ correcto */
None
```

Con `content-box` el `padding` y el borde se **suman** al 30%: el lateral mide 30% + 34px. Junto al 68% de la columna principal, no cabe en la línea y se coloca debajo. Con `border-box` el 30% ya incluye relleno y borde.

### Error 9. `width: 140` sin unidad
- **Dónde:** línea 63
- **Tipo:** Sintaxis · **Concepto:** Unidades

```css
/* ❌ con error */
    width: 140;

/* ✅ correcto */
    width: 140px;
```

Las longitudes distintas de 0 necesitan unidad (`140px`). Sin ella la declaración es inválida y los carteles se muestran con su tamaño original, mucho más grande.

### Error 10. `input[text]` en lugar de `input[type="text"]`
- **Dónde:** línea 117
- **Tipo:** Selector · **Concepto:** Selectores de atributo

```css
/* ❌ con error */
.buscador input[text] {

/* ✅ correcto */
.buscador input[type="text"] {
```

`[text]` busca un **atributo** llamado `text`, que no existe. El campo es `type="text"`: el atributo es `type` y su valor es `text`.

### Error 11. `repeat(3, 100%)` en lugar de `repeat(3, 1fr)`
- **Dónde:** línea 129
- **Tipo:** Lógica · **Concepto:** Grid (fr vs %)

```css
/* ❌ con error */
    grid-template-columns: repeat(3, 100%);

/* ✅ correcto */
    grid-template-columns: repeat(3, 1fr);
```

Cada columna de `100%` ocupa **todo el ancho** del contenedor, así que las tres juntas se salen y las categorías se desbordan. Con `1fr` cada columna recibe un tercio.

### Error 12. Falta el `;` después de `padding: 12px`
- **Dónde:** línea 107
- **Tipo:** Sintaxis · **Concepto:** Sintaxis básica (;)

```css
/* ❌ con error */
    padding: 12px

/* ✅ correcto */
    padding: 12px;
```

Sin el punto y coma, el navegador lee `padding: 12px background-color: #f7f3ee` como una sola declaración inválida y descarta **las dos**: los bloques pierden el relleno y el fondo.
