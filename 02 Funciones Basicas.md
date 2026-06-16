# Funciones Básicas

## Objetivo

En esta unidad aprenderás cómo crear funciones básicas en JavaScript y cómo devolver valores usando `return`.

## Crear Una Función

Empecemos con una función básica:

```javascript
function sum(x, y) {
    return x + y;
}
```

Este fragmento de código define una función llamada `sum`.

Esto significa que ahora puedes llamar a `sum(1, 3)`, lo cual devuelve `4`.

También puedes ejecutarla con diferentes valores, como `sum(2, 5)`, y devolverá el resultado de `2 + 5`, que es `7`.

## Devolver El Resultado

En JavaScript, tienes que devolver un valor desde dentro de las funciones.

Si olvidas escribir `return`, tu función devolverá `undefined`.

La palabra clave `return` también termina la ejecución de la función.

### Ejemplo

```javascript
function sum(x, y) {
    return x + y;
    console.log("Hello World"); // Esto NUNCA se ejecutará
}
```

La palabra clave `return` sale de la función con el resultado, que en este caso es `x + y`.

Por eso, el código escrito después de `return` nunca se ejecutará.

## Ejercicios

### Suma Básica

Completa la función `sum` de tal manera que devuelva la suma de `a` y `b`.

```javascript
/**
 * @param {number} a
 * @param {number} b
 * Suma básica
 */
function sum(a, b) {

}

// Sample usage - do not modify
console.log(sum(1, 3));
console.log(sum(2, 5));
```

### Multiplicación Básica

Completa la función `multiply` de modo que devuelva el producto de `a` y `b`.

```javascript
/**
 * @param {number} a
 * @param {number} b
 * Multiplicación básica
 */
function multiply(a, b) {

}

// Sample usage - do not modify
console.log(multiply(2, 4) + "cuentas");
console.log(multiply(3, 2));
```

## Resumen

- Una función permite reutilizar una acción o cálculo.
- La palabra clave `return` devuelve un valor desde una función.
- Si una función no tiene `return`, devuelve `undefined`.
- El código escrito después de `return` no se ejecuta.
