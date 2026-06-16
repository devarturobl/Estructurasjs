# Operador Más

## Objetivo

En esta unidad aprenderás cómo funciona el operador más `+` en JavaScript y cómo puede usarse tanto para sumar números como para concatenar cadenas.

## Introducción

Buen trabajo al terminar tu primer desafío del mundo real.

Revisaremos el proyecto de elipsis de texto varias veces en los siguientes capítulos para mejorarlo.

En JavaScript, el operador de suma `+` se comporta de manera diferente según los tipos de valores con los que lo uses.

## Suma De Números

Cuando usas el operador `+` con números, JavaScript realiza una suma.

### Ejemplo

```javascript
1 + 3; // 4
```

## Concatenación De Cadenas

También puedes usar el operador `+` para concatenar 2 cadenas.

Concatenar significa unir o fusionar valores en una sola cadena.

### Ejemplo

```javascript
"Hello" + "World"; // "HelloWorld"
```

Esto devolverá la cadena `"HelloWorld"`.

El operador `+` también es útil cuando quieres concatenar 2 o más cadenas usando variables.

### Ejemplo

```javascript
let prefix = "Mrs.";
let name = "Sam";
let string = prefix + " " + name; // "Mrs. Sam"
```

También es posible hacer lo anterior con interpolación de cadenas, pero eso se cubrirá en la próxima lección.

## Operador `+=`

Supongamos que tienes el siguiente código:

```javascript
let name = "Sam";

name = name + " Blue";

console.log(name); // "Sam Blue"
```

Puedes reescribir `name = name +` de una forma más corta usando el operador `+=`.

### Ejemplo

```javascript
let name = "Sam";

name += " Blue";

console.log(name); // "Sam Blue"
```

El operador `+=` toma el valor actual de una variable y le agrega otro valor.

## Ejercicios

### Concatenación De Cadenas

Completa la función `concatInitials` de tal manera que devuelva `firstNameInitial` seguido de `lastNameInitial`.

```javascript
/**
 * @param {string} firstNameInitial
 * @param {string} lastNameInitial
 * Concatenación de cadenas
 */
function concatInitials(firstNameInitial, lastNameInitial) {

}

// Sample usage - do not modify
console.log(concatInitials("J", "D")); // "JD"
console.log(concatInitials("S", "B")); // "SB"
```

### Elipsis De Texto: Proyecto II

Completa la función `getDescription` de tal manera que devuelva los primeros 10 caracteres del parámetro `text`, seguidos de una elipsis.

Una elipsis es el carácter punto escrito 3 veces: `...`.

> Para este desafío, `...` siempre debe estar presente, incluso si el texto tiene menos de 10 caracteres.

```javascript
/**
 * @param {string} text
 * Elipsis de texto Proyecto II
 */
export function getDescription(text) {
    console.log(text); // Write something in the BROWSER and see it in the console
}
```

## Resultado Esperado

![Ejemplo](image-1.png)

## Resumen

- El operador `+` se usa para sumar 2 números.
- El operador `+` se usa para concatenar 2 cadenas.
- Concatenar significa unir valores en una sola cadena.
- El operador `+=` permite agregar un valor al contenido actual de una variable.
