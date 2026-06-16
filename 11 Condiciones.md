# Condiciones

Las condiciones en JavaScript tienen el siguiente esquema:

```js
if (condition) {
    // do something
}
```

Tomemos un ejemplo:

```js
const grade = 15;

if (grade >= 10) {
    console.log("Passing grade");
}
```

El código anterior mostrará en la consola: `"Passing grade"`.

## `else`

También puedes añadir un bloque `else` para todos los demás casos:

```js
const grade = 3;

if (grade >= 10) {
    console.log("Passing grade");
} else {
    console.log("Failing grade");
}
```

El código anterior mostrará en la consola: `"Failing grade"`.

## `else if`

Varias condiciones pueden ser verificadas secuencialmente usando `else if`. Por ejemplo:

```js
const grade = 10;

if (grade > 10) {
    console.log("Passing grade");
} else if (grade === 10) {
    console.log("Passing on the limit");
} else {
    console.log("Failing grade");
}
```

El código anterior mostrará en la consola: `"Passing on the limit"`.

> MDN: `if...else`

Si nunca has trabajado con condiciones `if`, entonces este curso no es adecuado para ti. En ese caso, por favor dirígete a `learnprogramming.online`, que cubre las condiciones `if` a lo largo de varios capítulos.

## Una nota sobre las ligaduras

Ten en cuenta que el `===` que estás viendo son de hecho 3 signos de igual uno tras otro. El hecho de que aparezcan como un solo carácter es una característica que puedes habilitar en tu editor de código. Se llama ligadura y es compatible con algunas fuentes.

Aquí tienes otros ejemplos de ligaduras que verás:

- `>=` para `>=`
- `<=` para `<=`
- `===` para `===`
- `!==` para `!==`

¿No te gustan las ligaduras? Puedes desactivarlas desde el menú superior derecho.

## Resumen

- Usando una condición `if`, puedes ejecutar un fragmento de código cuando la condición se evalúa como `true`.
- La sintaxis es `if (condition)` y luego las llaves `{}` envuelven las líneas de código que corresponden a esta condición.
- La palabra clave `else` puede usarse para ejecutar otro código basado en todas las demás condiciones no satisfechas por el `if`.

## Ejemplo

```js
/**
 * @param {number} age
 * ¿Puedes votar?
 * Implementa la función canVote de tal manera que devuelva true siempre que
 * la edad sea 18 o superior y false en todos los demás escenarios.
 */
function canVote(age) {
    if (age >= 18) {
        return true;
    } else {
        return false;
    }
}

// Sample usage - do not modify
console.log(canVote(25)); // true
console.log(canVote(18)); // true
console.log(canVote(10)); // false
```

# Avanzado: `if`

**Last updated:** April 2026

A veces es posible omitir el `else`. Veamos un ejemplo:

```js
function canVote(age) {
    if (age >= 18) {
        return true;
    } else {
        return false;
    }
}
```

Dado que esta función realiza dos acciones diferentes basadas en el resultado de la condición `if` y su opuesto (`else`), podemos reescribirla omitiendo la palabra clave `else`:

```js
function canVote(age) {
    if (age >= 18) {
        return true;
    }

    return false;
}
```

Estas dos funciones tendrán exactamente el mismo resultado. Esto se debe a que la palabra clave `return` saldrá de la función con el resultado.

Entonces, cuando la edad sea mayor o igual a 18, la función devolverá `true` y el resto del código no se ejecutará. Sin embargo, cuando la edad sea menor de 18, el código dentro de la condición `if` no se ejecuta. Por lo tanto, la única línea que se ejecuta es la última, que es `return false`.

Aprovecharemos este consejo más adelante en este curso para aprender sobre un patrón común llamado retorno anticipado.

## Nota para versiones anteriores

Una nota rápida para versiones anteriores. Si encuentras `==` (doble igual) en JavaScript, intenta reemplazarlo con `===` (triple igual). El operador de doble igual realiza algunas conversiones que no esperarías. Siempre usa el triple igual en su lugar.

> Buena práctica: siempre usa el triple igual `===` al comparar la igualdad de 2 valores en JavaScript.

Si quieres saber más por qué no se recomienda `==`, entonces revisa esta comparación:

```js
"2" == 2;
```

¿Esto devolvería `true` o `false`?

Devolvería `true` porque JavaScript intentará convertir ambos valores al mismo tipo de dato. Por favor, no consideres esto una "característica". En su lugar, debes evitarlo y usar siempre el triple igual `===`, que solo devuelve `true` si ambos lados son del mismo tipo de dato y el mismo valor.

## Resumen

- Cuando tienes una condición `if/else` que devuelve dos resultados diferentes, es posible omitir la palabra clave `else`.
- Siempre usa el triple igual (`===`) al comparar la igualdad de 2 valores en JavaScript.

# Proyecto completo: Obtener la siguiente edad II

![alt text](image-7.png)

## Obtener la siguiente edad II

Completa la función `getNextAge` de modo que devuelva la edad del próximo año (sumando 1 a la edad actual).

Ten en cuenta que la `age` es proporcionada por el usuario en un cuadro de texto (que puedes probar en la pestaña del Browser). Sin embargo, cuando el cuadro de texto está vacío, la función devuelve `NaN`. Necesitamos arreglar eso y hacer que muestre `0` en lugar de `NaN`.

## `index.html`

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

## `index.css`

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

h1 {
  font-size: 36px;
  font-weight: 600;
}

h2 {
  font-size: 28px;
  font-weight: 500;
}

h3 {
  font-size: 24px;
  font-weight: normal;
}

p {
  line-height: 30px;
  font-size: 18px;
}

a {
  color: var(--primary-2);
  font-weight: bold;
  text-decoration: none;
}

a:hover {
  text-decoration: underline;
}

.rounded {
  border-radius: 30px;
}

.container {
  max-width: 900px;
  margin: 0 auto;
  padding: 0 20px;
}

/* BUTTONS */
.btn {
  border-radius: 3px;
  display: inline-block;
  cursor: pointer;
  font-size: 14px;
  font-weight: 600;
  padding: 13px 40px;
  border: 0;
  transition: background-color 200ms, color 200ms;
}

.btn-default {
  color: var(--white);
  background-color: var(--primary-1);
}

.btn-default:hover,
.btn-outline:hover {
  color: var(--white);
  background-color: var(--primary-2);
  text-decoration: none;
}

.btn-default:active,
.btn-outline:active {
  color: var(--primary-1);
  background-color: var(--primary-4);
}

.btn-default[disabled],
.btn-outline[disabled] {
  color: var(--primary-4);
  background-color: var(--primary-5);
  cursor: default;
}

.btn-accent {
  color: var(--white);
  background-color: var(--accent-1);
}

.btn-accent:hover {
  color: var(--white);
  background-color: var(--accent-2);
  text-decoration: none;
}

.btn-accent:active {
  color: var(--accent-1);
  background-color: var(--accent-4);
}

.btn-accent[disabled] {
  color: var(--accent-4);
  background-color: var(--accent-5);
  cursor: default;
}

.btn-outline {
  color: var(--primary-1);
  background-color: var(--primary-4);
  border: var(--primary-1) 2px solid;
  box-shadow: 1px 1px 7px #c4c4c4;
  padding: 8px 25px;
  border-radius: 10px;
}

/* FORMS */
.form h2 {
  font-size: 24px;
  font-weight: 400;
}

.form h3 {
  font-size: 20px;
  font-weight: 300;
  margin-bottom: 15px;
}

.form-section {
  border-bottom: var(--neutral-4) solid 1px;
  margin-bottom: 20px;
}

.input-required {
  color: var(--primary-2);
  text-decoration: none;
  font-weight: bold;
  padding: 0 1px;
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

::placeholder {
  color: var(--neutral-3);
}

input:not(.btn):focus {
  outline: none;
  border-left: 7px solid var(--primary-1);
}

/* NAVBAR */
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

## `age.js`

```js
/**
 * @param {string} age
 */
export function getNextAge(age) {
    if (age != "") {
        return parseInt(age, 10) + 1;
    } else {
        return 0;
    }
}
```

## `index.js`

```js
import { getNextAge } from "./age.js";

const age = document.querySelector("#your-age");
const nextAge = document.querySelector("#next-age");

age.addEventListener("keyup", () => {
    nextAge.textContent = getNextAge(age.value);
});
```

# Proyecto 2: Elipsis de texto Proyecto III

Completa la función `getDescription` de modo que devuelva los primeros 10 caracteres del parámetro `text` que recibe, seguido de una elipsis. Una elipsis es el carácter punto escrito 3 veces: `...`

Sin embargo, cuando el texto tenga 10 caracteres o menos, la elipsis no debería añadirse porque el texto no se está recortando.

Hay múltiples formas de resolver este desafío. Tómate tu tiempo y comete tantos errores como sea posible ;) Y asegúrate de probarlo en la pestaña del Browser.

![alt text](image-8.png)

## `index.html`

```html
<nav class="navbar">
    <h1 class="nav-brand">Text ellipsis</h1>
</nav>

<main class="container">
    <div>
        <label class="label" for="input">Enter text<span class="input-required">*</span></label>
        <input type="text" class="input" placeholder="Enter your text here" id="input" autocomplete="off">
    </div>

    <p id="output"></p>
</main>
```

## `index.css`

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

h1 {
  font-size: 36px;
  font-weight: 600;
}

h2 {
  font-size: 28px;
  font-weight: 500;
}

h3 {
  font-size: 24px;
  font-weight: normal;
}

p {
  line-height: 30px;
  font-size: 18px;
}

a {
  color: var(--primary-2);
  font-weight: bold;
  text-decoration: none;
}

a:hover {
  text-decoration: underline;
}

.rounded {
  border-radius: 30px;
}

.container {
  max-width: 900px;
  margin: 0 auto;
  padding: 0 20px;
}

/* FORMS */
.form h2 {
  font-size: 24px;
  font-weight: 400;
}

.form h3 {
  font-size: 20px;
  font-weight: 300;
  margin-bottom: 15px;
}

.form-section {
  border-bottom: var(--neutral-4) solid 1px;
  margin-bottom: 20px;
}

.input-required {
  color: var(--primary-2);
  text-decoration: none;
  font-weight: bold;
  padding: 0 1px;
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
  width: 100%;
}

::placeholder {
  color: var(--neutral-3);
}

input:not(.btn):focus {
  outline: none;
  border-left: 7px solid var(--primary-1);
}

/* NAVBAR */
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

## `helpers.js`

```js
/**
 * @param {string} text
 */
export function getDescription(text) {
    console.log(text); // write something in the BROWSER and see it in the console

    if (text.length > 10) {
        return text.substring(0, 10) + "...";
    } else {
        return text;
    }
}
```

## `index.js`

```js
import { getDescription } from "./helpers.js";

const input = document.querySelector("#input");
const output = document.querySelector("#output");

input.addEventListener("input", (event) => {
    output.textContent = getDescription(event.currentTarget.value);
});
```
