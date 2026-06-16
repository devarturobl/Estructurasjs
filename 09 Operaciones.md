# Operaciones

## Objetivo

En esta unidad aprenderás cómo multiplicar, dividir, obtener el resto de una división y usar algunos métodos comunes del objeto `Math`.

## Multiplicación Y División

Los números se pueden multiplicar y dividir en JavaScript.

Para multiplicar se usa el operador `*`.

Para dividir se usa el operador `/`.

### Ejemplo

```javascript
8 * 2; // 16
8 / 2; // 4
```

## Resto De La División

También puedes usar el operador de resto `%`.

Este operador devuelve el resto de dividir un número entre otro.

### Ejemplo

```javascript
8 % 2; // 0
7 % 2; // 1
```

## Cómo Funciona El Resto

En el caso de `8 % 2`, el resultado es `0` porque `8` se puede dividir exactamente entre `2`.

```text
8 = 4 * 2 + 0
```

En el caso de `7 % 2`, el resultado es `1`.

Primero se divide `7` entre `2`:

```text
7 / 2 = 3.5
```

Luego se toma la parte entera, que es `3`.

Después se multiplica ese número por `2`:

```text
3 * 2 = 6
```

Finalmente, el resto es:

```text
7 - 6 = 1
```

También puedes expresarlo así:

```text
7 = 3 * 2 + 1
```

Ese `1` final es el resto de la división.

Más adelante usaremos el operador `%` para comprobar si un número es par o impar.

## Métodos De Números

Aunque existen métodos que puedes llamar directamente en números, no son tan comunes.

Lo que sí se usa con frecuencia es el objeto `Math`, que contiene métodos útiles como:

- `Math.round()`
- `Math.floor()`
- `Math.ceil()`

## `Math.round()`

`Math.round()` redondea un número al entero más cercano.

Si la parte decimal es `0.5` o superior, redondea hacia arriba.

Si la parte decimal es menor que `0.5`, redondea hacia abajo.

### Ejemplo

```javascript
Math.round(2.1); // 2
Math.round(2.6); // 3
Math.round(2.5); // 3
```

## `Math.floor()`

`Math.floor()` siempre redondea hacia abajo al entero inferior.

### Ejemplo

```javascript
Math.floor(2.1); // 2
Math.floor(2.6); // 2
Math.floor(2.5); // 2
```

## `Math.ceil()`

`Math.ceil()` siempre redondea hacia arriba al entero superior.

### Ejemplo

```javascript
Math.ceil(2.1); // 3
Math.ceil(2.6); // 3
Math.ceil(2.5); // 3
```

## Proyecto: Resto De División

En este proyecto escribirás un número y se mostrará el resto de dividirlo entre `2`.

### Resultado Esperado

![Salida](image-6.png)

### Archivo `index.html`

```html
<nav class="navbar">
    <h1 class="nav-brand">Division remainder</h1>
</nav>

<main class="container">
    <div>
        <label class="label" for="your-number">Enter number</label>
        <input type="number" class="input" placeholder="Enter number" id="your-number" autocomplete="off">
    </div>

    <p>Division remainder by 2 is <span id="output"></span>.</p>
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

::placeholder {
  color: var(--neutral-3);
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

### Archivo `numbers.js`

```javascript
/**
 * @param {number} number
 */
export function getDivisionRemainderBy2(number) {
    return number % 2;
}
```

### Archivo `index.js`

```javascript
import { getDivisionRemainderBy2 } from "./numbers.js";

const number = document.querySelector("#your-number");
const output = document.querySelector("#output");

number.addEventListener("keyup", () => {
    output.textContent = getDivisionRemainderBy2(Number.parseInt(number.value, 10));
});
```

## Resumen

- El operador `*` se usa para multiplicar.
- El operador `/` se usa para dividir.
- El operador `%` devuelve el resto de la división entre 2 números.
- `Math.round()` redondea al entero más cercano.
- `Math.floor()` siempre redondea hacia abajo.
- `Math.ceil()` siempre redondea hacia arriba.

## Resumen Del Capítulo

- Convertir de número a cadena: `value.toString()`.
- `NaN` significa **Not a Number**.
- `NaN` suele ser una señal de error.
- Convertir de cadena a número: `Number.parseInt(value, 10)`.
- `Number.parseInt()` es el nombre de la función que estás llamando.
- `10` es la base que debes especificar.
- Asegúrate de especificar siempre la base para evitar sorpresas.
- El operador `%` devuelve el resto de la división entre 2 números.
- `Math.round()` redondea un número al entero más cercano.
- `Math.floor()` siempre redondea hacia abajo.
- `Math.ceil()` siempre redondea hacia arriba.
