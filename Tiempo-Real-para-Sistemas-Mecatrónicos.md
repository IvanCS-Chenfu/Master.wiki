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
   - [2.12. Registros Datasheet ATmega328P](#212-Registros-Datasheet-ATmega328P)

- [3. MPLAB](#3-MPLAB)
   - [3.1. Introducción](#31-Introducción)
   - [3.2. Variables, Registros, Memoria y Tiempo](#32-Variables-Registros-Memoria-y-Tiempo)
   - [3.3. Depuración de Rutinas](#33-Depuración-de-Rutinas)
   - [3.4. Structs y Arrays en memoria](#34-Structs-y-Arrays-en-memoria)
   - [3.5. Bucles y Decisiones](#35-Bucles-y-Decisiones)

- [4. Tiempo Real con Código Secuencial en CPUs](#4-Tiempo-Real-con-Código-Secuencial-en-CPUs)
   - [4.1. Introducción](#41-Introducción)
   - [4.2. Medidas de Tiempo en Programas Secuenciales](#42-Medidas-de-Tiempo-en-Programas-Secuenciales)
   - [4.3. Escribir un Código Secuencial para Tiempo Real](#43-Escribir-un-Código-Secuencial-para-Tiempo-Real)
   - [4.4. Delays Impredecibles en Códigos Secuenciales](#44-Delays-Impredecibles-en-Códigos-Secuenciales)

- [5. Adquisición y Generación de Señales Eléctricas](#5-Adquisición-y-Generación-de-Señales-Eléctricas)
   - [5.1. Introcucción](#51-Introcucción)
   - [5.2. Interfaces Digitales](#52-Interfaces-Digitales)
   - [5.3. Gererar Señales Temporizadas](#53-Gererar-Señales-Temporizadas)
   - [5.4. Interfaces Analógicas](#54-Interfaces-Analógicas)

- [6. Gestión de Interrupciones](#6-Gestión-de-Interrupciones)
   - [6.1. Conceptos Básicos](#61-Conceptos-Básicos)
   - [6.2. Secuencia Generar del Servicio de Interrupciones](#62-Secuencia-Generar-del-Servicio-de-Interrupciones)
   - [6.3. Interrucpiones Anidadas](#63-Interrucpiones-Anidadas)
   - [6.4. Aspectos de la Implementación](#64-Aspectos-de-la-Implementación)
   - [6.5. Interrupciones en el ATmega328P](#65-Interrupciones-en-el-ATmega328P)

- [7. Sistemas Operativos de Tiempo Real](#7-Sistemas-Operativos-de-Tiempo-Real)
   - [7.1. Introducción](#71-Introducción)
   - [7.2. Sistemas en Tiempo Real (STR)](#72-Sistemas-en-Tiempo-Real-STR)
   - [7.3. Diseño y Programación de SITR](#73-Diseño-y-Programación-de-SITR)
   - [7.4. Sistemas Operativos (SO)](#74-Sistemas-Operativos-SO)

- [8. Modularidad y Concurrencia](#8-Modularidad-y-Concurrencia)
   - [8.1. Módulos](#81-Módulos)
   - [8.2. Concurrencia](#82-Concurrencia)
   - [8.3. Práctica Concurrencia](#83-Práctica-Concurrencia)
   - [8.4. Sincronización y Comunicación](#84-Sincronización-y-Comunicación)

- [9. Temporización y Planificación](#9-Temporización-y-Planificación)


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

- ```<TIPO_DATO> <NOMBRE_VARIABLE_ARRAY> [<TAMAÑO_1>][<TAMAÑO_2>]...;```: Crea una tabla (matriz) de tamaño " $$TAMAÑO_1 \times TAMAÑO_2 \times ...$$ " en la que todos sus elementos son de tipo ```<TIPO_DATO>```. En memoria se almacenan sin huecos, todos los elementos seguidos. Los arrays de tipo ```char``` meten siempre al final un elemento con valor ```0```.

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

## 2.12. Registros Datasheet ATmega328P

### 2.12.1. Timers
- ```TCCR0A``` es igual a ```TCCR1A``` y a ```TCCR2A```.

<p align="center">
   <img width="833" height="102" alt="image" src="https://github.com/user-attachments/assets/f6df0fac-23da-4b64-9755-fc76d5cd7431" />
</p>

    - ```WGM01:WFM00```:  Lo ponen en modo CTC (```010```) o en modo PWM (```001```). 
    - ```COM0A1:COM0A0```: Acciones al realizar cuando el contador llega a ```OCR0A```. Depende del modo (CTC o PWM).
    - ```COM0B1:COM0B0```: Acciones al realizar cuando el contador llega a ```OCR0B```. Depende del modeo (CTC o PWM).

- ```TCCR0B``` es igual a ```TCCR2B``` (```TCCR1B``` y ```TCCR1C``` son diferentes pero las diferencias no se tocan).

<p align="center">
   <img width="837" height="99" alt="image" src="https://github.com/user-attachments/assets/587c6986-dfa9-47bc-ac40-930065103bad" />
</p>

    - ```WGM02```: Es el bit que faltaba antes para poner el modo CTC o en PWM.
    - ```FOC0A:FOC0B```: No se tocan
    - ```CS2:CS0```: Cambian el preescalado.

- Los valores del timer se ven en un byte llamado ```TCNT0``` o ```TCNT2``` (```TCNT1H``` y ```TCNT1L``` para el timer 1) y el contador se compara con los bytes ```OCR0A``` o ```OCR2A``` (```OCR1AH``` y ```OCR1AL``` para el timer 1) o los registros ```B```.

- ```TIMSK0``` es igual al ```TIMSK2``` que son diferentes a  ```TIMSK1``` (tiene el bit ```ICIE1``` que no sé lo que hace).

<p align="center">
   <img width="838" height="107" alt="image" src="https://github.com/user-attachments/assets/108548ba-4e35-4005-9d62-536dd2e3f3f8" />
</p>

    - ```OCIE0B```: Si está a ```1``` salta una interrupción cuando el timer llega a ```OCR0B```.
    - ```OCIE0A```: Si está a ```1``` salta una interrupción cuando el timer llega a ```OCR0A```.
    - ```TOIE0```: Si está a ```1``` salta una interrupción cuando el timer llega al final.

- ```TIFR0``` es igual al ```TIFR2``` que son diferentes a  ```TIFR1``` (tiene el bit ```ICF1``` que no sé lo que hace).

<p align="center">
   <img width="825" height="96" alt="image" src="https://github.com/user-attachments/assets/327e6454-304a-4a69-b004-d7e7fcbca062" />
</p>

    - ```OCIF0B```: Se ponen a 1 cuando ocurre la interrupción de ```OCIE0B```. Se borra solo al terminar la interrupción o cuando el usuario le escribe un ```1```.
    - ```OCIF0A```: Se ponen a 1 cuando ocurre la interrupción de ```OCIE0A```. Se borra solo al terminar la interrupción o cuando el usuario le escribe un ```1```.
    - ```TOV0```: Se ponen a 1 cuando ocurre la interrupción de ```TOIE0```. Se borra solo al terminar la interrupción o cuando el usuario le escribe un ```1```.

### 2.12.2. I/O Ports
- ```DDRB``` es igual a ```DDRC``` y a ```DDRD```.

<p align="center">
   <img width="827" height="95" alt="image" src="https://github.com/user-attachments/assets/c479b5e2-207c-48b1-9b0b-cf5bd3c8140c" />
</p>

    - Valor ```1```: Puerto de salida.
    - Valor ```0```: Puerto de entrada.

- ```PORTB``` es igual a ```PORTC``` y a ```PORTD```.

<p align="center">
   <img width="832" height="100" alt="image" src="https://github.com/user-attachments/assets/0b32717c-2bc0-4bd0-b26e-7a676a6dc04d" />
</p>

    - Si es puerto de salida: escribir un ```0``` da 0V y escribir un ```1``` da 5V.
    - Si es puerto de entrada: escribir un ```0``` desactiva el pull-up y escribir un ```1``` activa el pull-up.

- ```PINB``` es igual a ```PINC``` y a ```PIND```.

<p align="center">
   <img width="817" height="103" alt="image" src="https://github.com/user-attachments/assets/21fe97c3-9a20-45ff-98d0-b43434e49a57" />
</p>

    - Lee el valor del pin y devuelve un estado lógico (```0``` o ```1```).

### 2.12.3. ADC + MUX
- ```ADMUX```

<p align="center">
   <img width="756" height="99" alt="image" src="https://github.com/user-attachments/assets/fc609009-7c00-4408-87bb-6b2c896341b0" />
</p>

    - ```REFS1:REFS0```: Eligen el voltaje de referencia del ADC (desde 0V hasta Vref).
    - ```ADLAR```: Elige si los 10 bits dados por el ADC se escriben a la izquierda o a la derecha de los 2 registros ```ADCL``` y ```ADCH```.
    - ```MUX3:MUX0```: Eligen el puerto del cual se va a leer la señal analógica.

- ```ADCSRA```

<p align="center">
   <img width="833" height="96" alt="image" src="https://github.com/user-attachments/assets/bcf86a22-2ae6-4146-ae6d-0102116f7fe8" />
</p>

    - ```ADEN```: Habilita el ADC.
    - ```ADSC```: Inicia una conversión.
    - ```ADATE```: Si en el ```ADCSRB``` ponemos algún ```ADTS```, este bit se tendrá que pone a 1 para que la conversión se inicie cuando ocurra un el evento dado por ```ADTS```.
    - ```ADIF```: Se pone a 1 cuando termina una conversión. Se limpia escribiendo un 1 o al entrar en la ISR del ADC.
    - ```ADIE```: Activa las Interrupciones del ADC.
    - ```ADPS2:ADPS0```: Elije el preescalado del ADC (frecuencia de muestreo).

- ```ADCSRB```

<p align="center">
   <img width="847" height="95" alt="image" src="https://github.com/user-attachments/assets/b9657044-c57a-4137-a4e2-d8c503d89903" />
</p>

    - ```ACME```: ni idea
    - ```ADTS2:ADTS0```: Elige cuando quieres que se inicie una conversión del ADC.

# 3. MPLAB
## 3.1. Introducción
- Crear un Proyecto: ```file >> New Project... >> Microchip Embedded >> Application Project(s) >> Next```. 

Después de ello elegiremos el dispositivo [ATmega328P](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf) de la familia ```8-bit AVR MCUs (...)```. En cuanto al campo ```tool``` usaremos ```Simulator```.

<p align="center">
   <img height="70" alt="image" src="https://github.com/user-attachments/assets/fa8de72c-d0f9-480f-b167-67db816bf2db" />
</p>

En cuanto al comilador elegiremos el ```XC8 (...)```. Y finalmente le daremos nombre al proyecto desmarcando la casilla ```Open MCC on Finish```.

- Configuración del Proyecto: 
En la pestaña de ```Projects``` de la izquierda le daremos clic derecho a nuestro proyecto y accederemos a ```Properties >> Conf: [default] >> Loading ``` y marcaremos la casilla de ```Load symbols when programming or building for production```. 

Accederemos a ```Properties >> Conf: [default] >> XC8: Global Options >> XC8 Compiler``` y en el desplegable superior ```Option categories``` ponemos ```Optimizations```. Finalmente ponemos ```0``` en ```Optimization level```

- Creación de la Hoja de Texto ```.c```: En la pestaña de ```Projects``` de la izquierda le daremos clic derecho a ```Sources Files``` y pulsaremos ```New >> avr-main,c...```

- Compilar: Vamos a la pestaña superior ```Debug >> Discrete Debugger Operation >> Build for Debugging Main Project```.

- Run: Le damos al simolo de la imagen siguiente y pulsamos en ```Debug Main Project```.

<p align="center">
   <img height="30" alt="image" src="https://github.com/user-attachments/assets/7ddb93c4-15c7-4f60-99c4-3e0dd5488f39" />
</p>

## 3.2. Variables, Registros, Memoria y Tiempo

Nuestro código será el siguiente:
```c
unsigned int count; /*Variable Global*/

int main(void) {
    
    unsigned char x = 0xFF;     /*unsigned char = byte*/
    
    count = 1000;
    while (1) 
    {
        x^=0xff;
        ++count;
    }
}
```

- Pulsando en los números a la derecha del código podemos hacer que cuando pulsemos "Run", el programa se pare antes de que ejecute dicha línea.

<p align="center">
   <img height="40" alt="image" src="https://github.com/user-attachments/assets/348b7fa5-55c0-4dc9-b85b-0edf0c48253f" />
</p>

- Podemos ver los datos guardados en la RAM del dispositivo pulsando en la pestaña superior ```Window >> Target Memory Views >> SRAM Data Memory```
Si hemos parado el programa en la línea ```unsigned char x = 0xFF;``` veremos al correr el programa como el valor de la dirección ```8F0``` tiene el valor ```FF```.

- Podemos ver las acciones en ensamblador (como ver lo registros utilizados) si pulsamos en la pestaña superior ```Window >> Debugging >> Disassembly```. Para poder utilizarlo será necesario haber parado el programa pulsando los números a la derecha del código. Se abrirá una pestaña en la que veremos las acciones realizadas por cada comando después del comentario de cada comando. Podemos pasar de cada acción del ensamblador pulsando el siguiente símbolo.

<p align="center">
   <img height="30" alt="image" src="https://github.com/user-attachments/assets/755ee4c6-b2ab-4d53-bfb1-1fb730dbccfe" />
</p>

Los comandos ```LDI``` asignan un valor a un registro. Los comandos ```STD``` asignan el valor del registro a una dirección de la pila de la RAM. Los comandos ```STS``` asignan el valor del registro a una dirección de la memoria estática de la RAM. Los comandos ```LDD``` asignan el valor de una dirección de la pila de la RAM a un registro. Los comandos ```LDS``` asignan el valor de una dirección de la memoria estática de la RAM a un registro

- Los valores de cada registro se mostrarán en la pestaña superior ```Window >> Target Memory Views >> I/O Data Memory```

- Los tiempos en los que se ejecuta cada linea del código se observar en la pestaña superior ```Window >> Debugging >> Stopwatch```


## 3.3. Depuración de Rutinas
Nuestro código será el siguiente:
```c
unsigned int count; /*Variable Global*/

int addition (int a, int b)
{
    return(a+b);
}


int main(void) {
    
    unsigned char x = 0xFF;     /*unsigned char = byte*/
    
    count = 1000;
    while (1) 
    {
        x=(unsigned char)addition(x,count);
        ++count;
    }
}
```

- Con el fin de ver la memoria de programa (prácticamente vemos lo mismo que cuando abrimos los comandos del ensamblador) pulsaremos en la pestaña superior ```Window >> Target Memory Views >> Program Memory```.

- Con el fin de ver como funciona la llamada a una rutina, veremos en el ensamblador que en el "main", la siguiente instrucción a la llamada es la ```0x79```. Esto se guardará en el momento de la llamada en la dirección de memoria de la pila de la RAM dicha por el registro con nombre ```SP``` con el fin de volver a dicha instrucción cuando termine la rutina.

<p align="center">
   <img height="30" alt="image" src="https://github.com/user-attachments/assets/3ee88dfe-2717-4058-abc0-5c06313cc99b" />
   <img height="15" alt="image" src="https://github.com/user-attachments/assets/77bb2711-40dc-4819-bac7-888de8907b53" />
</p>

Se deberían borrar los datos de la pila al terminar la rutina pero no lo veo.


## 3.4. Structs y Arrays en memoria
Nuestro código será el siguiente:
```c
typedef struct{
    int x;
    char c[3];
    float f;
} MyStructType;

char d[3];
MyStructType mst;

int main(void) {
    
    d[0] = 1;
    d[1] = 2;
    d[2] = 3;
    
    mst.x = 10;
    mst.c[0] = 'a';
    mst.f = 10.0;
    
    return(0);
}
```

- Se observa como, en este caso, todas las variables están ordenadas en la memoria estática.

## 3.5. Bucles y Decisiones
Nuestro código será el siguiente:
```c
int main(void) {
    unsigned f;
    unsigned char x = 0xff;
    
    f = 1000;
    if (f == 1000)
        ++x;
    else
        --x;
    
    for (f = 0; f < 1000; ++f)
        x^=0xff;
    
    
    f = 0;
    do
    {
        x^=0xff;
        ++f;
    }while (f<1000);
    
    return(0);
}
```

- Sentencia ```if```: Carga el numero, lo compara y si no es igual salta a la instrucción ```0x55```.
```
0x4C: LDD R24, Y+1
0x4D: LDD R25, Y+2
0x4E: CPI R24, 0xE8
0x4F: SBCI R25, 0x03
0x50: BRNE 0x55
```

- Sentencia ```for```: Carga el número, lo compara y si es igual salta a la instrucción ```0x5B```
```
0x63: LDD R24, Y+1
0x64: LDD R25, Y+2
0x65: CPI R24, 0xE8
0x66: SBCI R25, 0x03
0x67: BRCS 0x5B
```
Realiza el cuerpo del bucle y suma 1 a f.
```
0x5B: LDD R24, Y+3
0x5C: COM R24
0x5D: STD Y+3, R24

0x5E: LDD R24, Y+1
0x5F: LDD R25, Y+2
0x60: ADIW R24, 0x01
0x61: STD Y+2, R25
0x62: STD Y+1, R24
```

- Sentencia ```do while```: Realiza todo, compara y si es verdad vuelve a la instrucción ```0x6A```.

- Para ver el valor de una variable en cada instante pulsa en la pestaña superior ```Window >> Debugging >> Whatches```, escribe el nombre de la variable que quieres ver y pulsa enter.


## 3.6. Puertos
Hablaremos del uso de los puertos del [ATmega328P](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf) utilizando la librería ```#include <avr/io.h>```. En el datasheet utilizar el apartado 23.9.

<p align="center">
   <img width="472" height="195" alt="image" src="https://github.com/user-attachments/assets/bd2a8ce4-3b9d-43eb-ae0c-06451042f4b3" />
</p>

- Usar el ADC. Para ello tenemos que poner el registro ADCSRA al valor ADEN (valor 7) según el datasheet.
<p align="center">
   <img width="1097" height="136" alt="image" src="https://github.com/user-attachments/assets/0a319aae-6e44-48be-9737-07d9c043ca78" />
</p>

```c
ADCSRA |= 1 << ADEN;     /*Habilita el ADC*/
ADCSRA &= ~(1 << ADIE);  /*No habilitar la interrupción cuando termine de convertir*/
ADCSRA = ADCSRA & ~(1 << ADPS0 | 1 << ADPS1) | (1 << ADPS2)         /*Eleccion del preescalado (frecuencia de muestreo)*/
```

Necesitaremos usar el multiplexor para utilizar el ADC.
<p align="center">
   <img width="1015" height="148" alt="image" src="https://github.com/user-attachments/assets/f3330d4c-1821-42e3-9aee-120590955511" />
</p>
```c
ADMUX = ADMUX | (1 << REFS0) & ~(1 << RFS1);  /*Poner el máximo voltaje del MUX a Vcc*/
ADMUX &= ~(1 << ADLAR);      /*Para alinear a la derecha*/
ADMUX = ADMUX | (1 << MUX3) | (1 << MUX2) | (1 << MUX1) & ~(1 << MUX0);     /*Elijo el puerto a leer*/
```

Con el fin de empezar una conversión activo el siguiente bit
```c
ADCSRA |= 1 << ADSC; 
while (ADCSRA & (1 << ADSC) != 0)   /* Esperamos hasta que se vuelva 0 el bit ADSC (pooling)*/

valor = ((unsigned)ADCH & 0x03) << 8 | (unsigned)ADCL;   /*El registro [ADCH ADCL] es donde se guarda el valor digital*/
ADCSRA |= 1 << ADIF;  /*ADIF a 1 para terminar*/
```

- Escribir o Leer pines digitales (en este ejemplo los del grupo D). Ir al apartado 13.4. del datasheet.
```c
DDRD = 0xff;        /*Poner a 1 todos los bits de DDRD hace que todos los pines D sean de salida*/
PORTD = valor >> 8; /*En este caso saco los 8 bits uno por cada puerto*/
```

Con ```I/O Port``` podemos ver los valores de los puertos (está todo guardado en las direcciones más bajas de la memoria RAM).

## 3.7. Interrupciones

```c
#include <avr/io.h>
#include <avr/interrupt.h>

ISR(TIMER0_COMPA_vect)
{
   ADCSRA |= 1 << ADSC; 
}

ISR(ADC_vect)
{
   unsigned v;
   v = (unsigned)ADCL | (((unsigned)ADCH & 0x03) << 8);
}

int main(void)
{
   cli();

   /*14.9 del datasheet*/
   TCCR0B &= ~(7<< CS00);   /*Preescalado a 0 para parar el Timer*/
   TIMSK0 = 2;              /*Interrupción cuando Match con A*/
   TCNT0 = 0;               /*Contador a 0*/
   OCR0A = 10;
   TCCR0A = (1 << COM0A0) | (2 << WGM00);     /*Hacer toggle cuando haya un match y modo CTC (los del centro hacen algo pero los quiero a 0)*/
   TCCR0B &= 0x07;          /*Termino CTC (los primeros me la pelan) dejando el preescalado*/
  
   /*23.9 del datasheet*/
   ADCSRA |= (1 << ADEN) | (1 << ADIE) | (3 << ADPS0);  /*Es mejor no activar ADIE ahora por el tema de que la primera interrupción duraba más*/
   ADMUX = (1 << REFS0) | (4 << MUX0)

   sei();
   TCCR0B &= ~(3<< CS00);   /*Preescalado para iniciar el timer*/

   while(1)
}
```

# 4. Tiempo Real con Código Secuencial en CPUs
## 4.1. Introducción
La mayoria de CPUs actuales tienen ciertos circuitos hardware que hacen que se reduzca el tiempo medio (ACET) pero que aumente el "jitter" (es complicado controlar exáctamente el tiempo). Una CPU genérica ("más antigua") es más util para tiempo real duro debido a esa reducción de "jitter" y realiza estos pasos (cada paso está bajo el tiempo dado por un reloj):

- Obtiene las instrucciones de memoria.
- Decodifica la instrucción.
- Ejecuta la instrucción (cada instrucción tiene tiempos diferentes e incluso una misma instrucción puede tener tiempos diferentes).
- Actualiza los registros (son memorias muy pequeñas y muy rápidas dentro de la CPU) internos o de memoria.
- Se miran las interrupciones pendientes y las sirven.

En cuanto a las clases de CPUs para tiempo real suave o sistemas de media/gran escala (microprocesadores): son computacionalmente poderosas, tienen gran costo (energético, económico, de tamaño...), expone sus buses y siguen una arquitectura "Von Neumann" (memoria de datos y programa es la misma).

En cuanto a las clases de CPUs para tiempo real duro y sistemas de pequeña escala (microcontroladores): tienen poco poder computacional, tienen bajo costo (energético, económico, de tamaño...), no expone sus buses (tienen periferia) y siguen una arquitectura "Harvard" (varios tipos de memorias puden ser accesibles a la vez). Los PLCs son microcontroladores preparados para media (y a veces gran) escala y para entornos hostiles (industrias).

Las FPGAs no son CPUs, son circuitos programables (se podría fabricar una CPU con dichos componentes). Estas FPGAs son útiles para tiempo real real (tiempos mínimos) ya que creas tu el circuito a tu medida.

## 4.2. Medidas de Tiempo en Programas Secuenciales
Los tiempos ACET y WCET se medirán en ciclos de reloj más que en segundos.
Para medir los tiempos iremos a cada una de las partes del código y calcularemos el ACET y el WCET. Una vez medidos realizaremos lo siguiente:

- Más Exacta: Saber el tiempo que tarda cada instrucción (o con simulación o con datasheet). En [este datasheet](https://mop.cv.uma.es/pluginfile.php/1446791/mod_resource/content/0/atmega328_datasheet_doc8161.pdf) vienen los ciclos de reloj de cada instrucción en el apartado "31. Instruction Set Summary".

- Intermedia 1: Saco un 1 y un 0 por un puerto del MCU antes y despues de una instrucción respectivamente. Con un osciloscopio puedo ver el tiempo que ha tardado. La instrucción de sacar un valor por un puerto tarda un tiempo (aunque el jitter sea nulo), por lo que no es super exacto.

```c
#include <avr/io.h>

unsigned x;

int main(void)
{
unsigned char f;
x = 8;

PORTB |= 1 << 1;
for(f=0; f < 1000; f++) x+=2;
PORTB &= ~(1 << 1);
}
```

- Intermedia 2: Usar interrupciones que te midan tiempo. Hay varios delays en el proceso (interrupción, comandos de asignación...) y hay jitter.

```c
# include <avr/io.h>
# include <avr/interrupt.h>

volatine unsigned long tcount;

ISR(TIMER0COMP_vect)
{
   ++tcount;
}

int main(void)
{
   unsigned long t0, t1, measured_time;

   while (1)
   {
       t0 = tcount;
       /*código a medir*/
       t1 = tcount;
       measured_time = t1-t0;
   }
}
```

- Menos Exacta: Usar librerías de tiempo. Más delay y más jitter.

```c
#include <time.h>

int main(void)
{
   clock_t t0,t1;
   double measured_time;
   
   while(1)
   {
       t0 = clock();
       /*código a medir*/
       t1 = clock();
       measured_time = (double)t1-t0/(double)CLOCKS_PER_SEC;
   }
}
```

Finalmente hablaremos de como medir ciertos procesos.
- Decisiones ```if```: Hay un jitter porque dependiendo de si va por la rama ```if``` o por ```else``` tarda un tiempo u otro. Existe el tiempo de evaluar la condición $t_{cond}$, el tiempo de saltar a entre cuerpos $t_{jump_i}$ y el tiempo del cuerpo $t_{body_i}$. El WCET se calculará $WCET = t_{cond} + max(rama_{true}, rama_{false})$. El ACET se calculará $ACET = t_{cond} + P_{true}*rama_{true} + P_{false}*rama_{false}$ (siendo $P_i$ la probabilidad de ir por esa rama). Los valores de ${rama}_i$ son los valores ACET o WCET (depende de lo que queramos calcular) de cada rama.

- Bucles ```for```: Hay jitter porque depende de las condiciones, de lo que tarde cada iteración, etc. En cuanto a tiempos existen el tiempo de inicializar la variable iterativa $t_{init}$, el tiempo de evaluar la condición $t_{cond}$, los tiempos de saltos $t_{jump_i}$, el tiempo del cuerpo $t_{body}$ y el tiempo de actualizar la variable iterativa $t_{iter}$. El cálculo de WCET es $WCET = t_{init} + N * (t_{cond}+t_{bucle}) + t_{cond} + t_{jump-out}$. El tiempo del bucle incluye el cuerpo más los saltos internos. El ACET es igual pero con tiempos ACET.

- Llamadas a rutinas: Los tiempos de la rutina son el tiempo de prólogo $t_{prologue}$, el tiempo de preparar las variables locales $t_{locals}$, el tiempo del cuerpo $t_{body}$, el tiempo de devolver el valor $t_{retval}$, el tiempo de descartar las variables locales $t_{end-locals}$, el tiempo del epílogo $t_{epilogue}$ y el tiempo de vuelta al programa $t_{return}$. En cuanto a la llamada a la rutina también hay tiempos de preparar parámetros $t_{params}$, llamar a la rutina $t_{call}$ y obtener el resultado y borrar parámetros $t_{ret}$.

## 4.3. Escribir un Código Secuencial para Tiempo Real
Con el fin de acelerar el código existente:
- Usa otros algoritmos para el mismo problema y compara los tiempos.
- Intenta mirar que partes del código tardan más e intenta acelerar esas partes (por ejemplo, mejor escribir 3 veces el mismo código que meterlo en un bucle).
- Crea tamblas (LUTs) con valores precalculados para que se utilicen y no los tengas que calcular tú.
- Usar coma fija en vez de coma flotante.
- Escribir parte del código en ensamblador. En c se hace de la siguiente forma.
```c
asm volatile
(
   "ldi r18, 12          ; assembly code\n\t"
   "out 0x2e,r18         \n\t"
);
```
- Usar tiempos no productivos (el programa está esperando) para realizar cálculos.
- Cambiar el reloj de la CPU.
- Cambia la CPU por una más rápida.
- Hazlo con una FPGA (hazlo con electrónica).

Con el fin de desacelerar partes del código (añadir delays).

- Tiempos pequeños con ensamblador o lineas de c no productivas.
```c
asm volatile
(
   "nop    ; delay 1 CPU clock period \n\t"
);
```
```c
volatile unsigned p;   /*volatile es para que el compilador no optimice y borre esas lineas*/ 
p |= 0;    /*Un método*/
p++; p--;  /*Otro método*/
```
- Tiempos más grandes con bucles inútiles.

## 4.4. Delays Impredecibles en Códigos Secuenciales
Dentro de un ordenador con sistemas operativos hay delays impredecibles. Incluso en un MCU sin S.O. también hay cosas impredecibles como:
- CPU pipeline: Mecanismo para acelerar la ejecución. Para cada instrucción hay 5 etapas y con este método se pueden hacer el paralelo haciendo que cada instrucción tarde una etapa. Sin embargo hay instrucciones que son condicionales y no se puede empezar con la siguiente instrucción hasta que se termine. Esto implica un jitter. En el MCU [ATmega328P](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf), hay dos estapas de pipeline (fetch + decode y execute + update + interr).

<p align="center">
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/778a8e10-739d-4167-beb3-ce9710aa8d8d" />
</p>

- Memoria Caché: Te traes una parte de la memoria RAM a la memoria de la CPU y trabajas con ello.
- Memoria Virtual: Necesita grandes tiempos y gran jitter (debido a que tiene que encontrar hueco, darselo, escribir en el disco, etc...).
- Interrupciones: Las interrupciones tienen un delay.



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

## 5.2. Interfaces Digitales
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

Procedimiento:
- Incluir ```#include <avr/io.h>```
- Parar el timer (se hace poniendo el preescalado a 0)
- Decir qué interrupciones queremos que nos avise con ```TIMSK#```
- Resetear ```TCNT#```
- Escribir el ```OCR#@```
- Sacar por pines las señales
- Configurar ```TCCR#*```
- Cambiar el preescalado a un valor querido (en el momento que se haga, se empieza a contar).

## 5.4. Interfaces Analógicas
Los voltajes que manejan los MCUs son de pequeña magnitud (máximo 5V o 3.3V). Normalmente el rango de [0V - 5V] suele dar valores discretos de [0 - 1023]. Se generan estas señales utilizando DACs. Se leen estas señales utilizando ADCs (este proceso requiere varios pasos por lo que es más lento). El [ATmega328P](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf) no tiene DACs pero si un ADC que se comparte en cada canal de entrada y tarda 25 ciclos de reloj en realizar la primera conversión y 13 en las demás.

Los registros a utilizar son: ```ADCSRA``` (para configuración), el ```ADMUX``` (multiplexador que elige el canal) y el ```ADCH/L``` (dos registros que dan el valor leido).

<p align="center">
   <img width="1020" height="133" alt="image" src="https://github.com/user-attachments/assets/f51fa090-7759-44b3-9b3e-6ec6a8a6c4bf" />
   <img width="1018" height="102" alt="image" src="https://github.com/user-attachments/assets/dd2a7da6-941c-46f6-96ee-f1d61072fd70" />
</p>

Procedimiento 
- Incluir ```#include <avr/io.h>```
- Encender el ADC poniendo el bit ```ADEN``` del ```ADCSRA``` a 1.
- Configurar el resto: Interrupciones (```ADIE```), usar reloj preescalado (```ADPS```)...
- Configurar el multiplexor: Rango en voltaje (```REFS```), donde poner los 10 bits (```ADLAR```), elegir el canal (```MUX```).
- Empezar la conversión con ```ADSC```.
- Cuando termine la conversión, ```ADIF``` se vuelve 1.
- Leer ```ADCL``` (priemero) y ```ADCH``` (segundo).
- Si se hace pooling, poner a 1 el ```ADIF``` para borrarlo.

# 6. Gestión de Interrupciones
## 6.1. Conceptos Básicos
Interrupción: Señal eléctrica que produce una pausa del programa principal. Tiene jitter (debido a que se tiene que terminar la instrucción anterior) aunque este es mínimo, y tiene un prólogo y un epílogo que aumentan la latencia. Es una rutina que es llamada de forma asíncrona sin parámetros de entrada ni de retorno (por eso son necesarias las variables globales).

<p align="center">
   <img width="886" height="429" alt="image" src="https://github.com/user-attachments/assets/a1fd12f1-ff63-4be3-b840-4b7d431c4630" />
</p>

Existe una tabla de interrupciones las cuales tienen prioridad unas sobre las otras, es decir, tanto si se llaman varias a la vez como si una de ellas se ejecuta y durante su ejecución se llama otra, se realizará la que mayor prioridad tenga. Esta tabla está compuesta por:
- Las direcciones de cada ISR.
- Instrucciones máquinas que salten a la ISR.
- Datos procesables para obtener la dirección a la que saltar.

Los vectores de interrupción son los índices de la tabla.

La máscara global de interrupciones (i-bit) es un bit que se guarda en el registro de estados que indica si la CPU puede servir o no interrupciones. Las máscaras individuales de interrupciones son iguales que las globales pero para cada interrupción (activar o desactivar una u otra interrupción).

La flag de interrupción individual pendiente es un bit que se activa cuando una interrupción es llamada y se borra por la CPU cuando se termina. Se pueden leer con un pooling y que no sean atendidas pero que sean borradas por el usuario escribiendo un 1.

La prioridad de las interrupciones es:
- Intrínseca (hardware): cuando la CPU se encuentra con varias peticiones de interrupción a la vez.
- Extrínseca (prioridades anidadas): se produce una interrupción cuando se está ejecutando una ISR. El usuario puede cambiar la prioridad. Normalmente al entrar en una ISR se desactiva el i-bit y no puede entrar otra, sin embargo, si queremos se puede dar estas prioridades y que se haga una pausa en una para entrar en otra con mayor prioridad.

## 6.2. Secuencia Generar del Servicio de Interrupciones

Debido a que una interrupción se ejecuta al terminar la última instrucción, hay un jitter. Una vez terminada la instrucción, si hay alguna interrupción pendiente (y el i-bit está habilitado) se elige la que tenga una prioridad intrínseca más alta (de las que tengan su máscara individual habilitada).

Una vez elegida la interrupción a realizar se guarda la dirección de retorno en la pila de la memoria RAM, se guardan los registros de estados en la CPU, se desactiva el i-bit, miro la tabla de interrupciones para obtener la dirección de la ISR y salto a la ISR. Todo lo anterior al salto no puede durar más de 4 ciclos en el caso del ATmega328P. El salto tarda 3 ciclos en el caso del ATmega328P.

Finalmente se retorna con la instrucción máquina ```RETI``` o ```IRET```, esta acción reinicia las flags de estado de la CPU y el i-bit, borra la flag de interrupción indiividual y se salta a la dirección de retorno que se encontraba en la pila. Esta instrucción tarda 4 ciclos de reloj.

## 6.3. Interrucpiones Anidadas
Cuando se está realizando una ISR y llega otra interrupción (prioridades extrinsecas), esto se realiza en el código por el usuario. Dentro del cuerpo de la ISR se debe leer y guardar en variables locales el estado de la máscara individual. Se habilitan las máscaras de las interrupciones a las que queremos darle mayor prioridad. Se habilita el i-bit. Se ejecuta la ISR. Se deshabilita el i-bit. Restauramos las máscaras individuales como estaban antes. Se retorna la ISR.

## 6.4. Aspectos de la Implementación
Compilación paramétrica (```ISR(<NOMBRE_INTERRUPCION>)```)

En el uso de variables globales junto a ISR es comun utilizar ```volatile``` ya que si no el código del main se podrá optimizar y borrar ciertas partes del código al creer que son inútiles.

El uso de variables atómicas es útil en cuanto a las interrupciones. Por ejemplo, si se trata una variable de 16 bits, se tratan primero 8 bits y luego otros 8 bits. Entre ambos tratos se puede llamar a una ISR que cambie dicha variable y estropee el segundo tratamiento.
Si utilizamos variables atómicas, es decir, de menos de un bus (un byte en ATmega328P) esto no ocurre. Una variable atómica significa que es su uso va a ser correcto lo uses como lo uses.

Con el fin de calcular el WCET/ACET de una ISR es muy parecido a una rutina. La latencia $t_{lat}$ (tiempo desde que ocurre la interrupción hasta que se llama a la ISR), el prólogo $t_{pro}$ (se puede no introducir si la ISR es naked, pero esto puede dejar la CPU en un estado incorrecto), el cuerpo $t_{body}$, el epílogo $t_{epi}$ (es 0 si es naked) y el retorno $t_{ret}$.

Como las ISRs son un poco impredecibles, no deberían tener mucho código.

En el ATmega328P las direcciones de las ISRs están al principio de la memoria de programa.

## 6.5. Interrupciones en el ATmega328P

Es necesaria la librería ```#include avr/interrupt.h```. Está todo en el apartado 12 del datasheet.

<p align="center">
   <img width="668" height="581" alt="image" src="https://github.com/user-attachments/assets/1b006fdc-23c9-4960-971d-de0bb6aaa0e5" />
</p>

Tiene más prioridad cuanto menor es la diercción de programa. Para escribir la ISR se pone el nombre puesto en "Source", quitando los espacios y añadiendo ```_vect```.

En cuanto a la configuración, las máscaras individuales se encuentran en los bits ```EIMSK``` (interrupción externa), ```TIMSK*``` (Timer *) y ```ADCSRA``` (ADC)
Las flags de interrupciones pendientes están en ```EIFR```, ```TIFT*``` y ```ADCSRA```.
Si queremos elegir si la interrupción es por nivel o por flanco ```EICRA```.

Utilizando ```cli()``` y ```sei()``` habilitan y deshabilitan el i-bit.




# 7. Sistemas Operativos de Tiempo Real
## 7.1. Introducción
El objetivo de esta parte es entender el diseño de sistemas informáticos para el control de sistemas mecatrónicos para tiempo real
## 7.2. Sistemas en Tiempo Real (STR)
Los componentes se relacionan entre sí de forma material (procesos físicos, mecanismos...) donde el paso del tiempo es significativo. Puede tener un modelo que prediga su futuro y puede incluir interacciones con personas.

<p align="center">
   <img width="527" height="248" alt="image" src="https://github.com/user-attachments/assets/56f0ab17-50f2-4876-8f4c-7b4542af1aaa" />
</p>

Si estos procesos están controlados por un procesador, entonces hablamos de Sistemas Informáticos de Tiempo Real (SITR).

<p align="center">
   <img width="656" height="255" alt="image" src="https://github.com/user-attachments/assets/40e1a5e2-4bfa-47aa-b166-7ef5db384dc3" />
</p>

Características de un SITR
- Interfaz hombre-máquina: El operario usa los periféricos.
- Monitorización y Parametrización.
- Modelo Computacional del Sistema de Control.
- Instrumentación: Tiempos de Respuesta acotados.
- Sistema fisico de tiempo real.

<p align="center">
   <img width="917" height="440" alt="image" src="https://github.com/user-attachments/assets/6c07dbf3-cd30-46e2-9ab3-724293a3266f" />
</p>

Requisitos de un SITR
- Selección del HW/SW para tener un coste razonable.
- Representar el comportamiento temporal del sistema.
- Considerar el tiempo de la traducción del lenguaje al código máquina.
- Máximizar la flexibilidad y la tolerancia a fallos.
- Diseñar los test y elegir los equipos de prueba.
- Aplicar los sistemas abiertos disponibles.
- Medir los tiempos de respuesta y analizar el rendimiento para que se cumplan los requisitos temporales.

Tipos de STR
- Soft-RT: El rendimiento del sistema se degrada cuando no se cumple el "deadline".
- Hard-RT: El rendimiento es catastrófico cuando no se cumple el "deadline".

Concéptos Erróneos de los STR
- Sistema de tiempo real es igual a sistema rápido
- En análisis [rate-monotonic](https://www.google.com/search?q=rate-monotonic&oq=rate-monotonic&gs_lcrp=EgZjaHJvbWUyBggAEEUYOTIJCAEQABgTGIAEMggIAhAAGBMYHjIICAMQABgTGB4yCAgEEAAYExgeMggIBRAAGBMYHjIICAYQABgTGB4yCAgHEAAYExgeMggICBAAGBMYHjIICAkQABgTGB7SAQgzNzMxajBqN6gCALACAA&sourceid=chrome&ie=UTF-8) ha resuelto el problema de los STR.
- Hay metodologías universales para diseñar SITR.
- No hay necesidad de desarrollar nuevos SOTR (Sistemas Operativos de Tiempo Real) porque hay muchos productos disponibles en el mercado.
- El estudio de los SITR es teoría de planificación.

## 7.3. Diseño y Programación de SITR
- Secuenciales (PseudoKernels): Bucle de control por sondeo (poolled loop, super loop). Son los más sencillos y los más deterministas.
   - Características:
      - Recomendado para sistemas sencillos.
      - Factible sobre un HW muy básico.
      - No explota el paralelismo intrínseco de la aplicación.
      - No aísla las diferentes actividades.
      - Espera activa (consumo).
   - Desventajas:
      - Aunque se sincronice fácilmente con el temporizador del sistema: es dificil de implementar si un sistema necesita varios tiempos de ciclo diferentes, se deben dividir las funciones que excedan el tiempo de ciclo y complican el SW (dificil de entender).
      - Un cambio simple puede tener efectos colaterales impredecibles, multiplicando el tiempo de análisis y depuración.

- Dirigido por Interrupciones: Requieren soporte HW de interrupciones, pequeña sobrecarga por cambio de contexto, existen híbridos (incluyen una tarea de fondo) y tienen concurrencia sencilla sin SO.
   - Características:
      - Las rutinas de interrupción requieren soporte HW para gestionar interrupciones y aíslan unas actividades de otras.
      - El bucle de espera (segundo plano) realiza una espera activa y pone al procesador en modo bajo consumo (realiza tareasque no requieran tiempo real).
   - Desventajas:
      - Las operaciones críticas se procesan dentro de una Rutina de Tratamiento de Interrupción (RTI): Las RTI se hacen complejas con largos tiempos de ejecución y el anidamiento de RTI puede dar lugar a tiempos impredecibles y un mayor requereminto de espacio en la pila.
      - El intercambio de datos entre el bucle principal y las RTI es a través de variables globales compartidas.

- Concurrentes: Para sistemas de media y gran escala, necesitan soporte para multiprogramación, conlleva una sobrecarga para la gestión de tareas y utiliza SOTR.
   - La aplicación se divide en tareas autocontenidas.
   - Utiliza políticas para la planificación de su ejecución.
   - Se requiere un mecanismo para el intercambio de tareas: normalmente programado en ensamblador debido a que depende de la arquitectura del procesador.
   - Es necesario proveer mecanismos de sincronicación y comunicación entre tareas.
   - Las tareas deben poder acceder a temporizadores.
   - Permite diseño modular.
   - Multiprocesamiento: destion de procesos y threads (creación, terminación, prioridad...)
   - Comunicación entre procesos y tareas (IPC): Señales, semáforos, memoria compartida, colas de mensajes...
   - Dificultades con la sincronización: exclusión mutua, interbloqueo, inaniciń (inversión de prioridad)...
   - Necesita un siporte para la ejecución de procesos o threads en tiempo real (SOTR)
   - El componente que proporciona el SOTR es el planificador de tiempo real (scheduler): Elige qué proceso de la cola de listos se despacha, cuándo y en qué condiciones se expuñsa un proceso en ejecución (expropiación)...


- Implementación de SITR
   - En los SITR embebidos sencillos: la aplicación ejecuta las funciones en orden fijo, las RTI se usan para respuestas críticas en tiempo del programa y es buena solución para sistemas pequeños (liitaciones para aplicaciones más complejas).
   - Es posible crear un SITR sin un SOTR mediante ejecución de una o más funciones en un bucle de control (pseudokernel + RTI). Sin embargo, hay muchos asuntos relacionados con la planificación, la temporización y el mantenimiento y el SOTR se encarga de ello (liberando al programador).


## 7.4. Sistemas Operativos (SO)
El SO es un programa que controla la ejecución de los programas de aplicación. Actúa como interfaz etre las aplicaciones y el hardware.

<p align="center">
   <img width="438" height="447" alt="image" src="https://github.com/user-attachments/assets/d194d13d-d23c-419e-9e4b-a6e300787128" />
</p>

Los objetivos del SO son hacer que el ordenador sea más cómodo de usar, usar los recursos del sistema de forma eficiente y conseguir que el desarrollo efectivo, testeo e introducción de nuevas funcionalidades no interfiera con el servicio.

El SO proporciona:
- Acceso al sistema: Usuarios, grupos, permisos...
- Ejecución de programas: Colas de batch, planificación, privilegios
- Acceso a dispositivos de entrada/salida: interfaces red, discos, periféricos...
- Controlar el acceso a los ficheros: permisos, accesos concurrentes...
- Herramientas para el desarrollo de programas: editores, compiladores y depuradores (debuggers).
- Contabilidad: realizar estadísticas, monitorizar el rendimiento, anticipar futuras mejoras, usado para cobrarle a los usuarios.
- Detección y respuesta a errores: Errores HW interos y externos (errores de memoria, fallo en un dispositivo...), errores SW (overflow, acceso prohibido a direcciones de memoria...) y el SO puede no conceder la petición de una aplicación.

Gesión de Recursos del SO:
- Funciona igual que cualquier otro programa del ordenador.
- Renuncia al control del procesador para que lo usen otros programas (depende del procesador para volver a tomar el control)
- No realiza trabajo neto, solo dirige al procesador en el uso de recursos y en la temporización de otros trabajos.
- Gestiona procesos, recursos y memoria, y proteje la información.

Procesos:
- Es un programa en ejecución.
- Una instancia de un programa ejecutando en un procesador.
- La entidad que puede ser "asignada a" o "ejecutada en" un procesador.
- Una unidad de actividad caracterizada por un hilo secuencial de ejecución, un estado actual y un conjunto de recursos asociados.

Gestión de la Memoria:
- Aislar procesos.
- Gestión y asignación automática.
- Soporte para programación modular.
- Protección y control de acceso.
- Almacenamientod de larga duración.

Memoria Virtual:
- Permite al programador direccional la memoria desde un punto de vista lógico.
- Evita que haya un vacío entre el desalojo de un proceso y la carga del siguiente.
- Necesita soporte HW.
- El HW y el SO proporcionan al usuario un "procesador virtual".
- En procesos de TR se puede evitar que sus páginas abandonen la memoria física.

Sistema de Ficheros:
- Sistema de memoria persistente: permanece aunque se apague el sistema.
- La información se almacena en objetos con nombres llamados ficheros.
- Implementa el almacenamiento de larga duración (long-term).

Planificación y Gestión de Recursos:
- Justicia: Proporcionar un acceso igual y justo a todos los procesos de la misma clase (prioridad)
- Respuesta Diferencial: discriminar entre diferentes clases de trabajos (prioridad)
- Eficiencia: Maximizar la productividad, minimizar el tiempo de respuesta y acomodar al mayor número de usuarios posible.

Sistemas Operativos de Tiempo Real (SOTR):
- Es de TR si es capaz de dar un soporte a tiempo (tiene que sear reactivo, tener consciencia del tiempo...): Son creados explícitamente para ser SOTR o son SO modificados.
- Puede dar soporte de Hard-RT o de Soft-RT.
- Incluye características nuevas a los SO y propias de SITR.
- Excluye facilidades innecesarias en estos sistemas para hacerlos más pequeños simples y rápidos disminuyendo los requerminientos (CPU, memoria, consumo...).
- Cambios rápidos de procesos/threads (context switch).
- Pequeño tamaño (funcionalidad mínima y suficiente).
- Respuesta rápida a interrupciones externas (interrupt delay).
- Multitarea y soporte IPC, sincronización, señales...
- Planificación expropiativa basada en prioridades.
- Reducción de los intervalos en los que están inhabilitadas las insterrupciones.
- Primitivas para detener, reanudar y demorar tareas.
- Alarmas especiales y temporizadores.
- Archivos secuenciales para acumular datos a alta velocidad.

Respuesta a un Evento en un SO:
- Ocurre la interrupción externa (hay posibles retrasos por prioridad o ISRs deshabilitadas...)
- Cambio de modo/contexto.
- Ejecución de la RTI del kernel.
- Ejecución del manejador de interrupción del driver: el manejador debe hacer su trabajo y retornar tan pronto como sea posible. Si hay mucho trabajo no se puede hacer aquí dentro.
- Si el proceso debe despertar a un proceso bloqueado: Tras la ejecución de la RTI el SO debe ejecutar el planificador. Se cambia el modo/contexto (proceso activado) y el proceso se bloquea dentro de una llamada al sistema (ésta debe finalizar y retornar)
- Es dificil para un SO cumplir con el estándar POSIX y dar con una respuesta a un evento en TR.

Qué queda fuera del SO:
- Soporte para multitud de periféricos, tarjetas exp...: Tarjetas de sonido, gráficas y lectores de CD/DVD, manejo de controladores más sencillo (drivers)...
- Soporte para gestión de usuarios/multiusuario: En dispositivos embebidos, control de acceso, encriptación...
- Soporte para memoria virtual: En sistemas que pueden carecer de disco duro, en SOTR con memoria virtual, capacidad para desactivar la
paginación en la aplicaciones de TR.


# 8. Modularidad y Concurrencia
## 8.1. Módulos
Definiciones: 
- Módulo: La colección de objetos y operaciones relacioneadas a nivel lógico.
- Encapsulación: Técnica de aislamiento de una función dntro de un módulo (ocultación de la información, compilación separada, tipos abstractos de datos).
- El ingeniero de software decide como se descomponen los sitemas grandes en módulos.

Ocultación de la Información:
- Una estructura modular permite visibilidad reducida: permite que parte de la información quede oculta en el interior del módulo.
- La especificación y el cuerpo del módulo se pueden suministrar por separado.
- La especificación debería ser compilada sin que el cuerpo esté escrito.
- En C, los módulos no están bien formalizados.
- Los programadores utilizan un archivo ```.h``` para la interfaz y un archivo ```.c``` para el cuerpo.
- Los móduos no son entidades de primer nivel en los lenguajes de programación.

Tipos de datos abstractos
- Un módulo puede definir tanto un tipo de dato como las operaciones sobre dicho tipo.
- Los detalles sobre el tipo deben estar ocultas.
- Hay que declarar los tipos. Las funciones reciben instancias de los tipos como parámetros.
- En C, los parámetros se pasan como punteros para garantizar que el usuario no tiene conocimiento de los datos internos del tipo. En el archivo ```.h``` se proporciona una declaración incompleta del tipo.

```c
typedef struct queue_t *queue_ptr_t;
queue_ptr_t create();

int empty(queue_ptr_t Q);
void insertE(queue_ptr_t Q, element E);
void removeE(queue_ptr_t Q, element *E);
```

Resumen:
- Los módulos soportan: ocultación de información, compilación separada y tipos de datos abstractos.
- C tiene una estructura de módulos estática.
- C no tiene un soporte formal de módulos.
- La compilación separada permite la construcción de librerías de componentes precompilada.
- La descomposición de un programa de gran tamaño en módulos es la esencia de la programación de sistemas grandes.
- El uso de tipos abstractos de datos o programación orientada a objetos, ofrece una de las herramientas principales que los programadores pueden utilizar para gestionar grandes sistemas de software.

## 8.2. Concurrencia
La concurrencia es el nombre dado a las técnicas de programación para representar el paralelismo potencial y resolver los problemas de sincronización y comunicación.

La programación concurrente es importante porque proporciona un marco en el que estudiar el paralelismo sin empantanarse en la implementación.

La implementación del paralelismo es un tema de ingeniería del computador (HW y SW) que es independiente de la programación concurrente.

<p align="center">
   <img width="841" height="572" alt="image" src="https://github.com/user-attachments/assets/84e1f76d-8c2f-4158-b7f4-cc6e9252b087" />
</p>

Es necesario ya que permite poder usar más de un ordenador para resolver un problema (operando en paralelo). Se crea un programa secuencial que maneja las diferentes actividades concurrentes. Esto complica la descomposición del problema.

Terminología:
- Un programa concurrente es una agrupación de procesos autónomos que se ejecutan (lógicamente) en paralelo. Cada proceso tiene  una secuencia de ejecución.
- Tipos de Implementación
   - Multiprogramación: Un unico procesador realiza varios procesos (se multiplexan los procesos)
   - Multiprocesamiento: Se utiliza un multiprocesador que tiene acceso a memoria distribuida.
   - Procesamiento Distribuido: Hay varios procesadores que no comparten memoria.

Procesos y Threads:

- Un proceso es un programa en ejecución. Todos los SO pueden crear procesos.
- Cada proceso tiene su memoria aislada (memoria virtual). Un proceso A no puede leer ni cambiar la memoria de un proceso B.
- Un thread (hilo) es una subtarea dentro de un proceso (al abrir chrome, un hilo muestra la página, otro descarga el archivo, otro reproduce un video...). Todos los hulos comparten la misma memoria (no tienen memoria aislada). Los KLT (Kernel Level Threads) los administra el SO y los ULT (User Level Threads) el SO ni siquiera saben que existen y se gestionan desde una librería de lenguaje.
- Un thread puede leer o modificar cualquier dato del proceso (tienen acceso ilimitado a la memoria virtual del proceso).
- Como dos threads pueden cambiar la misma variable a la vez, hay que proteger el acceso a los datos compartidos. Esto se hace con mecanismos como "mutex", "semáforos", "variables de condición", "monitores"...
- Hay un debate si el lenguaje (C, Java...) debe incluir herramientas de concurrencia o es mejor dejárselo al SO.

Programación:

Cuando ejecutamos un programa este programa se convierte en un proceso. Este proceso inicial se llama "proceso padre". 

- Fork: El "proceso padre" puede crear otros procesos ("procesos hijos") utilizando dicho comando. El "proceso hijo" tiene el mismo código que el proceso padre y se empieza a ejecutar a partir del comando ```fork()``` en paralelo al "proceso padre". El hijo copia el valor de las variables del padre, aunque a partir de su creación, la memoria de cada proceso es aislada.

```c
printf("A\n");
fork();
printf("B\n");
/*El resultado será A B B (siendo el segundo "B" impreso por el "proceso hijo")*/
```

Si el "proceso padre" realiza el comando ```pid_t pid_hijo = fork();``` obtiene el ID del "proceso hijo" que acaba de crear. Si un hijo realiza el comando, el ID obtenido será ```0```. Cuando se realiza el ```fork()``` primero se copian todas las variables del padre al hijo, se crea el hijo y después se le asigna el valor a la variable ```pid_hijo```. Esto quiere decir que aunque el hijo copie todas las variables del padre, la variable ```pid_hijo``` no tendrá el mismo valor que el padre porque primero se han copiado, luego se ha creado el hijo y después se ha asignado el valor de esa variable.

Un proceso puede conocer su ID con el comando ```pid_t mypid = getpid();```.

El comando ```exit(0)``` termina inmediatamente el proceso que lo ejecuta.

Para que un hijo realice un proceso hay varias opciones.
```c
for (int i = 0; i < 3; i++) {
    pid_t pid = fork();

    if (pid == 0) {
        // ESTO lo ejecuta CADA hijo según su valor de i
        printf("Soy el hijo %d con PID %d\n", i, getpid());

        if (i == 0) { tarea_del_hijo_0(); }
        if (i == 1) { tarea_del_hijo_1(); }
        if (i == 2) { tarea_del_hijo_2(); }

        exit(0);   // IMPORTANTE para evitar que el hijo siga creando hijos
    }
}
```
```c
pid_t pid = fork();
if (pid == 0) {
    pid_t yo = getpid();

    if (yo % 2 == 0) {
        tarea_par();
    } else {
        tarea_impar();
    }
}
```
```c
pid_t hijos[3];

for (int i = 0; i < 3; i++) {
    hijos[i] = fork();

    if (hijos[i] == 0) {
        ejecutar_tarea(i);
        exit(0);
    }
}
```
```c
pid_t pid1 = fork();
if (pid1 == 0) {
    tarea1();
    exit(0);
}

pid_t pid2 = fork();
if (pid2 == 0) {
    tarea2();
    exit(0);
}

pid_t pid3 = fork();
if (pid3 == 0) {
    tarea3();
    exit(0);
}
```
```c
pid_t pid = fork();

if (pid == 0) {
    execl("/bin/ls", "ls", "-l", NULL);  // hijo ejecuta ls
}
```

- Pthread_Create: Este comando crea threads dentro de un proceso que comparten todos la misma memoria (son más ligeros que la creación de un proceso). Cada thread tiene atributos, datos que controlan como se controla el thread (tamaño de pila, política de planificación, prioridades...). En POSIX estos atributos se guardan en una estructura especial.

Los threads se crean dandole el ID del thread, los atributos, una función creada en el programa y los parámetros de dicha función. Estos parámetros son variables las cuales el thread va a poder observar sus cambios en todo momento al compartir la misma memoria que el proceso.

```c
#include <pthread.h>         /* Librería POSIX Necesaria */
pthread_attr_t attributes;   /* Estructura de Atributos */
pthread_t xp, yp, zp;        /* Variables que guardan los IDs*/


void controller(int *dim)
{
   while (1) 
   {
       move_arm(*dim);
   }
}

}

int main() 
{
   PTHREAD_ATTR_INIT(&attributes);   /* Valores default de los atributos*/

   int X = obtenerX();
   int Y = obtenerY();
   int Z = obtenerZ();

   /* Creación de 3 threads que utilizan la misma función */
   PTHREAD_CREATE(&xp, &attributes, (void *)controller, &X);
   PTHREAD_CREATE(&yp, &attributes, (void *)controller, &Y);
   PTHREAD_CREATE(&zp, &attributes, (void *)controller, &Z);
   
   PTHREAD_JOIN(xp, &result);       /* Bloquea el proceso hasta que se terminen los threads*/

   exit(-1)       /* Devolvería un error ya que la función "controller" es un bucle y los threads no deberían terminar*/
}
```

- Debe la concurrencia están en el SO o en el lenguaje
   - A favor de estar en el SO: Es más facil componer aplicaciones multiproceso desarrollando en el lenguaje que mejor se adapte a sus requerimientos, hay estándares de concurrencia (POSIX) que cumplen muchos SO.
   - A davor de estar en el lenguaje: Los programas son más legibles y mantenibles, un sistema embebido puede no tener SO, para SOs diferentes puedes llevar el mismo programa.

## 8.3. Práctica Concurrencia

- [Concurrencia con Procesos](https://github.com/IvanCS-Chenfu/Master/blob/main/Tiempo%20Real%20para%20SIstemas%20Mecatr%C3%B3nicos/Segunda%20Parte/Pr%C3%A1ctica%201/dividing-server/dividing-server-1_fork.c)

Explicación del código:
1. El proceso padre obtiene un número
```c
printf("[PARENT SERVER] Give me a number: ");
fflush(stdout);
n = scanf("%d", &number);
```
2. El padre crea un hijo
```c
pid = fork();
```
3. El hijo hace calculos con el número y termina.
```c
switch (pid)
{
   case 0: // CHILD PROCESS on successful fork()
   {
     /* CUERPO */
     return (EXIT_SUCCESS);
     break;
   }
}
```
4. El padre espera a que el hijo termine y se repite el bucle.
```c
switch (pid)
{
   default: // PARENT PROCESS on successful fork()
   {
       pid2 = waitpid(pid, &status, 0);
       /* CUERPO */
   }
}
```

Posibles Casos de Error: En este caso si el proceso hijo tiene un error, el hijo muere pero el padre sobrevive obteniendo una señal de ```WIFSIGNALED```.

Si el número es 0, el hijo no puede dividir.
```c
result = N / number;
```

Si el número es -1, el hijo devuelve un error.
```c
if (ZERO_PAGE_KEY == number)
{
  printf("\n[CHILD PROCESS %d] accesing through NULL pointer\n", pid);
  *c = 0;
}
```

Si el número a introducir es una letra (```n = 0```), el padre no crea al hijo y repite el bucle.

```c
n = scanf("%d", &number);
if (1 == n)
{
   pid = fork();
   /* CUERPO */
}
else
{
   scanf("%*[^\n]%*c"); // clear stdin
   fprintf(stderr, "[PARENT SERVER] Not a valid number!\n");
}
```

- [Concurrencia con Threads](https://github.com/IvanCS-Chenfu/Master/blob/main/Tiempo%20Real%20para%20SIstemas%20Mecatr%C3%B3nicos/Segunda%20Parte/Pr%C3%A1ctica%201/dividing-server/dividing-server-2_mt.c)

Explicación del código:
1. El thread principal obtiene un número
```c
printf("[main thread]: Give me a number: ");
fflush(stdout);
n = scanf("%d", &number);
```
2. El hilo principal crea un thread (función ```void *worker(void *argv)```) con atributos nulos y el número como parámetro.
```c
status = pthread_create(&th1, NULL, worker, (void *) &number);
```
3. El thread "worker" obtiene el número hace cálculos con el número y termina
```c
void *worker(void *argv)
{
  int local_number = *((int *) argv);
  /* CUERPO*/
  pthread_exit(NULL);
}
```
4. El thread principal espera a que el thread "worker" termine y se repite el bucle
```c
pthread_join(th1, NULL);
```

Posibles Casos de Error: En este caso si el thread "worker" tiene un error, el proceso completo muere.

Si el número es 0, el thread "worker" no puede dividir.
```c
local_result = N / local_number;
```

Si el número es -1, el thread "worker" devuelve un error.
```c
if (ZERO_PAGE_KEY == local_number)
{
  printf("\t\t\t[Worker 0x%08lx]: accesing through NULL pointer\n", (long) tid);
  *c = 0; // c points to NULL, trying to write into invalid page!
}
```

Si el número a introducir es una letra (```n = 0```), el thread principal no crea al thread "worker" y repite el bucle.

```c
n = scanf("%d", &number);
if (1 == n)
{
   status = pthread_create(&th1, NULL, worker, (void *) &number);
   /* CUERPO */
}
else
{
   scanf("%*[^\n]%*c"); // clear stdin
   fprintf(stderr, "[main thread]: Not a valid number!\n");
}
```

- [Concurrencia con Threads (2)](https://github.com/IvanCS-Chenfu/Master/blob/main/Tiempo%20Real%20para%20SIstemas%20Mecatr%C3%B3nicos/Segunda%20Parte/Pr%C3%A1ctica%201/dividing-server/dividing-server-3_mt_corruptstack.c)

Explicación del código:
1. El thread principal obtiene un número
```c
printf("[main thread]: Give me a number: ");
fflush(stdout);
n = scanf("%d", &number);
```
2. El thread principal crea un thread (función ```void *worker(void *argv)```) con atributos nulos y el número como parámetro.
```c
status = pthread_create(&th1, NULL, worker, (void *) &number);
```
3. El thread "worker" obtiene el número hace cálculos con el número y termina
```c
void *worker(void *argv)
{
  int local_number = *((int *) argv);
  if (-1 == local_number)
  {
     /* CUERPO*/
  }
  else if (CORRUPT_KEY == local_number)
  {
     /* CUERPO*/
  }
  else
  {
     /* CUERPO*/
  }

  pthread_exit(NULL);
}
```
4. El thread principal llama a la función ```void calling_something(int *b)```  y espera a que el thread "worker" termine y se repite el bucle
```c
calling_something(&number);
printf("[main thread]: returned from subroutine\n");
pthread_join(th1, NULL);
```

5. La función ```void calling_something(int *b)``` cmabia los valores de las variables globales ```globalp1``` y ```globalp2```.
```c
void calling_something(int *b)
{
  int a;
  /* Get memory addresses surrounding the return stack of this call */
  globalp1 = &a; /* First local variable (on stack, *below* return addrress) */
  globalp2 = b; /* Argument (&number) points on the stack *above* the return address */
  
  /* CUERPO */
}
```

6. En el caso de que en el thread "worker" tengamos la condición ```else if (CORRUPT_KEY == local_number)```, se cambiarán todos los valores de la memoria entre ```globalp1``` y ```globalp2```. Esto nos muestra como distintos threads atúan sobre la misma memoria.

```c
printf("\t\t[Worker 0x%08lx]: overwriting stack of main thread\n", (long) tid);
for (stackp = globalp1; stackp < globalp2; stackp++)
      *stackp = 0;
```

Posibles Casos de Error: En este caso si el thread "worker" tiene un error, el proceso completo muere.

Si el número es 0, el thread "worker" no puede dividir.
```c
local_result = N / local_number;
```

Si el número es -1, el thread "worker" devuelve un error.
```c
if (ZERO_PAGE_KEY == local_number)
{
  printf("\t\t\t[Worker 0x%08lx]: accesing through NULL pointer\n", (long) tid);
  *c = 0; // c points to NULL, trying to write into invalid page!
}
```

Si el número a introducir es una letra (```n = 0```), el thread principal no crea al thread "worker" y repite el bucle.
```c
n = scanf("%d", &number);
if (1 == n)
{
   status = pthread_create(&th1, NULL, worker, (void *) &number);
   /* CUERPO */
}
else
{
   scanf("%*[^\n]%*c"); // clear stdin
   fprintf(stderr, "[main thread]: Not a valid number!\n");
}
```

Si el número es -2, el thread "worker" elimina de la memoria la dirección de retorno de la función ```void calling_something(int *b)```. Por eso la función no puede realizar el ```return``` y da error.

```c
void calling_something(int *b)
{
  globalp1 = &a; /* First local variable (on stack, *below* return addrress) */
  globalp2 = b; /* Argument (&number) points on the stack *above* the return address */
  /* CUERPO */
  return; // access to return address on stack (if still available)
}
```

- Tiempo entre [Procesos](https://github.com/IvanCS-Chenfu/Master/blob/main/Tiempo%20Real%20para%20SIstemas%20Mecatr%C3%B3nicos/Segunda%20Parte/Pr%C3%A1ctica%201/dividing-server/dividing-server-4_forkrate.c) y [Threads](https://github.com/IvanCS-Chenfu/Master/blob/main/Tiempo%20Real%20para%20SIstemas%20Mecatr%C3%B3nicos/Segunda%20Parte/Pr%C3%A1ctica%201/dividing-server/dividing-server-5_threadrate.c):

10000 Procesos: ```2.028806 seconds```
<p align="center">
   <img width="727" height="75" alt="image" src="https://github.com/user-attachments/assets/1eb9e550-6bd8-4b2d-9cc7-d52c35280090" />
</p>

10000 Threads: ```0.284165 seconds```
<p align="center">
   <img width="727" height="75" alt="image" src="https://github.com/user-attachments/assets/3310d46e-355b-4cd8-89a2-14bc14a1637e" />
</p>


## 8.4. Sincronización y Comunicación
### 8.4.1. Definiciones
- Sincronización: Cómo se entrelazan las acciones de los procesos restringiendose unas a otras, por ejemplo, una acción de un proceso solo ocurre tras la acción en otro. (Si un buffer está lleno, el productor no puede asignar datos. Si un buffer está vacío, el consumidor no puede obtener datos).

- Comunicación: Paso de información entre procesos

Ambos conceptos están relacionados ya que la comunicación requiere sincronización y la sincronizacion puede ser consideada comunicación sin contenido.

### 8.4.2. Comunicación por Variables
Compartir variables entre procesos es poco fiable ya que, por ejemplo, si dos procesos se comunican cambiando el valor de ```x```, cada proceso tiene que cargar el valor de ```x``` (load), asignarle un valor y guardar dicha variable en memoria (store). Estas son 3 instrucciones que no se realizan de forma atómica y podrían solaparse en ambos procesos.

En [este código](https://github.com/IvanCS-Chenfu/Master/blob/main/Tiempo%20Real%20para%20SIstemas%20Mecatr%C3%B3nicos/Segunda%20Parte/Sincronizaci%C3%B3n%20y%20Comunicaci%C3%B3n/resource_access/2_parallel_access.c) hay dos procesos que se ejecutan de forma concurrente 1000000 de veces cada uno. Un proceso incrementa una variable y otro la decrementa. El valor de esa variable debería ser 0, sin embargo:

<p align="center">
   <img width="385" height="21" alt="image" src="https://github.com/user-attachments/assets/2d55a3e8-0e76-4c84-b419-2497129504ec" />
   <img width="384" height="23" alt="image" src="https://github.com/user-attachments/assets/967a780d-f719-4766-a8e4-12ff6d914be0" />
   <img width="384" height="23" alt="image" src="https://github.com/user-attachments/assets/aed031c0-840e-442a-b80a-54427444d347" />
</p>

Estas instrucciones (como muchas otras) deben realizarse seguidas (de manera secuencial y no concurrentemente con otras instrucciones de otros procesos). Estas secuencias se llaman "Secciones Críticas" y la sincronización necesaria para que las secciones críticas funcionen correctamente se llama "Exclusión Mutua". Esto hará que esa parte del código se realice de forma atómica.

- Espera Activa

Se utilizan "flags" compartidas que cada proceso comprueba antes de realizar una acción y activa para que otro proceso realice algo.

Funciona bien en cuanto a sincronización pero no hay métodos simples de exclusión mutua (es complicado hacer código secuencial atómico).

Estos algoritmos generalmente son ineficientes ya que un proceso se mantiene en bucle (aunque no tenga nada que hacer) comprobando la flag y gastando CPU.

- Semáforos

Es una variable entera ```S``` no negativa a la cual solo se puede acceder mediante instrucciones P (wait) y V (signal/post).

Al ejecutar una instrucción P (wait) y ```(S > 0)``` se realiza la instrucción ```S--```. En el caso de que ```(S == 0)``` el proceso se quedará bloqueado hasta que otro proceso incremente ```S``` (en ese caso el proceso actual se desbloqueará, realizará ```S--``` y seguirá con la siguiente instrucción).

Al ejecutar una instrucción V (signal) se realiza la instrucción ```S++```.

Estas instrucciones son atómicas.

En el siguiente caso, si el semáforo ```mutex``` empieza con el valor 1, cuando se ejecute el ```statemente Y```, el semáforo tendrá el valor de 0 (debido al ```wait(mutex)```) por lo que el otro proceso, cuando termine el ```statement A``` se quedará bloqueado en la sentencia ```wait(mutex)``` hasta que el proceso ```P1``` realice la acción ```signal(mutex)``` (haciendo que el semáforo tenga el valor de 1).

En [este código](https://github.com/IvanCS-Chenfu/Master/blob/main/Tiempo%20Real%20para%20SIstemas%20Mecatr%C3%B3nicos/Segunda%20Parte/Sincronizaci%C3%B3n%20y%20Comunicaci%C3%B3n/resource_access/3_protected_access.c) se crea un semáforo con la variable ```pthread_spinlock_t lock;```. Esta variable tiene que ser parte de una estructura que tenga el dato al cual queremos realizar la exclusión mutua.

```c
typedef struct {
	int data;
	pthread_spinlock_t lock;
} protected_data_t;

protected_data_t *p;
```

Finalmente se realiza la instrucción P (wait) con ```pthread_spin_lock(&p->lock)``` y la instrucción V (signal) con ```pthread_spin_unlock(&p->lock);```.

```c
pthread_spin_lock(&p->lock);
p->data++;	// <- use of shared data (critical section)
pthread_spin_unlock(&p->lock);
```

Esto tiene inconvenientes, por ejemplo el deadlock (que ambos procesos se queden bloqueados en la sentencia ```wait``` esperando a que uno despierte al otro, sin embargo, al estar bloqueados no pueden), o el livelock (ambos procesos se quedan en un bucle esperando a que alguien cambie un flag, sin embargo, dentro del buble no hay sentencias de cambiar el flag.)

Existen semáforos binarios y genericos (contadores)

<p align="center">
   <img width="836" height="268" alt="image" src="https://github.com/user-attachments/assets/25c18f95-3ee4-4740-9fae-ec3a6cdcbfb9" />
</p>

Utilizando POSIX tenemos varias instrucciones para realizar la Exclusión Mutua (mutex)

En [este código](https://github.com/IvanCS-Chenfu/Master/blob/main/Tiempo%20Real%20para%20SIstemas%20Mecatr%C3%B3nicos/Segunda%20Parte/Sincronizaci%C3%B3n%20y%20Comunicaci%C3%B3n/capacity_exclusion/2_mutual_exclusion.c), se crean 20 procesos los cuales se va a ir ejecutando de uno en uno en orden (y hasta que no termine uno no se ejecutará el siguiente).

Se debe pensar en ```mutex``` como un buffer en el cual van entrando procesos y se van poneindo a la cola. Cuando alguien realiza el ```unlock```, se despierta el primero de la cola.

```c
pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;  /* Creación mutex como variable global*/

/* En el cuerpo de la función thread*/
{
   pthread_mutex_lock(&mutex);    /*Bloqueo para que al pasar un thread los demás se queden esperando en cola*/
   /* Cuerpo de la Sección Crítica*/
   pthread_mutex_unlock(&mutex);  /*Desbloqueo del mutex para que pase el primero de la cola*/
}
```

En [este código](https://github.com/IvanCS-Chenfu/Master/blob/main/Tiempo%20Real%20para%20SIstemas%20Mecatr%C3%B3nicos/Segunda%20Parte/Sincronizaci%C3%B3n%20y%20Comunicaci%C3%B3n/capacity_exclusion/3_int_capacity_excl.c), se cambia el ```mutex``` por un semáforo de capacidad 3 el cual dejará entrar en la sección crítica procesos de 3 en 3. Cuando termine un proceso se introducirá el siguiente de la cola, sin embargo, solo podrá haber como máximo 3 procesos en la sección crítica.

Recordar que el semáforo es un valor entre 0 y 3. Con la intstrucción ```sem_wait``` se resta un valor al semáforo o se queda el thread bloqueado en cola. Con la instrucción ```sem_post``` se incrementa el valor del semáforod dejando pasar al siguiente de la cola.

```c
sem_t capacity;  /* Creación del semáforo como variable global*/
sem_init(&capacity, 0, 3);

/* En el cuerpo de la función thread*/
{
   sem_wait(&capacity);    /*Se bloquean threads en la cola de "capacity" hasta que el semáforo sea mayor a 0*/
   /* Cuerpo de la Sección Crítica*/
   sem_post(&capacity);    /*Incremento el semáforo para dejar pasar al siguiente de la cola*/
}
```

En [este código](https://github.com/IvanCS-Chenfu/Master/blob/main/Tiempo%20Real%20para%20SIstemas%20Mecatr%C3%B3nicos/Segunda%20Parte/Sincronizaci%C3%B3n%20y%20Comunicaci%C3%B3n/capacity_exclusion/4_not_int_cap_excl.c) cada proceso gastará un número entre el 1 y el 3 de "energía". El número máximo de "energía" es 5 por lo que se podrán meter tantos procesos como gasten la "energía" (5 procesos de 1 de "energía", 1 proceso de 3 y otro de 2 de "energía"...)

En este ejemplo hay 2 colas en las que se esperan los procesos, ```mutex```y ```cond```.

```c
pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;
pthread_cond_t cond = PTHREAD_COND_INITIALIZER;
int available = 5;
```

Sabiendo que la función ```cond_evaluation``` comprueba si queda "energía" disponible para que el proceso pueda entrar, en el caso de que haya "energía" suficiente ocurre lo siguiente: Se cierra el mutex para evaluar la condición de uno en uno, al haber "energía" suficiente este proceso entra en la Sección Crítica por lo que queda menos "energía" disponible (se resta). Ahora se permite que el siguiente proceso evalúe la condición (con el nuevo valor de ```available```). El proceso realiza la sección crítica y al terminar hay más "energía" disponible (se suma).

En el caso de que no haya suficiente "energía" el procesos se queda en la cola de ```cond``` y libera el ```mutex``` para que el siguiente proceso pueda evaluar la condición (esto permite que si hay poca "energía", un proceso de 3 de no pueda entrar pero que si el siguiente proceso gasta 1, sí pueda entrar). Finalmente, cuando un proceso termina la sección crítica libera al primero de la cola de ```cond``` (utilizando ```pthread_cond_signal```) para que vuelva a evaluar la condición para ver si hay suficiente "energía" o no.

```c
{
   pthread_mutex_lock(&mutex);
   while (!cond_evaluation(n, available, required)) pthread_cond_wait(&cond, &mutex);
   available -= required;
   pthread_mutex_unlock(&mutex);

   /* Cuerpo de la Sección Crítica*/

   pthread_mutex_lock(&mutex);
   available += required;

   pthread_cond_signal(&cond);
   //pthread_cond_broadcast(&cond);	// smaller ones overtake biggers
}
```

Hay muchos comandos de este tipo que se encuentran en [este pdf](https://mop.cv.uma.es/pluginfile.php/1446850/mod_resource/content/5/2_Modularidad_y_Concurrencia.pdf).

- Lectores y Escritores: Hay que tener en cuenta que infinitos lectores pueden leer la misma variable a la vez pero solo un escritor puede escribir en una variable de forma secuencial (no puede haber concurrencia). Ni si quiera un lector puede leer una variable mientras un escritor está escribiendo en ella. POSIX proporciona cerrojos de lecuta/escritora (```rwlock```)

- Definiciones Repaso:
   - Critical Section: código que debe ejecutarse bajo exclusión mutua.
   - Productor-Consumidor: dos o más procesos intercambian datos a través de un buffer finito.
   - Espera Activa: un proceso comprueba continuamente una condición para ver si puede progresar.
   - Livelock: una condición de error en la que uno o más procesos no pueden progresar mientras que están usando ciclos de procesamiento.
   - Interbloqueo: una colección de procesos bloqueados que no pueden progresar.
   - Inanición: un proceso no puede progresar porque no se le asigna un recurso que necesita.
   - Elementos: Semáforos, Mutex y variables de condición, Rwlocks y  Barriers.


## 8.4.3. Práctica Sincronización y Comunicación
[Código](https://github.com/IvanCS-Chenfu/Master/blob/main/Tiempo%20Real%20para%20SIstemas%20Mecatr%C3%B3nicos/Segunda%20Parte/Pr%C3%A1ctica%202/02_barbershop/barbershop_1.c)

1. Qué mecanismos se usan:
Semáforos POSIX de tipo contador (```capacidad_maxima```, ```sofa```, ```sillon```, ```coord```...) y de tipo binario/mutex (```mutex1```, ```me```, ```md```)

Todo esto ocurre en un único proceso con varios threads.

2. Numero máximo de clientes en los recursos limitados
Aforo de la barbería
```c
sem_init(&capacidad_maxima, 0, maxcap);
/* Cliente Entra */
sem_wait(&capacidad_maxima);   
/* Cliente Sale */
sem_post(&capacidad_maxima);
```

Sofá
```c
sem_init(&sofa, 0, nsofa);
/* Cliente Se Sienta en Sofá */
sem_wait(&sofa);
/* Cliente Se Levanta del Sofá*/
sem_post(&sofa);
```

Sillón Barbero
```c
sem_init(&sillon, 0, nbarbero);
/* Cliente Se Sienta en Sillón */
sem_wait(&sillon);
/* Cliente Se Levanta del Sillón */
sem_post(&sillon);
```

Si un thread llega a un ```sem_wait()``` y el semáforo vale 0, se quedará dicho thread bloqueado (encolado en el semáforo) hasta que alguien sume uno al semáforo. 

3. Comunicación entre Clientes y Servidores
Se utiliza un buffer circular en memoria compartida que actúa como cola de mensajes de tickets.

```c
#define TAM_COLA MAX_THREADS
ticket_t q[TAM_COLA];
int head, tail;
sem_t hueco, item, me, md;
```

Los clientes producen mensajes con ```encolar(ticket)``` y los barberos consumen con ```desencolar()```.

```c
void encolar(ticket_t t)
{
  sem_wait(&hueco);
  sem_wait(&me);
  q[tail++]=t;
  if (tail>=TAM_COLA) tail=0;
  sem_post(&me);
  sem_post(&item);
}

ticket_t desencolar()
{
  sem_wait(&item);
  sem_wait(&md);
  ticket_t t=q[head++];
  if(head>=TAM_COLA) head=0;
  sem_post(&md);
  sem_post(&hueco);
  return t;
}
```

- ```hueco``` y ```item```: controlan cuantos mensajes hay en la cola.
- ```me``` y ```md```: dan exclusión mutua sobre ```tail``` y ```head```.

4. Corrupción de los datos
- Exclusión entre clientes

```c
sem_wait(&mutex1);
minumero = count;
count++;
sem_post(&mutex1);
```
```c
sem_wait(&me);
q[tail++]=t;
if (tail>=TAM_COLA) tail=0;
sem_post(&me);
```

- Exclusión entre servidores

```c
sem_wait(&md);
ticket_t t=q[head++];
if(head>=TAM_COLA) head=0;
sem_post(&md);
```

- Relación cliente - servidor
Los clientes sólo escriben en la cola (productores: ```encolar()```).

Los barberos sólo leen de la cola (consumidores: ```desencolar()```).

Los semáforos ```item``` y ```hueco``` garantizan: Un barbero nunca lee de una posición vacía. Un cliente nunca sobreescribe una posición todavía no consumida.

Para otros recursos compartidos (sillones, sofá, aforo, servicios activos) se usan semáforos contadores (```sillon```, ```sofa```, ```capacidad_maxima```, ```coord```) que coordinan clientes y servidores indirectamente.

5. Numero de Servidores (barbero + cajero) y cuántos están en ejecución como máximo.

Se crea 1 cajero y 3 barberos por defecto.

```c
/* Por defecto nbarbero = 3 */
if ((nbarbero<=0)||(nbarbero+1>MAX_THREADS)) nbarbero=3;
/* Crear un cajero*/
pthread_create(&tid[0], NULL, cajero, (void *)0);
/* Crear 3 barberos */
for (i=1; i<=nbarbero; i++)
    pthread_create(&tid[i], NULL, barbero, (void *)i);
```

Los barberos y cajeros usan el semáforo ```coord``` el cual tiene como máximo una cola de 3.
```c
sem_init(&coord, 0, nbarbero);
```
```c
sem_wait(&coord);
printf("B%ld comienza a cortar el pelo al cliente C%d.\n",n,micliente);
core_barbero(rand()%5); /* Accion del servidor barbero*/
printf("B%ld termina de cortar el pelo al cliente C%d.\n",n,micliente);
sem_post(&coord);
```
```c
sem_wait(&coord);
printf("$  acepta el pago.\n");
core_cajero(0); /* Accion del servidor cajero */
printf("$  entrega la factura.\n");
sem_post(&coord);
```

6. Disfunción en la coordinación entre clientes y barberos
```B1``` estaba cortando a ```C0``` y ```B3``` a ```C4```, como ```B3``` tarda menos que ```B1```, desencola al primer cliente en el semaforo ```terminacion```, en este caso el primero que entró fue ```C0```.

```bash
B1 comienza a cortar el pelo al cliente C0.
...
B3 comienza a cortar el pelo al cliente C4.
...
B3 termina de cortar el pelo al cliente C4.   <-- termina B3 con C4
C0 se levanta del sillon del barbero.        <-- se levanta C0 (¡no C4!)
C0 paga al cajero y espera la factura.
B3 limpia el sillon usado por el cliente C4.
```

Barbero
```c
printf("B%ld termina de cortar...", n, micliente);
sem_post(&terminacion);
```

Cliente
```c
sem_wait(&terminacion);
printf("C%d se levanta del sillon del barbero.\n",minumero);
```

7. Coordinación correcta entre clientes y barberos
Cada cliente crea su propio semáforo de terminación

Antes:
```c
typedef struct{
  int number;
}ticket_t;
```

Después:
```c
typedef struct{
  int number;
  sem_t* terminacion;
}ticket_t;
```

El cliente crea el semáforo de terminación

```c
sem_t terminacion;
sem_init(&terminacion, 0, 0);

ticket.number = minumero;
ticket.terminacion = &terminacion;
encolar(ticket);

sem_wait(&terminacion);
```

El barbero recibe el puntero al semáforo correcto

```c
ticket = desencolar();
micliente  = ticket.number;
terminacion = ticket.terminacion;

sem_wait(&coord);
printf("B%ld comienza a cortar ... C%d\n", n, micliente);
core_barbero(...);
printf("B%ld termina de cortar ... C%d\n", n, micliente);
sem_post(&coord);

sem_post(terminacion);
```

## 8.4.4. Paso de Mensajes 
En esta forma de comunicación no se comparte memmoria entre 2 procesos/threads, sino que un proceso/thread le envía un mensaje al otro (parecido a ROS). Esto une sincronización y comunicación en un único mecanismo.

Los tres criterios para clasificar el paso de mensajes son los siguientes: Modelo de Sicronización, Direccionamiento y Estructura del Mensaje.

- Modelo de Sicronización: Envío Asíncrono
El emisor no espera al receptor. El mensaje se deposita en un buffer y el emisor continúa su ejecución. Si la cola está llena o el ```send``` falla, el proceso/thread se puede o bloquear o devolver un error.

Este pseudocódigo muestra una comunicación asíncrona entre 2 procesos:
```c
/*P1*/
asyn_send(msg)

/*P2*/
wait(msg)
```

- Modelo de Sicronización: Envío Síncrono
El proceso/thread que realiza el ```send``` se queda bloqueado hasta que otro realice el ```recive```. Aquí no existe ningún buffer.

Este pseudocódigo muestra una comunicación síncrona entre 2 procesos hecho con comandos asíncronos:
```c
/*P1*/
asyn_send(msg)
wait(ack)

/*P2*/
wait(msg)
asyn_send(ack)
```

- Modelo de Sincronización: Invocación Remota
Es una extensión del "Envío Síncrono". El emisor se bloquea hasta que el receptor reciva el mensaje y responda al emisor diciéndole que todo ha ido bien.

Este pseudocódigo muestra una comunicación "Invocación Remota" entre 2 procesos hecho con comandos síncronos:
```c
/*P1*/
syn_send(msg)
wait(reply)

/*P2*/
wait(msg)
construct reply
syn_send(reply)
```

- Direccionamiento Directo
El emisor conoce al receptor ```send <msg> to <process_i/thread_i>```

Esto es simple pero acopla fuertemente los procesos (poca modularidad).
- Direccionamiento Indirecto
Se usa una entidad intermedia (cola, mailbox...): P1 ```send <msg> to <cola_i>``` y P2 ```recive <msg> from <cola_i>```

Desacopla al emisor del receptor por lo que favorece a la modularidad.

- Colas de Mensajes de POSIX
   - Comunicación Asíncrona
   - Direccionamiento Indirecto
   - Muchos emisores y muchos receptores
   - Cada mensaje tiene tamaño fijo máximo y pueden tener prioridad
   - Es un mecanismo de comunicación entre procesos (no threads)

Crear / abrir cola: ```O_i``` puede ser ```O_CREAT```, ```O_RDWR```, ```O_RDONLY```...
```c
mqd_t my_queue;
struct mq_attr attr;
#define MODE . . . /* mode info for mq_open */ 

my_queue = mq_open("/<NOMBRE>", O_i, mode, &attr);
```

Enviar:
```c
char buf[DEFAULT_NBYTES];
int nbytes = 4;

mq_send(my_queue, &buf[0], nbytes, <PRIORIDAD>);
```

Recibir:
```c
ssiz_t len;

len = mq_receive(my_queue, &buf[0], nbytes, <PRIORIDAD>);
```
# 9. Temporización y Planificación

## 9.1. Servicios de Tiempo Real

Ofrecen los siguientes mecanismos:

- Acceder al tiempo (relojes).
Desde un sistema se puede obtener el tiempo de dos formas:
   - Entornos externos (GPS, NTP)
   - Relojes internos
En POSIX se definen y acceden a relojes de la siguiente manera:
```c
/*Definición*/
struct timespec {
 time_t tv_sec; /* number of seconds */
 long tv_nsec; /* number of nanoseconds */
};
typedef clockid_t;

/* Obtener Tiempo */
int clock_gettime(clockid_t clock_id, struct timespec *tp);

/* Establecer Tiempo */
int clock_settime(clockid_t clock_id, const struct timespec *tp);

/* Obtener y Restablecer Tiempo ¿?¿?¿ */
int clock_getres(clockid_t clock_id, struct timespec *res);

/* YOKESE */
int clock_getcpuclockid(pid_t pid, clockid_t *clock_id);
int clock_getcpuclockid(pthread_t thread_id, clockid_t *clock_id);

/* Dormir el Proceso */
int nanosleep(const struct timespec *rqtp, struct timespec *rmtp);
/* nanosleep return -1 if the sleep is interrupted by a signal. In this case, rmtp has the remaining sleep time */
```

- Retrasar la ejecución de procesos (delays).
Los procesos pueden retrasarse de dos formas:
   - Retrasos Relativos: "Dormir" un tiempo concreto desde ahora.
```c
clock_gettime(CLOCK_MONOTONIC,&start);
first_action();
clock_gettime(CLOCK_MONOTONIC,&now);
delay = 10 – diff(now,start); // esto es pseudocodigo
clock_nanosleep(CLOCK_MONOTONIC,0,&delay,null);
second_action();
```
   - Retrasos Absolutos: "Dormir" hasta un instante concreto del futuro.
```c
clock_gettime(CLOCK_MONOTONIC,&start);
first_action();
when = {10+start.tv_sec,start.tv_nsec}; //10 secs
clock_nanosleep(CLOCK_MONOTONIC,TIMER_ABSTIME,&when,null);
second_action();
```
Los retrasos no son exactos ya que dependen de la granularidad del reloj (frecuencia de los ticks), de si hay interrupciones en curso, de si al despertarse hay alguna CPU que lo pueda seguir ejecutando y de la planificación.

Existen derivas temporales:
   - Deriva Local: Retraso inevitable causado por planificación, interrupciones, etc.
   - Deriva Acumulativa: Suma de derivas locales en ejecuciones periódicas.
La solución es usar retrasos absolutos en lugar de relativos, así se evita la deriva acumulativa.
```c
/* Retraso Relativo (Existe Deriva Acumulativa)*/
while(1) {
 clock_gettime(CLOCK_MONOTONIC,&start);
 action();
 clock_gettime(CLOCK_MONOTONIC,&now);
 delay = 5 – diff(now,start); // periodo = 5s.
 clock_nanosleep(CLOCK_MONOTONIC,0,&delay,null);
}
```
```c
/* Retraso Absoluto (No Existe Deriva Acumulativa)*/
clock_gettime(CLOCK_MONOTONIC,&start);
next = start + 5; //pseudocodigo
while(1) {
 action();
 clock_nanosleep(CLOCK_MONOTONIC,TIMER_ABSTIME,&next,…);
 next = next + 5; //pseudocodigo
}
```
- Detectar ausencias de eventos (timeouts).
- Especificar requisitos temporales (como periodos de ejecución o deadlines).
   - Formal: Uso de lenguajes y modelos temporales
   - Analítico: Estudio de si el sistema puede cumplir los requisitos con los recursos disponibles.
Los Ámbitos Temporales (AT) por los que un proceso se puede definir son:
   - Deadline: Fin máximo.
   - Retraso Mínimo y Máximo: Tiempo mínimo y máximo antes de comenzar.
   - Tiempo Máximo de Ejecución (WCET).
   - Tiempo Máximo Transcurrido.

<p align="center">
   <img width="937" height="710" alt="image" src="https://github.com/user-attachments/assets/d1a42908-7009-4c71-bb99-441bb7ca1bd3" />
</p>

Los AT pueden ser: Periódicos, Esporádios o Aperiódicos.

Los Deadlines pueden ser: Hard (incumplirlo es catastrófico), Firm (si los fallos son ocasionales, es tolerable) y soft (inclumplirlo afecta al rendimiento, no al sistema).

- Planificar procesos que cumplan esos requisitos.

Un "Watchdog Timer" sirve para vigilar que un proceso cumpla su deadline, para detectar retrasos excesivos, lanzar una señal si el proveso no termina a tiempo... Normalmente un "thread" monitor supervisa a otro thread servidor. Si el servidor se retrasa, se activa un mecanismo de recuperación.

Si un proceso supera su WCET puede hacer que otros pierdan sus deadlines. Incluso procesos de baja prioridad pueden verse afectados.

Las soluciones son detectar el exceso de tiempo de CPU monitorizando relojes específicos ```CLOCK_PROCESS_CPUTIME_ID``` y ```CLOCK_THREAD_CPUTIME_ID```.

## 9.2. Práctica Tiempos

El código se encuentra [aquí](https://github.com/IvanCS-Chenfu/Master/tree/main/Tiempo%20Real%20para%20SIstemas%20Mecatr%C3%B3nicos/Segunda%20Parte/Pr%C3%A1ctica%203).

- Todos los códigos tienen lo siguiente en común: Ejecutan una función ```void payloadFunction()``` de forma periódica y miden el tiempo de llegada ```ts```, el periodo efectivo ```DIF_TS(ts,prev)```, y la deriva acumulativa ```DIF_TS(ts,next)```.

```c
clock_gettime(CLOCK_MONOTONIC,&ts);
if (next.tv_sec==0 && next.tv_nsec==0) next=ts;
else printf("%010lu\t%010lu\t%010lu\t\t%010ld\n",
              ts.tv_sec,ts.tv_nsec, // arrival time [s,ns]
              DIF_TS(ts,prev),      // effective period
              DIF_TS(ts,next));     // cummulative drift
prev=ts;
timeAdd(next,period);  // next <- next + period
```

- El código [periodic_process_1.c](https://github.com/IvanCS-Chenfu/Master/blob/main/Tiempo%20Real%20para%20SIstemas%20Mecatr%C3%B3nicos/Segunda%20Parte/Pr%C3%A1ctica%203/periodic_process_1.c) crea un "thread" que se duerme 1 segundo relativo sin compensar.

Para ello pasa el periodo y la función "payload" al "thread"

```c
periodicProcessArgument_t periodicProcessArgument;

periodicProcessArgument.period=period;
periodicProcessArgument.function=payloadFunction;

pthread_create(&thid,NULL,periodicProcess,&periodicProcessArgument))

/* FUNCIÓN DEL THREAD */
static void* periodicProcess(void *argument)
{
  periodicProcessArgument_t *perProc = argument;
  struct timespec delay;

  while(1) {
    perProc->function();
    delay=perProc->period;
    // duerme hasta el instante de la siguiente ejecucion
    clock_nanosleep(CLOCK_MONOTONIC,0,&delay,NULL);
  }
  return NULL;
}
```

El periodo real en este caso es $P_{real} = T_{payload} + sleep(1s) + jitter$

<p align="center">
   <img width="716" height="126" alt="image" src="https://github.com/user-attachments/assets/8242da24-7738-4e39-bff4-49f23965092f" />
</p>

- El código [periodic_process_2.c](https://github.com/IvanCS-Chenfu/Master/blob/main/Tiempo%20Real%20para%20SIstemas%20Mecatr%C3%B3nicos/Segunda%20Parte/Pr%C3%A1ctica%203/periodic_process_2.c) compensa el tiempo de cómputo (mejor la deriva local).

Intenta que el total por interación sea 1 segundo, para ello duerme el periodo querido menos lo que tardó la función.

```c
/* FUNCIÓN DEL THREAD */
static void* periodicProcess(void *argument)
{
  periodicProcessArgument_t *perProc = argument;
  struct timespec start,now,delay;

  while(1) {
    clock_gettime(CLOCK_MONOTONIC,&start);
    perProc->function();
    clock_gettime(CLOCK_MONOTONIC,&now);
    delay=perProc->period;

    timeSub(now,start);    // now = now - start  => tiempo de cómputo
    timeSub(delay,now);    // delay = period - computo

    // duerme hasta el instante de la siguiente ejecucion
    clock_nanosleep(CLOCK_MONOTONIC,0,&delay,NULL);
  }
  return NULL;
}
```

El Periodo efectivo se acerca mucho más a 1s (se reduce la deriva local) pero sigue fallando debido a que la deriva acumulativa aumenta (debido al sleep relativo).

<p align="center">
   <img width="716" height="126" alt="image" src="https://github.com/user-attachments/assets/3041d4b6-18cc-4161-bf16-ea0eefe020a2" />
</p>

- El código [periodic_process_4.c](https://github.com/IvanCS-Chenfu/Master/blob/main/Tiempo%20Real%20para%20SIstemas%20Mecatr%C3%B3nicos/Segunda%20Parte/Pr%C3%A1ctica%203/periodic_process_4.c) utiliza un "Timer POSIX" y una señal "SIGRTMIN" para evitar la deriva acumulativa por software.

En vez de utilizar un "thread" que se duerme, utiliza un temporizador del kernel. Cada un segundo se dispara, el timer manda una señal "SIGRTMIN" al proceso y esta señal ejecuta la función "Payload".

```c
struct sigaction sa;  // la accion que realiza el receptor

// Establecer el manejador de SIGNAL SIGRTMIN
sa.sa_flags = SA_SIGINFO;
sa.sa_sigaction = payloadFunction;   /* Asocia payloadFunction como manejador de la señal */
sigemptyset(&sa.sa_mask);
if (sigaction(SIGRTMIN, &sa, NULL) == -1)
  errExit("sigaction");


struct sigevent   sev;  // el evento que envia el temporizador

// Crear el timer (SIGRTMIN) que notifica por señal (SIGEV_SIGNAL)
sev.sigev_notify = SIGEV_SIGNAL;
sev.sigev_signo = SIGRTMIN;  
sev.sigev_value.sival_ptr = &timerid;
if (timer_create(CLOCK_MONOTONIC, &sev, &timerid) == -1)
  errExit("timer_create");


struct itimerspec its;  // especificacion de tiempos del temporizador

// Arranca el timer en modo periódico
its.it_value=period;
its.it_interval=period;  
if (timer_settime(timerid, 0, &its, NULL) == -1)
  errExit("timer_settime");
```

Al ser un temporizador del kernel no acumula el error por ir "durmiendo" de forma relativa. 

<p align="center">
   <img width="716" height="126" alt="image" src="https://github.com/user-attachments/assets/ce195498-9926-440b-8bf3-09dfdc5eb02c" />
</p>


- El código [periodic_process_5.c](https://github.com/IvanCS-Chenfu/Master/blob/main/Tiempo%20Real%20para%20SIstemas%20Mecatr%C3%B3nicos/Segunda%20Parte/Pr%C3%A1ctica%203/periodic_process_5.c) utiliza también un "Timer POSIX" pero con "SIGEV_THREAD" (más cómodo/seguro que la señal)

En vez de utilizar un "thread" que se duerme, utiliza un temporizador del kernel. Cada un segundo se dispara, el timer manda una señal "SIGRTMIN" al proceso y esta señal ejecuta la función "Payload".

```c
struct sigevent   sev;  // thread que crea el temporizador

// Crear el timer
sev.sigev_notify = SIGEV_THREAD;
sev.sigev_notify_function = payloadFunction;  /* Configura el timer para que ejecute una función */
sev.sigev_notify_attributes = NULL;
sev.sigev_value.sival_ptr = &timerid;
if (timer_create(CLOCK_MONOTONIC, &sev, &timerid) == -1)
  errExit("timer_create");


struct itimerspec its;  // especificacion de tiempos del temporizador

// Arranca el timer periódico
its.it_value = period;
its.it_interval = period;
if (timer_settime(timerid, 0, &its, NULL) == -1)
  errExit("timer_settime");
```

Eliminas las señales y sus restricciones (```payloadFunction()``` ya no es un handler de señal, es más usable)

<p align="center">
   <img width="865" height="127" alt="image" src="https://github.com/user-attachments/assets/e9a49020-c9ea-451e-ac0f-463405b31dee" />
</p>

- En esta práctica se nos pide crear el código [periodic_process_3.c](https://github.com/IvanCS-Chenfu/Master/blob/main/Tiempo%20Real%20para%20SIstemas%20Mecatr%C3%B3nicos/Segunda%20Parte/Pr%C3%A1ctica%203/periodic_process_3.c) el cual utilice la función ```clock_nanosleep``` en tiempo absoluto.

Para ello establece un instante inicial y se duerme hasta el instante absoluto previamente calculado. Debido a eso el "thread" se despertará en los instantes $t_0 + N * T$.

Debido a eso el "script" será una copia del "periodic_process_2.c" cambiando la función ```periodicProcess(void *argument)``` a la siguiente:

```c
static void* periodicProcess(void *argument)
{
  periodicProcessArgument_t *perProc = argument;
  struct timespec next_release;

  // Ancla temporal: instante actual (t0)
  clock_gettime(CLOCK_MONOTONIC, &next_release);

  // Primera "marca" ideal: t0 + periodo
  timeAdd(next_release, perProc->period);

  while (1) {
    // Ejecuta la carga
    perProc->function();

    // Duerme hasta el instante absoluto programado (evita deriva acumulativa)
    clock_nanosleep(CLOCK_MONOTONIC, TIMER_ABSTIME, &next_release, NULL);

    // Siguiente marca ideal: +periodo
    timeAdd(next_release, perProc->period);
  }

  return NULL;
}
```

<p align="center">
   <img width="717" height="182" alt="image" src="https://github.com/user-attachments/assets/22a9de7d-58b7-4367-a3cd-81bbdb1aab27" />
</p>

## 9.3. Planificación de la CPU
Un STR no solo necesita que el código sea correcto, sino que necesita garantizar que la tarea termina antes de su deadline. Debido a eso se necesita un esquema planificador (scheduler).

En general un algoritmo de planificación aporta 2 cosas: Un algoritmo para decidir qué proceso/thread usa la CPU en cada momento, y una forma de predecir el peor caso (análisis) para saber si con ese algoritmo se cumplen los deadlines.

La Notación que seguiremos de ahora en adelante será la siguiente:
- B: Tiempo de bloqueo (por recursos compartidos).
- C: WCET.
- D: Deadline.
- I: Tiempo de Interferencia del Proceso.
- J: Desfase de Activación del Proceso (release jitter).
- N: Número de procesos del sistema.
- P: Prioridad asignada al proceso.
- T: Tiempo mínimo entre activaciones de proceso (Periodo).
- U: Uso de CPU del proceso (U = C/T).

Pensar en cada tarea como algo que llega cada "T", necesita como máximo "C" de CPU y debe acabar antes que "D".

Para empezar, se asume que la aplicación consta de $N$ procesos cuyo periodo es de $T_i$. Todos los procesos son independientes de los otros y se ignora toda la sobrecarga del sistema (cambios de contexto, interrupciones...). Todos los procesos tienen un Deadline igual que sus periodos ($D_i = T_i$) y tienen un WCET fijo.

Expropiatividad y no Expropiatividad: Un proceso es expropiativo si al llegar algo con mayor prioridad, puede interrumpirse. Un proceso es no expropiativo si aunque venga un proceso con mayor prioridad, éste nuevo se tenga que esperar a que termine el actual (el no expropiativo).

En TR se suele preferir procesos expropiativos (aunque hay más cambios de contexto, mejora la capacidad de reacción).

Existe la estrategias como Expropiación Diferida o Planificación Cooperativa las cuales dejan a los procesos de poca prioridad un tiempo limitado para terminar. Tanto EDF como VBS pueden ser expropiativo como no-expropiativos.

- Planificaiones de Prioridad
   - Planificación de Prioridad Fija (FPS)
Cada proceso tiene una prioridad estática decidida antes de ejecutar. Se ejecuta siempre el listo con mayor prioridad. En TR la prioridad no se elije por "importancia funcional", sino por requisitos temporales (quién necesita responder antes).

   - Earliest Deadline First (EDF)
Se ejecuta el proceso cuyo deadline absoluto es el más cercano. Es dinámico, el orden puede cambiar en tiempo de ejecución.

   - Planificación Basada en Valor (VBS)
Para situaciones de sobrecarga: asignas un "valor" a cada proceso y con un algoritmo de planificación decides qué proceso será el siguiente.

   - FPS + asignación Rate Monotonic
Dentro de FPS, una regla clásica de asignación de prioridades es Rate Monotonic. Esta regla dice que los procesos con menor periodo tendrán mayor prioridad (si $T_i < T_j$, entonces $P_i > P_j$).

Si nuestro sistema es FPS, expropiativo, periódico, con $D_i = T_i$, y existe un único procesador: dentro de todas las asignaciones fijas que podemos realizar sobre las prioridades, la regla "Rate Monotonic" es la más óptima para cumplir los deadlines. Si "Rate Monotonic" no lo cumple, ninguna otra asignación arbitraria lo hará.


- Test a Aplicar
   - Test de Análisis Basado en Uso
Según el número $N$ de procesos/threads no se podrá superar los siguientes $U$ (siendo $U = N * (2^{1/N} - 1)$). Cuando $N$ tiende a infinito, $U = 0.693$.

<p align="center">
   <img width="385" height="292" alt="image" src="https://github.com/user-attachments/assets/5d698b13-741e-4a5f-a1e2-9e1eb5def3ab" />
</p>

$U$ se calculará de la siguiente manera: $U = \sum_{i=1}^{N} \frac{C_i}{T_i}$.

En el siguiente ejemplo de $N = 3$, $U = 82% > 78%$ lo cual significa que no supera el test. Si una aplicación supera el test, es 100% planificable. Si no lo supera no significa que no sea planificable al 100%. NO es exacto ni general pero es de orden $O(N)$ (rápido y suficiente, aunque no necesario).

<p align="center">
   <img width="744" height="213" alt="image" src="https://github.com/user-attachments/assets/e3c21823-a220-4508-8093-2cf02c6ec0e5" />
</p>

   - Test Basado en Uso para EDF
Es el test más simple y más potente para $D = T$. Si $U = \sum \frac{C_i}{T_i} <= 1$ entonces EDF puede planificarlo.

Sin embargo, FPS es más fácil de implementar (FPS tiene prioridades estáticos y EDF es dinámico) y en sobrecarga EDF es impredecible (puede ocurrir efecto dominó en el cual varios procesos pierdan sus deadlines).

   - Peor Caso de Tiempo de Ejecución (WCET).
El WCET se puede obtener mediante medida (dificil saber si se ha observado el peor caso) o por análisis (necesitas un modelo de la CPU con cachés, pipelines, memoria...).

Para calcular C, primero se descompone el código en un grafo dirigido de bloques básicos (un bloque básico representa un código lineal), se estima el tiempo de cada bloque y se colapsa el grago para obtener el peor camino.

- Conjuntos de Procesos con $D < T$

Para $D = T$, "Rate Monotonic" era óptimo. Para $D < T$, "Deadline Monotonic" es el óptimo. Si $D_i < D_j$, entonces $P_i > P_j$.

- Tipos de Procesos
   - Esporádicos: Tienen un intervalo mínimo entre activaciones y suelen requerir $D < T$. En la práctica el WCET puede ser mucho mayor al ACET (interrupcioens que llegan en ráfagas, una lectura anormal de un sensor...). Es complicado analizar el peor caso (puede llevar a infrautilizar la CPU).
   - Aperiódicos: No tienen un intervalo mínimo (pueden llegar en cualquier momento). Normalmente se ejecutan a baja prioridad para no "robar" CPU a procesos "hard" (esto puede hacer que los "soft" pierdan el deadline con mayor precuencia). Para mejorar la situación de los "soft" se puede emplear un servidor que protegen los recursos requeridos por los "hard" pero permiten a los "sogt" ejecutarse tan pronto como sea posible (Posix soporta Sporadic Servers PSS).

- Reglas Generales para Hard/Soft y Sobrecarga Transitoria
   - Regla 1: Todos deberían ser planificables usando valores medios (situación normal). Habrá situaciones donde no sea posible cumplir los deadlines (en los "Soft"). Esto se conoce como Sobrecarga Transitoria.
   - Regla 2: Todos los "Hard" deben ser planificables usando "peor caso" para los demás (incluyendo los "Soft"). Esta regla hace que los "Hard" no pierdan sus deadlines. Si la utilización es inaceptable, hay que reducir los WCET.

- Interacciones y Bloqueos en Procesos
Si un proceso de alta prioridad espera por uno de baja que tiene un recurso, el planificador de prioridades queda "socavado" y ocurre una inversión de prioridad. Mínimo tiene que haber 3 procesos para una inversión de prioridad.

En la siguiente imagen $P_d > P_c > P_b > P_a$ y $Q$ y $V$ son recursos que los programas obtienen y no sueltan hasta que cambien de letra.

<p align="center">
   <img width="834" height="234" alt="image" src="https://github.com/user-attachments/assets/c5981f2f-344b-4c73-b28e-bcaba77d6e4b" />
   <img width="906" height="433" alt="image" src="https://github.com/user-attachments/assets/0afc921e-e23d-47b5-bf46-2918d6ff2117" />
</p>

Las flechas son saltos entre procesos, lo azul es $E$, lo amarillo una sección crítica del proceso donde se usa $Q$, lo verde igual pero con  $V$, lo rojo es bloqueado y lo blanco es expropiado. La inversión de prioridad es mala ya que si hay muchos procesos con prioridad central, el más prioritario pierde su deadline debido a que el menos prioritario no ha terminado su sección crítica.

Para evitar la inversión de prioridad tenemos los siguientes métodos:

Se suele realizar "herencia" asignando al proceso que utiliza el recurso (en este caso "a") la prioridad del proceso "d".

<p align="center">
   <img width="940" height="450" alt="image" src="https://github.com/user-attachments/assets/45ef7fce-a682-490c-8f5f-d61b323e0b89" />
</p>

Los siguientes protocolos (en el caso de usar monoprocesador) garantizan que un proceso de alta prioridad sea bloqueado como mucho una vez por tarea, evitan interbloqueos y bloqueos transitivos y aseguran la exclusión mutua.

   - Protocolo de Techo de Prioridad Original (OCPP): Cada recurso tiene un "techo" (la máxima prioridad de las tareas que lo usan), un proceso solo  adquiere un recurso si su prioridad dinámica es mayor que el techo de caulquier recurso adquirido. En el ejemplo siguiente, el proceso "a" obtiene "Q" por lo que el techo total ahora vale "4". En el instante 3 el proceso "c" quiere obtener "V", pero no puede ya que la prioridad de "c" es menor a la del techo (no puede coger ningún recurso, aunque sean diferentes).
En OCPP, cuando un recurso se toma, ningun otro proceso podrá coger ningún otro recurso hasta que este termine, sin embargo, esos procesos prioritarios podrán ejecutarse si no obtienen ningún recurso). En OCPP cada recurso (V o Q) tiene un techo y en la siguiente imagen, c) podría coger V la primera vez si el techo de V fuese mayor que el techo de Q. Al entrar en secciones críticas es cuando se cambian las prioridades. En el ejemplo, en el intante 3, "a" tiene prioridad 3 ya que ha bloqueado a 3 (en el instante 6 tiene prioridad 4 ya que bloquea a 4). Cuando "a" libera el recurso "Q", vuelve a tener la prioridad 1.

<p align="center">
   <img width="945" height="461" alt="image" src="https://github.com/user-attachments/assets/420e08f0-4db2-4c0d-9d45-649a3de60bd6" />
</p>

   - Protocolo de Techo de Prioridad Inmediato (ICPP): En este caso en el momento que un proceso toma un recurso, su proridad dinámica se vuelve la del techo.

<p align="center">
   <img width="951" height="464" alt="image" src="https://github.com/user-attachments/assets/5b0c8aa9-b8e3-4530-b0fe-2976775783c2" />
</p>

   - Diferencias: 
      - ICPP Es más fácil de implementar que OCCP ya que no hay que monitorizar las relaciones de bloqueo.
      - ICPP da lugar a menos cambios de contexto.
      - ICPP requiere más cambio de prioridad (ya que ocurre al adquirir y al liberar) y OCPP cambia de prioridad solo si ha ocurrido un bloqueo.

En POSIX, el ICPP se llama Priority Protect Protocol en los mutex (no en semáforos).

- Planificación Cooperativa
En sistemas muy críticos, un comportamiento totalmente expropiativo puede no ser aceptable

La expropiación diferida/cooperativa divide el trabajo en "rodajas" (slots)

Se limita cuando puedes expropiar, la exclusión mutua se facilita porque no se interrumpe arbitrariamente y se puede mejorar la planificabilidad y reducir interferencias al final de ejecución.

**A PARTIR DE AQUÍ NO CAE EN EL EXAMEN**
- Tolerancia a Fallos y Tiempo Real 
La recuperación de errores siempre introduce computación extra. En un sistema tolerante a fallos, debes cumplir deadlines incluso con cierto nivel de fallo (modo fallo). Por tanto, el análisis de tiempo de respuesta debe incluir ese coste extra.

- Sistemas Dinámicos y Análisis Online
El "Soft" hay patrones que pueden no conocerse a priori, así que se requiere análisis online (gestionar cualquier sobrecarga debido a la dinámica del entorno). EDF es óptimo pero se comporta mal con sobrecargas transitorias (efecto cascada).

Para contrarrestar el efecto dominó se utilizan dos mecanismos:
   - Un módulo decide que tareas se admiten.
   - EDF planifica solo las admitidas.

Para admitir/rechazar tareas necesitas un "valor" de importancia que puede ser estático, dinámico o adaptativo (cambia durante la ejecución).

- POSIX y Planificación por Prioridades
Políticas (POSIX garantiza rangos mínimos de prioridades)
   - FIFO: un proceso/thread corre hasta bloquear o terminar
   - Round-Robin: un proceso/thread se ejecuta hasta que termina, se bloquea o expira su cuanto de tiempo (quamtum).
   - Sporadic Server: un proceso/thread se ejecuta como un servidor esporádico.
   - OTHER: definida por la implementación.

System Contention vs Process Contention
   - SC: Los threads compiten con todo el sistema según sus políticas y prioridades.
   - PC: Los threads compiten con otros dentro del mismo proceso

Servidores Esporádicos: Dan un "presupuesto" (tiempo de ejecución que consume) de la CPU a los eventos aperiódicos
   - Tiene periodo de reposición y presupuesto.
   - Dos prioridades: alta si hay presupuesto y baja si se agota.
   - Presupuesto consumido se repone tras el periodo.
   - CUando el presupuesto llega a 0, la prioridad del servidor se asigna al valor menor.

Otras funcionalidades de POSIX
   - Mutex con herencia/techo (Priority Protected Protocol = ICPP)
   - Colas de mensajes ordenados por prioridad.
   - Funciones para consultar y asignar dinámicamente prioridad a los threads.
   - Opciones de thread para indicar si sus atributos deben ser heredados por cualquier thread hijo.

## 9.4. Práctica 4

- El archivo [1_DoNothing.c](https://github.com/IvanCS-Chenfu/Master/blob/main/Tiempo%20Real%20para%20SIstemas%20Mecatr%C3%B3nicos/Segunda%20Parte/Pr%C3%A1ctica%204/1_DoNothing.c) arranca el simulador y no hace defensa.

Crea el mundo del simulador (misiles, radar, cañon...), configura el debug y obtiene el bombardero.
```c
debug_setlevel(1);
w=createWorld("TRSM 2016",1,2);
b=getBomber(w);
```

Empieza el bombardeo (empiezan a caer misiles)
```c
signal(SIGINT,handler);
startBombing(b);
pause();
```

Maneja ```Ctrl+C``` con una señal (SIGINT) llamando a la función ```handler()``` y parando el bombardeo.
```c
signal(SIGINT,handler);

Bomber_ptr_t b;
void handler(int signum)
{
  stopBombing(b);
}
```

Finalmente termina la simulación.

```c
printf("Press Control+C to finish\n");
pause();
destroyWorld(w);

exit(EXIT_SUCCESS);
```

El resultado es el siguiente:

<p align="center">
   <img width="516" height="504" alt="image" src="https://github.com/user-attachments/assets/0702f786-53c7-42a4-9f95-8eb8e5ff0af8" />
</p>

- El archivo [2_Serial.c](https://github.com/IvanCS-Chenfu/Master/blob/main/Tiempo%20Real%20para%20SIstemas%20Mecatr%C3%B3nicos/Segunda%20Parte/Pr%C3%A1ctica%204/2_Serial.c) realiza una defensa "en serie". Atiende a un misil de principio a fin y luego al siguiente.

Crea el radar y el cañón
```c
r=getRadar(w);
c=getCannon(w,0); /* [0..n-1] cannon number 0 (first of one)        */
```

Una vez empezado el bombardeo se le asigna a cada bomba ```x``` parámetros (como el radar que le va a ver, el cañón que le va a disparar...) en bucle y una tras una.
```c
typedef struct{
  int id;
  Radar_ptr_t   r;
  Cannon_ptr_t  c;
  Missile_ptr_t m;
} Args_t;

while(1)
{
  x=(Args_t*)malloc(sizeof(Args_t));
  x->id=missileCount++;
  x->r=r;
  x->c=c;
  x->m=radarWaitMissile(r);
  searchAndDestroy(x);
}
```

Cada bomba llama de una en una a la función ```searchAndDestroy(x)```. En esta función se observará si el misil está activo con el comando ```sm=radarReadMissile(x->r,x->m,&p);```.
```c
sm=radarReadMissile(x->r,x->m,&p);
if (sm != MISSILE_ACTIVE)
{
  /* HA IMPACTADO O HA SIDO DESTRUIDO */
}
else
{
  /* MUEVE EL CAÑÓN Y DISPARA */
  cannonMove(x->c,p.x);
  clock_nanosleep(CLOCK_MONOTONIC,0,&stallTime,NULL); /*espera antes*/
  cannonFire(x->c);

  while ((sm=radarReadMissile(x->r,x->m,&p)) == MISSILE_ACTIVE)
    {
	/* TRAS DISPARAR BLOQUEAMOS HASTA QUE EL MISIL DESAPAREZCA */
        clock_nanosleep(CLOCK_MONOTONIC,0,&relaxTime,NULL);
    }
    switch (sm)
    {
      case MISSILE_INTERCEPTED:
           /* SE DESTRUYÓ EL MISIL */
           break;
      case MISSILE_IMPACTED:
           /* EL MISIL IMPACTÓ CON EL SUELO */
           break;
      case MISSILE_ERROR:
      default:
           /* ERROR DE SEGUIMIENTO */
}

free(x);     /* SE VUELVE AL BUCLE PRINCIPAL PARA INTERCEPTAR EL SIGUIENTE MISIL */
```

El resultado es el siguiente:

<p align="center"> 
   <img width="685" height="525" alt="image" src="https://github.com/user-attachments/assets/d688a793-ee19-4257-a19c-fbaac11bd30e" />
</p>

- El archivo [3_Parallel](https://github.com/IvanCS-Chenfu/Master/blob/main/Tiempo%20Real%20para%20SIstemas%20Mecatr%C3%B3nicos/Segunda%20Parte/Pr%C3%A1ctica%204/3_Parallel.c) realiza una defensa en paralelo: Crea un thread por misil.

Ahora las propiedades del misil tienen consigo el el ```id``` del thread.
```c
typedef struct{
  int id;
  pthread_t thid;
  Radar_ptr_t   r;
  Cannon_ptr_t  c;
  Missile_ptr_t m;
} Args_t;
```

En el ```main```, la variable ```l``` guarda los workers acrivos para cancelarlos en salida. (Los threads son detached, así no se necesita el comando ```pthread_join```).

```c
l=createList("Threads","worker",2); /* listname,elemname,debuglevel */
pthread_attr_init(&attr);
pthread_attr_setdetachstate(&attr,PTHREAD_CREATE_DETACHED);
```

En el bucle infinito se crea un thread sobre la función ```searchAndDestroy()```
```c
while(1)
{
  x=(Args_t*)malloc(sizeof(Args_t));
  x->id=workerCount++;
  x->r=r;
  x->c=c;
  x->m=radarWaitMissile(r);
  pthread_create(&x->thid,&attr,searchAndDestroy,(void*)x);
}
```

En la función ```searchAndDestroy()``` el código es exáctamente igual que el el archivo anterior, sin embargo, antes y después del ```if (sm != MISSILE_ACTIVE)``` se escriben estos dos comandos para poner y quitar el thread de una lista para que el programa sepa que threads están vivos.

```c
list_enqueue(x,x->id,l);

if (sm != MISSILE_ACTIVE)
/* CUERPO */

list_remove(x,l);
free(x);
pthread_exit(NULL);
```

El resultado es el siguiente:

<p align="center"> 
   <img width="685" height="525" alt="image" src="https://github.com/user-attachments/assets/d3b06b4d-fa17-449e-8cb8-f32c3f2eeb59" />
</p>



a) En serie el porcentaje de aciertos y fallos es el siguiente

<p align="center"> 
   <img width="533" height="80" alt="image" src="https://github.com/user-attachments/assets/d74b6032-914c-411f-bb51-2d1a0abd5448" />
</p>

b) En paralelo mejora?

<p align="center"> 
   <img width="533" height="169" alt="image" src="https://github.com/user-attachments/assets/282e31c8-f038-4760-b936-9da2420c7dc9" />
</p>

No debido a que todos los threads utilizan el mismo cañón ```x->c=c;``` y cada uno hace un movimiento + espera + disparo sin ningún control.

```c
cannonMove(x->c,p.x);
clock_nanosleep(... stallTime ...);
cannonFire(x->c);
```

c) Mejora 1: Realizando exclusión mutua del cañón
Mejora 2: Limitar el número de threads para evitar saturación.

d) Añadiendo un mutex de la siguiente manera tenemos los resultados de la imagen

```c
static pthread_mutex_t cannon_mutex = PTHREAD_MUTEX_INITIALIZER;

pthread_mutex_lock(&cannon_mutex);

printf("[%03d] ---> Moving cannon to position %d\n",x->id,p.x);
cannonMove(x->c,p.x);
clock_nanosleep(CLOCK_MONOTONIC,0,&stallTime,NULL);
cannonFire(x->c);

pthread_mutex_unlock(&cannon_mutex);
```

<p align="center"> 
   <img width="531" height="80" alt="image" src="https://github.com/user-attachments/assets/f27b4f0e-202b-4e86-a2b1-126a13b76236" />
</p>

e) Añadimos EDF para hacer que el misil con menor Deadline tenga mayor prioridad.

Para eso en las propiedades del misil añadimos el campo ```deadline_ns```

```c
typedef struct{
  int id;
  pthread_t thid;
  Radar_ptr_t   r;
  Cannon_ptr_t  c;
  Missile_ptr_t m;
  
  long long deadline_ns;    /* EDF: deadline estimado (ns) = tiempo restante hasta impacto */
} Args_t;
```

Se crea una nueva lista en la cual se irán ordenando los misiles por prioridad según EDF.
```c
List_ptr_t l_edf;
static pthread_mutex_t edf_mutex = PTHREAD_MUTEX_INITIALIZER;  /* evita que varios threads modifiquen l_edf a la vez */
static pthread_cond_t  edf_cv    = PTHREAD_COND_INITIALIZER;   /* despierta a los threads (cuando el orden cambia o cuando alguien termina) */
```

Se crea una función la cual comapara deadlines
```c
int edf_cmp(void *a, void *b)
{
  Args_t *x = (Args_t*)a;
  Args_t *y = (Args_t*)b;
  return (x->deadline_ns > y->deadline_ns);
}
```

Creamos otra función la cual estima el deadline del misil. Para ello utilizamos la función de la recta: $y = \frac{dy}{dt} * t + y_2 $.

El tiempo que queremos calcular (deadline) será cuando $y = 0 \rightarrow 0 = \frac{dy}{dt} * Deadline + y_2 \rightarrow Deadline = -\frac{y_2 * dt}{dy}$

Todo esto lo hace la función. Si no puede acceder al misil entonces el tiempo será máximo ```LLONG_MAX```.

```c
static double estimate_deadline_ns(Radar_ptr_t r, Missile_ptr_t m, Pos *p_out)
{
  Pos p1, p2;
  struct timespec t1, t2;
  MissileState sm;

  double est = LLONG_MAX;

  clock_gettime(CLOCK_MONOTONIC, &t1);
  sm = radarReadMissile(r, m, &p1);
  if (sm == MISSILE_ACTIVE)
  {
    clock_nanosleep(CLOCK_MONOTONIC, 0, &TS_10ms, NULL);

    clock_gettime(CLOCK_MONOTONIC, &t2);
    sm = radarReadMissile(r, m, &p2);
    *p_out = p2;
  }
  else
  {
    *p_out = p1;
  }

  if (sm == MISSILE_ACTIVE)
  {
    double dt = (double)diff_ts(t2, t1); // ns 

    if (dt <= 0) 
    {
      dt = 1;
    }

    double dy = (double)(p2.y - p1.y);

    if (dy < 0) 
    {
      est = -((double)p2.y * dt) / dy;
      if (est < 0) 
      {
        est = 0;
      }
    }
  }

  return est;
}
```

Finalmente se ejecuta el EDF dentro de la función ```searchAndDestroy()```.

Con lo siguiente creamos una lista en la cual se ordenan según la función ```edf_cmp```
```c
x->deadline_ns = estimate_deadline_ns(x->r, x->m, &p);
pthread_mutex_lock(&edf_mutex);
list_insert(x, edf_cmp, x->id, l_edf);
pthread_cond_broadcast(&edf_cv);   // hay nueva info
pthread_mutex_unlock(&edf_mutex);
```

Con lo siguiente hacemos que el primero de la lista salga y los demás se queden bloqueados.
```c
pthread_mutex_lock(&edf_mutex);
Args_t *first = (Args_t*)list_dequeue(l_edf, 1);
while (first != x) 
{
  list_insert(first, edf_cmp, first->id, l_edf);

  first = (Args_t*)list_dequeue(l_edf, 1); /* bloquea hasta que haya alguien */
  
  pthread_cond_wait(&edf_cv, &edf_mutex);
}
pthread_mutex_unlock(&edf_mutex);
```

Finalmente, tras disparar se recalcula quien es el siguiente EDF.

```c
pthread_mutex_lock(&edf_mutex);
pthread_cond_broadcast(&edf_cv);
pthread_mutex_unlock(&edf_mutex);
```

Este modelo al principio funciona muy bien, sin embargo, al pasar el tiempo el sistema se sobrecarga y se satura.

<p align="center"> 
   <img width="506" height="81" alt="image" src="https://github.com/user-attachments/assets/b607929b-f249-409f-b675-0b3aa914b5e1" />
   <img width="535" height="60" alt="image" src="https://github.com/user-attachments/assets/4ce279d0-e347-4d33-a3f0-636db1457b08" />
</p> 


f) En este ultimo archivo se pide que en vez de ordenar la lista por deadlines, que se ordene por distancia a donde esté apuntado el cañón en este momento. Se crearán 2 listas, una para los misiles a la izquierda de donde apunta el cañón y otra a la izquierda (```List_ptr_t q_right;``` y ```List_ptr_t q_left;```). El cañón irá destruyendo misiles en orden hasta que llegue al último de la lista, en ese momento cambiará de sentido.


Para ello, los parámetros del misil serán los siguientes:
```c
typedef struct{
  int id;
  pthread_t thid;
  Radar_ptr_t   r;
  Cannon_ptr_t  c;
  Missile_ptr_t m;
  
  int target_x;                /* coordenada X fija del misil (objetivo del cañón) */
  pthread_mutex_t fired_mtx;
  pthread_cond_t  fired_cv;
  int fired;                   /* 0 = aún no disparado, 1 = ya disparado */

} Args_t;
```

Se creará un nuevo thread el cual alternará la dirección del cañón y disparará a los misiles. Para ello utilizará las dos listas nombradas anteriormente las cual la función ```searchAndDestroy()``` irá rellenando.

Solo se necesita un thread porque solo hay un cañón.
```c
void* scheduler(void *arg)
{
  (void)arg;

  const struct timespec stallTime = TS_1ms;

  while (1)
  {
    Args_t *job = NULL;

    pthread_mutex_lock(&q_mutex);

    /* Esperar a que haya algo en alguna cola */
    while (qn_right == 0 && qn_left == 0) 
    {
      pthread_cond_wait(&q_cv, &q_mutex);
    }

    /* Si no hay objetivos en la dirección actual, invierte */
    if ((sweep_dir == +1 && qn_right == 0) || (sweep_dir == -1 && qn_left == 0)) 
    {
      sweep_dir = -sweep_dir;
    }
    else
    {
      sweep_dir = sweep_dir;
    }

    /* Extraer siguiente objetivo según dirección */
    if (sweep_dir == +1) 
    {
      job = (Args_t*)list_dequeue(q_right, 1);
      if (job != NULL)      /* Puede ser que otro thread haya vaciado la cola antes */ 
      {
        qn_right--;
      } 
    }
    else
    {
      job = (Args_t*)list_dequeue(q_left, 1);
      if (job != NULL)
      {
        qn_left--;
      }
    }

    pthread_mutex_unlock(&q_mutex);

    if (job != NULL)
    {
      /* Usar el cañón (exclusión mutua) */
      pthread_mutex_lock(&cannon_mutex);

      printf("[SCH] ---> Move cannon to %d (dir=%d)\n", job->target_x, sweep_dir);

      cannonMove(job->c, job->target_x);
      clock_nanosleep(CLOCK_MONOTONIC, 0, &stallTime, NULL);
      cannonFire(job->c);

      cannon_x = job->target_x;

      pthread_mutex_unlock(&cannon_mutex);

      /* Avisar al worker de que ya se ha disparado por él */
      pthread_mutex_lock(&job->fired_mtx);
      job->fired = 1;
      pthread_cond_signal(&job->fired_cv);
      pthread_mutex_unlock(&job->fired_mtx);

      /* Despertar por si alguien estaba esperando cambios */
      pthread_mutex_lock(&q_mutex);
      pthread_cond_broadcast(&q_cv);
      pthread_mutex_unlock(&q_mutex);
    }
  }
}
```

Los demás threads irán añadiendo en las listas los misiles vistos dentro de la función ```searchAndDestroy()```.

```c
pthread_mutex_lock(&q_mutex);
if (x->target_x >= cannon_x)
{
  list_insert(x, cmp_x_asc, x->id, q_right);
  qn_right++;
}
else
{
  list_insert(x, cmp_x_desc, x->id, q_left);
  qn_left++;
}
pthread_cond_broadcast(&q_cv);
pthread_mutex_unlock(&q_mutex);
```

Finalmente en esta misma función, cuando el thread ```scheduler()``` haya disparado desbloqueará a los otros threads para que diga lo que ha pasado con el misil. Eso lo hará gracias al ```mutex``` y al ```cond_wait```.

```c
pthread_mutex_lock(&x->fired_mtx);
while (!x->fired)
{
  pthread_cond_wait(&x->fired_cv, &x->fired_mtx);
}
pthread_mutex_unlock(&x->fired_mtx);


/* bucle de monitorizacion hasta intercepcion */
while ((sm=radarReadMissile(x->r,x->m,&p)) == MISSILE_ACTIVE)
{
  //printf("[%03d] ---> en seguimiento (%d,%d)\n",x->id,p.x,p.y);
  clock_nanosleep(CLOCK_MONOTONIC,0,&relaxTime,NULL);
}
switch (sm)
{
  case MISSILE_INTERCEPTED:
       printf("[%03d] ---> Interceptado en (%d,%d)\n",x->id,p.x,p.y);
       break;
  case MISSILE_IMPACTED:
       printf("[%03d] ---> Impacta en suelo (%d)\n",x->id,p.x);
       break;
  case MISSILE_ERROR:
  default:
      printf("[%03d] ---> Error de seguimiento del misil\n",x->id);
}
```

En el main se crea el thread ```scheduler``` y los demás threads.

```c
pthread_create(&scheduler_th, NULL, scheduler, NULL);     /* Nuevo thread para realizar el scheduler */

printf("Press ctrl+C to stop bombing\n");
startBombing(b);
while(1)
{
  x=(Args_t*)malloc(sizeof(Args_t));
  x->id=workerCount++;
  x->r=r;
  x->c=c;
  x->m=radarWaitMissile(r);

  x->target_x = 0;
  x->fired = 0;

  pthread_create(&x->thid,&attr,searchAndDestroy,(void*)x);
}
```

Finalmente tenemos el siguiente rate:

<p align="center"> 
   <img width="537" height="96" alt="image" src="https://github.com/user-attachments/assets/bdf06070-6010-4811-b73c-a6c7553704e9" />
</p>
