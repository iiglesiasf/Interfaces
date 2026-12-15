# Soluciones – Ejercicios de buscar errores en CSS
Cada ejercicio tiene **12 errores**. Los números de línea corresponden al archivo `style.css` entregado al alumnado.
Tipos de error: *Nombre de propiedad*, *Valor no válido*, *Sintaxis*, *Selector*, *Lógica* (la propiedad es válida pero no hace lo que se pretende), *Cascada/especificidad* y *Unidades*.

---

## Ejercicio 9: Ciclos Breogán – Taller de bicicletas

*Contenidos:* Selectores y combinadores, pseudoclases, listas, bordes, modelo de caja

### Error 1. Falta la coma entre `h2` y `h3`
- **Dónde:** línea 46
- **Tipo:** Selector · **Concepto:** Selectores (agrupación)

```css
/* ❌ con error */
h2 h3 {

/* ✅ correcto */
h2,
h3 {
```

Para dar el mismo estilo a varios elementos se separan los selectores con **coma** (`h2, h3`). Con un espacio, `h2 h3` significa «un `h3` dentro de un `h2`», que no existe, y los títulos pierden el margen.

### Error 2. `.producto .oferta` en lugar de `.producto.oferta`
- **Dónde:** línea 65
- **Tipo:** Selector · **Concepto:** Combinadores / varias clases

```css
/* ❌ con error */
.producto .oferta {

/* ✅ correcto */
.producto.oferta {
```

El `div` tiene **las dos clases a la vez** (`class="producto oferta"`): el selector va **sin espacio** (`.producto.oferta`). Con espacio se buscaría un elemento `.oferta` *dentro* de `.producto`, y la tarjeta en oferta pierde su color.

### Error 3. `h3 + .precio`: no es el hermano inmediato
- **Dónde:** línea 70
- **Tipo:** Selector · **Concepto:** Combinadores (+)

```css
/* ❌ con error */
h3 + .precio {

/* ✅ correcto */
.desc + .precio {
```

El combinador `+` solo selecciona al hermano **inmediatamente siguiente**. Después de `h3` viene `.desc`, no `.precio`, así que la regla no se aplica. El hermano inmediato de `.precio` es `.desc`.

### Error 4. `:nth-child(n3)` con la fórmula al revés
- **Dónde:** línea 96
- **Tipo:** Selector · **Concepto:** Pseudoclases (nth-child)

```css
/* ❌ con error */
.lista li:nth-child(n3) {

/* ✅ correcto */
.lista li:nth-child(3n) {
```

En las fórmulas de `:nth-child` el número multiplica a la `n`: `3n` selecciona cada tercer elemento (3º, 6º…). `n3` no es una expresión válida y la regla se descarta.

### Error 5. `list-style-type: squared`
- **Dónde:** línea 88
- **Tipo:** Valor no válido · **Concepto:** Listas

```css
/* ❌ con error */
    list-style-type: squared;

/* ✅ correcto */
    list-style-type: square;
```

El valor correcto es `square` (cuadrado). Con `squared` es inválido y se usan los puntos por defecto.

### Error 6. `dash` en lugar de `dashed`
- **Dónde:** línea 60
- **Tipo:** Valor no válido · **Concepto:** Modelo de caja (border)

```css
/* ❌ con error */
    border: 2px dash #7fb69e;

/* ✅ correcto */
    border: 2px dashed #7fb69e;
```

Los estilos de borde son `solid`, `dotted`, `dashed`… Con `dash` el atajo `border` completo es inválido y las tarjetas se quedan sin borde.

### Error 7. `text-decoration: none` en el contenedor y no en los enlaces
- **Dónde:** línea 25
- **Tipo:** Selector · **Concepto:** Herencia

```css
/* ❌ con error */
    text-decoration: none;

/* ✅ correcto */
    text-decoration: none;
```

`text-decoration` no se hereda como el color: los enlaces tienen su propio subrayado por defecto y hay que quitárselo **a los `<a>`**. Poniéndolo en `.menu` los enlaces siguen subrayados.

### Error 8. Falta `box-sizing: border-box`
- **Dónde:** en la regla de la línea 1 (`* {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Modelo de caja (box-sizing)

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    box-sizing: border-box;
```

Sin `box-sizing: border-box`, el `width: 31%` no incluye el padding ni el borde (modelo por defecto `content-box`). Cada tarjeta mide más de lo previsto y los tres productos no caben bien en la fila.

### Error 9. `margin-left: auto` solo centra a medias
- **Dónde:** línea 42
- **Tipo:** Valor incorrecto · **Concepto:** Modelo de caja (margin: auto)

```css
/* ❌ con error */
    margin-left: auto;

/* ✅ correcto */
    margin: 0 auto;
```

Para centrar un bloque con ancho definido hay que poner `auto` en **los dos lados** (`margin: 0 auto`). Solo con `margin-left: auto` el bloque se empuja hacia la derecha.

### Error 10. Faltan los `:` de `:hover`
- **Dónde:** línea 34
- **Tipo:** Sintaxis · **Concepto:** Pseudoclases

```css
/* ❌ con error */
.menu a hover,

/* ✅ correcto */
.menu a:hover,
```

Sin los dos puntos, `hover` se interpreta como una **etiqueta** `<hover>` dentro de `a`. La pseudoclase se escribe `a:hover`.

### Error 11. Falta el punto de la clase en `nota`
- **Dónde:** línea 110
- **Tipo:** Selector · **Concepto:** Selectores (clase)

```css
/* ❌ con error */
.nota ~ nota {

/* ✅ correcto */
.nota ~ .nota {
```

`nota` (sin punto) selecciona una **etiqueta** `<nota>`, que no existe. Para una clase hay que escribir `.nota`.

### Error 12. Coma dentro de `box-shadow`
- **Dónde:** línea 62
- **Tipo:** Sintaxis · **Concepto:** Sombras

```css
/* ❌ con error */
    box-shadow: 0 4px 8px, rgba(0, 0, 0, 0.15);

/* ✅ correcto */
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
```

En `box-shadow` los valores (desplazamientos, difuminado y color) van **separados por espacios**. La coma separa sombras distintas, y aquí la segunda sombra queda incompleta: la declaración entera es inválida y no hay sombra.

---

## Ejercicio 10: TareaFlow – Tablero de tareas

*Contenidos:* Flexbox: ejes, ajuste de línea, flex abreviado, order y márgenes automáticos

### Error 1. Falta los `:` en `flex 1`
- **Dónde:** línea 48
- **Tipo:** Sintaxis · **Concepto:** Flexbox (flex)

```css
/* ❌ con error */
    flex 1;

/* ✅ correcto */
    flex: 1;
```

Toda declaración tiene la forma `propiedad: valor`. Sin los dos puntos la línea es inválida y las columnas dejan de repartirse el ancho: cada una mide lo que ocupa su contenido.

### Error 2. `flex-direction: columns` (en plural)
- **Dónde:** línea 50
- **Tipo:** Valor no válido · **Concepto:** Flexbox (flex-direction)

```css
/* ❌ con error */
    flex-direction: columns;

/* ✅ correcto */
    flex-direction: column;
```

El valor es `column`, en singular. Con `columns` es inválido y las tareas de cada columna se colocan en horizontal en lugar de apilarse.

### Error 3. `align-self: flex-end` en lugar de `margin-top: auto`
- **Dónde:** línea 89
- **Tipo:** Lógica · **Concepto:** Flexbox (margin auto / ejes)

```css
/* ❌ con error */
    align-self: flex-end;

/* ✅ correcto */
    margin-top: auto;
```

En una columna flex, `align-self: flex-end` mueve el elemento al borde **derecho** (eje cruzado), no al fondo. Para empujar la última tarjeta hasta el final de la columna se usa un margen automático: `margin-top: auto`.

### Error 4. Falta `flex-wrap: wrap`
- **Dónde:** en la regla de la línea 100 (`.avatares {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Flexbox (flex-wrap / align-content)

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    flex-wrap: wrap;
```

`align-content` solo actúa cuando hay **varias líneas**, y para eso el contenedor debe tener `flex-wrap: wrap`. Sin él los 7 avatares se aprietan en una sola fila.

### Error 5. `space-betwen` (falta una «e»)
- **Dónde:** línea 14
- **Tipo:** Valor no válido · **Concepto:** Flexbox (justify-content)

```css
/* ❌ con error */
    justify-content: space-betwen;

/* ✅ correcto */
    justify-content: space-between;
```

El valor correcto es `space-between`. Con el error ortográfico la declaración es inválida y los elementos de la barra superior quedan juntos a la izquierda.

### Error 6. `flex-grow: 1px` con unidad
- **Dónde:** línea 79
- **Tipo:** Valor no válido · **Concepto:** Flexbox (flex-grow)

```css
/* ❌ con error */
    flex-grow: 1px;

/* ✅ correcto */
    flex-grow: 1;
```

`flex-grow` es un **número sin unidad** (cuántas partes del espacio sobrante recibe). Con `px` la declaración es inválida y el título de la tarea no crece, así que la prioridad queda pegada al texto en vez de ir al extremo derecho.

### Error 7. Falta `display: flex` en `.contador`
- **Dónde:** en la regla de la línea 64 (`.contador {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Display

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    display: flex;
    align-items: center;
    justify-content: center;
```

El contador es un `<span>` (en línea), y los elementos en línea **ignoran `width` y `height`**. Sin `display: flex` (o `inline-block`) el círculo no se forma; además, `align-items` y `justify-content` no tendrían efecto.

### Error 8. Falta `display: flex` en `.tarea`
- **Dónde:** en la regla de la línea 72 (`.tarea {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Flexbox (display: flex)

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    display: flex;
    align-items: center;
```

Las propiedades `align-items` y `flex-grow` de los hijos solo funcionan si el elemento es un contenedor flex. Sin `display: flex`, el título y la prioridad se apilan en lugar de ir en la misma línea.

### Error 9. `order: 1` en lugar de `order: -1`
- **Dónde:** línea 122
- **Tipo:** Valor incorrecto · **Concepto:** Flexbox (order)

```css
/* ❌ con error */
    order: 1;

/* ✅ correcto */
    order: -1;
```

Los hijos se ordenan de menor a mayor `order` (el valor por defecto es 0). Para que «YO» vaya el **primero** necesita un valor menor que 0. Con `1` pasa al final.

### Error 10. `flex-direction: reverse`
- **Dónde:** línea 23
- **Tipo:** Valor no válido · **Concepto:** Flexbox (flex-direction)

```css
/* ❌ con error */
    flex-direction: reverse;

/* ✅ correcto */
    flex-direction: row-reverse;
```

Los valores válidos son `row`, `row-reverse`, `column` y `column-reverse`. Con `reverse` es inválido y los enlaces aparecen en el orden del HTML, con «+ Nueva tarea» a la izquierda.

### Error 11. `flex: 0 0 40` sin unidad en `flex-basis`
- **Dónde:** línea 112
- **Tipo:** Sintaxis · **Concepto:** Flexbox (flex-basis / unidades)

```css
/* ❌ con error */
    flex: 0 0 40;

/* ✅ correcto */
    flex: 0 0 40px;
```

En el atajo `flex`, el tercer valor es `flex-basis` y es una longitud: necesita unidad (`40px`). Sin ella la declaración es inválida y los avatares se reducen al tamaño de su texto.

### Error 12. `margin: left auto` en lugar de `margin-left: auto`
- **Dónde:** línea 135
- **Tipo:** Sintaxis · **Concepto:** Flexbox (margin auto) / atajos

```css
/* ❌ con error */
    margin: left auto;

/* ✅ correcto */
    margin-left: auto;
```

`margin` es el atajo de los cuatro lados y no admite la palabra `left`. Para dar `auto` solo a la izquierda hay que usar `margin-left: auto`, que empuja el último párrafo hasta el extremo derecho del pie.

---

## Ejercicio 11: Escuela de idiomas – Horario semanal

*Contenidos:* CSS Grid: pistas, líneas, posicionamiento de elementos, alineación y selector de atributo

### Error 1. Coma entre los valores de `grid-template-columns`
- **Dónde:** línea 35 (`grid-template-columns` de `.horario`)
- **Tipo:** Sintaxis · **Concepto:** Grid (grid-template-columns)

```css
/* ❌ con error */
    grid-template-columns: 70px, repeat(5, minmax(100px, 1fr));

/* ✅ correcto */
    grid-template-columns: 70px repeat(5, minmax(100px, 1fr));
```

Los tamaños de las columnas se separan con **espacios**, no con comas (la coma solo se usa dentro de funciones como `repeat()` o `minmax()`). Con la coma la declaración es inválida y todo el horario se apila en una sola columna.

### Error 2. `spam` en lugar de `span`
- **Dónde:** línea 74
- **Tipo:** Sintaxis · **Concepto:** Grid (span)

```css
/* ❌ con error */
    grid-row: 2 / spam 3;

/* ✅ correcto */
    grid-row: 2 / span 3;
```

La palabra clave es `span` (abarcar). Con el error tipográfico la declaración es inválida y la clase de alemán solo ocupa una celda.

### Error 3. `grid-column: 3 / 2`: la línea final es anterior a la inicial
- **Dónde:** línea 67
- **Tipo:** Lógica · **Concepto:** Grid (líneas)

```css
/* ❌ con error */
    grid-column: 3 / 2;

/* ✅ correcto */
    grid-column: 3 / span 2;
```

La línea final debe ser **mayor** que la inicial. Si no, el navegador las intercambia (`2 / 3`) y la clase de francés se coloca en la columna del lunes, encima de la de inglés. Para abarcar 2 columnas desde la 3 se escribe `3 / span 2` o `3 / 5`.

### Error 4. `minmax(1fr, 100px)` con los argumentos al revés
- **Dónde:** línea 35
- **Tipo:** Sintaxis · **Concepto:** Grid (minmax)

```css
/* ❌ con error */
repeat(5, minmax(1fr, 100px))

/* ✅ correcto */
repeat(5, minmax(100px, 1fr))
```

`minmax(mínimo, máximo)`: el primer valor es el mínimo y no puede ser una fracción `fr`. Con los argumentos invertidos la función es inválida y toda la declaración se descarta.

### Error 5. `justify-items` en lugar de `justify-content`
- **Dónde:** línea 93
- **Tipo:** Propiedad equivocada · **Concepto:** Grid (justify-content / justify-items)

```css
/* ❌ con error */
    justify-items: center;

/* ✅ correcto */
    justify-content: center;
```

`justify-items` alinea el contenido **dentro de cada celda**; `justify-content` coloca **la rejilla entera** cuando sobra espacio. Para centrar la leyenda hay que usar `justify-content: center`.

### Error 6. Tres valores en `gap`
- **Dónde:** línea 37
- **Tipo:** Sintaxis · **Concepto:** Grid (gap)

```css
/* ❌ con error */
    gap: 6px 8px 6px;

/* ✅ correcto */
    gap: 6px 8px;
```

`gap` admite **uno o dos** valores (filas y columnas). Con tres no es válido y desaparece el espacio entre las celdas.

### Error 7. `.horas` en lugar de `.hora`
- **Dónde:** línea 45
- **Tipo:** Selector · **Concepto:** Selectores (clase)

```css
/* ❌ con error */
.horas {

/* ✅ correcto */
.hora {
```

El nombre de la clase en el HTML es `hora`. Con `.horas` el selector no coincide y las horas pierden su posición (se colocan donde las deja la rejilla automática).

### Error 8. `-2` en lugar de `-1` como línea final
- **Dónde:** línea 85
- **Tipo:** Lógica · **Concepto:** Grid (líneas negativas)

```css
/* ❌ con error */
    grid-column: 2 / -2;

/* ✅ correcto */
    grid-column: 2 / -1;
```

`-1` es la **última línea** de la rejilla explícita; `-2` es la penúltima. Con `2 / -2` el taller libre se queda una columna corta y el viernes queda vacío.

### Error 9. Falta la altura del banner
- **Dónde:** en la regla `.banner` (línea 12) falta `height: 90px`
- **Tipo:** Propiedad olvidada · **Concepto:** Grid (align-items / altura)

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    height: 90px;
```

`align-items` solo se aprecia si las filas tienen altura sobrante. Sin `height: 90px` el banner se ajusta al contenido y los elementos ya no «flotan» centrados en una franja más alta.

### Error 10. `repeat(3, 70px)`: faltan filas
- **Dónde:** línea 36
- **Tipo:** Lógica · **Concepto:** Grid (repeat)

```css
/* ❌ con error */
    grid-template-rows: 40px repeat(3, 70px);

/* ✅ correcto */
    grid-template-rows: 40px repeat(4, 70px);
```

El horario necesita 1 fila de cabecera + 4 de horas. Con `repeat(3, 70px)` solo hay 3 filas de 70px y la cuarta fila se crea automáticamente con altura `auto`, descuadrando el taller y la clase de alemán.

### Error 11. Nombre de atributo equivocado
- **Dónde:** línea 57
- **Tipo:** Selector · **Concepto:** Selectores de atributo

```css
/* ❌ con error */
.clase[data-level="avanzado"] {

/* ✅ correcto */
.clase[data-nivel="avanzado"] {
```

El atributo del HTML es `data-nivel`, no `data-level`. El selector `[atributo="valor"]` exige coincidir en el **nombre** y en el valor.

### Error 12. `justify-content` en lugar de `justify-items` en el banner
- **Dónde:** línea 15
- **Tipo:** Propiedad equivocada · **Concepto:** Grid (justify-items / justify-content)

```css
/* ❌ con error */
    justify-content: center;

/* ✅ correcto */
    justify-items: center;
```

Las columnas `1fr 2fr 1fr` ya ocupan todo el ancho, así que `justify-content` no tiene espacio que repartir. Para centrar cada elemento en su celda se usa `justify-items: center`.

---

## Ejercicio 12: Hotel Mar de Ons

*Contenidos:* Float y clear, position, overflow, combinadores y pseudoclases

### Error 1. `float: rigth` (letras cambiadas)
- **Dónde:** línea 31
- **Tipo:** Valor no válido · **Concepto:** Float

```css
/* ❌ con error */
    float: rigth;

/* ✅ correcto */
    float: right;
```

El valor es `right`. Con el error ortográfico `float` es inválido y el menú no se coloca a la derecha de la cabecera.

### Error 2. `::afther` (pseudoelemento mal escrito)
- **Dónde:** línea 18
- **Tipo:** Selector · **Concepto:** Pseudoelementos / clear

```css
/* ❌ con error */
.cabecera::afther {

/* ✅ correcto */
.cabecera::after {
```

El pseudoelemento es `::after`. Con el error el selector es inválido, no se genera el elemento con `clear: both` y la cabecera colapsa: el logo y el menú se salen de su fondo.

### Error 3. Falta `overflow: hidden` en el hero
- **Dónde:** en la regla de la línea 46 (`.hero {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Overflow

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    overflow: hidden;
```

La imagen es más alta que los 240px del hero. Sin `overflow: hidden` el sobrante no se recorta y la foto se desborda por encima del contenido.

### Error 4. `position: abosolute`
- **Dónde:** línea 56
- **Tipo:** Valor no válido · **Concepto:** Position

```css
/* ❌ con error */
    position: abosolute;

/* ✅ correcto */
    position: absolute;
```

El valor correcto es `absolute`. Con el error tipográfico el pie de foto no se superpone a la imagen: se queda en el flujo normal debajo de ella y el hero lo recorta.

### Error 5. `float: left` en el lateral
- **Dónde:** línea 110
- **Tipo:** Valor incorrecto · **Concepto:** Float

```css
/* ❌ con error */
    float: left;

/* ✅ correcto */
    float: right;
```

La columna lateral debe flotar a la **derecha** (`float: right`). Con `left` queda pegada a la columna principal en lugar de ir al borde derecho del contenedor.

### Error 6. Falta `clear: both` en el pie
- **Dónde:** en la regla de la línea 165 (`.pie {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Float / clear

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    clear: both;
```

Las dos columnas están flotando y salen del flujo; sin `clear: both` el pie sube y se coloca a su lado, solapándose con ellas.

### Error 7. `+` en lugar del combinador descendiente
- **Dónde:** línea 147
- **Tipo:** Selector · **Concepto:** Combinadores / display

```css
/* ❌ con error */
.servicio:hover + .tooltip {

/* ✅ correcto */
.servicio:hover .tooltip {
```

El `tooltip` está **dentro** del `.servicio` (es su hijo), no es un hermano. Con `+` nunca coincide y la burbuja de información no aparece al pasar el ratón; hay que usar `.servicio:hover .tooltip` (o `>`).

### Error 8. `overflow: scroll-y`
- **Dónde:** línea 154
- **Tipo:** Valor no válido · **Concepto:** Overflow

```css
/* ❌ con error */
    overflow: scroll-y;

/* ✅ correcto */
    overflow-y: scroll;
```

El eje se indica en el nombre de la propiedad: `overflow-y: scroll`. `scroll-y` no es un valor de `overflow`, así que la declaración es inválida y las opiniones se salen de la caja sin barra de desplazamiento.

### Error 9. `bottom: -40px` desplaza hacia abajo
- **Dónde:** línea 116
- **Tipo:** Lógica · **Concepto:** Position (relative)

```css
/* ❌ con error */
    bottom: -40px;

/* ✅ correcto */
    top: -40px;
```

Con `position: relative`, `top: -40px` sube el elemento 40px, pero `bottom: -40px` lo **baja** 40px (el desplazamiento se mide desde el borde inferior). Para solapar el hero hay que subirlo con `top: -40px`.

### Error 10. `:nth-child(3)` en lugar de `:nth-child(3n)`
- **Dónde:** línea 89
- **Tipo:** Selector · **Concepto:** Pseudoclases (nth-child)

```css
/* ❌ con error */
.habitacion:nth-child(3) {

/* ✅ correcto */
.habitacion:nth-child(3n) {
```

`:nth-child(3)` solo selecciona el **tercer** elemento. Para que lo haga con cada tercero (3º, 6º…) hay que usar la fórmula `3n`. La 6.ª habitación conserva su margen derecho y no cabe en la fila: salta a la línea siguiente.

### Error 11. `>` en lugar de `+`
- **Dónde:** línea 159
- **Tipo:** Selector · **Concepto:** Combinadores (+ y >)

```css
/* ❌ con error */
.resenas p > p {

/* ✅ correcto */
.resenas p + p {
```

Las opiniones son párrafos **hermanos**, no hijos unos de otros. `p > p` no encuentra ninguno; se necesita el hermano adyacente `p + p` para separar cada opinión de la anterior.

### Error 12. Falta `overflow: hidden` en `.habitacion`
- **Dónde:** en la regla de la línea 80 (`.habitacion {`)
- **Tipo:** Propiedad olvidada · **Concepto:** Overflow / border-radius

```css
/* ❌ con error */
/* (falta esta declaración) */

/* ✅ correcto */
    overflow: hidden;
```

Sin `overflow: hidden` la imagen no se recorta con las esquinas redondeadas de la tarjeta y sobresale por arriba con las esquinas cuadradas.
