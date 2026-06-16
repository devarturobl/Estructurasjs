# Cadenas

## Objetivo

En esta unidad aprenderás cómo crear cadenas en JavaScript, cómo obtener su longitud y cómo usar algunos métodos básicos.

## Crear Cadenas

Puedes crear una cadena en JavaScript utilizando comillas dobles `"` o comillas simples `'`.

### Ejemplo

```javascript
"This is a string";
'This is another string!';
```

No hay diferencia entre usar comillas dobles o comillas simples. Ambas formas crean cadenas de texto.

Ninguna de estas cadenas soporta interpolación. Esto significa que no reemplazan automáticamente una variable con su valor dentro de la cadena.

La interpolación de cadenas se tratará en una lección futura.

## Propiedad `.length`

La propiedad `.length` se utiliza para devolver la longitud de una cadena.

### Ejemplo

Así puedes obtener la longitud de `"Nice!"`:

```javascript
"Nice!".length; // 5
```

Si tienes una variable llamada `text`, así puedes obtener su longitud:

```javascript
let text = "Hello World";

text.length; // 11
```

## Métodos Básicos De Cadena

Los métodos permiten realizar acciones sobre una cadena.

## Método `.toLowerCase()`

Este método devuelve una nueva cadena con todos sus caracteres en minúsculas.

### Ejemplo

```javascript
"BLUE".toLowerCase(); // "blue"
```

Ten en cuenta que `.length` no debe tener paréntesis `()` porque es una propiedad.

En cambio, `.toLowerCase()` sí lleva paréntesis porque es un método, es decir, una acción que estás realizando.

## Método `.toUpperCase()`

Este método devuelve una nueva cadena con todos sus caracteres en mayúsculas.

### Ejemplo

```javascript
"red".toUpperCase(); // "RED"
```

## Visualizar Una Variable O Expresión

Al resolver desafíos, puedes usar `console.log()` para visualizar una variable o expresión.

El resultado aparecerá en la pestaña de consola.

### Ejemplo

```javascript
function sum(a, b) {
    console.log(a);
    console.log(a + b);
    return a + b;
}

// Sample usage
sum(1, 3);
```

Con el código anterior, verás `1` y luego `4` registrados en la consola debido a `console.log(a)` y `console.log(a + b)`.

Ten en cuenta que `console.log()` no reemplaza a `return`.

Todavía tienes que devolver un valor después de usar `console.log()`.

## Ejercicios

### Longitud De Cadena

Completa la función `getCharCount` de modo que devuelva el número de caracteres en el parámetro `str`.

```javascript
/**
 * @param {string} str
 * Longitud de cadena
 */
function getCharCount(str) {
    return str.length;
}

// Sample usage - do not modify
console.log(getCharCount("Sam")); // 3
console.log(getCharCount("Alex 123")); // 8
console.log(getCharCount("Charley is here")); // 15
```

### Grita Mi Nombre

Completa la función `shoutMyName` de modo que devuelva el parámetro `name` en mayúsculas.

```javascript
/**
 * @param {string} name
 * Grita mi nombre
 */
function shoutMyName(name) {
    return name.toUpperCase();
}

// Sample usage - do not modify
console.log(shoutMyName("Sajas jasoj oas do asdm")); // "SAM"
console.log(shoutMyName("Charley")); // "CHARLEY"
console.log(shoutMyName("alex")); // "ALEX"
```

### Cadena En Minúsculas

Completa la función `lowerName` de tal manera que devuelva el parámetro `name` en minúsculas.

```javascript
/**
 * @param {string} name
 * Cadena en minúsculas
 */
function lowerName(name) {
    return name.toLowerCase();
}

// Sample usage - do not modify
console.log(lowerName("Sam")); // "sam"
console.log(lowerName("ALEX")); // "alex"
```

## Resumen

- Puedes crear cadenas con comillas dobles `"` o comillas simples `'`.
- `.length` es una propiedad que devuelve la longitud de una cadena.
- `.toUpperCase()` convierte una cadena a mayúsculas.
- `.toLowerCase()` convierte una cadena a minúsculas.
- Los paréntesis `()` son obligatorios en las llamadas a métodos.
- `.length` es una propiedad precalculada, por lo que no necesita paréntesis.
- `console.log()` se usa para depuración y no reemplaza a `return`.
