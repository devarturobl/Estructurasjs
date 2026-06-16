# Template Strings

## Objetivo

En esta unidad aprenderás qué son las cadenas de plantilla, cómo escribir cadenas multilínea y cómo usar interpolación en JavaScript.

## ¿Qué Es Una Cadena De Plantilla?

Ya sabes que puedes crear cadenas con comillas dobles `"` o comillas simples `'`.

Sin embargo, esas cadenas no admiten interpolación.

Las cadenas de plantilla, también conocidas como **template strings**, sí admiten interpolación y otras características útiles.

## Tu Primera Cadena De Plantilla

Una cadena de plantilla se escribe usando tildes graves.

### Ejemplo

```javascript
`This is a template string`;
```

La diferencia principal es que las cadenas de plantilla comienzan y terminan con el carácter de tilde grave: `` ` ``.

En muchos teclados, la tilde grave se encuentra encima de la tecla `Tab`.

## Cadenas Multilínea

A diferencia de las cadenas con comillas simples o dobles, las cadenas de plantilla pueden ocupar varias líneas.

### Ejemplo

```javascript
let text = `This is a multiline
string that
just works!`;
```

Esto no sería posible de la misma forma usando una cadena normal con comillas simples o dobles.

## Interpolación

Las cadenas de plantilla admiten interpolación.

Esto significa que puedes escribir una variable dentro de la cadena y obtener su valor.

La sintaxis consiste en envolver el nombre de la variable con un signo de dólar y llaves: `${variableName}`.

### Ejemplo

```javascript
let language = "JavaScript";

`I am learning ${language}`; // "I am learning JavaScript"
```

Recuerda que la interpolación de cadenas solo funciona con tildes graves.

Si alguna vez lo intentas y no funciona, verifica que estés usando tildes graves en lugar de comillas simples o dobles.

## Ejemplos Adicionales

### Interpolación Con Expresiones

```javascript
const name = "Sam";

console.log(`Welcome ${name}.
You have ${2 * 5} new notifications!`);
```

### Cadena Multilínea

```javascript
const text = `Using the backtick character,
you can define a string that
spans multiple lines.`;
```

## Ejercicios

### Interpolación De Cadenas

Completa la función `sayHello` de modo que interpole la variable `name` en una cadena de texto con el formato `"Hello name"`.

```javascript
/**
 * @param {string} name
 * Interpolación de cadenas
 */
function sayHello(name) {
    return `Hello ${name}`;
}

// Sample usage - do not modify
console.log(sayHello("Alex")); // "Hello Alex"
console.log(sayHello("Sam")); // "Hello Sam"
```

### Interpolación De Cadenas Avanzada

Completa la función `getFullName` de modo que devuelva el nombre completo de la persona utilizando interpolación.

```javascript
/**
 * @param {string} firstName
 * @param {string} lastName
 * Interpolación de cadenas avanzado
 */
function getFullName(firstName, lastName) {
    return `${firstName} ${lastName}`;
}

// Sample usage - do not modify
console.log(getFullName("Sam", "Doe")); // "Sam Doe"
console.log(getFullName("Alex", "Blue")); // "Alex Blue"
```

### Cadena Multilínea

Completa la función `getMultilineString` de modo que devuelva la siguiente cadena multilínea:

```text
I am learning JavaScript
and I found it to be
quite fun!
```

Es una buena idea copiar y pegar la cadena en lugar de reescribirla para evitar pequeños errores tipográficos.

```javascript
function getMultilineString() {
    return `I am learning JavaScript
and I found it to be
quite fun!`;
}

// Sample usage - do not modify
console.log(getMultilineString());
```

### Capitalizar Palabra

Completa la función `capitalize` de modo que capitalice el parámetro `word` que recibe.

No hay un método `capitalize` en JavaScript, así que tienes que escribirlo tú mismo.

```javascript
/**
 * @param {string} word
 * Capitalizar palabra
 */
function capitalize(word) {
    return word.at(0).toUpperCase() + word.slice(1).toLowerCase();
}

// Sample usage - do not modify
console.log(capitalize("sam")); // "Sam"
console.log(capitalize("ALEX")); // "Alex"
console.log(capitalize("chARLie")); // "Charlie"
```

## Proyecto: Tabla Nutricional I

Es muy común en JavaScript devolver una cadena que represente código HTML.

De hecho, haremos esto con bastante frecuencia en los capítulos del DOM.

La interpolación de cadenas resulta útil aquí porque soporta cadenas de varias líneas e interpolación.

## Instrucciones Del Proyecto

Completa la función `renderTableRow` de tal manera que devuelva el siguiente HTML:

```html
<tr>
    <td>label here</td>
    <td>value here</td>
</tr>
```

Los textos `label here` y `value here` deben reemplazarse con los parámetros `label` y `value`, respectivamente.

Asegúrate de revisar el código en `index.js` para ver cómo se está utilizando esta función.

Es posible que el código del DOM todavía no sea comprensible en este punto, porque se explicará más adelante.

No olvides ver el resultado final en la pestaña **BROWSER**.

### Archivo `index.html`

```html
<nav class="navbar">
    <h1 class="nav-brand">Nutrition table</h1>
</nav>

<main class="container">
    <table class="table" id="nutrition-table">
        <thead>
            <tr>
                <th>Nutrition</th>
                <th>Value</th>
            </tr>
        </thead>
        <tbody></tbody>
    </table>
</main>
```

### Archivo `index.css`

```css
:root {
  --white: #fff;
  --black: #000;

  /* Primary colors*/
  --primary-1: #2b8379;
  --primary-2: #19a596;
  --primary-3: #7fd1c7;
  --primary-4: #7fd1c7;
  --primary-5: #d0f3ef;

  /* Neutral colors */
  --neutral-1: #2c2c2c;
  --neutral-2: #434343;
  --neutral-3: #94868b;
  --neutral-4: #d9cfd3;
  --neutral-5: #f2ecee;

  /* Accent-blue colors */
  --accent-1: #970e3d;
  --accent-2: #c43464;
  --accent-3: #de7699;
  --accent-4: #e6c3ce;
  --accent-5: #fff2f7;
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

.table {
  width: 100%;
  border-collapse: collapse;
}

.table thead {
  background-color: var(--primary-1);
  color: white;
  border: 1px solid white;
}

.table th {
  padding: 15px;
}

.table td {
  padding: 10px;
}

.table tbody {
  font-size: 18px;
  border: 1px solid white;
}

.table tbody tr:nth-child(2n) {
  background-color: white;
}

.table tbody tr:nth-child(2n + 1) {
  background-color: var(--neutral-5);
}
```

### Archivo `nutrition.js`

```javascript
/**
 * @param {string} label
 * @param {string} value
 */
export function renderTableRow(label, value) {
    return `<tr>
    <td>${label}</td>
    <td>${value}</td>
</tr>`;
}
```

### Archivo `index.js`

```javascript
import { renderTableRow } from "./nutrition.js";

let htmlForCarbs = renderTableRow("Carbs", "17g");
let htmlForProtein = renderTableRow("Protein", "19g");
let htmlForFat = renderTableRow("Fat", "5g");

const tbody = document.querySelector("#nutrition-table tbody");

tbody.insertAdjacentHTML("beforeend", htmlForCarbs);
tbody.insertAdjacentHTML("beforeend", htmlForProtein);
tbody.insertAdjacentHTML("beforeend", htmlForFat);
```

### Resultado Esperado

![Salida](image-2.png)



## Proyecto 02: Variaciones De Nombre

En este proyecto crearás una tabla que muestra diferentes variaciones del nombre escrito por el usuario.

![alt text](image-3.png)

### Archivo `index.html`

```html
<nav class="navbar">
    <h1 class="nav-brand">Name variations</h1>
</nav>

<main class="container">
    <div>
        <label class="label" for="your-name">Enter your name</label>
        <input type="text" class="input" placeholder="Your name" id="your-name" autocomplete="off">
    </div>

    <table class="table" border="1">
        <thead>
            <tr>
                <th width="200px">Variation</th>
                <th>Result</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>Number of characters</td>
                <td id="answer1"></td>
            </tr>
            <tr>
                <td>First character</td>
                <td id="answer2"></td>
            </tr>
            <tr>
                <td>Last character</td>
                <td id="answer3"></td>
            </tr>
            <tr>
                <td>Lower case</td>
                <td id="answer4"></td>
            </tr>
            <tr>
                <td>Upper case</td>
                <td id="answer5"></td>
            </tr>
            <tr>
                <td>Capitalize</td>
                <td id="answer6"></td>
            </tr>
        </tbody>
    </table>
</main>
```

### Archivo `index.css`

```css
:root {
  --white: #fff;
  --black: #000;

  /* Primary colors*/
  --primary-1: #2b8379;
  --primary-2: #19a596;
  --primary-3: #7fd1c7;
  --primary-4: #7fd1c7;
  --primary-5: #d0f3ef;

  /* Neutral colors */
  --neutral-1: #2c2c2c;
  --neutral-2: #434343;
  --neutral-3: #94868b;
  --neutral-4: #d9cfd3;
  --neutral-5: #f2ecee;

  /* Accent-blue colors */
  --accent-1: #970e3d;
  --accent-2: #c43464;
  --accent-3: #de7699;
  --accent-4: #e6c3ce;
  --accent-5: #fff2f7;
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

.table {
  width: 100%;
  border-collapse: collapse;
}

.table thead {
  background-color: var(--primary-1);
  color: white;
  border: 1px solid white;
}

.table th {
  padding: 15px;
}

.table td {
  padding: 10px;
}

.table tbody {
  font-size: 18px;
  border: 1px solid white;
}

.table tbody tr:nth-child(2n) {
  background-color: white;
}

.table tbody tr:nth-child(2n + 1) {
  background-color: var(--neutral-5);
}
```

### Archivo `variations.js`

```javascript
/** @param {string} name */
export function getNumberOfChars(name) {
    return name.length;
}

/** @param {string} name */
export function getFirstChar(name) {
    return name.at(0);
}

/** @param {string} name */
export function getLastChar(name) {
    return name.at(-1);
}

/** @param {string} name */
export function getLower(name) {
    return name.toLowerCase();
}

/** @param {string} name */
export function getUpper(name) {
    return name.toUpperCase();
}

/** @param {string} name */
export function getCapitalized(name) {
    return name.at(0).toUpperCase() + name.slice(1).toLowerCase();
}
```

### Archivo `index.js`

```javascript
import {
    getNumberOfChars,
    getFirstChar,
    getLastChar,
    getLower,
    getUpper,
    getCapitalized
} from "./variations.js";

const answer1 = document.querySelector("#answer1");
const answer2 = document.querySelector("#answer2");
const answer3 = document.querySelector("#answer3");
const answer4 = document.querySelector("#answer4");
const answer5 = document.querySelector("#answer5");
const answer6 = document.querySelector("#answer6");

const name = document.querySelector("#your-name");

name.addEventListener("keyup", () => {
    const value = name.value;

    answer1.textContent = getNumberOfChars(value);
    answer2.textContent = getFirstChar(value);
    answer3.textContent = getLastChar(value);
    answer4.textContent = getLower(value);
    answer5.textContent = getUpper(value);

    if (value) {
        answer6.textContent = getCapitalized(value);
    } else {
        answer6.textContent = "";
    }
});
```

## Resumen

- Una cadena de plantilla se crea con el carácter de tilde grave: `` ` ``.
- Las cadenas de plantilla pueden ocupar varias líneas.
- Las cadenas de plantilla admiten interpolación con la sintaxis `${variableName}`.
- También puedes interpolar expresiones, como `${2 * 5}`.
- Las cadenas de plantilla son útiles para crear cadenas largas o fragmentos de HTML.
- Puedes combinar métodos de cadenas como `.at()`, `.slice()`, `.toUpperCase()` y `.toLowerCase()` para transformar texto.
