# Índice
- [1. Introducción](#1-Introducción)
   - [1.1. Qué es un Sistema en Tiempo Real](#11-Qué-es-un-Sistema-en-Tiempo-Real)
   - [1.2. Clasificaciones](#12-Clasificaciones)
   - [1.3. Características](#13-Características)

- [2. Lenguaje C](#2-Lenguaje-C)
   - [2.1. Introducción](#21-Introducción)
   - [2.2. Tipos de Datos Simples](#22-Tipos-de-Datos-Simples)
   - [2.3. Prefijos para los Tipos de Datos Simples](#23-Prefijos-para-los-Tipos-de-Datos-Simples)
   - [2.4. Variables y Constantes](#24-Variables-y-Constantes)
   - [2.5. Tipos de Datos Compuestos](#25-Tipos-de-Datos-Compuestos)
   - [2.6. Renombrado de Tipos](#26-Renombrado-de-Tipos)
   - [2.7. Expresiones](#27-Expresiones)
   - [2.8. Control de Flujo](#28-Control-de-Flujo)
   - [2.9. Rutinas](#29-Rutinas)
   - [2.10. Modularidad/Organización del Programa](#210-Modularidad/Organización-del-Programa)
   - [2.11. Punteros](#211-Punteros)

- [3. MPLAB](#3-MPLAB)
   - [3.1. Creación de un Archivo](#31-Creación-de-un-Archivo)
   - [3.2. Variables, Registros, Memoria y Tiempo](#32-Variables,-Registros,-Memoria-y-Tiempo)

- [4. Tiempo Real con Código Secuencial en CPUs](#4-Tiempo-Real-con-Código-Secuencial-en-CPUs)

- [5. Adquisición y Generación de Señales Eléctricas](#5-Adquisición-y-Generación-de-Señales-Eléctricas)
   - [5.1. Introcucción](#51-Introcucción)
   - [5.2. Interfaces Digitales](#52-Interfaces-Digitales)
   - [5.3. Gererar Señales Temporizadas](#53-Gererar-Señales-Temporizadas)
   - [5.4. Interfaces Analógicas](#54-Interfaces-Analógicas)

- [6. Gestión de Interrupciones](#6-Gestión-de-Interrupciones)


# 1. Introducción
## 1.1. Qué es un Sistema en Tiempo Real
Distintas Definiciones de Tiempo Real:
- Es un sitema de tiempo real si y solo sí responde a eventos externos antes de tiempos finitos conocidos.
- Es un sistema de tiempo real si y solo si su comportamiento produce resultados correctos y a tiempo.
- Es un sistema de tiempo real si y solo si produce una respuesta correcta ante un evento. La respuesta la producirá con una probabilidad dentro de una región de tiempo finita (la probabilidad y la región deben de ser conocidas de antemano). La región no tiene por que ser en tiempos rápidos.

<p align="center">
   <img width="834" height="190" alt="image" src="https://github.com/user-attachments/assets/6f6e4707-632c-472a-a74e-b258d88ea80f" />
</p>

Como se puede observar, parte de la campana de gauss está fuera de la región verde. Eso es normal (hay probabilidad de q no se cumpla el rango de tiempo, sin embargo, sigue siendo de tiempo real). Si la camapana se encuentra totalmente dentro de la región verde, es un proceso "Determinista".

Definiciones:
- Deadline: El mayor tiempo permitido para responder a los eventos (extremo final de la zona verde).
- WCET (Worst Case Execution Time): El peor tiempo que le lleva a un sistema procesar un evento. Si queremos un sistema determinista, tendrá que ser menor que el "Deadline".
- ACET (Average Case Execution Time): El tiempo medio que le lleva a un sistema procesar un evento.
- JITTER: Es la varianza de lo que tarda un sistema en responder.
- LATENCIA: Tiempo desde que el evento aparece hasta que el sistema esté en el momento de procesarlo.

## 1.2. Clasificaciones

Según Determinismo:
- Deterministas/Duros/Críticos: Tienen una probabilidad de responder en su región verde de 1. Nunca violan un "Deadline" (esto en la práctica es imposible, pero haces que sea determinista en situaciones deseadas). Existen los normales (tiempos de "Deadline" mayores a los milisegundos) y los reales (tiempos menores a los milisegundos).
- Suaves/No Críticos: Tienen una probabilidad menor a 1 de responder en la región verde. Pueden violar el "Deadline". Sin embargo, hacen que ek ACET esté dentro de la región verde. Existen los normales (aunque se pasen el "Deadline", nunca fallan) y los firmes (al pasar el "Deadline", pueden fallar).

Según la Escala:
- Pequeña Escala: Tienen pocos recursos. Por ejemplo (micro controladores, PLCs...): una sola CPU (1 core), no hay S.O. y no hay red. Casi todos los sistemas deterministas son de pequeña escala.
- Media y Larga Escala: Con sistemas operativos de cierta complejidad (multiprocesadores, ordenadores, redes de ordenadores...)

## 1.3. Características
Generales:
- El determinismo depende de todos y cada uno de los componentes del sistema (Hardware y Software). Para que un sistema sea determinista, todos sus sitemas tienen q ser deterministas.
- Todos los sitemas son heterogéneos, es decir, todos los componentes que lo componen son de una disciplina diferente (teleco, software, electrónica...).
- Tienen que ser eficientes.
- Tiene que ser tolerante a fallos (situaciones imprevistas). Por ejemplo, un avión tiene 4 ordenadores haciendo lo mismo por si uno se rompe.

Sistemas de Cómputo:
- Necesidad de temporización: Medir el tiempo y ejecutar el código en ciertos momentos.
- Casi siempre vamos a necesitar multitarea ya que necesitaremos atender a varios eventos.
- Se necesitan interfaces hardware con el mundo físico.
- Se necesitan interrupciones hardware para responder a los eventos a tiempo.
- Necesita tratar números reales y no enteros (en el ordenador tratas con numeros enteros pero, puedes trabajar con voltajes con decimales).
- El bit más significativo (MSB) es el de la izquierda y el menos (LSB) el de la derecha. Los números negativos están en complemento a 2 ($2^n + NumeroNegativo$). Los números reales pueden estar en coma fija (primeros 4 bits para entero y ultimos para decimales) o en coma flotante.

# 2. Lenguaje C
## 2.1. Introducción
- C es muy utilizado para Sistemas Embebidos, Sistemas Operativos y para cuestiones muy cercanas a la máquina. Es el programa que incluye mas opciones para programar (android, windows, linux...).
- C es un lenguaje de alto-medio nivel de abstracción (tratas con memoria finita, variables finitas...).
- Hay varios estándares: c89, c90, c99 (pocos compiladores lo implementan completamente). Aquí vamos a utilizar c90 (que es igual a c89). La versión está metida en una variable llamada ```__STDC_VERSION__```.

## 2.2. Tipos de Datos Simples
- ```char```: Guarda un entero de un byte (ASCII) o tantos bytes como la máquina considere que ocupa un carácter (UTF-8). Normalmente en "c", el tamaño de un byte va a ser el número de bytes que conformen un dato de tipo ````char```. Este entero puede tener signo (pero no obligatoriamente, depende de la máquina).
- ```int```: Entero de al menos dos bytes con signo. Mide los mismo bytes que los registros de la CPU (normalmente 2 bytes).
- ```float```: Real de coma flotante con mínimo 6 decimales de precisión.

Con la función ```sizeof(<TIPO_DATO>)``` obtenemos el número de bytes de dicho tipo en memoria.

## 2.3. Prefijos para los Tipos de Datos Simples

Prefijos del Tamaño:
- ```short <TIPO_DATO>```: El resultado tiene el mismo o menor tamaño en memoria. No existe ni el ```short float``` ni el ```short char``` (ya que el tamaño de ```char``` es el decidido por la máquina para ser un byte).

- ```long <TIPO_DATO>```: El resultado tiene igual o más tamaño. No existe el ```long char``` y el ```long float``` se debe escribir como ```double```.

Prefijos de Signo:
- ```unsigned <TIPO_DATO>```: Se gana un bit (el bit del signo). No existe el ```unsigned float```.
- ```signed <TIPO_DATO>```: Fuerza a que haya signo. Los ```char``` no se sabe muchas veces si tiene o no signo.

Otros Prefijos:
- ```volatile <TIPO_DATO>```: Significa que la variable puede ser modificada desde fuera del programa (como un temporizado hardware).
- ```enum <NOMBRE_NUEVO_DATO> {<NOMBRE_1>, <NOMBRE_2>, ...}```: Son equivalentes a un ```int```  ¿?¿?¿?
- ```enum <NOMBRE_NUEVO_DATO> {<NOMBRE_1> = <NÚMERO_1>, <NOMBRE_2> = <NÚMERO_2>, ...}```: Son equivalentes a un ```int```  ¿?¿?¿?

Conversiones de Tipos:
- ```(float)8```: Pasa ```8``` de tipo ```int``` a tipo ```float```
- ```(enum <NOMBRE_NUEVO_DATO>)9.2```: Pasa ```9.2``` de tipo ```float``` a tipo ```enum <NOMBRE_NUEVO_DATO>```  

## 2.4. Variables y Constantes
Guardado en memoria:

- Automático: La memoria automática (pila) es variable. La CPU guarda las direcciones de retorno de las rutinas (funciones) en la memoria RAM en las direcciones altas de la memoria RAM (la pila). Las variables locales (se crean al entrar en la rutina y se eliminan al salir de ella) también se almacenan en la pila de la memoria RAM.
- Estática: La memoria estática es fija y se encuentra en las direcciones bajas de la memoria RAM. Aquí se almacenan las variables globales (están fueras de toda rutina y toda rutina puede ver).
- Dinámica: La memoria dinámica (heap) es variable, ya que es la resta entre la pila y la memoria estática. Se encuentra en las direcciones medias de la memoria RAM. Aquí se guardan las variables creadas dinámicamente durante la ejecución. No es útil para tiempo real duro debido a que acceder a ella utiliza instrucciones complejas (aumenta el jitter). 
- Memoria de Programa: Las constantes no van a la RAM, sino que van a la memoria de programa (En muchos ordenadores la memoria de programa se encuentra en la memoria RAM, sin embargo, en microcontroladores no. En el "[ATmega328P](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf)", la memoria del programa se encuentra en la memoria Flash).

<p align="center">
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/d09c5834-bebe-40bd-b33e-1f270630654f" />
</p>

Declaración de Variables: ```<TIPO_DATO> <NOMBRE_VARIABLE>;```. Estas variables no tienen ningún valor definido, excepto algunas variables locales poniendo el prefijo ```static <TIPO_DATO> <NOMBRE_VARIABLE>;``` (se guardan en la memoria estática y no se eliminan al salir de la rutina) que se inicializan a 0. Todas las variables se han de declarar al principio de la rutina (lo obliga el estandar c90).

Declaración de Constantes: ```const <TIPO_DATO> <NOMBRE_CONSTANTE> = <VALOR_CONSTANTE>;```. Estas constantes no se pueden usar siempre (por ejemplo, en el tamaño de un array). Para poder usar las constantes siempre, se pueden declarar como macros (```#define <NOMBRE_CONSTANTE> <VALOR_CONSTANTE>```). Las macros no se compilan sino que se preprocesan (sustituye ```<NOMBRE_CONSTANTE>``` por ```<VALOR_CONSTANTE>``` en el código y luego compila). Las macros también se pueden utilizar como funciones (```#define prod(x,y) (x)*(y)``` --> ```prod(2,3)``` pasará a ```(2)*(3)```)

## 2.5. Tipos de Datos Compuestos

- ```<TIPO_DATO> <NOMBRE_VARIABLE_ARRAY> [<TAMAÑO_1>][<TAMAÑO_2>]...;```: Crea una tabla (matriz) de tamaño " $$TAMAÑO_1 \times TAMAÑO_2 * ...$$ " en la que todos sus elementos son de tipo ```<TIPO_DATO>```. En memoria se almacenan sin huecos, todos los elementos seguidos. Los arrays de tipo ```char``` meten siempre al final un elemento con valor ```0```.

- Los structs almacenan varios tipos de datos. En memoria se almacenan pero no de forma contigüa. Se almacenan en orden pero pueden existir saltos.
```c
struct 
{
   <TIPO_DATO_1> <NOMBRE_DATO_1>;
   <TIPO_DATO_2> <NOMBRE_DATO_2>;
   \vdots
   <TIPO_DATO_N> <NOMBRE_DATO_3>;
} <NOMBRE_VARIABLE_STRUCT>;

// En una rutina
<NOMBRE_VARIABLE_STRUCT>.<NOMBRE_DATO_1> = <VALOR QUERIDO>;
```
```c
struct <NOMBRE_TIPO_STRUCT>
{
   <TIPO_DATO_1> <NOMBRE_DATO_1>;
   <TIPO_DATO_2> <NOMBRE_DATO_2>;
   \vdots
   <TIPO_DATO_N> <NOMBRE_DATO_3>;
}

// En una rutina
struct <NOMBRE_TIPO_STRUCT> <NOMBRE_VARIABLE_STRUCT>;
```

- Crea una unión. Una unión es un tipo igual al struct pero que todos los campos se almacenan en la misma dirección de memoria (solapados). Esto es útil si por ejemplo, dentro de un struct tenemos dos variables y cada cual se utiliza cuando la otra no (Si se utiliza uno se guarda esa información en memoria y la otra no. Si se utiliza el otro, alrevés).

## 2.6. Renombrado de Tipos
- ```typedef <NOMBRE_ANTIGUO> <NOMBRE_NUEVO>;```: Se compila y cambia un texto por otro en todo el programa.

## 2.7. Expresiones
- Rutinas Aritméticas: ```+```, ```-```, ```/``` ```*```, y ```%```.
- Rutinas Lógicas: ```!=```, ```==```, ```<```, ```>```, ```<=```, ```>=```, ```!```, ```&&``` y ```||```. En c, ```0``` es falso y cualquier otro número es verdadero (no existe variable booleana, son enteros).
- Manipulación de Bits: ```<<``` (mover bits a la izquierda), ```>>``` (mover bits a la derecha), ```^``` (xor), ```~``` (not), ```&``` (and) y ```|``` (or).

<p align="center">
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/ebae2a25-b482-4270-9412-e455b64fa6f0" />
</p>

## 2.8. Control de Flujo
- La sentencia ```if/else``` realiza una acción si se cumple (o no) una condición.

```c
if (<CONDICIÓN_LÓGICA_1>) 
{
   <CUERPO_1>
}
else if (<CONDICIÓN_LÓGICA_2>) 
{
   <CUERPO_3>
}
else
{
   <CUERPO_3>
}
``` 

- La sentencia ```switch``` realiza una acción por cada valor que tenga una variable.

```c
switch (<VARIABLE>) 
{
   case <VALOR_1>:
   {
       <CUERPO_1>
       break; /*Sale de Switch*/
   }
   case <VALOR_2>:
   {
       <CUERPO_2>
       break;
   }
   case <VALOR_3>:
   case <VALOR_4>:
   case <VALOR_5>:   /* Casos con el mismo cuerpo*/
   {
       <CUERPO_3_4_5>
       break;
   }
   default:   /*Si no se cumple ninguno de los casos anteriores*/
   {
       <CUERPO_DEFAULT>
       break;
   }
}
``` 

- La sentencia ```while``` ejecuta el cuerpo en bucle mientras se cumpla la condición.
```c
while (<CONDICIÓN_LÓGICA>)
{
   <CUERPO>
  /*También se puede utilizar "break;" para salir del bucle*/
  /*Si utilizamos "continue;" termina la iteración actual, pero no sale del bucle.*/
}
```

- La sentencia ```do while``` ejecuta el cuerpo en bucle hasta que se cumpla una condición. Este bucle siempre se ejecuta mínimo una vez.
```c
do
{
   <CUERPO>
}while (<CONDICIÓN_LÓGICA>);
```

- La sentencia ```for``` ejecuta el cuerpo en bucle para contar. El bucle se ejecutará mientras se cumpla la <CONDICIÓN_LÓGICA>. Esta condición dependerá de una <VARIABLE_INICIAL> que irá modificando su valor en cada iteración (por ejemplo: ```i++```).
```c
for (<VARIABLE_INICIAL> ; <CONDICIÓN_LÓGICA> ; <MODIFICACIÓN>)
{
   <CUERPO>
}
```

## 2.9. Rutinas
La rutina es una función la cual al llamarse se le pasan parámetros de ciertos tipos (variables locales dentro de la rutina), trata dichos parámetros dentro del cuerpo y devuelve un valor cuyo tipo de dato sea el de la función. Si no quiero devolver ningun valor, el ```<TIPO_DATO>``` es igual a ```void```. Si no quiero parámetros en mi función, entre los paréntesis pongo también ```void```.

```c
<TIPO_DATO> <NOMBRE_RUTINA>(<TIPO_DATO_1> <PARÁMETRO_1>, <TIPO_DATO_2> <PARÁMETRO_2>,...);   /*Prototipo*/

<TIPO_DATO> <NOMBRE_RUTINA>(<TIPO_DATO_1> <PARÁMETRO_1>, <TIPO_DATO_2> <PARÁMETRO_2>,...)    /*Rutina*/
{
   <CUERPO>
   return <VARIABLE_DE_TIPO_DATO>
}

<NOMBRE_RUTINA>(<TIPO_DATO_1> <VALOR_1>, <TIPO_DATO_2> <VALOR_2>,...);    /*Llamar Rutina*/
```

Para tiempo real duro no se deberían usar llamadas recursivas (no controlo el tiempo ni las variables creadas en la pila).

Los parámetros pasados a la rutina son nuevas variables locales que se crean en la pila con el valor dado. Si se modifica su valor dentro de la rutina, al ser una variable copiada, no se modifica el valor de la variable de fuera de la rutina que ha sido utilizada como parámetro. En c++, para modificar el valor de la variable fuera de la rutina se debe pasar la variable por referencia (se pasa la dirección en memoria de dicha variable), sin embargo, c no lo tiene. Por ello, por eficiencia, no se debería pasar tipos compuestos como parámetros ni que sean devueltos por la rutina.

## 2.10. Modularidad/Organización del Programa
En cada módulo (menos el que empieza la ejecución) debería haber 2 ficheros. El archivo header (```.h```) el cual muestra todas las definiciones públicas (variables, rutinas, etc. que puedan utilizar otros módulos) y el archivo código (```.c```) que mostrará las definiciones privadas (variables, rutinas, etc. que no quiero que los otros módulos vean) y realizará el código necesario con las variables del header.

El módulo que empieza la ejecución solo tendrá el archivo código, ya que este se encargará de llamar al resto de módulos. Este archivo será el único que tenga la rutina ```int main(void)``` (utilizado cuando el controlador que ejecuta el programa no tiene S.O.) o ```int main (int argc, char **argv)``` (Cuando hay S.O. se le pueden pasar parámetros al ejecutable). Con el fin de utilizar otros módulos utilizaremos ```#include "<NOMBRE_MÓDULO>.h"``` (tipicamente se utilizan ```""``` para módulos propios y ```<>``` para módulos que vienen ya en el lenguaje. 

Cada módulo da un archivo ```.obj``` (en windows) o ```.o``` (en linux) al compilarse, y todos juntos dan el archivo ```.exe``` (en windows) o sin extensión (en linux). 
Las disposiciones en memorias de cada módulo no están claras hasta que se crea el ejecutable (se pone el código seguido, todas las variables juntas, etc...). 

## 2.11. Punteros
Es un tipo de dato simple que guarda una dirección de memoria + el tipo de dato apuntado.

Declaración: ```<TIPO_DATO>* <NOMBRE_PUNTERO>;```

<p align="center">
   <img height="60" alt="image" src="https://github.com/user-attachments/assets/9e687338-9eb4-48ed-92c5-7b7538c03d35" />
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/f4c688c9-4b5c-40ce-855a-27c9a95fef01" />
</p>

Dar valor: 
- ```int* <NOMBRE_PUNTERO> = (int*)0x<DIRECCIÓN_MEMORIA>;```: Es un caster de un valor ```int``` (el valor de ```0x<DIRECCIÓN_MEMORIA>``` es un ```int``` hexadecimal) a un valor ```int*```.
- ```<NOMBRE_PUNTERO> = &<NOMBRE_VARIABLE>;```: El operador ```&``` devuelve la dirección en memoria de la variable ```<NOMBRE_VARIABLE>```.
- ```<NOMBRE_PUNTERO> = NULL;```: Necesaria la librería ```#include <stdlib.h>```
- ```<NOMBRE_PUNTERO> = (int*)malloc(sizeof(int));```: Necesaria la librería ```#include <stdlib.h>```. Me busca un espacio en el heap de la memoria RAM en el que quepa un ```int```. Para liberar ese espacio de memoria usaremos ```free(<NOMBRE_PUNTERO>);```. Esto es muy útil para devolver punteros de una rutina (el que llame a la rutina se tiene que encargar de liberarlo).

Uso del puntero:
- ```<NOMBRE_VARIABLE> = *<NOMBRE_PUNTERO>;```: El valor de ```<NOMBRE_VARIABLE>``` es el valor de lo apuntado por ```<NOMBRE_PUNTERO>```.
- ```*<NOMBRE_PUNTERO> = <VALOR>;```: Se le asigna un valor a la variable apuntada por el puntero. Esto es muy útil en los tipos ```struct``` ya que si ```p = &<VARIABLE_STRUCT>;```, podemos darle valor a las variables internas ```(*p).x = <VALOR>;```. Esto último se puede traducir por ```p->x =<VALOR>;```.
- Puedo pasar un puntero como parámetro de una rutina pero si pongo el prefijo ```const``` ya que no puedo modificar el valor del contenido del puntero, solo puedo consultarlo para utilizarlo. (En realidad si no pones ```const``` puedes modificarlo, no sé por que dice antes que no se puede pasar por referencia en c).

Álgebra de punteros:
- ```<NOMBRE_PUNTERO>+=<VALOR>;```: Aumenta la dirección ```<VALOR>``` veces el tamaño del tipo de dato del puntero.
- Si creamos un array, el valor de ```<NOMBRE_ARRAY>``` es un puntero que apunta al primer elemento del array. Esto quiere decir que ```<NOMBRE_ARRAY>[2]=1;``` es igual que ```*(<NOMBRE_ARRAY>+2)=1;``` (le asigno 1 a la dirección de memoria 2 veces superior al inicio del array).


# 3. MPLAB
## 3.1. Creación de un Archivo
## 3.2. Variables, Registros, Memoria y Tiempo

# 4. Tiempo Real con Código Secuencial en CPUs



# 5. Adquisición y Generación de Señales Eléctricas
## 5.1. Introcucción
- Transductores: Sensores y Actuadores. La periferia de la CPU trabaja con señales eléctricas. Los transductores cambian las señales entre el dominio eléctrico y otro.

### 5.1.1. Formas de Leer Datos Externos

- Pooling / Busy-Waiting: Realizo un bucle que observa todo el rato si hay datos. En el caso de que existan los datos los lee. 

Aunque sea muy fácil de programar, este bucle lo ejecuta la CPU. Esto significa que la CPU no puede hacer otra cosa, solo mirar si hay datos en bucle. 

Por otro lado, desde que se da cuenta de que hay un dato hasta que lo lee, hay un "jitter" (retraso desde que el dato está en el exterior hasta que se obtiene).

<p align="center">
   <img width="311" height="310" alt="image" src="https://github.com/user-attachments/assets/ac146493-fbea-4c53-b923-bd04f960b381" />
</p>

- Muestreo de Datos guiado por Interrupciones: Si existe un dato en el exterior, se da una iterrupción asíncrona para avisarnos de que está el dato. Esto tiene un tiempo de latencia y en el momento que se trata la interrupción (con el fin de leer el dato), el prgrama principal deja de funcionar. El "jitter" se minimiza (aunque la latencia total, debido al la interrupción y al prólogo, puede ser mayor que en pooling).

<p align="center">
   <img width="582" height="367" alt="image" src="https://github.com/user-attachments/assets/57f7b4e8-e754-4540-b769-1b782e6b1e9d" />
</p>

## 4.2. Interfaces Digitales
La perferia de la MCU (Unidad Micro Controlador) trabaja con voltajes (en rangos medidos como $[0->5]$V o $[0->3.3]$V), no corrientes. La CPU interpreta el voltaje analógico en bits digitales.

Las salidas digitales tienen buffers (almacenan el último dato dicho por la CPU) pero las entradas no.

La periferia es una circuitería independiente a la CPU (funciona en paralelo). Ambos se comunican a través de registros específicos (como tópicos en ROS2). 

<p align="center">
   <img width="862" height="439" alt="image" src="https://github.com/user-attachments/assets/c3d751f4-7dc4-40e6-ac66-051728982565" />
</p>

En el "[ATmega328P](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf)" existen 3 tipos de registros: 

- Asignar entrada o Salida: Los registros DDRB, DDRC y DDRD de 8 bits cada uno (un bit por cada pin de cada zona B, C o D) son de salida o de entrada si pondremos un "1" o un "0" respectivamente.
- Leer datos externos: Los registros PINB, PINC, PIND de 8 bits cada uno (un bit por cada pin de cada zona B, C o D).
- Escribir datos al exterior: Los registros PORTB, PORTC, PORTD de 8 bits cada uno (un bit por cada pin de cada zona B, C o D).

En esta MCU,los nombres son de tipo ```volatile unsigned char``` pero el compilador los entiende como direcciones en memoria al utilizar el módulo ```#include <avr/io.h>```.

Ejemplo de uso:
```c
DDRB |= (1 << 2) | (1 << 4);
```

- ```|=```: es similar a ```+=``` para las variables numéricas pero con la función lógica "OR" ```|```.
- ```(1 << 2)```: desplaza un bit "1" dos hacia la izquierda (```00000001``` -> ```00000100```).

## 5.3. Gererar Señales Temporizadas
### 5.3.1. PWM

Esta señal es muy util porque con señales digitales, depende del tiempo que esté en alta y en baja, muchos circuitos interpretan esto como una señal analógica. No se suele variar "P", lo que varía es "W".

<p align="center">
   <img width="851" height="182" alt="Captura desde 2025-11-05 13-30-00" src="https://github.com/user-attachments/assets/44b43702-dca5-4357-a765-90f0aa4509f0" />
</p>

$$
\Huge{
duty\clycle = W/P*100
}
$$

### 5.3.2. Timers
Esta periferia es necesaria para producir estas señales. Pre-Escala el reloj de la MCU (o lo deja igual o disminuye la frecuencia) y cuenta cada pulso hasta que se llegue al número deseado (puede ser que el "counter register" sume o reste con cada pulso). 

<p align="center">
   <img width="852" height="381" alt="image" src="https://github.com/user-attachments/assets/39edd62a-fdbb-4090-a0b6-08f49aa07c2a" />
</p>

En el "[ATmega328P](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf)" existen 3 tipos de timers (OC0, OC1 y OC2).

Según la imagen anterior, en esta MCU tenemos 2 acciones por cada timer (aunque ambas tienen la misma cuenta).

- El timer OC0 es normal: Su "counter register" es TCNT0. Sus "comparison register" son OCR0A y OCROB. Sus "configuration registers" son TCCR0A y TCCR0B (Aquí "A" y "B" no tienen nada que ver con los pines).

- El timer OC1 tiene una resolución más fina: Puede contar valores más grandes. Su "counter register" es TCNT1 y es un registro doble (16 bits). Para escribir en ese registro (2 distintas instrucciones), primero el MSB y segundo el LSB. Para leer, primero el LSB y segundo el MSB. Sus "comparison register" son OCR1A y OCR1B (funcionan igual que el TCNT1). Sus "configuration registers" son TCCR1A, TCCR1B y TCCR1C.

- El timer OC2 usa más frecuencias: Velocidades a las que contar. Su "counter register" es TCNT2. Sus "comparison register" son OCR2A y OCR2B. Sus "configuration registers" son TCCR2A y TCCR2B (Aquí "A" y "B" no tienen nada que ver con los pines).

Los timers pueden generar interrupciones cuando se cumplen las igualdades o cuando el "counter register" se desborda.

Para códigos de repetición y timeouts utilizar el módo CTC (Clear Timer on Compare-match) de los timers con el fin de que funcionen a tiempo real. Solo se puede aplicar a los pines "A" de los timers.

Cuando el timer realiza un match, puede actuar de varias maneras (aunque siempre actuará en el siguiente instante de tiempo al match). Nosotros veremos dos:

- Toggle Output: Cambiar la salida de 0 a 1 o viceversa.

<p align="center">
   <img width="861" height="317" alt="image" src="https://github.com/user-attachments/assets/9c82122c-6024-406f-bb51-1c1a9606d57b" />
</p>

$$
\Huge{
period = 2*(OCR#A + 1) * PreScaledPeriod
}
$$

- Set Output: Poner la salida a 1.

<p align="center">
   <img width="1036" height="387" alt="image" src="https://github.com/user-attachments/assets/bb47d064-2ba4-4d00-b40d-b0aaf2c2630b" />
</p>

$$
\Huge{
timeout = (OCR#A + 1) * PreScaledPeriod
}
$$

Para la generación de señales PWMs utilizar el módo PWM Phase Correct Mode de los timers con el fin de que funcionen a tiempo real. Pone a 0 cuando sube y a 1 cuando baja.

<p align="center">
   <img width="855" height="336" alt="image" src="https://github.com/user-attachments/assets/2aab9937-319d-4910-b08c-8a09aa9e626e" />
</p>

## 5.4. Interfaces Analógicas


# 6. Gestión de Interrupciones