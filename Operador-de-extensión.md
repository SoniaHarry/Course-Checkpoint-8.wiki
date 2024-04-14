<p align="center">
  <img src="https://github.com/SoniaHarry/Course-Checkpoint-8/blob/ec777007c73b7acfb1f67472ad00180a928d684e/img/spread.png">
</p>

# ¿Qué hace el operador de extensión en JS?

El operador de extensión **(…)** nos permite trabajar con datos en Javascript de una manera concisa y flexible, simplificando operaciones complejas. 

Permite concatenar arrays de forma concisa y limpia, clonar arrays y objetos, fusionar objetos, crear argumentos de función de forma dinámica, clonar objetos y arrays anidados complejos, etc...

A continuación se muestran varios ejemplos que muestran de lo que es capaz el operador de extensión.

<ins>_Ejemplo concatenar arrays usando el operador de extensión:_<ins>

```
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
const arr3 = [...arr1, ...arr2]; // Aquí se utiliza el operador de extensión
console.log(arr3); // Devuelve: [1, 2, 3, 4, 5, 6]
```

<ins>_Ejemplo extendiendo cadenas:_<ins>

```
const str = "Hello";
// Spread characters of a string into an array
const charArray = [...str];
console.log(charArray); // Output: ['H', 'e', 'l', 'l', 'o']
```

<ins>_Ejemplo fusionar objetos:_<ins>

```
const obj1 = { a: 1, b: 2 };
const obj2 = { b: 3, c: 4 };
const mergedObj = { ...obj1, ...obj2 };
console.log(mergedObj); // Devuelve: { a: 1, b: 3, c: 4 }

<ins>_Ejemplo de clonar objetos:_<ins>

```
// Clone an object using spread operator
const clonedObj = { ...obj1 };
console.log(clonedObj); // Output: { a: 1, b: 2 }
```

Ejemplo extender Argumentos de Función :

para pasar valores de manera dinámica a una función o constructor.

//Pass array elements as arguments to a function using the spread operator
const numbers = [1, 2, 3];

const sum = (a, b, c) => a + b + c;

console.log(sum(...numbers)); // Output: 6

Ejemplo combinación del operador Spread con el parámetro rest

El operador spread puede utilizarse junto con otras funciones modernas de JavaScript, como la desestructuración de arrays y objetos, para habilitar potentes técnicas de programación funcional. Te permite extraer y manipular elementos de arrays o propiedades de objetos con una sintaxis concisa y expresiva.

const numbers = [1, 2, 3, 4, 5];
const [first, second, ...rest] = numbers;

console.log(first); // Output: 1
console.log(second); // Output: 2
console.log(rest); // Output: [3, 4, 5]

OJO!! Copias superficiales

Ejemplo:
const originalArray = [[1, 2, 3, 4], 12];
const copiedArray = [...originalArray];

copiedArray[0].push(99);

console.log(originalArray); // Output: [[1, 2, 3, 4, 99], 12]
console.log(copiedArray); // Output: [[1, 2, 3, 4, 99], 12]

En este código, originalArray es una array con cuatro elementos. Utilizando el operador spread, creamos un nuevo array copiedArray y propagamos en él los elementos de originalArray. A continuación, modificamos el primer elemento de copiedArray añadiendo 99 con el método push.

Cuando obtengas la salida de copiedArray, la salida mostrará que se ha añadido 99 al array del primer elemento, pero hay un problema con la copia superficial que hace el operador spread. El cambio en copiedArray afecta a originalArray.

Esto se debe a que el operador spread no crea copias completamente nuevas de los elementos o propiedades, sino que comparte referencias a los elementos o propiedades originales. Esto puede tener implicaciones de rendimiento cuando se trabaja con arrays u objetos grandes.
