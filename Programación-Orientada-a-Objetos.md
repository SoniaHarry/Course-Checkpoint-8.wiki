<p align="center">
  <img src="https://github.com/SoniaHarry/Course-Checkpoint-8/blob/e7e61aaa78a1e9832fd9d4b15d1dc978145348e7/img/poo.jpeg">
</p>

# ¿Qué es la programación orientada a objetos?

La programación orientada a objetos (POO ó OOP) es un estilo de programación muy utilizado, donde creas y utilizas estructuras de datos de una forma muy similar a la vida real, lo que facilita considerablemente la forma de planificar y preparar el código de tus programas o aplicaciones.

## ¿Qué son las clases?

Uno de los conceptos importantes dentro de la POO son las clases.

Es una forma de organizar las variables, constantes y las funciones y tenerlo todo bien agrupado, de modo que con el tiempo, sea sencillo de entender, modificar y ampliar. Todos los elementos relacionados con esa clase se van a incluir en su interior.

> **_NOTA:_** Una norma de estilo es que las clases deben siempre empezar en mayúsculas

### ¿Qué son las propiedades?

Las propiedades de una clase son las variables y constantes incluidas en ella, y se utilizan para guardar información relacionada. 

Las propiedades pueden ser:
* públicas ->  Se puede acceder desde fuera de la clase
* privada -> No se puede acceder desde fuera de la clase
* computadas -> Las propiedades computadas son un tipo de propiedad especial que se declara como una función, y que se ejecuta cuando accedemos a la propiedad con dicho nombre. Hay dos tipos de propiedades computadas, los getters y los setters.

<ins>_Ejemplo propiedades públicas:_<ins>

```
class Usuario {
  name;
  age = 10;

  constructor(name) {
    this.name = name;
  }
}

const mario = new Usuario("Mario");     // { name: "Mario", age: 10 }
mario.name;                   // "Mario" (se puede acceder desde fuera)
mario.name = "Evil Mario";
mario.name; 
console.log (mario.name);  // Devuelve "Evil Mario"
```

<ins>_Ejemplo propiedades privadas:_<ins>

> **_NOTA:_** Por defecto, todas las propiedades y métodos son públicos por defecto, sin embargo, si añadimos el carácter **#** justo antes del nombre de la propiedad, se tratará de una propiedad privada.

```
class Usuario {
  #name;
  age = 10;

  constructor(name) {
    this.#name = name;
  }
}

const mario = new Usuario("Mario");     // { name: "Mario", energy: 10 }

mario.#name; //Uncaught SyntaxError: Private field '#name' must be declared in an enclosing class (no se puede acceder desde fuera)
mario.#name = "Evil Mario"; //Uncaught SyntaxError: Private field '#name' must be declared in an enclosing class (no se puede acceder desde fuera)
console.log (mario.#name); //Uncaught SyntaxError: Private field '#name' must be declared in an enclosing class (no se puede acceder desde fuera)
// Lo siguiente funcionará, pero ha creado otra propiedad 'name' que no es la misma que '#name'
mario.name; // "undefined" 
mario.name = "Evil Mario"; //"Evil Mario"
console.log (mario.name); //"Evil Mario"
```

#### Ámbito de propiedades de clase

Existen dos ámbitos de propiedades de clase:

* Ámbito de método 
* Ámbito de clase

* Ámbito de método 

En primer lugar, veamos el ámbito dentro de un método. Si declaramos propiedades dentro de un método con let o const, estos elementos existirán sólo en el método en cuestión. Además, no serán accesibles desde fuera del método.

<ins>_Ejemplo:_<ins>

```
class Usuario {
  constructor() {
    const name = "Pilar";
    console.log("Constructor: " + name);
  }

  method() {
    console.log("Método: " + name);
  }
}

const c = new Usuario(); // 'Constructor: Pilar'

c.name;       // undefined
c.method();   // 'Método: '
```

Observa que la variable name solo se muestra cuando se hace referencia a ella dentro del constructor() que es donde se creó y el ámbito donde existe.

* Ámbito de clase

Si creamos propiedades:
- Precedidas por this. desde dentro del constructor 
- ó al inicio de la clase, fuera del constructor 
En cualquiera de estos dos casos, las propiedades tendrán alcance en toda la clase, por lo que podremos acceder a ellas tanto desde el constructor, como desde otros métodos de la clase.

<ins>_Ejemplo:_<ins>

```
class Usuario {
  name = "Pilar";           

  constructor() {
    this.name = "Pilar";    
    console.log("Constructor: " + this.name);
  }

  metodo() {
    console.log("Método: " + this.name);
  }
}

const c = new Usuario(); // 'Constructor: Pilar'

c.name;     // 'Pilar'
c.metodo(); // 'Método: Pilar'
```


### ¿Qué son los métodos?	

Los métodos de una clase son las funciones incluidas en ella y se utilizan para realizar una acción relacionada con la clase.

<ins>_Ejemplo:_<ins>

```
class Usuario {
  constructor({ nombre, rol }) {
    this.nombre = nombre;
    this.rol = rol;
  }

  login(){
    return (this.rol);
  }
}

const pedro= new Usuario ({ nombre: 'Pedro Fernandez', rol: 'admin'});
console.log(pedro.nombre); // Devuelve: 'Pedro Fernandez'
console.log(pedro.rol); // Devuelve: 'admin'
console.log(pedro.login()); // Devuelve: 'admin'
```

En el ejemplo anterior tenemos dos métodos y uno de ellos es el constructor.

> **_NOTA:_** Lo primero que haremos al construir una clase es construir también lo que se llama una función constructora ó método constructor. Se escribe exactamente como se llama constructor. Y cuál es este rol, su rol, es ejecutar todos los procesos que quieras. Cada vez que se crea un nuevo usuario.

Si creas un nuevo usuario. Entonces, cada vez que haces eso dices: Quiero un nuevo usuario. Todo lo que esté dentro de esta función constructora se ejecutará.

Los métodos pueden ser:
* públicos -> Se puede acceder al método desde dentro y fuera de la clase.
* privados -> Se puede acceder al método sólo desde dentro de la clase.

<ins>_Ejemplo método público:_<ins>

```
class Usuario {
  name = "Mario";

  constructor() {
    this.hablar();
  }

  hablar() {
    console.log("It's me, Mario!");
  }
}

const mario = new Usuario();      // It's me, Mario! (se ha accedido a hablar() desde dentro de la clase)
mario.hablar();                     // It's me, Mario! (se ha accedido a hablar() desde fuera de la clase)
```

> **_NOTA:_** Por norma general, los métodos de una clase son públicos, por lo que podemos acceder tanto desde dentro de la clase como desde fuera. 

<ins>_Ejemplo método privado:_<ins>

Para ello, simplemente le añadimos el símbolo # antes del nombre, asegurándonos también de incluirlo en las llamadas al método.

```
class Usuario {
  name = "Mario";

  constructor() {
    this.#hablar();
  }

  #hablar() {
    console.log("It's me, Mario!");
  }
}

const mario = new Usuario();      // It's me, Mario! (se ha accedido a #hablar() desde dentro de la clase)

// Da error, no se permite acceder a un método privado desde fuera de la clase
// Uncaught SyntaxError: Private field '#hablar' must be declared in an enclosing class
mario.#hablar();

// Da error, el método hablar() no existe, ya que el nombre del método es #hablar()
// Uncaught TypeError: mario.hablar is not a function
mario.hablar();
```

#### Métodos estáticos

Este tipo de métodos no requieren crear una instancia, sino que se pueden ejecutar directamente sobre la clase.

<ins>_Ejemplo:_<ins>

```
class Usuario {
  static despedirse() {
    return "Adiós";
  }

  hablar() {
    return "Español";
  }
}

Usuario.despedirse();        // Método estático (no requiere instancia): 'Adiós'
Usuario.hablar();            // Uncaught TypeError: Usuario.hablar is not a function

const pablo = new Usuario();  // Creamos una instancia

pablo.despedirse();          // Uncaught TypeError: pablo.despedirse is not a function
pablo.hablar();              // Método no estático (requiere instancia): 'Español'
 

```

> **_NOTA:_** Lo habitual suele ser utilizar métodos normales (no estáticos), ya que normalmente nos suele interesar crear múltiples objetos y guardar información (estado) en cada uno de ellos, y para eso necesitaríamos instanciar un objeto. Una de las limitaciones de los métodos estáticos es que en su interior sólo podremos hacer referencia a elementos que también sean estáticos. No podremos acceder a propiedades o métodos no estáticos.


***

:books:REFERENCIAS:

[https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Object-oriented_programming](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Object-oriented_programming)

[https://www.freecodecamp.org/espanol/news/programacion-orientada-a-objectos-en-javascript-explicado-con-ejemplos/](https://www.freecodecamp.org/espanol/news/programacion-orientada-a-objectos-en-javascript-explicado-con-ejemplos/)

[https://lenguajejs.com/javascript/oop/metodos-clase/](https://lenguajejs.com/javascript/oop/metodos-clase/)

