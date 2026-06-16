# Substrings

## Objetivo

En esta unidad aprenderás qué es una subcadena y cómo obtener una parte específica de una cadena de texto usando el método `.substring()`.

## ¿Qué Es Una Subcadena?

Una subcadena es una parte o una porción de una cadena de texto.

Por ejemplo, `"rain"` es una subcadena de `"brain"` porque puedes obtener `"rain"` tomando los últimos 4 caracteres.

Cuando trabajas con cadenas de texto, a menudo necesitas obtener algunos caracteres de una cadena en lugar de todos ellos.

Para eso usamos el método `.substring()`.

## Firma De `.substring()`

Una firma de función explica los parámetros que necesitas pasar a un método.

La firma de `.substring()` es la siguiente:

```javascript
someString.substring(indexStart, indexEnd);
```

Esto significa que, cuando llamas a `.substring()`, puedes pasarle 2 parámetros:

- `indexStart`: la posición del primer carácter que quieres incluir.
- `indexEnd`: la posición del primer carácter que quieres ignorar.

Esto significa que un `indexEnd` de `5` solo incluirá hasta el carácter en la posición `4`.

La combinación de estos dos valores te dará una subcadena.

## Ejemplo De `.substring()`

Tomemos una variable llamada `language` con el valor `"JavaScript"`.

Si usamos un `indexStart` de `1` y un `indexEnd` de `4`, obtendremos una cadena compuesta por los caracteres desde la posición `1` hasta la posición `3`.

La posición `4` es el primer carácter que se ignora.

El resultado será `"ava"`.

```javascript
let language = "JavaScript";

language.substring(1, 4); // "ava"
```

## Parámetros Opcionales

El parámetro `indexEnd` es opcional.

Esto significa que puedes pasar solamente `indexStart`, y JavaScript asumirá que `indexEnd` es igual a la longitud de la cadena.

### Ejemplo

```javascript
let language = "JavaScript";

language.substring(4); // "Script"
```

En este caso, JavaScript asume que `indexEnd` es la longitud de la cadena, que en este ejemplo es `10`.

## Nota Para Versiones Anteriores

Si ya conoces un poco de JavaScript, es posible que hayas usado otro método que produce un resultado similar.

No se recomienda usar ese método porque está obsoleto.

> No utilices el método `.substr()`, ya que está obsoleto y funciona de manera diferente.

Utiliza siempre el método `.substring()`.

## Ejercicio

### Saltar El Primer Carácter

Completa la función `skipFirstCharacter` para que devuelva todos los caracteres excepto el primero del parámetro `text`.

```javascript
/**
 * @param {string} text
 * Saltar el primer carácter
 */
function skipFirstCharacter(text) {

}

// Sample usage - do not modify
console.log(skipFirstCharacter("Bustamante")); // "ustamante"
console.log(skipFirstCharacter("Hello")); // "ello"
```

## Proyecto: Elipsis De Texto

Este es el primer desafío donde puedes usar la pestaña **BROWSER**.

Se te proporciona el código dentro de los archivos `index.html`, `index.css` y `index.js`.

Puedes probar tu código haciendo clic en la pestaña **BROWSER** e interactuando con el desafío. Por ejemplo, en este desafío puedes escribir texto dentro del cuadro de texto proporcionado.

El código proporcionado en `index.js` puede ser nuevo para ti, ya que manipula el DOM. Esto se explicará en capítulos posteriores del curso.

También notarás que la función proporcionada está precedida por la palabra clave `export`.

Asegúrate de mantener esta palabra clave, ya que permite importar tu código en el archivo `index.js`.

## Instrucciones Del Proyecto

Completa la función `getDescription` de tal manera que devuelva los primeros 10 caracteres del parámetro `text`.

## Archivo `index.html`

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

## Archivo `index.css`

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

## Archivo `helpers.js`

```javascript
/**
 * @param {string} text
 */
export function getDescription(text) {
    console.log(text.substring(0, 10)); // Write something in the BROWSER and see it in the console
    return text.substring(0, 10);
}
```

## Archivo `index.js`

```javascript
import { getDescription } from "./helpers.js";

const input = document.querySelector("#input");
const output = document.querySelector("#output");

input.addEventListener("input", (event) => {
    output.textContent = getDescription(event.currentTarget.value);
});
```

## Resultado Esperado

![Salida](image.png)

## Resumen

- Una subcadena es una parte o una porción de una cadena de texto.
- `string.substring(indexStart, indexEnd)` se usa para devolver una porción de la cadena.
- `indexStart` es la posición del primer carácter que quieres incluir.
- `indexEnd` es la posición del primer carácter que quieres ignorar.
- El argumento `indexEnd` es opcional.
- Se recomienda usar `.substring()` en lugar de `.substr()`.
