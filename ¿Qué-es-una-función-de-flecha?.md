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

