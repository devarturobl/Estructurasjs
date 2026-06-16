# Números

## Objetivo

En esta unidad aprenderás cómo trabajar con números en JavaScript, cómo convertir números a cadenas y cómo convertir cadenas a números usando `Number.parseInt()`.

## Ejemplos De Números

Todos los siguientes valores son números en JavaScript:

```javascript
1;
2;
-5;
3.5;
2000;
2021;
-23.51;
```

No importa si el número es negativo o positivo, o si tiene decimales. En JavaScript todos estos valores pertenecen al tipo número.

## Separador Numérico `_`

Puedes representar números grandes de forma más clara usando el separador numérico `_`.

### Ejemplo

```javascript
let nb = 1_000; // Equivalente a 1000
```

Esto hace que los números grandes sean más fáciles de leer.

### Ejemplo

```javascript
let nb = 1_000_000; // 1000000, es decir, 1 millón
```

JavaScript elimina el `_` del número al interpretarlo. Por eso, `10_00` es equivalente a `1000`.

## Convertir Número A Cadena

Aunque no se usa con tanta frecuencia, puedes convertir un número a una cadena llamando al método `.toString()`.

### Ejemplo

```javascript
let answer = 42;

answer.toString(); // "42"
```

En la próxima lección veremos cómo hacer lo contrario: convertir una cadena de texto en un número.

## Documentación En La Web

Si revisas documentación en línea, a veces verás nombres como `String.prototype.toString()`.

Por ahora, cuando veas `String.prototype.something()`, puedes entenderlo como un método `something()` que puedes llamar en una cadena de texto.

Mozilla Developer Network, también conocido como MDN, es uno de los sitios más importantes para consultar documentación de JavaScript.

Sin embargo, cuando estás empezando, puede resultar un poco difícil de entender. Por eso, en este curso se usan explicaciones más cortas y fáciles de consumir.

## `NaN`

A veces puedes encontrar `NaN`, que significa **Not a Number**.

Esto ocurre, por ejemplo, si intentas multiplicar un número por una cadena de texto.

### Ejemplo

```javascript
"abc" * 4; // NaN
```

`NaN` suele ser una señal de que algo anda mal en tu código.

Una causa común es olvidar convertir una cadena de texto a un número antes de hacer operaciones matemáticas.

## Ejercicio

### Conversión De Número A Cadena

Completa la función `convertNumberToString` de modo que convierta el número que recibe en una cadena de texto.

```javascript
/**
 * @param {number} number
 * Conversión de número a cadena
 */
function convertNumberToString(number) {

}

// Sample usage - do not modify
console.log(convertNumberToString(42)); // "42"
console.log(convertNumberToString(97)); // "97"
console.log(convertNumberToString(11)); // "11"
```

## Convertir String A Number

En algunos escenarios necesitarás convertir una cadena a un número.

Para eso puedes usar el método `Number.parseInt()`.

### Ejemplo

```javascript
let str = "42";

Number.parseInt(str, 10); // 42
```

El nombre completo de la función es `Number.parseInt()`.

Esto se debe a que existe un objeto global llamado `Number`, que contiene un método llamado `parseInt()`.

## Firma De `Number.parseInt()`

Este método espera 2 parámetros:

```javascript
Number.parseInt(string, radix);
```

- `string`: la cadena que deseas convertir en número.
- `radix`: la base numérica que se usará para la conversión.

## ¿Qué Es La Base?

La base es el sistema numérico que deseas usar.

En la mayoría de los casos usarás la base `10`, que representa el sistema decimal.

El sistema decimal usa los dígitos del `0` al `9`, que es la forma en que contamos normalmente.

Otro ejemplo es la base `2`, que representa el sistema binario.

Como resumen rápido: si no estás seguro de qué base usar, casi siempre será `10`.

## ¿Puedo Omitir La Base?

Aunque la base es un parámetro opcional, no debes omitirla.

Esto se debe a que `Number.parseInt()` no siempre usa base `10` por defecto.

```javascript
Number.parseInt("42", 10); // 42
```

> Asegúrate de especificar siempre la base para evitar sorpresas.

## Nota Para Versiones Anteriores

JavaScript es un lenguaje en evolución con más de 25 años de antigüedad.

Algunas notas para versiones anteriores explican comportamientos confusos o funciones antiguas que podrías encontrar.

`Number.parseInt()` y `parseInt()` funcionan igual, pero se recomienda usar `Number.parseInt()`.

```javascript
Number.parseInt("42", 10); // Recomendado
parseInt("42", 10);        // También funciona
```

## Casos De Uso

Una razón común para convertir una cadena a número es cuando el usuario escribe un valor en un cuadro de texto.

Aunque el usuario escriba un número, el valor leído desde el input suele ser una cadena.

Si olvidas convertir una cadena a número, la suma puede comportarse como concatenación.

### Ejemplo

```javascript
let a = 10;
let b = "20";

a + b; // "1020"
```

El método `Number.parseInt()` intentará convertir la cadena que recibe en un número.

```javascript
Number.parseInt("123abc", 10); // 123
Number.parseInt("5 meters", 10); // 5
```

## Ejercicio

### Obtener La Siguiente Edad I

Completa la función `getNextAge` de modo que devuelva la edad del próximo año, sumando `1` a la edad actual.

```javascript
/**
 * @param {string} age
 * Obtener la siguiente edad I
 */
export function getNextAge(age) {

}
```

## Proyecto: Tu Edad El Próximo Año

En este proyecto leerás la edad escrita por el usuario, la convertirás a número y mostrarás la edad que tendrá el próximo año.

### Resultado Esperado

![Salida](image-4.png)

### Archivo `index.html`

```html
<nav class="navbar">
    <h1 class="nav-brand">Your age next year</h1>
</nav>

<main class="container">
    <div>
        <label class="label" for="your-age">Enter age</label>
        <input type="number" class="input" placeholder="Enter age" id="your-age" min="0" max="130" autocomplete="off">
    </div>

    <p>Next year, you will be <span id="next-age"></span>.</p>
</main>
```

### Archivo `index.css`

```css
:root {
  --white: #fff;
  --black: #000;

  --primary-1: #2b8379;
  --primary-2: #19a596;
  --primary-3: #7fd1c7;
  --primary-4: #7fd1c7;
  --primary-5: #d0f3ef;

  --neutral-1: #2c2c2c;
  --neutral-2: #434343;
  --neutral-3: #94868b;
  --neutral-4: #d9cfd3;
  --neutral-5: #f2ecee;
}

body {
  background-color: var(--neutral-5);
  margin: 0;
}

p {
  line-height: 30px;
  font-size: 18px;
}

.container {
  max-width: 900px;
  margin: 0 auto;
  padding: 0 20px;
}

.label {
  display: block;
  font-weight: 500;
}

.input {
  font-size: 16px;
  margin-top: 1em;
  margin-bottom: 1.5em;
  padding: 0.75em 0.5em;
  min-width: 200px;
  border: none;
  border-left: 7px solid var(--neutral-4);
  transition: border-left-color 160ms;
  background-color: white;
}

input:not(.btn):focus {
  outline: none;
  border-left: 7px solid var(--primary-1);
}

.navbar {
  background-color: white;
  padding: 10px;
  box-shadow: 0px 3px 7px 1px rgba(0, 0, 0, 0.07),
    0px -3px 7px 1px rgba(0, 0, 0, 0.07);
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20px;
}

.nav-brand {
  font-weight: 450;
  text-decoration: none;
  padding-left: 20px;
  margin-top: 15px;
  margin-bottom: 15px;
  color: initial;
}
```

### Archivo `age.js`

```javascript
/**
 * @param {string} age
 */
export function getNextAge(age) {
    return Number.parseInt(age, 10) + 1;
}
```

### Archivo `index.js`

```javascript
import { getNextAge } from "./age.js";

const age = document.querySelector("#your-age");
const nextAge = document.querySelector("#next-age");

age.addEventListener("keyup", () => {
    nextAge.textContent = getNextAge(age.value);
});
```

## Proyecto: Obtener Ancho De Caja

Completa la función `getBoxWidth` de tal manera que devuelva el ancho como número de la cadena que recibe.

Ten en cuenta que la cadena se ve como `"50px"` o `"100px"`, que es un formato común en CSS.

La función debe devolver solamente el número.

### Archivo `index.html`

```html
<nav class="navbar">
    <h1 class="nav-brand">Measure</h1>
</nav>

<main class="container">
    <div id="box1" class="box">Box 1</div>
    <div id="box2" class="box">Box 2</div>
</main>
```

### Archivo `index.css`

```css
:root {
  --white: #fff;
  --black: #000;

  --primary-1: #2b8379;
  --primary-2: #19a596;
  --primary-3: #7fd1c7;
  --primary-4: #7fd1c7;
  --primary-5: #d0f3ef;

  --neutral-4: #d9cfd3;
  --neutral-5: #f2ecee;

  --accent-1: #970e3d;
}

body {
  background-color: var(--neutral-5);
  margin: 0;
}

.container {
  max-width: 900px;
  margin: 0 auto;
  padding: 0 20px;
}

.navbar {
  background-color: white;
  padding: 10px;
  box-shadow: 0px 3px 7px 1px rgba(0, 0, 0, 0.07),
    0px -3px 7px 1px rgba(0, 0, 0, 0.07);
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20px;
}

.nav-brand {
  font-weight: 450;
  text-decoration: none;
  padding-left: 20px;
  margin-top: 15px;
  margin-bottom: 15px;
  color: initial;
}

.box {
  background-color: var(--primary-1);
  border-radius: 4px;
  height: 50px;
  margin-bottom: 20px;
  color: white;
  display: grid;
  place-items: center;
}

#box1 {
  width: 200px;
}

#box2 {
  background-color: var(--accent-1);
  width: 150px;
}
```

### Archivo `measure.js`

```javascript
/**
 * @param {string} value
 */
export function getBoxWidth(value) {
    return Number.parseInt(value, 10);
}
```

### Archivo `index.js`

```javascript
import { getBoxWidth } from "./measure.js";

const box1 = document.querySelector("#box1");
const box2 = document.querySelector("#box2");

const box1Value = getComputedStyle(box1).width;
const box2Value = getComputedStyle(box2).width;

console.log("First box width", getBoxWidth(box1Value));
console.log("Second box width", getBoxWidth(box2Value));
```

### Resultado Esperado

![Salida](image-5.png)

## Resumen

- JavaScript permite trabajar con números positivos, negativos y decimales.
- Puedes usar `_` como separador numérico para mejorar la legibilidad.
- Para convertir un número a cadena puedes usar `value.toString()`.
- `NaN` significa **Not a Number** y suele indicar un error.
- Para convertir una cadena a número puedes usar `Number.parseInt(value, 10)`.
- Siempre es recomendable especificar la base `10` al usar `Number.parseInt()`.
