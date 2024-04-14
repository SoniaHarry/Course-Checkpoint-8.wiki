<p align="center">
  <img src="https://github.com/SoniaHarry/Course-Checkpoint-8/blob/e6fd46803b202eb6076723cbe0e11b3a393efd0f/img/desestructuracionjs.png">
</p>

# ¿Qué es una deconstrucción de variables?

Desconstrucción ó desestructuración ambas palabras significan lo mismo. Es la utilización de una expresión de JavaScript que permite desempacar valores de **arrays** o propiedades de **objetos** en distintas variables.

Comenzaremos con las operaciones de **desconstrucción de arrays**. 

## Deconstrucción de Arrays

En los siguientes ejemplos vamos a separar elementos de un array y sacarlo a variables individuales y lo vamos a realizar de la forma básica, aunque primero mostraremos un ejemplo de cómo hacer lo mismo sin utilizar la deconstrución y posterioremente el mismo ejemplo con deconstrucción.

<ins>_Ejemplo sin decontrucción:_<ins>

```
let sentence = ["Hola", "Yo" , "soy", "Sonia"];
let greeting = sentence[0];
let who = sentence[1];

console.log(greeting); // "Hola"
console.log(who); // "Yo"
```

Y así podemos ir sacando cada uno de los datos del array. Como vemos es un proceso repetitivo que podemos simplificar utilizando la deconstrucción.

<ins>_Ejemplo con decontrucción de arrays:_<ins>

```
let sentence = ["Hola", "Yo" , "soy", "Sonia"];;
let [greeting, who] = sentence;

console.log(greeting); // "Hola"
console.log(who); // "Yo"
```

También podemos realizar lo siguiente y obtener lo mismo:

```
let [greeting, who] = ["Hola", "Yo" , "soy", "Sonia"];;

console.log(greeting); // "Hola"
console.log(who); // "Yo"
```

Y también podemos declarar las variables antes de la declaración:

```
let greeting, who;
[greeting, who] = ["Hola", "Yo" , "soy", "Sonia"];

console.log(greeting); // "Hola"
console.log(who); // "Yo"
```

> **_NOTA:_** Las variables se establecen de izquierda a derecha. Así que la primera variable obtiene el primer elemento del arreglo, la segunda variable obtiene el segundo elemento, y así sucesivamente.

### Omitir Elementos de un Array

<ins>_Ejemplo:_<ins>

```
let [greeting,,, name] = ["Hola", "Yo" , "soy", "Sonia"];;

console.log(greeting); // "Hola"
console.log(name); // "Sonia"
```

En el ejemplo anterior se puede observar que en lugar de tener solo una coma, tenemos tres. El separador de coma se utiliza para omitir valores en un array. Por lo que, si se desea omitir un elemento en un array de sebera hacer uso de las comas.

<ins>Ejemplo para saltar el primer y tercer elemento de la lista:_<ins>

```
let [,who,, name] = ["Hola", "Yo" , "soy", "Sonia"];;

console.log(who); // "Yo"
console.log(name); // "Sonia"
```

### Asignando Resto de un Array

Para asignar parte de los datos de un array a variables y el resto de elementos a otra variable concreta, tenemos que utilizar los tres puntos (...):

<ins>_Ejemplo:_<ins>

```
let [greeting, ...sentence] = ["Hola", "Yo" , "soy", "Sonia"];;

console.log(greeting); // "Hola"
console.log(sentence); // ["Yo", "soy", "Sonia"]
```

### Asignación de Variables

Asignar a las variables su valor mediante una deconstrucción separada de la declaración de la variable.

<ins>_Ejemplo:_<ins>

```
let num1, num2;

[num1, num2] = [1, 2];
console.log(num1); // 1
console.log(num2); // 2
```

### Valores Predeterminados

Los valores predeterminados se pueden asignar a las variables en caso de que el valor extraído del arreglo sea undefined.

<ins>_Ejemplo:_<ins>

```
let num1, num2;

[num1 = 6, num2 = 8] = [1];
console.log(num1); // 1
console.log(num2); // 8
```

### Intercambio de Variables

Los valores de dos variables se pueden intercambiar en una expresión de deconstrucción.

<ins>_Ejemplo:_<ins>

```
let a = 1;
let b = 3;

[a, b] = [b, a];
console.log(a); // 3
console.log(b); // 1

const arr = [1, 2, 3];
[arr[2], arr[1]] = [arr[1], arr[2]];
console.log(arr); // [1,3,2]
```

### Deconstrucción con Funciones

También podemos extraer datos de un arreglo devuelto por una función. Digamos que tenemos una función que devuelve un arreglo como el del siguiente ejemplo:

<ins>_Ejemplo:_<ins>

```
function obtenerDatos() {
    return ["Hola", "Yo" , "soy", "Sonia"];
} 

let [greeting, who] = obtenerDatos();

console.log(greeting); // "Hola"
console.log(who); // "Yo"
```

Y también se pueden ignorar los valores de retorno que no interesan.

<ins>_Ejemplo:_<ins>

```
function obtenerDatos() {
    return ["Hola", "Yo" , "soy", "Sonia"];
} 

let [greeting,,, name] = obtenerDatos();

console.log(greeting); // "Hola"
console.log(name); // "Sonia"
```

Incluso ignorar todos los valores devueltos.

<ins>_Ejemplo:_<ins>

```
function obtenerDatos() {
    return ["Hola", "Yo" , "soy", "Sonia"];
} 

let [,,,] = obtenerDatos();
```

### Desempacar Valores Coincidentes con una Expresión Regular

Cuando el método de expresión regular exec() encuentra una coincidencia, devuelve un arreglo que contiene primero toda la parte coincidente de la cadena y luego las partes de la cadena que coinciden con cada grupo entre paréntesis en la expresión regular. La deconstrucción te permite desempacar fácilmente las partes de este arreglo, ignorando la coincidencia completa si no es necesaria.

<ins>_Ejemplo:_<ins>

```
function parseProtocol(url) {
  const parsedURL = /^(\w+)\:\/\/([^\/]+)\/(.*)$/.exec(url);
  if (!parsedURL) {
    return false;
  }
  console.log(parsedURL);
  // ["https://developer.mozilla.org/es/Web/JavaScript",
      "https", "developer.mozilla.org", "es/Web/JavaScript"]

  const [, protocol, fullhost, fullpath] = parsedURL;
  return protocol;
}

console.log(parseProtocol('https://developer.mozilla.org/es/Web/JavaScript'));
// "https"
```

##  Deconstrucción de Objetos:

Empecemos por el caso más sencillo. Imaginemos que tenemos una estructura de datos que es un objeto. Utilizando la deconstrucción de objetos podemos separar en variables las propiedades que teníamos en el objeto.

<ins>_Ejemplo:_<ins>

```
const user = {
  name: "Sonia",
  role: "admin",
  age: 49
}

const { name, role, age } = user;

console.log(name); // "Sonia"
console.log(role, age); // "admin" 49
```

Comentar que estas dos ultimas líneas que muestran por consola esas variables, se pueden simplificar en una sola instrucción utilizando la deconstrucción.

<ins>_Ejemplo:_<ins>

```
const user = {
  name: "Sonia",
  role: "admin",
  age: 49
}

const { name, role, age } = user;

console.log({ name, role, age });
/* Devuelve:
{
  "name": "Sonia",
  "role": "admin",
  "age": 49
}
*/
```

### Asignando Resto en la Deconstrucción de Objetos

La sintaxis de resto, recordemos que es la utilización de los tres puntos **(...)** también se puede utilizar para recopilar claves de propiedad que aún no han sido asignadas durante la deconstrucción. Dichas claves y sus valores se copian en un nuevo objeto

<ins>_Ejemplo:_<ins>

```
let user = {
  name: "Sonia",
  pais: "España",
  trabajo: "Desarrollador",
  amigas: ["Bego", "Lucia"],
};

let { name, amigas, ...otras } = user;

console.log(name); // "Sonia"
console.log(amigas); // ["Bego", "Lucia"]
console.log(otras); // {pais: "España", trabajo: "Desarrollador"}
```

En el ejemplo las propiedades restantes cuyas claves no formaban parte de los nombres de variable enumerados se asignaron a la variable **otras**. 

### Asignar a nuevos Nombres de Variable

Además se pueden renombrar las propiedades.

<ins>_Ejemplo:_<ins>

```
const user = {
  name: "Sonia",
  role: "admin",
  age: 49
}

const { name, role: type, age } = user;

console.log({ name, type, age });
/* Devuelve:
{
  "name": "Sonia",
  "type": "admin",
  "age": 49
}
*/
```

En este ejemplo se ha renombrado la propiedad **role** por **type**, por lo tanto después de ser renombrada se podrá acceder a ella utilizando **type**.

### Valores Predeterminados

Y se puede pasar un valor por defecto como se suele hacer en los parámetros de una función.

<ins>_Ejemplo:_<ins>

```
const user = {
  name: "Sonia",
  age: 49
}

const { name, role = "normal user", age = 18 } = user;

console.log({ name, role, age });
/* Devuelve:
{
  "name": "Sonia",
  "role": "normal user",
  "age": 49
}
*/
```

### Asignar Nombres a nuevas Variables y proporcionar Valores Predeterminados

En este apartado juntamos lo aprendido en los dos últimos apartados:

* Deconstrucción de un objeto y asignación a una variable con un nombre diferente.
* Asignación de un valor predeterminado en caso de que el valor desempacado sea **undefined**.

<ins>_Ejemplo:_<ins>

```
const { a: aa = 10, b: bb = 5 } = { a: 3 };

console.log(aa); // 3
console.log(bb); // 

const user = {
  name: "Sonia"
}

const { name: title= "Yo", role: type = "normal user" } = user;

console.log({ title, type });
/* Devuelve:
{
  "title": "Sonia",
  "role": "normal user"
}
*/
```

### Deconstrucción con Funciones

Desempacar campos de objetos pasados como parámetro de función.

<ins>_Ejemplo:_<ins>

Esto desempaca el id, displayName y firstName del objeto user y los imprime.

```
const user = {
  id: 99,
  displayName: "sdelgado",
  fullName: {
    firstName: "Sonia",
    lastName: "Delgado",
  },
};

function userId({ id }) {
  return id;
}

function whois({ displayName, fullName: { firstName: name } }) {
  return `${displayName} es ${name}`;
}

console.log(userId(user)); // 99
console.log(whois(user)); // "sdelgado es Sonia"
```

### Establecer el Valor Predeterminado de un Parámetro de Función

<ins>_Ejemplo:_<ins>

```
function drawChart({
  size = "big",
  coords = { x: 0, y: 0 },
  radius = 25,
} = {}) {
  console.log(size, coords, radius);
  // haz un dibujo de gráfico
}

drawChart({
  coords: { x: 18, y: 30 },
  radius: 30,
});

/* Devuelve:
"big" // [object Object] 
{
  "x": 18,
  "y": 30
} 30
*/
```

> **_NOTA:_** En la declaración de la función para drawChart anterior, el lado izquierdo desestructurado se asigna a un objeto literal vacío en el lado derecho: 
`{size = 'big', coords = {x: 0, y: 0}, radius = 25} = {}. `
Si se omite la asignación del lado derecho, la función buscará al menos un argumento para ser proporcionado cuando se invoca, mientras que en su forma actual, simplemente puedes llamar a drawChart() sin proporcionar ningún parámetro. 

### Combinando Arreglos con Objetos

Las arreglos también se pueden usar con objetos en la deconstrucción de objetos.

<ins>_Ejemplo:_<ins>

```
let user = {
    name: "Sonia", 
    pais: "España", 
    amigas: ["Bego", "Lucia"],
};

let {name: foo, amigas: bar} = user;

console.log(foo); // "Sonia"
console.log(bar); // ["Bego", "Lucia"]
```

### Anidamiento en la Deconstrucción de Objetos

Los objetos también se pueden anidar al desestructurar.

<ins>_Ejemplo:_<ins>

```
let user = {
    name: "Sonia",
    lugar: {
        pais: "España", 
        ciudad: "Pais Vasco" 
    }, 
    amigas : ["Bego", "Lucia"]
};

let {
  name: foo,
  lugar: { pais: bar, ciudad: x },
} = user;

console.log(foo); // "Sonia"
console.log(bar); // "España"
```


***

:books:REFERENCIAS:

[https://www.freecodecamp.org/espanol/news/desestructuracion-de-arreglos-y-objetos-en-javascript/#:~:text=Es%20una%20expresi%C3%B3n%20de%20JavaScript,objectos%20y%20asignarlos%20a%20variables.](https://www.freecodecamp.org/espanol/news/desestructuracion-de-arreglos-y-objetos-en-javascript/#:~:text=Es%20una%20expresi%C3%B3n%20de%20JavaScript,objectos%20y%20asignarlos%20a%20variables.)

[https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)

[https://lenguajejs.com/javascript/objetos/desestructuracion-objetos/](https://lenguajejs.com/javascript/objetos/desestructuracion-objetos/)