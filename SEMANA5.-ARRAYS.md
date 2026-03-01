SEMANA 5 01-MARZO A 07-MARZO

Objetivo
Que el alumno comprenda:
1. Qué es un array
2. Cómo declararlo y usarlo
3. Cómo recorrerlo con for y while
4. Cómo modificar y acceder a sus valores

***

### Que es un Array?
Un array es una estructura que permite almacenar varios valores del mismo tipo dentro de una sola variable.

Ejemplo sin array:
`int numero1 = 10;`
`int numero2 = 20;`
`int numero3 = 30;`

Ejemplo con array:
`int[] numeros = {10, 20, 30};` **Ahora tenemos varios números guardados en una sola variable llamada numeros.**

***

### Declaración de un Array

Forma 1: Declarar y luego asignar tamaño

`int[] edades = new int[5];`

Esto significa:
* int[] → es un arreglo de enteros
* new int[5] → tiene espacio para 5 posiciones

Todas las posiciones empiezan en 0

Forma 2: Declarar con valores iniciales

`int[] edades = {18, 19, 17, 20, 21};`

Aquí Java automáticamente:
* Crea el array
* Le asigna tamaño 5
* Guarda los valores

***
### Acceder a un Elemento del Array

Se usa el índice (posición)
`System.out.println(edades[0]);`

Modificar un Valor
`edades[2] = 25;`
Ahora el valor en la posición 2 cambió.

Recorrer un Array con FOR

<img width="576" height="98" alt="image" src="https://github.com/user-attachments/assets/c4f0a93a-bb67-43ad-b385-63808926c3f2" />

Explicación:
* i = 0 → empieza en la primera posición
* i < edades.length → hasta el tamaño total
* edades[i] → accede a cada posición

Recorrer con WHILE

<img width="457" height="182" alt="image" src="https://github.com/user-attachments/assets/424e9323-cb72-475a-a7eb-a3ff4e1a78d0" />

***
### Ejemplo Arrays

<img width="1456" height="553" alt="image" src="https://github.com/user-attachments/assets/b8eb3536-2a34-416e-b84e-0e06850a8cd8" />

<img width="274" height="274" alt="image" src="https://github.com/user-attachments/assets/e6671f72-035d-4823-a894-cb9ec10a5ffb" />
