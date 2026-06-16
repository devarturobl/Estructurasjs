# Acceso a Caracteres
## Objetivo

En esta unidad aprenderás cómo acceder a caracteres específicos dentro de una cadena de texto en JavaScript.

## Acceso Con Corchetes

Puedes acceder a un carácter específico en una cadena utilizando la sintaxis de corchetes `[]`.

Debes proporcionar el índice del carácter al que deseas acceder. Los índices comienzan desde `0`.

### Ejemplo

Tomemos un ejemplo donde la variable `language` tiene el valor `"JavaScript"`. Así puedes acceder al primer, segundo y tercer carácter:

```javascript
let language = "JavaScript";

language[0]; // "J" (primer carácter)
language[1]; // "a" (segundo carácter)
language[2]; // "v" (tercer carácter)
```

Si quieres depurar tu código y ver el resultado de `language[1]` en la consola, debes imprimirlo de la siguiente manera:

```javascript
console.log(language[1]); // "a"
```

## Combinación Con `.length`

También puedes combinar el acceso a caracteres con la propiedad `.length`.

Usando la misma variable `language`, así puedes obtener el penúltimo carácter:

```javascript
let language = "JavaScript";

language[language.length - 2]; // "p" porque es el penúltimo carácter de "JavaScript"
```

Ten en cuenta que `language[language.length]` será `undefined` porque el acceso a caracteres comienza en `0`.

Por ejemplo, si una cadena tiene `9` caracteres, el último carácter estará en la posición `8`.

## Método `.at(index)`

Desde 2022, JavaScript cuenta con el método `.at()`, que permite leer el carácter ubicado en un índice determinado. Este índice también puede ser negativo.

### Ejemplos

```javascript
let language = "JavaScript";

language.at(0);  // "J"
language.at(1);  // "a"
language.at(-1); // "t"
language.at(-2); // "p"
```

El uso principal del método `.at()` es trabajar con índices negativos. Esto puede ser más sencillo que depender de la propiedad `.length`.

Cuando se especifica un índice negativo, se empieza a contar desde el final:

- `-1` representa el último carácter.
- `-2` representa el carácter anterior al último.
- Y así sucesivamente.

Puedes seguir usando la sintaxis de corchetes para los demás casos, pero debes recordar que `language[-1]` devuelve `undefined`.

Por lo tanto, cuando necesites usar índices negativos, utiliza el método `.at()`.

## JSDoc

En muchos desafíos encontrarás comentarios como este:

```javascript
/**
 * @param {string} name
 */
```

Estos comentarios se utilizan para mejorar tu experiencia de codificación. Le permiten al editor de código saber qué métodos sugerirte mientras escribes.

Puedes ignorar estos comentarios. No tendrás que cambiarlos ni agregarlos, y no afectan las pruebas.

## ¿Qué Es El "Sample Usage"?

También encontrarás código de uso de ejemplo al final de cada desafío.

Por ejemplo, para la función `getCharCount`, podrías ver lo siguiente:

```javascript
// Uso de ejemplo - no modificar
console.log(getCharCount("Sam")); // 3
console.log(getCharCount("Alex 123")); // 8
console.log(getCharCount("Charley is here")); // 15
```

El objetivo del uso de ejemplo es mostrarte las distintas formas en que se espera llamar a la función. A veces, también se muestra la salida esperada en un comentario.

Ten en cuenta que, en las pruebas, tu función puede ser llamada con más ejemplos que no son visibles en el código de ejemplo.

Esto sirve para comprobar que tu respuesta funciona en varios escenarios, no solo en uno o dos casos específicos.

## Resumen

- Los corchetes `[index]` se usan para acceder a un índice específico de una cadena.
- El índice comienza en `0`, por lo que el primer carácter está en el índice `0`.
- Puedes combinar el acceso por índice con `.length` para obtener caracteres en distintas posiciones.
- El método `.at()` permite leer un carácter en un índice determinado.
- El método `.at()` también permite usar índices negativos.

/**
 * @param {string} name
 * Obtener primer carácter 
 * Complete la función getFirstCharacter de modo que devuelva el primer carácter del parámetro name que recibe.
 */

function getFirstCharacter(name) {

}

// Sample usage - do not modify
console.log(getFirstCharacter("Amsterdam")); // "A"
console.log(getFirstCharacter("Japan")); // "J"

/**
 * @param {string} name
 * Obtener el último carácter
 * Completa la función getLastCharacter de tal manera que devuelva el último carácter del parámetro name que recibe.
 */
 
function getLastCharacter(name) {
 
}

// Sample usage - do not modify
console.log(getLastCharacter("Sam")); // "m"
console.log(getLastCharacter("Alex")); // "x"
console.log(getLastCharacter("Charley")); // "y"