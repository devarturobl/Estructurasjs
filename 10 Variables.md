# Variables

## Objetivo

En esta unidad aprenderás cómo declarar variables en JavaScript usando `let` y `const`, cuándo usar cada una y por qué se recomienda evitar `var`.

## Características Y Preguntas Frecuentes

Ahora que has completado los primeros capítulos del curso, se recomienda leer la página de **Características y Preguntas Frecuentes** desde el menú superior derecho.

Esa sección te ayudará a conocer las funciones disponibles en la aplicación y la razón detrás de algunas de ellas.

También explica la importancia del **sueño** al aprender algo nuevo.

Además, si deseas saltar a un capítulo determinado, puedes hacerlo desde el **Centro de Ayuda**, ubicado en la esquina inferior derecha.

Sin embargo, no se recomienda saltar capítulos, ya que el curso sigue una estructura cuidadosamente planificada y muchos temas se basan en conceptos anteriores.

## Formas De Declarar Variables

Hay 2 maneras principales de definir una variable en JavaScript moderno:

- `let`
- `const`

Veamos la diferencia entre ambas.

## `let`

La primera vez que defines una variable con `let`, debes escribir la palabra clave antes del nombre de la variable.

### Ejemplo

```javascript
let name = "Sam";

console.log(name);
```

Este código define una variable llamada `name` con el valor `"Sam"`.

La próxima vez que quieras usar esa variable, la referencias por su nombre.

Solo usas la palabra clave `let` cuando declaras la variable por primera vez.

## Reasignar Variables Con `let`

Las variables definidas con `let` pueden ser reasignadas más tarde.

### Ejemplo

```javascript
let language = "C++";

language = "JavaScript";
```

También puedes usar `let` con números.

```javascript
let sum = 0;

sum += 1;
```

Esto es especialmente útil cuando quieres crear una variable que necesita incrementarse o disminuirse, como un contador.

## `const`

Las variables definidas con `const` no pueden ser reasignadas.

Esto significa que solo puedes usar el signo `=` una vez al definir la variable.

### Ejemplo

```javascript
const language = "C++";

console.log(language); // "C++"

language = "Python"; // Error: esto romperá tu script
```

## Nota Sobre `const`

Una nota importante es que `const` no crea un valor constante o inmutable.

Esto se explicará con más detalle cuando aprendas sobre arrays y objetos.

Por ahora, lo que necesitas saber es lo siguiente:

- Solo puedes asignar una variable `const` una vez.
- No puedes reasignar esa variable.
- Más adelante verás que aún puedes cambiar elementos dentro de un array u objeto definido con `const`.

## `let` Vs `const`

La regla general es sencilla:

- Usa `const` por defecto.
- Cambia a `let` cuando necesites reasignar la variable más adelante.

Con el tiempo se vuelve más fácil decidir cuál usar.

Por ejemplo, si defines una variable `count` que esperas incrementar, probablemente necesitarás usar `let`.

El beneficio de usar `const` es que te da más seguridad sobre el tipo de valor que contiene una variable.

Por ejemplo, si una variable se define como un array usando `const`, seguirá siendo un array, aunque más adelante aprenderás que sus elementos internos pueden cambiar.

## ¿Puedo Usar `var`?

Cuando busques documentación en Internet o respuestas en StackOverflow, verás muchos fragmentos de código usando `var` en lugar de `let` o `const`.

Aunque `var` todavía funciona, su uso está desaconsejado porque puede ser confuso en muchos escenarios.

Puedes reemplazar `var` con `let`, o con `const` si la variable no será reasignada.

> Evita usar `var` al definir variables. Usa `let` o `const` en su lugar.

Una explicación más detallada sobre por qué se debe evitar `var` aparecerá hacia el final del curso.

## Ejercicios

### Definir Una Variable

Define una variable llamada `count` con un valor original de `0` y luego increméntala en la siguiente línea.

```javascript
// Define a variable "count" with value 0

// Then increment it
```

### Límite De Edad

Define una variable `ageLimit` que no pueda reasignarse y asígnale un valor de `18`.

```javascript
const ageLimit = 18;
```

## Notas Adicionales

Definir variables te permitirá trabajar en desafíos más interesantes, especialmente después de aprender sobre arrays.

Las variables definidas con `let` y `const` tienen **ámbito de bloque**.

Esto se explicará la primera vez que encuentres un bloque dentro de una función.

Si vienes de `learnprogramming.online`, puede que hayas notado que no se mencionaba `const` en ese curso.

Eso fue a propósito para facilitar el aprendizaje inicial. Ahora que conoces `const`, intenta usarlo cuando sea posible.

## Resumen

- Cuando usas una variable por primera vez en JavaScript, necesitas declararla con `let` o `const`.
- Usa `let` para variables que necesitarás reasignar más adelante.
- Usa `const` para variables que no necesitarás reasignar.
- Las variables declaradas con `const` no pueden ser reasignadas.
- `const` no significa que el valor sea completamente inmutable.
- Si ves `var`, pertenece a una forma antigua de escribir JavaScript.
- Puedes convertir `var` a `let`, o a `const` si la variable no se reasigna.
