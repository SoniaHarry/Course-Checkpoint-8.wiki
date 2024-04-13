# Bienvenido al Course-Checkpoint-8 wiki!

## Qué tipo de bucles hay en JS?

JavaScript soporta varios tipos de bucles, a continuación se muestra cada tipo:

* ### **FOR**

<ins>_Sintaxis:_</ins>

```
for (expresion1; expresion2; expresion3) {
  // bloque de código a ejecutar
}
```

$\color{blue}expresion1$ -> Se ejecuta (una vez) antes de la ejecución del bloque de código.

$\color{blue}expresion2$ -> Define la condición para ejecutar el bloque de código.

$\color{blue}expresion3$ -> Se ejecuta (cada vez) después de que se haya ejecutado el bloque de código.

<ins>_Ejemplo:_</ins>

```
for (let i = 0; i < 5; i++) {
  text += "The number is " + i + "<br>";
}
```

<ins>_Analicemos este caso:_</ins>

$\color{blue}expresion1$ -> let i = 0
Se usa para inicializar la variable inicial

> **_NOTA:_** Se pueden inicializar en la expresion1 varios valores siempre separados por una coma. 

```
for (let i = 0, len = cars.length, text = ""; i < len; i++) {
  text += cars[i] + "<br>";
}
```

> **_NOTA:_** La expresion1 es opcional, habrá que inicializar la variable inicial antes del bucle.

```
let i = 0
for (; i < 5; i++) {
  text += "The number is " + i + "<br>";
}
```

$\color{blue}expresion2$-> i < 5
Se usa para evaluar la condición de la variable inicial. Si la expresion2 es verdadera el ciclo comenzará de nuevo, si la expresion2 devuelve falso el ciclo finalizará.

> **_NOTA:_** La expresion2 es opcional. Pero es IMPORTANTE que dentro del bucle exista la instrucción *break* que provoca una interrupción del bucle, ya que sino el bucle nunca terminaría provocando que el navegador se bloquee.

$\color{blue}expresion3$ -> i++
Se usa para incrementar el valor de la variable inicial, aunque puede hacer cualquier cosa; incrementar, decrementar, ...

> **_NOTA:_** La expresión3 es opcional. Pero habrá que incrementarla o realizar la operación que sea dentro del bucle. Ejemplo:

``` 
for (let i = 0; i < 5;) {
  text += "The number is " + i + "<br>";
  i++
}
```

* ### **FOR IN**

<ins>_Sintaxis:_</ins>

```
for (key in object) {
  // bloque de código a ejecutar
}
```

<ins>_Ejemplo:_<ins>

```
const client = {name:"John", surname:"Doe", age:25};

let text = "";
for (let c in client) {
  text += person[c];
}
```

<ins>_Analicemos este caso:_</ins>

En este caso el bucle *for* interatua sobre el objeto $\color{blue}client$.
Cada iteración devuelve una clave $\color{blue}c$ (name, surname,...)
La clave se utiliza para acceder al valor, es decir, $\color{blue}client[c]$
(client['name'], ...)

Además utilizando *for in* se pueden recorrer las propiedades de una matriz.
Ejemplo:

```
const numbers = [45, 4, 9, 16, 25];

let text = "";
for (let x in numbers) {
  text += numbers[x];
}
```

> **_NOTA:_** No use este *for in* en una matriz si el orden del índice es importante. Es mejor utilizar un bucle *for of* ó *Array.forEach()* cuando el orden es importante.

Array.forEach()
El método forEach() llama a una función (una función de devolución de llamada) una vez para cada elemento de la matriz. 
Ejemplo:

```
const numbers = [45, 4, 9, 16, 25];

let text = "";
numbers.forEach(myFunction);

function myFunction(value, index, array) {
  text += value;
}
```

* ### **FOR OF**

Recorre los valores de un objeto iterable. Le permite recorrer estructuras de datos iterables como matrices, cadenas, listas ...

<ins>_Sintaxis:_</ins>

```
for (variable of iterable) {
  // bloque de código a ejecutar
}
```

$\color{blue}variable$  -> Para cada iteración, el valor de la siguiente propiedad se asigna a la variable. La variable se puede declarar con const, let o var.

$\color{blue}iterable$ -> Un objeto que tiene propiedades iterables como matrices, cadenas, listas ...

<ins>_Ejemplo array:_<ins>

```
const cars = ["BMW", "Volvo", "Mini"];

let text = "";
for (let x of cars) {
  text += x;
}
```

<ins>_Ejemplo string:_<ins>

```
let language = "JavaScript";

let text = "";
for (let x of language) {
text += x;
}
```

* ### **WHILE**

El bucle while recorre un bloque de código siempre que una condición especificada sea verdadera.

<ins>_Sintaxis:_</ins>

```
while (condition) {
  // bloque de código a ejecutar
}
```

<ins>_Ejemplo:_<ins>

```
while (i < 10) {
  text += "The number is " + i;
  i++;
}
```

$\color{blue}condition$ -> i < 10 . 
El código del bucle se ejecutará una y otra vez, siempre que la variable (i) sea menor que 10.

> **_NOTA:_** Recuerde incrementar el valor de la variable usada en la condición ( i++; ) porque sino el bucle nunca terminará y estaríamos delante de un bucle infinito.

* ### **DO WHILE**

Este bucle es una variante del bucle while. Este bucle ejecutará el bloque de código una vez, antes de verificar si la condición es verdadera, luego repetirá el bucle mientras la condición sea verdadera.

<ins>_Sintaxis:_</ins>

```
do {
  // bloque de código a ejecutar
}
while (condition);
```

<ins>_Ejemplo:_</ins>

El siguiente ejemplo utiliza un bucle do while. El bucle siempre se ejecutará al menos una vez, incluso si la condición es falsa, porque el bloque de código se ejecuta antes de que se pruebe la condición.

```
do {
  text += "The number is " + i;
  i++;
}
while (i < 10);
```

> **_NOTA:_** Recuerde incrementar el valor de la variable usada en la condición ( i++; ) porque sino el bucle nunca terminará y estaríamos delante de un bucle infinito.

REFERENCIAS:

[https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Loops_and_iteration](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Loops_and_iteration)

[https://www.freecodecamp.org/espanol/news/javascript-bucles-explicados-for-while-loops/](https://www.freecodecamp.org/espanol/news/javascript-bucles-explicados-for-while-loops/)

[https://www.w3schools.com/js/js_loop_for.asp](https://www.w3schools.com/js/js_loop_for.asp)

[https://www.w3schools.com/js/js_loop_forin.asp](https://www.w3schools.com/js/js_loop_forin.asp)

[https://www.w3schools.com/js/js_loop_forof.asp](https://www.w3schools.com/js/js_loop_forof.asp)

[https://www.w3schools.com/js/js_loop_while.asp](https://www.w3schools.com/js/js_loop_while.asp)





## ¿Qué es una función de flecha?

Las funciones de flecha nos permiten escribir una sintaxis de función más corta.

<ins>_Sintaxis_<ins>

```
let namefunc = (arg1, arg2, ..., argN) => expression;
```

<ins>_Ejemplo con parámetros:_<ins>

```
let myFunction = (a, b) => {
  return a * b;
}
```

> **_NOTA:_** Si la función tiene solo una declaración y la declaración devuelve un valor, se puede eliminar los corchetes y la palabra clave return quedando así:

```
let myFunction = (a, b) => a * b;
```

Para ejecutar la anterior función:

```
myFunction (2,3);
```

<ins>_Ejemplo sin parámetros:_<ins>

```
hello = () => {
  return "Hello World!";
}
```

> **_NOTA:_** Si la función tiene solo una declaración y la declaración devuelve un valor, se puede eliminar los corchetes y la palabra clave return quedando asi:

```
hello = () => "Hello World!";
```

Para ejecutar la anterior función:

```
hello();
```

Si quisiéramos escribir la función tradicional serían estas en ambos casos:

```
myFunction = function(a,b){
  return a * b;	
}

hello = function(){
  return "Hello World!";	
}
```
La forma de llamar a las funciones tradicionales es la misma que cuando llamamos a funciones flecha.

La utilización de las funciones flecha es limitada y no se puede utilizar en todas las situaciones.

### Diferencias y limitaciones

* No tiene sus propios enlaces a this o super y no se debe usar como métodos.
* No tiene argumentos o palabras clave new.target.
* No apta para los métodos call, apply y bind, que generalmente se basan en establecer un ámbito o alcance
* No se puede utilizar como constructor.
* No se puede utilizar yield dentro de su cuerpo.

### Resumen
* Las funciones de flecha son útiles para acciones simples, especialmente las de una sola línea. 

* LAs funciones de flecha vienen en dos variantes:

Sin llaves: 

`(...args) => expression` –> el lado derecho es una expresión; la función la evalúa y devuelve el resultado. Pueden omitirse los paréntesis si solo hay un argumento, por ejemplo:

`n => n*2´.

Con llaves: `(...args) => { body }` –> las llaves nos permiten escribir varias declaraciones dentro de la función, pero necesitamos un return explícito para devolver algo.

REFERENCIAS:

[https://www.w3schools.com/js/js_arrow_function.asp](https://www.w3schools.com/js/js_arrow_function.asp)

[https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Functions/Arrow_functions](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Functions/Arrow_functions)


## ¿Qué es una deconstrucción de variables?

