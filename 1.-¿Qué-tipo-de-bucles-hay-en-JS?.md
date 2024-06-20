## Contenido
* [Bucle For](#For)
* [Bucle While](#While)
* [Bucle do...while](#dowhile)
* [Bucle for...in](#forin)
* [Bucle for...of](#forof)
* [Bucle for...each](#foreach)
* [Bucle anidado/Nested Loop](#Nestedloop)
* [Enlaces de interés](#enlaces)
 

 
<a name="FOR"></a>
### Bucle for
 Se puede agregar condiciones y manipular el proceso de iteración. Se puede agregar condiciones y manipular directamente elementos en una array en lugar de devolver un nuevo array.

**Ejemplo**

Multiplicar  cada elmento del array por 2

```
let numbers = [1, 2, 3, 4, 5] 
for (let i = 0; i < numbers.length; i++) 
{     numbers[i] = numbers[i] * 2} 
console.log(numbers) // [2, 4, 6, 8, 10]
```
El bucle for se compone de tres partes :

**La inicialización** es donde declaramos una variable y la igualamos a un valor inicial. Se establece i igual a 0. Usamos esta variable para realizar un seguimiento del índice del array y podemos nombrarla como queramos. 
i es un nombre de variable común para este propósito. 
La variable se declara con la palabra clave let porque se quiere poder cambiar el valor de la variable mientras se ejecuta el bucle.

**La condición** es una expresión booleana que determina la cantidad de veces que se ejecutará un bucle y cuándo se detendrá. Sin él, el bucle seguirá ejecutándose indefinidamente. En este caso, el bucle continuará ejecutándose mientras i sea menor que la longitud del array de números.

**La expresión final** es donde se incrementa o disminuye la variable. En nuestro ejemplo, incrementamos i en 1 en cada iteración del bucle. 
La primera vez que se ejecuta el ciclo, i es 0. 
La segunda vez, i es 1, y así sucesivamente. Así es como se puede acceder a cada elemento del array. 
El bucle continuará ejecutándose hasta que ya no se cumpla la condición.



 [Subir](#top)
<a name="While"></a>
### Bucle While

Es similar al blucle for pero no tiene expresión final. Se utiliza cuando no sabemos cuántas veces se ejecutará un bucle.


**Ejemplo**

En un juego de dados en el que se tira un dado hasta obtener un 6, se podría obtener un 6 en la primera tirada o se podrían necestiar 10 tiradas. Al no saber cuántas veces no se puede utilizar el bucle for. Con el while puedes seguir tirando el dado siempre que el valor no sea 6

```
let dieRoll = 0 while (dieRoll !== 6) 
{    dieRoll = Math.ceil(Math.random() * 6)    
.log(`Sacaste un ${dieRoll}`)}
```

Si el primer lanzamiento es un 6, el bucle se ejecutará solo una vez. Si se necesitan 10 lanzamientos, el bucle se ejecutará 10 veces. El bucle while continuará ejecutándose mientras la condición sea verdadera.


 
[Subir](#top)
 <a name="dowhile"></a>
### Bucle do...while

Un bucle do-while es similar a un bucle while, pero a diferencia del bucle while, la condición se verifica después de que se ejecuta el bucle. Esto significa que el bucle siempre se ejecutará al menos una vez. 
En el ejemplo con el juego de dados, donde se asigna a dieRoll un valor de 6 al declararla, el bucle do-while aún se ejecutaría una vez:
 
**Ejemplo**

```
let dieRoll = 6 do {    dieRoll = Math.ceil(Math.random() * 6)    
console.log(`Sacaste un ${dieRoll}`)} 
while (dieRoll !== 6)

```

[Subir](#top)
<a name="forin"></a>
### Bucle for...in

La diferencia radica en la palabra in en lugar de of, por el resto la estructura es igual.
for (variable in array/objeto) { ... } Su objetivo sería la de proporcionar las posiciones que ocupa cada elemento. 

**Ejemplo**

```
let listaFrameworks = ['Angular', 'React', 'Vue', 'Ember', 'Elm'];

for (const posicion in listaFrameworks) {
    console.log(posicion);
}
//0
//1
//2
//3
//
```


[Subir](#top)
<a name="forof"></a>
### Bucle for...of

Se recorre el array, o lista, para obtener su contenido.
for (variable of array/objeto) { ... }

**Ejemplo**

```
let listaFrameworks = ['Angular', 'React', 'Vue', 'Ember', 'Elm'];

for (const framework of listaFrameworks) {
    console.log(framework);
}
//Angular
//React
//Vue
//Ember
//Elm
```

Por eso mismo usaremos el for...of para iterar los elementos de un array en el orden en el que están definidos

![](https://github.com/Gisela8/M4C8/blob/main/bucles-for-1.3.png)
 


[Subir](#top)
<a name="foreach"></a>
### Bucle for...each
Se usa un bucle for...each en JavaScript para iterar fácilmente sobre una colección, por ejemplo, una matriz.

**Ejemplo**

```
let vowels = ["a", "e", "i", "o", "u"];
vowels.forEach(
        function(entry)
        {
                document.write(entry + " ");
        }
);
document.write("<BR/>");
```


[Subir](#top)
<a name="nestedloop"></a>
### Bucle Anidado/Nested Loop

Anidar un bucle dentro de otro bucle para romper y continuar. Una declaración de interrupción detendrá el bucle actual y 
continuará hasta la siguiente declaración del programa después del bucle.

**Ejemplo**

```
let i = 0;
while(i < 10)
{
        i += 1;
        if(i == 5)
        {
                break;
        }
        document.write(i + " ");
}
document.write("<BR/>");
```

[Subir](#top)
<a name="enlaces"></a>
### Enlaces de interés

[DMZ](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Loops_and_iteration)
[lenguajes.com](https://lenguajejs.com/fundamentos/bucles-e-iteraciones/que-son/)
[freecodecamp](https://www.freecodecamp.org/espanol/news/javascript-bucles-explicados-for-while-loops/)
[esdocu.dev](https://esdocu.dev/javascript/bucles)
[cosmiclearn](https://www.cosmiclearn.com/lang-es/javascript-loops.php)