# ¿Qué tipo de bucles hay en JS?

Si queremos repetir un bloque de instrucciones varias veces podríamos escribir el bloque varias veces , pero si queremos repetirlo un número varable de veces esa solución no es viable. Por ejemplo recorrer los elementos de una lista de longitud variable.

Aunque eso de escribir el mismo código varias veces no está dentro de las buenasa prácticas en la programación.

![bucles.jpg](https://www.aulascript.com/imgs/bucles.jpg)

Para solucionarlo tenemos la sentencias de bucles. En esencia la ejecución de un bucle en un programa consiste en ejecutar repetidas veces un bloque de instrucciones (cuerpo del bucle) hasta que se cumpla una determinada condición, en cuyo caso se acaba la repetición y el programa continúa con su flujo normal.

Un iterador es un bucle, solo que usado para recorrer el contenido de objetos iterables, por ejemplo un array, set y otros que puedan crearse en el programa. La condición para acabar el bucle en un iterador no se ve, pero está implicita en la instrucción.

Cualquier bucle puede detenerse mediante la instrucción break, fuerza la salida del bucle.

Y una repetición o iteración del bucle pude forzarse medinate la instrucción continue, salta la iteracción actual y pasa a la siguiente.

Al utilizar bucles como do..until or while, debemos tener sumo cuidado para evitar entrar en un ciclo sin fin. Es decir ahy que asegurarse que la condición de salida siempre se va a alcanzar.

Si tenemos alguna duda o existe alguna posibilidad de que el bucle entre en un ciclo sin fin debemos agregar alguna manera de asegurar que se alcanza alguna condicióon de salida.

## Declaración for

Un ciclo `for` se repite hasta que una condición especificada se evalúe como `false`. El bucle `for` de JavaScript es similar al bucle for de Java y C.

Una declaración `for` tiene el siguiente aspecto:

```
for ([expresiónInicial]; [expresiónCondicional]; 
[expresiónDeActualización])
  instrucción
```
Cuando se ejecuta un bucle for, ocurre lo siguiente:

1. Se ejecuta la expresión de iniciación `expresiónInicial`, si existe. Esta expresión normalmente inicia uno o más contadores de bucle, pero la sintaxis permite una expresión de cualquier grado de complejidad. Esta expresión también puede declarar variables.
1. Se evalúa la expresión `expresiónCondicional.` Si el valor de `expresiónCondicional` es verdadero, se ejecutan las instrucciones del bucle. Si el valor de `condición` es falso, el bucle `for` termina. (Si la expresión `condición` se omite por completo, se supone que la condición es verdadera).
1. Se ejecuta la `instrucción`. Para ejecutar varias instrucciones, usa una declaración de bloque (`{ ... }`) para agrupar esas declaraciones.
1. Si está presente, se ejecuta la expresión de actualización `expresiónDeActualización`.
1. El control regresa al paso 2.

### Ejemplo

En el siguiente ejemplo, la función contiene una instrucción `for` que cuenta el número de opciones seleccionadas en una lista de desplazamiento (el elemento `select` de HTML representa un control que proporciona un menú de opciones que permite múltiples selecciones). La instrucción `for` declara la variable `i` y la inicia a `0`. Comprueba que `i` es menor que el número de opciones en el elemento <select>, realiza la siguiente instrucción `if` e incrementa `i` después de cada pasada por el bucle.
```
<form name="selectForm">
  <p>
    <label for="musicTypes"
      >Elija algunos tipos de música, luego haga clic en el botón de
      abajo:</label
    >
    <select id="musicTypes" name="musicTypes" multiple="multiple">
      <option selected="selected">R&B</option>
      <option>Jazz</option>
      <option>Blues</option>
      <option>New Age</option>
      <option>Classical</option>
      <option>Opera</option>
    </select>
  </p>
  <p><input id="btn" type="button" value="¿Cuántos están seleccionados?" /></p>
</form>

<script>
  function howMany(selectObject) {
    let numberSelected = 0;
    for (let i = 0; i < selectObject.options.length; i++) {
      if (selectObject.options[i].selected) {
        numberSelected++;
      }
    }
    return numberSelected;
  }

  let btn = document.getElementById("btn");
  btn.addEventListener("click", function () {
    alert(
      "Número de opciones seleccionadas: " +
        howMany(document.selectForm.musicTypes),
    );
  });
</script>
```
## Declaracion do...while

La instrucción `do...while` se repite hasta que una condición especificada se evalúe como falsa.

Una declaración `do...while` tiene el siguiente aspecto:
```
do
  expresión
while (condición);
```

`exposición` siempre se ejecuta una vez antes de que se verifique la condición. (Para ejecutar varias instrucciones, usa una declaración de bloque (`{ ... }`) para agrupar esas declaraciones).

Si `condición` es `true`, la declaración se ejecuta de nuevo. Al final de cada ejecución, se comprueba la condición. Cuando la condición es `false`, la ejecución se detiene y el control pasa a la declaración que sigue a `do...while`.

### Ejemplo

En el siguiente ejemplo, el bucle `do` itera al menos una vez y se repite hasta que `i` ya no sea menor que `5`.
```
let i = 0; do { i += 1; console.log(i); } while (i < 5);
```

## Declaracion while

Una declaración `while` ejecuta sus instrucciones siempre que una condición especificada se evalúe como `true`. Una instrucción `while` tiene el siguiente aspecto:
```
while (condición)
  expresión
```
Si la `condición` se vuelve `false`, la `instrucción` dentro del bucle se deja de ejecutar y el control pasa a la instrucción que sigue al bucle.

La prueba de condición ocurre antes de que se ejecute la `expresión` en el bucle. Si la condición devuelve `true`, se ejecuta la `expresión` y la `condición` se prueba de nuevo. Si la condición devuelve `false`, la ejecución se detiene y el control se pasa a la instrucción que sigue a `while`.

Para ejecutar varias instrucciones, usa una declaración de bloque (`{ ... }`) para agrupar esas declaraciones.

### Ejemplo 1

El siguiente ciclo del while se repite siempre que n sea menor que `3`:
```
let n = 0;
let x = 0;
while (n < 3) {
  n++;
  x += n;
}
```
Con cada iteración, el bucle incrementa `n` y agrega ese valor a `x`. Por lo tanto, `x` y `n` toman los siguientes valores:

Después de la primera pasada: `n` = `1` y `x` = `1`
Después de la segunda pasada: `n` = `2` y `x` = `3`
Después de la tercera pasada: `n` = `3` y `x` = `6`
Después de completar la tercera pasada, la condición `n < 3` ya no es `true`, por lo que el bucle termina.

### Ejemplo 2

Evita los bucles infinitos. Asegúrate de que la condición en un bucle eventualmente se convierta en `false`; de lo contrario, el bucle nunca terminará. Las declaraciones en el siguiente bucle `while` se ejecutan indefinidamente porque la condición nunca se vuelve `false`:
```
// ¡Los bucles infinitos son malos!
while (true) {
  console.log("¡Hola, mundo!");
}
```
## Declaracion labeled

Una `label` proporciona una instrucción con un identificador que te permite hacer referencia a ella en otra parte de tu programa. Por ejemplo, puedes usar una etiqueta para identificar un bucle y luego usar las declaraciones `break` o `continue` para indicar si un programa debe interrumpir el bucle o continuar su ejecución.La sintaxis de la instrucción etiquetada es similar a la siguiente:label : instrucción

El valor de `label `puede ser cualquier identificador de JavaScript que no sea una palabra reservada. La `declaración` que identifica a una etiqueta puede ser cualquier enunciado.

### Ejemplo

En este ejemplo, la etiqueta `markLoop` identifica un bucle `while`.

markLoop: `while (theMark === true) { doSomething(); }`

Declaración `break`

Usa la instrucción `break` para terminar un bucle, `switch` o junto con una declaración etiquetada.

* Cuando usas `break` sin una etiqueta, inmediatamente termina el `while,` `do-while`, `for` o `switch` y transfiere el control a la siguiente declaración.
* Cuando usas `break` con una etiqueta, termina la declaración etiquetada especificada.

La sintaxis de la instrucción `break` se ve así:
```
break;
break [label];
```

1. La primera forma de la sintaxis termina el bucle envolvente más interno o el `switch`.
1. La segunda forma de la sintaxis termina la instrucción etiquetada específica.

### Ejamplo 1

El siguiente ejemplo recorre en iteración los elementos de un arreglo hasta que encuentra el índice de un elemento cuyo valor es `theValue`:
```
for (let i = 0; i < a.length; i++) {
  if (a[i] === theValue) {
    break;
  }
}
```
### Ejamplo 2: romper una etiqueta
```
let x = 0;
let z = 0;
labelCancelLoops: while (true) {
  console.log("Bucles externos: " + x);
  x += 1;
  z = 1;
  while (true) {
    console.log("Bucles internos: " + z);
    z += 1;
    if (z === 10 && x === 10) {
      break labelCancelLoops;
    } else if (z === 10) {
      break;
    }
  }
}
```

## Declaracion `continue`

La instrucción `continue` se puede usar para reiniciar un `while`, `do-while`, `for`, o declaración `label`.]

* Cuando utilizas `continue` sin una etiqueta, finaliza la iteración actual del `while`, `do-while` o `for` y continúa la ejecución del bucle con la siguiente iteración. A diferencia de la instrucción `break`, `continue` no termina la ejecución del bucle por completo. En un bucle `while`, vuelve a la condición. En un bucle `for`, salta a la `expresión-incremento`.
* Cuando usas `continue` con una etiqueta, se aplica a la declaración de bucle identificada con esa etiqueta.

La sintaxis de la instrucción continue se parece a la siguiente:
```
continue [label];
```
### Ejamplo 1

El siguiente ejemplo muestra un bucle `while` con una instrucción `continue` que se ejecuta cuando el valor de `i` es `3`. Por lo tanto, `n` toma los valores `1`, `3`, `7` y `12`.
```
let i = 0;
let n = 0;
while (i < 5) {
  i++;
  if (i === 3) {
    continue;
  }
  n += i;
  console.log(n);
}
//1,3,7,12

let i = 0;
let n = 0;
while (i < 5) {
  i++;
  if (i === 3) {
    // continue;
  }
  n += i;
  console.log(n);
}
// 1,3,6,10,15
```

### Ejemplo 2
Una declaración etiquetada `checkiandj` contiene una declaración etiquetada `checkj`. Si se encuentra `continue`, el programa termina la iteración actual de `checkj` y comienza la siguiente iteración. Cada vez que se encuentra `continue`, `checkj` reitera hasta que su condición devuelve `false`. Cuando se devuelve `false`, el resto de la instrucción checkiandj se completa y `checkiandj` reitera hasta que su condición devuelve `false`. Cuando se devuelve `false`, el programa continúa en la declaración que sigue a `checkiandj`.

Si `continue` tuviera una etiqueta de `checkiandj`, el programa continuaría en la parte superior de la declaración `checkiandj`.
```
let i = 0; let j = 10; checkiandj: while (i < 4) { console.log(i); i += 1; checkj: while (j > 4) { console.log(j); j -= 1; if ((j % 2) === 0) { continue checkj; } console.log(j + 'es impar.'); } console.log('i = ' + i); console.log('j = ' + j); }
```

## Declaración `for...in`

La instrucción `for...in` itera una variable especificada sobre todas las propiedades enumerables de un objeto. Para cada propiedad distinta, JavaScript ejecuta las instrucciones especificadas. Una declaración `for...in` tiene el siguiente aspecto:
```
for (variable in objeto)
  instrucción
```
### Ejemplo

La siguiente función toma como argumento un objeto y el nombre del objeto. Luego itera sobre todas las propiedades del objeto y devuelve una cadena que enumera los nombres de las propiedades y sus valores.
```
function dump_props(obj, obj_name) {
  let result = "";
  for (let i in obj) {
    result += obj_name + "." + i + " = " + obj[i] + "<br>";
  }
  result += "<hr>";
  return result;
}
```

Para un objeto `car` con propiedades `make` y `model`, `result` sería:
```
car.make = Ford;
car.model = Mustang;
```

### Arrays
Aunque puede ser tentador usar esto como una forma de iterar sobre los elementos `Array` la instrucción `for...in` devolverá el nombre de sus propiedades definidas por el usuario además de los índices numéricos.

Por lo tanto, es mejor usar un bucle `for` tradicional con un índice numérico cuando se itera sobre arreglos, porque la instrucción `for...in` itera sobre las propiedades definidas por el usuario además de los elementos del arreglo, si modificas el objeto `Array` (tal como agregar propiedades o métodos personalizados).

## Declaración `for...of`

La declaración `for...of` crea un bucle que se repite sobre objetos iterables (incluidos `Array`, `Map`, `Set`, objetos `arguments` y así sucesivamente), invocando un bucle de iteración personalizado con declaraciones que se ejecutarán para el valor de cada distinta propiedad.
```
for (variable of objeto)
  expresión
```
El siguiente ejemplo muestra la diferencia entre un bucle `for...of` y un bucle `for...in`. Mientras que `for...in` itera sobre los nombres de propiedad, `for...of` itera sobre los valores de propiedad:
```
const arr = [3, 5, 7];
arr.foo = "hola";

for (let i in arr) {
  console.log(i); // logs "0", "1", "2", "foo"
}

for (let i of arr) {
  console.log(i); // logs 3, 5, 7
}
```

# ¿Cuáles son las diferencias entre const, let y var?

## `const`

El uso de `const` en JavaScript es una forma de declarar variables que no pueden ser reasignadas una vez que han sido inicializadas. Esto significa que una vez que se asigna un valor a una variable con `const`, ese valor no puede ser cambiado en el futuro. 

La sintaxis para utilizar `const` es muy simple, solo se necesita la palabra clave `const` seguida del nombre de la variable y el valor que se le asignará, por ejemplo:

```javascript
const pi = 3.14159;
```

Una de las ventajas de usar `const` es que ayuda a prevenir errores al hacer que el código sea más seguro y predecible. Al utilizar `const`, se evita accidentalmente reasignar valores a una variable que no debería cambiar. 

Una buena práctica al utilizar `const` es utilizarlo para variables que se sabe que no deben cambiar durante la ejecución del programa, como constantes matemáticas o valores que se inicializan una sola vez.

Por otro lado, es importante tener en cuenta que `const` solo previene la reasignación del valor de la variable, pero no impide que el valor en sí mismo sea cambiado si se trata de un objeto o un array. Por ejemplo:

```javascript
const arr = [1, 2, 3];
arr.push(4);
console.log(arr); // Output: [1, 2, 3, 4]
```

`const` en JavaScript es una forma de declarar variables que no pueden ser reasignadas, lo que ayuda a hacer el código más seguro y predecible. Es una buena práctica utilizar `const` para variables que no deberían cambiar y tener en cuenta que si se trata de objetos o arrays, el contenido de la variable aún puede ser modificado.

## `let`

El operador `let` en JavaScript se utiliza para declarar variables locales dentro de un bloque de código. A diferencia del operador `var`, el cual declara variables de forma global o local en una función, el `let` se limita al ámbito en el que se encuentra.

La sintaxis para declarar una variable con `let` es la siguiente:

```javascript
let variable = valor;
```

Por ejemplo, podemos declarar una variable `nombre` con el valor `'Juan'` de la siguiente manera:

```javascript
let nombre = 'Juan';
```

Una de las ventajas de utilizar `let` en lugar de `var` es que evita los problemas de hoisting y permite tener un código más limpio y fácil de entender. Además, al limitar el alcance de las variables, se reducen los posibles errores en el código.

Es importante tener en cuenta que, al igual que con cualquier variable en JavaScript, es recomendable seguir buenas prácticas al utilizar `let`. Por ejemplo, asignar un valor inicial a la variable al declararla, utilizar nombres descriptivos para las variables, y evitar redeclarar una variable ya existente.

El operador `let` en JavaScript es una herramienta poderosa que permite declarar variables locales de forma segura y eficiente. Su uso adecuado puede mejorar la legibilidad y mantenimiento del código, ayudando a evitar posibles errores en el desarrollo de aplicaciones web.

Por todas estas razones, es importante entender el uso y la sintaxis de `let` en JavaScript, para poder aprovechar al máximo sus beneficios y escribir un código más robusto y eficiente.

## `const`

En JavaScript, la palabra clave `const` se utiliza para declarar una constante, es decir, una variable cuyo valor no puede ser modificado una vez que se le asigna un valor inicial. Esto significa que una vez que se ha asignado un valor a una constante, no se puede cambiar su valor más adelante en el código.

La sintaxis para declarar una constante en JavaScript es la siguiente:

```javascript
const nombreDeLaConstante = valor;
```

Por ejemplo, si queremos declarar una constante con el valor de PI, podemos hacerlo de la siguiente manera:

```javascript
const PI = 3.14159;
```

Es importante tener en cuenta que al declarar una constante con `const`, el valor inicial debe asignarse obligatoriamente al momento de la declaración. No se pueden declarar constantes sin asignarles un valor inicial.

La utilización de constantes en JavaScript es una práctica recomendada siempre que se necesite un valor que no deba cambiar a lo largo del programa. Esto ayuda a prevenir errores de programación y mejora la legibilidad del código, ya que hace evidente que se trata de un valor constante que no debe modificarse.

Además de `const`, en JavaScript también se puede utilizar la palabra clave `let` para declarar variables que pueden ser modificadas posteriormente en el código. Es importante elegir el tipo de declaración (const o let) dependiendo de si se necesita o no que el valor de la variable sea constante.

`const` en JavaScript se utiliza para declarar constantes cuyo valor no cambiará a lo largo del programa, lo cual ayuda a mejorar la claridad y la seguridad en el código. Es una buena práctica utilizar constantes para valores que no deberían modificarse, y siempre es recomendable seguir las convenciones de nomenclatura al declararlas.

`const`, `let` y `var` son tres formas de declarar variables en JavaScript. Cada una de ellas tiene sus propias características y se utiliza en diferentes situaciones dependiendo de lo que se necesite.

## **Diferencias**

- **`var`**: Es la forma antigua de declarar variables en JavaScript, ha sido reemplazado por `let` y `const`. La principal diferencia es que `var` tiene un alcance de función, lo que significa que la variable declarada con `var` estará disponible en toda la función donde se declaró.

- **`let`**: Es una forma más moderna de declarar variables en JavaScript. A diferencia de `var`, el alcance de `let` es de bloque, lo que significa que la variable declarada con `let` estará disponible solo dentro del bloque donde se declaró.

- **`const`**: Es similar a `let`, pero la diferencia es que una vez que se asigna un valor a una variable declarada con `const`, no se puede reasignar. Es decir, la variable se vuelve inmutable. Sin embargo, esto no significa que el valor en sí mismo sea inmutable, solo que la variable no puede apuntar a otro valor.

## **Sintaxis**

### 1. `var`
```javascript
var variable = "Hola Mundo";
```

### 2. `let`
```javascript
let variable = "Hola Mundo";
```

### 3. `const`
```javascript
const PI = 3.1416;
```

## **Buenas prácticas**

- **Siempre preferir `const` sobre `let`**: Siempre es recomendable declarar variables con `const`, a menos que sepas que el valor de la variable va a cambiar en algún momento. De esta manera, se evitan errores involuntarios de reasignación.

- **Evitar usar `var`**: Es recomendable dejar de lado el uso de `var` y utilizar `let` o `const` en su lugar. Esto evita problemas con el alcance de las variables.

## **Por qué se utilizan**

- **`var`**: Aunque ha sido reemplazado por `let` y `const`, todavía se puede encontrar en código antiguo. Pero en nuevos desarrollos, no tiene mucho sentido utilizarlo.

- **`let`**: Se utiliza cuando se necesita una variable que pueda cambiar su valor y solo se necesita dentro de un bloque específico.

- **`const`**: Se utiliza cuando se quiere garantizar que una variable no cambie su valor a lo largo del programa, es decir, cuando se quiere crear una constante.

En resumen, `const` se utiliza para valores que nunca cambiarán, `let` se utiliza para variables que necesitan cambiar y `var` es una forma obsoleta de declarar variables. Es importante elegir la forma correcta de declarar variables dependiendo de la necesidad específica en cada situación.

# ¿Qué es una función de flecha?

Una función de flecha es una característica introducida en ECMAScript 6 (también conocido como ES6 o ES2015) que permite definir funciones de una manera más concisa y clara en comparación con las funciones tradicionales en JavaScript. Las funciones de flecha son una alternativa a las funciones anónimas y son especialmente útiles en el manejo de eventos, operaciones asíncronas y funciones de orden superior.

En términos más técnicos, una función de flecha es una expresión que tiene una sintaxis más corta que una función tradicional. Se define utilizando la sintaxis () => {}, donde los paréntesis incluyen los parámetros de la función y las llaves contienen el cuerpo de la función. 
```
let func = (arg1, arg2, ..., argN) => expression;

```
Esto crea una función `func` que acepta los parámetros `arg1..argN`, luego evalúa la `expression` del lado derecho mediante su uso y devuelve su resultado.

En otras palabras, es la versión más corta de:
```
let func = function(arg1, arg2, ..., argN) {
  return expression;
};
```
Veamos un ejemplo concreto:
```
let sum = (a, b) => a + b;

/* Esta función de flecha es una forma más corta de:

let sum = function(a, b) {
  return a + b;
};
*/

alert( sum(1, 2) ); // 3
```
Como puedes ver, `(a, b) => a + b` significa una función que acepta dos argumentos llamados `a` y `b`. Tras la ejecución, evalúa la expresión `a + b` y devuelve el resultado.

Si solo tenemos un argumento, se pueden omitir paréntesis alrededor de los parámetros, lo que lo hace aún más corto.

Por ejemplo:
```
let double = n => n * 2;
// Más o menos lo mismo que: let double = function(n) { return n * 2 }

alert( double(3) ); // 6
```
Si no hay parámetros, los paréntesis estarán vacíos; pero deben estar presentes:
```
let sayHi = () => alert("¡Hola!");

sayHi();
```
Las funciones de flecha se pueden usar de la misma manera que las expresiones de función.

Por ejemplo, para crear dinámicamente una función:
```
let age = prompt("What is your age?", 18);

let welcome = (age < 18) ?
  () => alert('¡Hola!') :
  () => alert("¡Saludos!");

welcome();
```
Las funciones de flecha pueden parecer desconocidas y poco legibles al principio, pero eso cambia rápidamente a medida que los ojos se acostumbran a la estructura.

Son muy convenientes para acciones simples de una línea, cuando somos demasiado flojos para escribir muchas palabras.

## Funciones de flecha multilínea

Las funciones de flecha que estuvimos viendo eran muy simples. Toman los parámetros a la izquierda de `=>`, los evalúan y devuelven la expresión del lado derecho.

A veces necesitamos una función más compleja, con múltiples expresiones o sentencias. En ese caso debemos encerrarlos entre llaves. La diferencia principal es que las llaves necesitan usar un `return` para devolver un valor (tal como lo hacen las funciones comunes).

Como esto:
```
let sum = (a, b) => {  // la llave abre una función multilínea
  let result = a + b;
  return result; // si usamos llaves, entonces necesitamos un "return" explícito
};

alert( sum(1, 2) ); // 3
```

## Resumen

Las funciones de flecha son útiles para acciones simples, especialmente las de una sola línea. Vienen en dos variantes:

1. Sin llaves: `(...args) => expression` – el lado derecho es una expresión: la función la evalúa y devuelve el resultado. Pueden omitirse los paréntesis si solo hay un argumento, por ejemplo `n => n*2`.
1. Con llaves: `(...args) => { body }` – las llaves nos permiten escribir varias declaraciones dentro de la función, pero necesitamos un `return` explícito para devolver algo.

# ¿Qué es la deconstrucción de variables?

La deconstrucción de variables es una técnica utilizada en programación que permite extraer los valores de un objeto u array y asignarlos a variables individuales de forma más concisa y legible. Esta técnica es especialmente útil en lenguajes de programación modernos como JavaScript, Python o Ruby, donde se pueden asignar múltiples variables en una sola declaración.

La sintaxis de la deconstrucción de variables varía ligeramente dependiendo del lenguaje de programación que se esté utilizando. En JavaScript, por ejemplo, se puede utilizar la sintaxis de llaves ({}) para extraer los valores de un objeto:

```javascript
const persona = { nombre: 'Juan', edad: 25 };
const { nombre, edad } = persona;

console.log(nombre); // Juan
console.log(edad); // 25
```

En Python, la deconstrucción de variables se realiza utilizando la sintaxis de corchetes ([]):

```python
persona = {'nombre': 'María', 'edad': 30}
nombre, edad = persona.values()

print(nombre)  # María
print(edad)  # 30
```

La deconstrucción de variables es una técnica muy útil en programación funcional y desestructuración de datos, ya que permite simplificar el código y hacerlo más legible. Además, facilita la reutilización de datos en diferentes partes del código y mejora la modularidad del programa.

Algunas buenas prácticas al utilizar la deconstrucción de variables incluyen dar nombres descriptivos a las variables extraídas, y evitar el uso excesivo de esta técnica en una sola declaración para no complicar el código. También es importante asegurarse de que el objeto o array del que se están extrayendo las variables tenga la estructura adecuada para evitar errores.

## Desestructuración Básica de Arreglos

Si queremos extraer datos de un arreglo, es bastante sencillo usando la sintaxis de desestructuración.

Tomando como referencia el primer ejemplo. En lugar de pasar por ese proceso repetitivo, haríamos esto:
```
let introduccion = ["Hola", "Yo" , "soy", "Sarah"];;
let [saludo, pronombre] = introduccion;

console.log(saludo); // "Hola"
console.log(pronombre); // "Yo"
```
También podemos lo siguiente, y conseguir el mismo resultado:
```
let [saludo, pronombre] = ["Hola", "Yo" , "soy", "Sarah"];

console.log(saludo); // "Hola"
console.log(pronombre); // "Yo"
```

### Declarando Variables antes de la Asignación

Las variables se pueden declarar antes de ser asignadas de esta manera:
```
let saludo, pronombre;
[saludo, pronombre] = ["Hola", "Yo" , "soy", "Sarah"];

console.log(saludo); // "Hola"
console.log(pronombre); // "Yo"
```
Observa que las variables se establecen de izquierda a derecha. Así que la primera variable obtiene el primer elemento del arreglo, la segunda variable obtiene el segundo elemento, y así sucesivamente.

### Omitiendo elementos en un Arreglo

¿Qué pasa si queremos obtener el primer y último elemento de nuestro arreglo en lugar del primero y el segundo, y queremos asignar solo dos variables? Esto también se puede hacer. Fíjate en el siguiente ejemplo:
```
let [saludo,,,nombre] = ["Hola", "Yo" , "soy", "Sarah"];

console.log(saludo); // "Hola"
console.log(nombre); // "Sarah"
```
¿Qué acaba de suceder?

Pon atención al lado izquierdo de la asignación de variables del arreglo. Observa que en lugar de tener solo una coma, tenemos tres. El separador de coma se utiliza para omitir valores en un arreglo. Por lo que, si deseas omitir un elemento en un arreglo, usa comas.

Veamos otro ejemplo. Si queremos saltar el primer y tercer elemento de la lista. ¿Cómo lo haríamos?
```
let [,pronombre,,nombre] = ["Hola", "Yo" , "soy", "Sarah"];

console.log(pronombre); // "Yo"
console.log(nombre); // "Sarah"
```
Como ves, el separador de comas es el que hace la magia. Entonces, si queremos omitir todos los elementos, simplemente hacemos esto:
```
let [,,,,] = ["Hola", "Yo" , "soy", "Sarah"];
```

### Asignando el resto de un arreglo

¿Qué sucede si queremos asignar parte del arreglo a variables y el resto de elementos de dicho arreglo a otra variable en particular? En ese caso, haríamos esto:
```
let [saludo, ...introduccion] = ["Hola", "Yo" , "soy", "Sarah"];

console.log(saludo); // "Hola"
console.log(introduccion); // ["Yo", "soy", "Sarah"]
```
Utilizando este patrón, puedes desempacar y asignar la parte restante de un arreglo a una variable.

### Desestructuración con Funciones

También podemos extraer datos de un arreglo devuelto por una función. Digamos que tenemos una función que devuelve un arreglo como el del siguiente ejemplo:
```
function obtenerArreglo() {
    return ["Hola", "Yo" , "soy", "Sarah"];
} 

let [saludo, pronombre] = obtenerArreglo();

console.log(saludo); // "Hello"
console.log(pronombre); // "I"
```
Como puedes observar, obtenemos los mismos resultados.

### Usando Valores Predeterminados

Los valores predeterminados se pueden asignar a las variables en caso de que el valor extraído del arreglo sea undefined:
```
let [saludo = "hey", nombre = "Sarah"] = ["Hola"];

console.log(greeting); // "Hola"
console.log(name); // "Sarah"
```
Por lo tanto, nombre se vuelve "Sarah" porque no está definido en el arreglo.

### Intercambiando Valores mediante Desestructuración
Una cosa más. Podemos usar la desestructuración para intercambiar los valores de las variables:
```
let a = 3;
let b = 6;

[a, b] = [b, a];

console.log(a); // 6
console.log(b); // 3
```

## Desestructuración de Objetos

Primero, veamos por qué es necesaria la desestructuración de objetos.

Digamos que queremos extraer datos de un objeto y asignarlos a nuevas variables. Antes de ES6, ¿cómo se haría esto?
```
let persona = {
    nombre: "Sarah", 
    pais: "Nigeria", 
    trabajo: "Desarrollador"
};

let nombre = persona.nombre;
let pais = persona.pais;
let trabajo = persona.trabajo;

console.log(nombre); // "Sarah"
console.log(pais); // "Nigeria"
console.log(trabajo); // "Desarrollador"
```
Observa lo tedioso que es extraer todos los datos. Tenemos que hacer lo mismo repetidamente. Por suerte, la desestructuración de ES6 provee una solución. Saltemos directamente a ella.

### Desestructuración Básica de Objetos
Repitamos el ejemplo anterior con ES6. En lugar de asignar valores uno por uno, podemos usar el objeto de la izquierda para extraer los datos:
```
let persona = {
    nombre: "Sarah", 
    pais: "Nigeria", 
    trabajo: "Desarrollador"
};

let {nombre, pais, trabajo} = persona;

console.log(nombre); // "Sarah"
console.log(pais); // "Nigeria"
console.log(trabajo); // "Desarrollador"
```
Obtendrás los mismos resultados. También es válido asignar variables a un objeto que no ha sido declarado:
```
let {nombre, pais, trabajo} = {
    nombre: "Sarah", 
    pais: "Nigeria", 
    trabajo: "Desarrollador"
};

console.log(nombre); // "Sarah"
console.log(pais); // "Nigeria"
console.log(trabajo); // "Desarrollador"
```

### Declarando Variables antes de ser asignadas
Las variables en los objetos se pueden declarar antes de asignarlas con desestructuración. Probemos eso:
```
let persona = {
    nombre: "Sarah", 
    pais: "Nigeria", 
    trabajo: "Desarrollador"
}; 

let nombre, pais, trabajo;

{nombre, pais, trabajo} = persona;

console.log(nombre); // Error : "Unexpected token ="
```
Espera, ¿qué acaba de pasar? Oh, nos olvidamos de agregar `()` antes de las llaves.

Los paréntesis  `( ) `alrededor de la asignación es una sintaxis requerida cuando se usa la desestructuración literal de un objeto sin una declaración. Esto se debe a que `{}` en el lado izquierdo se considera un bloque y no un objeto literal. Aquí te muestro la forma correcta de hacerlo:
```
let persona = {
    nombre: "Sarah", 
    pais: "Nigeria", 
    trabajo: "Desarrollador"
}; 

let nombre, pais, trabajo;

({nombre, pais, trabajo} = persona);

console.log(nombre); // "Sarah"
console.log(trabajo); // "Desarrollador"
```
También es importante tener en cuenta que al usar esta sintaxis, los paréntesis `()` deben ir precedido de un punto y coma. De lo contrario, podría usarse para ejecutar una función de la línea anterior.

Observa como las variables del objeto en el lado izquierdo deben tener el mismo nombre que una clave de propiedad en el objeto` persona`. Si los nombres son diferentes, obtendremos `undefined`:
```
let persona = {
    nombre: "Sarah", 
    pais: "Nigeria", 
    trabajo: "Desarrollador"
};

let {nombre, amigos, trabajo} = persona;

console.log(nombre); // "Sarah"
console.log(amigos); // undefined
```
Pero si queremos usar un nuevo nombre de variable, bueno, también podemos hacerlo.

### Usando un nuevo Nombre de Variable

Si queremos asignar valores de un objeto a una nueva variable en lugar de usar el nombre de la propiedad, podemos hacer esto:
```
let persona = {
    nombre: "Sarah", 
    pais: "Nigeria", 
    trabajo: "Desarrollador"
};

let {nombre: foo, trabajo: bar} = persona;

console.log(foo); // "Sarah"
console.log(bar); // "Desarrollador"
```
Entonces, los valores extraídos son pasados a las nuevas variables foo y bar.

### Usando Valores Predeterminados

Los valores predeterminados también se pueden usar en la desestructuración de objetos, en el caso de que una variable del objeto que se quiere extraer datos esté `undefined`:
```
let persona = {
    nombre: "Sarah", 
    pais: "Nigeria", 
    trabajo: "Desarrollador"
};

let {nombre = "miNombre", amiga = "Annie"} = persona;

console.log(nombre); // "Sarah"
console.log(amiga); // "Annie"
```
Entonces, si el valor no es indefinido (undefined), la variable almacena el valor extraído del objeto como en el caso de `nombre`. De lo contrario, usará el valor predeterminado como lo hizo con `amiga`.

También podemos establecer valores predeterminados cuando asignamos valores a una nueva variable:
```
let persona = {
    nombre: "Sarah", 
    pais: "Nigeria", 
    trabajo: "Desarrollador"
};

let {name: foo = "miNombre", amiga: bar = "Annie"} = persona;

console.log(foo); // "Sarah"
console.log(bar); // "Annie"
```
Aquí `nombre` se extrajo de `persona` y se asignó a una variable diferente. `amiga`, por otro lado, estaba `undefined` en `persona`, por lo que a la nueva variable `bar`  se le asignó el valor predeterminado.

### Nombre de Propiedad Calculado

El nombre de propiedad calculado es otra funcionalidad de objectos literales que también funciona al desestructurar. Puedes especificar el nombre de una propiedad a través de una expresión si la pones entre corchetes:
```
let prop = "nombre";

let {[prop] : foo} = {
    nombre: "Sarah", 
    pais: "Nigeria", 
    trabajo: "Desarrollador"
};

console.log(foo); // "Sarah"
```
### Combinando Arreglos con Objetos

Las arreglos también se pueden usar con objetos en la desestructuración de objetos:
```
let persona = {
    nombre: "Sarah", 
    pais: "Nigeria", 
    amigas: ["Annie", "Becky"],
};

let {nombre: foo, amigas: bar} = persona;

console.log(foo); // "Sarah"
console.log(bar); // ["Annie", "Becky"]
```
### Anidamiento en la Desestructuración de Objetos

Los objetos también se pueden anidar al desestructurar:
```
let persona = {
    nombre: "Sarah",
    lugar: {
        pais: "Nigeria", 
        ciudad: "Lagos" 
    }, 
    amigas : ["Annie", "Becky"]
};

let {
  nombre: foo,
  lugar: { pais: bar, ciudad: x },
} = persona;

console.log(foo); // "Sarah"
console.log(bar); // "Nigeria"
```
### Resto (...rest) en la Desestructuración de Objetos

La sintaxis de resto también se puede utilizar para recopilar claves de propiedad que aún no han sido asignadas durante la desestructuración. Dichas claves y sus valores se copian en un nuevo objeto:
```
let persona = {
  nombre: "Sarah",
  pais: "Nigeria",
  trabajo: "Desarrollador",
  amigas: ["Annie", "Becky"],
};

let { nombre, amigas, ...otras } = persona;

console.log(nombre); // "Sarah"
console.log(amigas); // ["Annie", "Becky"]
console.log(otras); // {pais: "Nigeria", trabajo: "Desarrollador"}
```
Aquí, las propiedades restantes cuyas claves no formaban parte de los nombres de variable enumerados se asignaron a la variable `otras`. La sintaxis de resto (rest) en el ejemplo es `...otras`. Cuyo nombre `otras` se puede cambiar por cualquiera de tu preferencia.

Una última cosa – veamos cómo se puede usar la Desestructuración de Objetos en funciones.

### Desestructuración de Objetos y Funciones

La Desestructuración de Objetos se puede utilizar para asignar parámetros a funciones:
```
function persona({ nombre: x, trabajo: y } = {}) {
  console.log(x);
}

persona({ nombre: "Michelle" }); // "Michelle"
persona(); // undefined
persona(amiga); // Error : amiga is not defined
```
Observa los `{}` en el lado derecho de los parámetros del objecto. Nos permite llamar a la función sin pasar ningún argumento. Por eso recibimos `undefined`. Si lo eliminamos, obtendremos un mensaje de error.

También podemos asignar valores predeterminados a los parámetros:
```
function person({ nombre: x = "Sarah", trabajo: y = "Desarrollador" } = {}) {
  console.log(x);
}

person({ nombre }); // "Sarah"
```
Como hemos podido ver, se pueden hacer un montón de cosas con la Desestructuración de Arreglos y Objectos.

# ¿Qué hace el operador de extensión en JS?

![banner_javascript](https://github.com/krylchuk/Checkpoint_7_images/blob/main/banner_javascript.png)

El spread operator u Operador de expansión, también conocido como ‘los tres puntos `(…)`, es un operador incorporado por ECMAScript 6, permite que una expresión sea expandida donde se esperan múltiples argumentos o elementos.

Vamos con ejemplos de una vez. Para los ejemplos usaré [Repl.it](https://repl.it/languages/javascript), que es un IDE, editor, compilador, intérprete y REPL en línea (no necesitas instalar nada).

Si declaramos un array y lo imprimimos, este se verá como tal (un array):

![spread_operator_ejemplo](https://github.com/krylchuk/Checkpoint_7_images/blob/main/01_ejayo_spread_operator_ejemplo.png)

Si aplicamos el Spread Operador al imprimir, obtendremos cada valor por separado:

![spread_operator_ejemplo-1](https://github.com/krylchuk/Checkpoint_7_images/blob/main/02_ejayo_spread_operator_ejemplo-1.png)

¿Cuánto usarlo? A continuación unos ejemplos.

//Enviar elementos en un array a una función

## Añadir un array a otro array

Por ejemplo tenemos dos arrays, el primero llamado aula con 3 alumnos y un segundo array con 2 alumnos. Si queremos agregar los 2 alumnos al aula, podríamos usar push:

![ejayo_spread_operator_ejemplo.png](https://github.com/krylchuk/Checkpoint_7_images/blob/main/03_ejayo_spread_operator_ejemplo.png)

Si los alumnos a agregar son varios podrías pensar en un bucle para recorrerlo y con un push en cada iteración agregarlo a la clase.

Pero podemos simplicar usando el `Spread Operator`, quedando más fácil:

![ejayo_spread_operator_ejemplo](https://github.com/krylchuk/Checkpoint_7_images/blob/main/04_ejayo_spread_operator_ejemplo.png)

Claro que no siempre tendrás que usar el push para añadir un array dentro de otro, eso lo podrás aplicar de acuerdo a tu necesidad. Por ejemplo en este otro ejemplo sencillo:

![ejayo_spread_operator_ejemplo.](https://github.com/krylchuk/Checkpoint_7_images/blob/main/05_ejayo_spread_operator_ejemplo.png)

## Concatenar arrays

Generalmente usamos la función ‘concat‘ para concatenar arrays, pero con el spread operator también podemos realizar una concatenación. En el siguiente ejemplo defino 2 array, luego en un tercer array llamado arrCon los concatenamos:

![ejayo_spread_operator_ejemplo](https://github.com/krylchuk/Checkpoint_7_images/blob/main/06_ejayo_spread_operator_ejemplo.png)

Para crear una copia o clonar también podemos usar el spread operator:

![ejayo_spread_operator_ejemplo](https://github.com/krylchuk/Checkpoint_7_images/blob/main/07_ejayo_spread_operator_ejemplo.png)

## Enviar parámetros indefinidos a una función

Para este ejemplo usaré la librería `Math`.

Para este ejemplo imaginemos que tenemos un array de números el cual no conocemos la cantidad de elementos o longitud, y queremos obtener el mínimo, tal vez lo primero que podemos pensar es aplicar la función `apply`:

![ejayo_spread_operator_ejemplo.](https://github.com/krylchuk/Checkpoint_7_images/blob/main/09_1_ejayo_spread_operator_ejemplo.png)


Pero la tarea se hace más fácil con el operador de expansión:

![spread_operator_ejemplo](https://github.com/krylchuk/Checkpoint_7_images/blob/main/09_2_ejayo_spread_operator_ejemplo.png)

## Eliminar elementos duplicados

Algo tan simple como eliminar elementos duplicados nos solía hacer gastar algunas líneas de código más, hacíamos un bucle para ir comparando y finalmente obtener el (o los) duplicado. Con el operador de expansión se nos hace más fácil, para ello debemos echar mano del objeto `Set`.

Primero apliquemos directamente Set al array, veremos que nos devuelve un objeto (observa que el resultado en la pantalla negra es tipo Set):

![ejayo_spread_operator_ejemplo](https://github.com/krylchuk/Checkpoint_7_images/blob/main/10_1_ejayo_spread_operator_ejemplo.png)

Pero si queremos que el resultado sea un array, aplicamos spread operator al Set, preste atención que ahora todo lo ponemos entre corchetes ([]) y ponemos los tres puntos antes del new Set:


## También aplica para objetos

![ejayo_spread_operator_ejemplo](https://github.com/krylchuk/Checkpoint_7_images/blob/main/10_1_ejayo_spread_operator_ejemplo.png)

Como puedes ver este nuevo operador nos va ser de mucha ayuda.

# ¿Qué es la programación orientada a objetos?

La programación orientada a objetos en JavaScript es un paradigma de programación que se basa en el uso de objetos para modelar y manipular los datos y el comportamiento de un programa. En este enfoque, los objetos son entidades que contienen datos y funciones que actúan sobre esos datos.

En JavaScript, los objetos son una parte fundamental del lenguaje y están presentes en todas partes. Los objetos en JavaScript se definen utilizando la sintaxis de llaves y pares clave-valor. Por ejemplo, un objeto que representa a una persona podría tener las propiedades `nombre` y `edad`:

```javascript
let persona = {
  nombre: 'Juan',
  edad: 30
};
```

Además de definir objetos de forma literal como en el ejemplo anterior, en JavaScript también se pueden crear objetos utilizando funciones constructoras o clases. Por ejemplo, se puede definir una clase `Persona` con un constructor que inicialice las propiedades `nombre` y `edad`:

```javascript
class Persona {
  constructor(nombre, edad) {
    this.nombre = nombre;
    this.edad = edad;
  }
}
```

Una vez definida la clase `Persona`, se pueden crear instancias de esta clase utilizando la palabra clave `new`:

```javascript
let juan = new Persona('Juan', 30);
```

La programación orientada a objetos en JavaScript se utiliza principalmente para organizar y estructurar el código de una manera que sea más fácil de entender, mantener y ampliar. Al encapsular los datos y el comportamiento en objetos, se pueden crear abstracciones que simplifiquen la resolución de problemas complejos y promuevan la reutilización de código.

Algunas buenas prácticas a la hora de programar en JavaScript orientado a objetos incluyen seguir los principios de encapsulamiento, herencia y polimorfismo, así como utilizar patrones de diseño como el patrón de módulo y el patrón de constructor.

la programación orientada a objetos en JavaScript es una técnica poderosa y versátil que permite crear código más modular, robusto y mantenible. Su uso es fundamental en el desarrollo de aplicaciones web modernas y su dominio puede marcar la diferencia entre un código de calidad y uno que resulte difícil de mantener y escalar.

## La base de la POO en JavaScript

La POO en JavaScript se basa en la creación de clases, que son plantillas para la creación de objetos. Las clases se definen utilizando la sintaxis de la declaración de clase introducida en ECMAScript 2015.

En este ejemplo, creamos una clase llamada Persona. La clase tiene un constructor que acepta dos parámetros: `nombre` y `edad`. Estos parámetros nos permiten establecer el nombre y la edad de cada instancia de la clase.
```
	class Persona {
  constructor(nombre, edad) {
    this.nombre = nombre
    this.edad = edad
  }
 
  saludar() {
    console.log(`Hola, mi nombre es ${this.nombre} y tengo ${this.edad} años.`)
  }
}
```
El constructor de la clase asigna los valores de los parámetros a las propiedades correspondientes de la instancia utilizando la sintaxis `this.nombre = nombre y this.edad = edad`.

Además del constructor, la clase Persona también tiene un método llamado `saludar()`. Este método muestra un mensaje por consola utilizando los valores de las propiedades nombre y edad de la instancia.
```
const persona1 = new Persona("Juan", 25)
persona1.saludar() // ¡Hola! Mi nombre es Juan y tengo 25 años.
 
const persona2 = new Persona("María", 30)
persona2.saludar() // ¡Hola! Mi nombre es María y tengo 30 años.
```
En el ejemplo anterior, creamos dos instancias de la clase Persona utilizando el operador new. Luego, llamamos al método `saludar()` en cada instancia, lo que muestra un mensaje personalizado en la consola con el nombre y la edad de cada persona.

La clase `Persona` es un ejemplo básico de cómo crear una estructura de objeto reutilizable en JavaScript. A medida que avances en tu conocimiento de JavaScript, podrás agregar más propiedades y métodos a la clase para expandir su funcionalidad y hacerla aún más útil en tus aplicaciones.

## Encapsulamiento

El encapsulamiento permite proteger los datos y ocultar su implementación interna. En JavaScript, puedes utilizar una convención de nomenclatura o técnicas de encapsulamiento para indicar que el atributo es privado, pero el acceso no será restringido.

Por ejemplo, podrías nombrar la variable como `_saldo` para indicar que es un miembro privado, aunque no esté técnicamente protegido de accesos externos.
```
class CuentaBancaria {
  constructor() {
    this._saldo = 0
  }
 
  depositar(cantidad) {
    this._saldo += cantidad
  }
 
  retirar(cantidad) {
    if (cantidad <= this._saldo) {
      this._saldo -= cantidad
    } else {
      console.log("Saldo insuficiente.")
    }
  }
 
  obtenerSaldo() {
    return this._saldo
  }
}
 
let cb = new CuentaBancaria()
 
cb.depositar(1500)
cb.retirar(1000)
 
console.log(cb.obtenerSaldo()) // 500
```

En este caso, el uso del prefijo `_` en `this._saldo` indica que es un miembro privado, pero es importante destacar que esto no impide el acceso directo desde fuera de la clase. Es una convención de nomenclatura utilizada para indicar que el atributo es considerado como privado y se espera que se acceda a través de los métodos públicos de la clase.

# Polimorfismo

En JavaScript, podemos lograr el polimorfismo utilizando la técnica de sobreescritura de métodos, es una característica de la herencia que nos permite redefinir un método en una clase derivada para proporcionar una implementación específica.

Cuando una clase derivada tiene un método con el mismo nombre que un método en la clase base, el método de la clase derivada reemplaza al de la clase base. Esto significa que al llamar al método en un objeto de la clase derivada, se ejecutará la implementación específica de esa clase, en lugar de la implementación de la clase base.
```
class Animal {
  hacerSonido() {
    console.log("El animal hace un sonido.")
  }
}
 
class Perro extends Animal {
  hacerSonido() {
    console.log("El perro ladra: ¡Guau, guau!")
  }
}
 
class Gato extends Animal {
  hacerSonido() {
    console.log("El gato maulla: ¡Miau, miau!")
  }
}
 
const animal1 = new Perro()
const animal2 = new Gato()
 
animal1.hacerSonido() // El perro ladra: ¡Guau, guau!
animal2.hacerSonido() // El gato maulla: ¡Miau, miau!
```
En el ejemplo anterior, hemos definido la clase base `Animal` y las clases derivadas `Perro` y `Gato`. Ambas clases derivadas tienen su propia implementación del método `hacerSonido()`. Cuando creamos instancias de las clases Perro y Gato y llamamos al método `hacerSonido()`, se ejecutará la implementación correspondiente de cada clase.

Este comportamiento de sobreescritura de métodos nos permite lograr el polimorfismo, ya que podemos tratar los objetos de las clases derivadas como objetos de la clase base y llamar a los métodos correspondientes, y la ejecución se realizará de manera polimórfica, es decir, se utilizará la implementación específica de cada objeto.

El polimorfismo en JavaScript nos permite escribir código más flexible y extensible, ya que podemos trabajar con diferentes objetos de clases derivadas utilizando una interfaz común proporcionada por la clase base. Esto facilita la reutilización de código y nos permite diseñar estructuras más escalables y modulares.

## Abstracción

La abstracción consiste en definir clases abstractas o interfaces para establecer comportamientos comunes entre varias clases. En JavaScript, no hay soporte nativo para clases abstractas o interfaces, pero podemos simularlos utilizando convenciones de nomenclatura y documentación. Por ejemplo:
```
class Vehiculo {
  // Método abstracto simulado
  conducir() {
    throw new Error("Método conducir() debe ser implementado.")
  }
}
 
class Automovil extends Vehiculo {
  conducir() {
    console.log("Conduciendo el automóvil.")
  }
}
 
class Motocicleta extends Vehiculo {
  conducir() {
    console.log("Conduciendo la motocicleta.")
  }
}
 
let elVehiculo = new Vehiculo()
let elAutomovil = new Automovil()
let laMotocicleta = new Motocicleta()
 
elAutomovil.conducir() // Conduciendo el automóvil.
laMotocicleta.conducir() // Conduciendo la motocicleta.
elVehiculo.conducir() // Error: Método conducir() debe ser implementado.
```
La clase `Vehiculo` se define como una clase abstracta mediante la definición de un método `conducir()` sin una implementación concreta. Al marcar este método con la palabra clave `throw new Error`, indicamos que cualquier intento de llamar a este método directamente en la clase abstracta o en una instancia de la clase abstracta resultará en un error. Esto sirve como una señal para las clases derivadas de que deben implementar este método de forma obligatoria.

En JavaScript no se producirá un error al intentar crear una instancia de una clase abstracta, ya que no hay soporte nativo para clases abstractas. La instancia se creará sin problemas, pero es importante tener en cuenta que la intención detrás de marcar una clase como abstracta es indicar que no se debe crear una instancia directamente de ella.

Esta simulación de clases abstractas en JavaScript nos permite establecer un contrato entre la clase abstracta y las clases derivadas, asegurando que las clases derivadas implementen los comportamientos requeridos. Esto nos brinda un nivel de abstracción y flexibilidad en nuestro código, al definir comportamientos comunes en una clase abstracta y permitir que las clases derivadas agreguen funcionalidades adicionales según sea necesario.

## En conclusión
La Programación Orientada a Objetos en JavaScript te proporciona una forma estructurada y modular de escribir código. A través de la creación de clases, herencia, encapsulamiento, polimorfismo y abstracción, puedes desarrollar aplicaciones más flexibles, mantenibles y escalables.

# ¿Qué es una promesa en JS?

Una promesa en JavaScript es un objeto que representa un valor que puede estar disponible de forma asíncrona en el futuro. Las promesas son utilizadas para manejar operaciones asincrónicas de una manera más fácil y más limpia que el uso de callbacks.

Las promesas tienen tres estados posibles: pendiente, cumplida o rechazada. Cuando una promesa se crea, está en estado pendiente. Una vez que la operación asíncrona se completa con éxito, la promesa se cumple y se devuelve el valor deseado. Si la operación asíncrona falla, la promesa se rechaza y se devuelve un motivo de error.

## Sintaxis

La sintaxis del constructor para un objeto promesa es:
```
let promise = new Promise(function(resolve, reject) {
  // Ejecutor (el código productor, "cantante")
});
```
La función pasada a `new Promise` se llama ejecutor. Cuando se crea `new Promise`, el ejecutor corre automáticamente. Este contiene el código productor que a la larga debería producir el resultado. En términos de la analogía anterior: el ejecutor es el “cantante”.

Sus argumentos `resolve` y `reject` son callbacks proporcionadas por el propio JavaScript. Nuestro código solo está dentro del ejecutor.

Cuando el ejecutor obtiene el resultado (más tarde o más temprano, eso no importa), debe llamar a una de estas dos callbacks:

* `resolve(value)` – resuelto: si el trabajo finalizó con éxito, con el resultado `value`.
* `reject(error)` – rechazado: si ocurrió un error, con un objeto `error`.
Para resumir: el ejecutor corre automáticamente e intenta realizar una tarea. Cuando termina con el intento, llama a `resolve` si fue exitoso o `reject` si hubo un error.

El objeto `promise` devuelto por el constructor `new Promise` tiene estas propiedades internas:

* `state` – inicialmente "`pendiente`"; luego cambia a "`cumplido`" cuando se llama a `resolve`, o a "`rechazado`" cuando se llama a `reject`.
* `result` – inicialmente `undefined`; luego cambia a `valor` cuando se llama a `resolve(valor)`, o a `error` cuando se llama a `reject(error)`.

## Buenas prácticas

- Siempre es buena práctica manejar tanto el caso de la promesa cumplida como el caso de la promesa rechazada utilizando los métodos ``then`` y ``catch`` respectivamente.
- Encadenar varias promesas utilizando el método ``then`` puede hacer que el código sea más legible y mantenible.
- Evitar encadenar demasiadas promesas anidadas para evitar el problema conocido como "callback hell".

## Consumidores: then y catch
Un objeto Promise sirve como enlace entre el ejecutor (el “código productor” o el “cantante”) y las funciones consumidoras (los “fanáticos”), que recibirán un resultado o un error. Las funciones de consumo pueden registrarse (suscribirse) utilizando los métodos `.then` y `.catch`.

### then

El más importante y fundamental es `.then`.

La sintaxis es:
```
promise.then(
  function(result) { /* manejar un resultado exitoso */ },
  function(error) { /* manejar un error */ }
);
```
El primer argumento de `.then` es una función que se ejecuta cuando se resuelve la promesa y recibe el resultado.

El segundo argumento de `.then` es una función que se ejecuta cuando se rechaza la promesa y recibe el error.

Por ejemplo, aquí hay una reacción a una promesa resuelta con éxito:
```
let promise = new Promise(function(resolve, reject) {
  setTimeout(() => resolve("hecho!"), 1000);
});

// resolve ejecuta la primera función en .then
promise.then(
  result => alert(result), // muestra "hecho!" después de 1 segundo
  error => alert(error) // no se ejecuta
);
```
La primera función fue ejecutada.

Y en el caso de un rechazo, el segundo:
```
let promise = new Promise(function(resolve, reject) {
  setTimeout(() => reject(new Error("Vaya!")), 1000);
});

// reject ejecuta la segunda función en .then
promise.then(
  result => alert(result), // no se ejecuta
  error => alert(error) // muestra "Error: ¡Vaya!" después de 1 segundo
);
```
Si solo nos interesan las terminaciones exitosas, entonces podemos proporcionar solo un argumento de función para `.then`:
```
let promise = new Promise(resolve => {
  setTimeout(() => resolve("hecho!"), 1000);
});

promise.then(alert); // muestra "hecho!" después de 1 segundo
```
### catch
Si solo nos interesan los errores, entonces podemos usar `null` como primer argumento: `.then(null, errorHandlingFunction)`. O podemos usar `.catch(errorHandlingFunction)`, que es exactamente lo mismo:
```
let promise = new Promise((resolve, reject) => {
  setTimeout(() => reject(new Error("Vaya!")), 1000);
});

// .catch(f) es lo mismo que promise.then(null, f)
promise.catch(alert); // muestra "Error: ¡Vaya!" después de 1 segundo
```
La llamada `.catch(f)` es completamente equivalente a `.then(null, f)`, es solo una forma abreviada.

## Ejemplo de uso

```javascript
function obtenerDatos() {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve('Datos obtenidos');
    }, 2000);
  });
}
obtenerDatos()
  .then((resultado) => {
    console.log(resultado); // Imprime: Datos obtenidos
  })
  .catch((error) => {
    console.error(error);
  });
```

En este ejemplo, creamos una función que devuelve una promesa que se resuelve después de 2 segundos. Luego, utilizamos el método ``then`` para manejar el caso de la promesa cumplida e imprimir el resultado en la consola.

Las promesas en JavaScript son una poderosa herramienta para manejar operaciones asincrónicas de manera más eficiente y legible. Su sintaxis sencilla y su capacidad para manejar tanto casos de éxito como de error las convierten en una opción popular para trabajar con código asíncrono.

# ¿Qué hacen async y await por nosotros?

Existe una sintaxis especial para trabajar con promesas de una forma más confortable, llamada “async/await”. Es sorprendentemente fácil de entender y usar.

## Funciones async
Comencemos con la palabra clave `async`. Puede ser ubicada delante de una función como aquí:
```
async function f() {
  return 1;
}
```
La palabra “async” ante una función significa solamente una cosa: que la función siempre devolverá una promesa. Otros valores serán envueltos y resueltos en una promesa automáticamente.

Por ejemplo, esta función devuelve una promesa resuelta con el resultado de 1; Probémosla:
```
async function f() {
  return 1;
}

f().then(alert); // 1
```
…Podríamos explícitamente devolver una promesa, lo cual sería lo mismo:
```
async function f() {
  return Promise.resolve(1);
}

f().then(alert); // 1
```
Entonces,` async` se asegura de que la función devuelva una promesa, o envuelve las no promesas y las transforma en una. Bastante simple, ¿correcto? Pero no solo eso. Hay otra palabra, `await`, que solo trabaja dentro de funciones `async` y es muy interesante.

## Await

La sintaxis:
```
// funciona solamente dentro de funciones async
let value = await promise;
```
`await` hace que JavaScript espere hasta que la promesa responda y devuelve su resultado.

Aquí hay un ejemplo con una promesa que resuelve en 1 segundo:
```
async function f() {

  let promise = new Promise((resolve, reject) => {
    setTimeout(() => resolve("¡Hecho!"), 1000)
  });

  let result = await promise; // espera hasta que la promesa se resuelva (*)

  alert(result); // "¡Hecho!"
}

f();
```
La ejecución de la función es pausada en la línea `(*)` y se reanuda cuando la promesa responde, con `result` volviéndose su resultado. Entonces el código arriba muestra “¡Hecho!” en un segundo.

Enfaticemos: `await` literalmente suspende la ejecución de la función hasta que se establezca la promesa, y luego la reanuda con el resultado de la promesa. Eso no cuesta ningún recurso de CPU, porque el motor de JavaScript puede hacer otros trabajos mientras tanto: ejecutar otros scripts, manejar eventos, etc.

Es simplemente una sintaxis más elegante para tener el resultado de una promesa que `promise.then`, es más fácil de leer y de escribir.

Tomemos el ejemplo `showAvatar()` del capítulo Encadenamiento de promesas y rescribámoslo usando `async/await`:

1. Necesitaremos reemplazar los llamados `.then` con `await`.
1. También debemos hacer que la función sea `async` para que aquellos funcionen.
```
async function showAvatar() {

  // leer nuestro JSON
  let response = await fetch('/article/promise-chaining/user.json');
  let user = await response.json();

  // leer usuario github
  let githubResponse = await fetch(`https://api.github.com/users/${user.name}`);
  let githubUser = await githubResponse.json();

  // muestra el avatar
  let img = document.createElement('img');
  img.src = githubUser.avatar_url;
  img.className = "promise-avatar-example";
  document.body.append(img);

  // espera 3 segundos
  await new Promise((resolve, reject) => setTimeout(resolve, 3000));

  img.remove();

  return githubUser;
}

showAvatar();
```

## Resumen
El comando `async` antes de una función tiene dos efectos:

1. Hace que siempre devuelva una promesa.
1. Permite que sea usado `await` dentro de ella.
El comando `await` antes de una promesa hace que JavaScript espere hasta que la promesa responda. Entonces:

1. Si es un error, la excepción es generada — lo mismo que si `throw error` fuera llamado en ese mismo lugar.
1. De otro modo, devuelve el resultado.
Juntos proveen un excelente marco para escribir código asincrónico que es fácil de leer y escribir.

Con `async/await` raramente necesitamos escribir `promise.then/catch`, pero aún no deberíamos olvidar que están basados en promesas porque a veces (ej. como en el nivel superior de código) tenemos que usar esos métodos. También `Promise.all` es adecuado cuando esperamos por varias tareas simultáneas.