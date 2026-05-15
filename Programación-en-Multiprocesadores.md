# Índice
- [1. Paralelismo con Threads](#1-Paralelismo-con-Threads)
   - [1.1. Exclusión Mutua](#11-Exclusión-Mutua)
   - [1.2. Barriers](#12-Barriers)
   - [1.3. Privatización y Reducción en Árbol](#13-Privatización-y-Reducción-en-Árbol)
   - [1.4. Técnica de Padding](#14-Técnica-de-Padding)


- [2. OpenMP](#2-OpenMP)
   - [2.1. Análisis de Rendimiento](#21-Análisis-de-Rendimiento)
   - [2.2. Introducción a Programación OpenMP](#22-Introducción-a-Programación-OpenMP)
   - [2.3. Tareas OpenMP](#23-Tareas-OpenMP)
   - [2.4. OpenMP + SIMD](#24-OpenMP--SIMD)
   - [2.5. Introducción a las GPUs](#25-Introducción-a-las-GPUs)





# 1. Paralelismo con Threads
## 1.1. Exclusión Mutua
## 1.2. Barriers
## 1.3. Privatización y Reducción en Árbol
## 1.4. Técnica de Padding

# 2. OpenMP
## 2.1. Análisis de Rendimiento
### 2.1.1. Importancia Hardware
Cuando ejecutas un programa en paralelo, no solo importan los recursos que permiten hacer más trabajo a la vez, sino los recursos que comparten todos los hilos (pueden convertirse en cuellos de botella). El modelo escalable viene de los recursos paralelos, mientras que la saturación suele venir de los recursos compartidos.

- Recursos Paralelos: Los que permiten aumentar el rendimiento cuando añades más trabajo concurrente. Ejemplo: Núcleos, SIMD, Sockets, GPUs...
- Recursos Compartidos: Son los que varios núcleos, sockets o aceleradores usan a la vez, y por eso pueden saturarse. Ejemplo: L3, Memoria, Enlaces, Buses...

<p align="center">
   <img width="943" height="475" alt="image" src="https://github.com/user-attachments/assets/392a8886-daba-4616-88b0-ffb04c037d04" />
</p>

Ejemplo:

<p align="center">
   <img width="969" height="288" alt="image" src="https://github.com/user-attachments/assets/a2cc76d7-559d-4823-9f8f-6a475bd6bbbc" />
</p>

En la imagen se observan dos "Sockets" o dominios de cómputo prinicpales, cada uno con varios núcleos dentro.

RECURSOS PARALELOS

- 4. Socket / Dominio ccNUMA: Procesador instalado en la placa. Cada socket suele tener varios nuvleos, cachés privadas y compartidas, interfaz hacia memoria, enlaces con otro sockets, y accesos a dispositivos externos. "ccNUMA" significa "cache-coherent" (aunque haya varias cachés y varias memorias cercanas a distintos sockets, el hardware mantiene coherencia entre copias de datos) y "Non-Uniform Memory Access" (el tiempo de acceso a memoria no es uniforme). Esto quiere decir que un hilo que se ejecuta en un socket accede más rápido a la memoria "cercana" a ese socket que a la memoria "remota" conectada a otro socket. Añadir más sockets aporta capacidad de cómputo, pero también complica la topología.

- 1. Unidades de Ejecución / SIMD Units: Dentro de cada núcleo hay unidades de ejecución, bloques que realmente hacen operaciones (sumas, multiplicaciones, comparaciones, cargas/almacenamientos, operaciones vectoriales SIMD...). SIMD significa "Single Instruction, Multiple Data), es decir, con una sola instrucción, el procesador puede operar sobre varios datos a la vez (por ejemplo, sumar varios números en paralelo usando registros vectoriales).

- 2. Cores o Núcleos: Cada bloque azul con una "P" representa un core. Un núcleo puede ejecutar uno o varios hilos hardware y tiene sus pipelines y sus cachñes privadas pequeñas.

- 3. Inner Cache Levels: Debajo de cada núcleo aparecen dos niveles internos de caché. "L1" es muy pequeña pero muy rápida y "L2" suele ser más grande, pero algo más lenta. Sirven para reducir el coste de acceder a memoria principal. Si los datos están el "L1" o "L2" el acceso es bastante rápido, sin embargo, si fallan ambas cachés (no tiene los datos queridos) toca ir a la memoria (mucho más caro)

- 5. Multiple Accelerators: Representan dispositivos especializados para ejecutar mucho paralelismo (GPUs, aceleradores de IA, FPGAs, otros coprocesadores...). Añade muchas unidades de cómputo adicionales separadas de la CPU.

RECURSOS COMPARTIDOS

- 6. Outer Cache Level per Socket: La banda L3 es la última caché compartida del socket. Es el nivel más externo dentro del procesador, ates de llegar a la memoria principal. En muchos sistemas modernos, L1 y L2 son privadas por núcelo y L3 es compartida por todos los núcleos del socket. Puede ser cuello de botella ya que muchos núcleos pueden pedir distintos datos distintos expulsando continuamente líneas de caché.

- 7. Memory Bus per Socket: Conecta el procesador con su memoria principal. Aunque el procesador haga millones de operaciones por segundo, si los datos no llegan a tiempo desde la RAM, los núcleos se quedan esperando, bajando el rendimiento. Con pocos hilos el rendimiento sube, sin embargo, con muchos hilos, llega a un punto donde la memoria ya no da más de sí.

- 8. Intersocket Link: Permite que los sockets se comuniquen, mantengan coherencia de caché, accedan a memoria remota y transfieran datos entre sí. Toda transacción de coherencia entre sockets pasa por ese enlace. Hay problemas cuando un hilo de un socket accede continuamente a datos de la memoria del otro socket, cuando hay mucha escritura compartida entre sockets y cuando hay false sharing entre hilos de sockets distintos.

- 9. PCIe link: PCI Exoress es el bus típico para conectar GPUs, tarjetas de red, SSDs NVMe, aceleradores, otros dispositivos de alto rendimiento. Aunque una GPU sea rápida, si se necesitan copiar muchos datos entre CPUs y GPUs, el rendimiento queda limitado por PCIe y no por la GPU.

- 10. Other I/O Resources: Resto de recursos de entrada y salida (almacenamiento, red, interfaces con periféricos, controladores, buses auxiliares...)



La arquitectura moderna está llena de detalles. Para sacar el máximo rendimiento hay que aprovechar el paralelismo, y detectar y evitar cuellos de botella.

Programando con "pthreads" o "OpenMP", se permite paralelismo sin obligarte a describir toda la topología física del hardware. Esto lo hace más limpio, sin embargo, la máquina sigue existiendo y el rendimiento real depende de ella (a veces se necesita indagar para mejorar).

Definiciones:
- Latencia: el tiempo que tarda en llegar un dato. Si el procesador necesita un dato y este no está en caché, tiene que esperar, el pipeline se frena y baja el rendimiento.
- Ancho de Banda: es cuantos datos puedes mover por segundo. Si muchos hilos leen y escriben a la vez, la memoria puede saturarse aunque haya muchos núcleos libres. Muchos programas paralelos no están limitados por capacidad de cálculo sino por memoria.

Gran parte del trabajo de optimización lo hace el compilador y las librerías runtime.
- El compilador: vectoriza bucles, desenrolla iteraciones, reorganiza instrucciones, elimina código redundante, mejora registros, simplifica accesos, aplica distintos niveles de optimización (```-O0```,```-O1```,```-O2```, y ```-O3```). Los compiladores hacen un gran trabajo, pero no pueden arreglarlo todo si el algoritmo usa mal la memoria, el orden de acceso es pésimo, hay mucha dependencia, la granularidad paralela es mala o la estructura de datos es hostil a la caché.
- El Runetime de OpenMP: decide cosas como creación y gestión de hilos, scheduling de iteraciones, afinidad, barreras, reducción, balance de carga... Es decir, tú describes el paralelismo, pero parte del comportamiento real la decide la librería de ejecución.


### 2.1.2. Obtener Información del Hardware
Antes de optimizar un programa, necesitas describir a máquina. No se puede hablar de rendimiento si no se sabe cuantos procesadores físicos hay, cuantos cores tiene cada uno, cuantos hilos hardware existen, que memoria hay, y cómo es la jerarquía de cachés.

Con el comando ```lscpu``` en la terminal, se muestra información importante del hardware: si hay hyperthreading o no, si la máquina es de uno o varios sockets, cuántos hilos podrías lanzar como máximo, si el sistema es NUMA...

Con el comando ```cat /proc/cpuinfo``` se muestra información detallada sobre los contextos hardware del procesador: modelo exacto, vendor, familia/modelo/stepping, frecuencia, flags del procesador, identificadores del procesador lógico, core id, physical id...

Con el comando ```cat /proc/meminfo``` se muestra informmación sonbre la memoria del sistema: memoria total, memoria libre, caché del sistema, buffers, swap, páginas activas/inactivas...

Con el comando ```getconf -a | grep CACHE``` se muestra información sobre la jerarquía de caché. La caché importa mucho, ya que si los datos caben el L1 o L2, el programa puede ir muy rápido.

Está bien complementar la información con páginas como (ark.intel.com)[ark.intel.com] y (cpu-world.com)[cpu-world.com]. Aquí se muestran datos como: microarquitectura exacta, TDP, número de canales de memoria, frecuencia turbo, instrucciones soportadas, detalles formales de caché, fecha de lanzamiento...

No basta con saber la información del hardware que tengo, también hay que saber cómo están organizados.

Con el comando ```lstopo``` se muestra información sobre la jerarquía física/lógica del nodo: máquina completa, soquets/packages, Numa nodes, L3/L2/L1, cores, processing units, dispositivos PCI. El rendimiento depende mucho de qué nodos comparten L3, qué memoria es local a cada socjet, dónde están conectadas GPUs, SSDs o NICs...

Con el comando ```hwloc-info``` se muestra información sobre objetos concretos de la topología. Te permite mirar detalles más finos: un NUMA node, un socket, una caché, una precessing unit, un dispositivo.

Con el comando ```cat /sys/devices/system/node/node*/distance``` se mira las distancias NUMA entre nodos de memoria.

Con el comando ```numactl -H``` muestra las latencias relativas de memoria entre nodos NUMA: cuantos nodos NUMA hay, qué CPUs pertenecen a cada nodo, cuátna memoria tiene cada nodo, distancias entre nodos...

Otra herramienta es usar "likwid-topology".

Con el comando ```likwid-topology -h``` muestra la ayuda del comando diciendo las opciones disponibles y entendiendo los parámetros.

Con el comando ```likwid-topology -g``` muestra los sockets, cores, hardware threads, relacion entre ellos, niveles de caché...

Con el comando ```likwid-topology -c``` muestra tamaño de caché, asociatividad, tamaño de línea, niveles, que núcleos comparten cada caché...


### 2.1.3. Medir Tiempos

El comando ```time <nombre_programa>``` ejecuta el programa y muestra un pequeño resumen tempoarl al terminar. Devuelve 3 tiempos:
   - real: Tiempo transcurrido desde que el programa empieza hasta que termina. Puede ser mayor que "user" + "sys" ya que el programa puede pasar parte del tiempo esperado sin ejecutar.
   - user: Tiempo que la CPU ha pasado ejecutando el código de usuario del programa.
   - sys:  Tiempo dedicado a llamadas al sistema y trabajo del kernel del S.O. en nombre del programa.
   
En vez de utilizar comandos en la terminal, se puede meter un cronómetro dentro de un programa:
 
```cpp
struct timeval stime, etime;

gettimeofday(&stime,NULL);
<code section>
gettimeofday(&etime,NULL);

elapsed_sec = (double)etime.tv_sec + (double)etime.tv_usec/1000000 - ((double)stime.tv_sec + (double)stime.tv_usec/1000000);
```

Esto es muy sencillo pero no es la opción más cómoda cuando estás trabajando con OpenMP. Aun así, si se utilizan programas paralelos OpenMP se puede utilizar:

```cpp
double stime, etime;

stime = omp_get_wtime();
<code section>
etime = omp_get_wtime();

elapsed_sec = etime - stime;
```

Aun así, si tenemos un programa grande, esto es incómodo ya que hay que eidtar el texto, decidir dónde poner medidas, recompilar...

Para obtener la información temporal del programa sin actuar sobre él, se puede compilar con ```-fopenmp```.

```
gcc -O0 -fopenmp mul-sum-t.c -o mul-sum-t-0
gcc -O1 -fopenmp mul-sum-t.c -o mul-sum-t-1
gcc -O2 -fopenmp mul-sum-t.c -o mul-sum-t-2
gcc -O3 -fopenmp mul-sum-t.c -o mul-sum-t-3
```

Aunque esto mida de manera muy correcta el tiempo de un programa, al buscar, obtener y calcular la información temporal, el programa tarda aproximadamente 5 veces más en ejecutarse. Para programas pequeños no está mal, pero para grandes es demasiado lento.

Problemas del "profiling" manual: hay muchas funciones, muchas rutas de ejecución, muchas regiones posibles y es dificil decidir donde medir (todo esto consume mucho tiempo).

Debido a esto se puede utilizar la herramienta ```gprof``` para mostrar datos de las rutinas del programa sin necesidad de instrumentar manualmente el programa. Permite identificar las secciones del código que más tiempo consumen (para ver donde hay que optimizar más).

Para utilizarlo hay que activar el profiling al compilar poniendo ```-pg```.

```
gcc -pg <program>.c -o <program>-gp
```

Se ejecuta normalmente generando los datos.

```
./<program>-gp
```

Después se analiza el ejecutable. Es necesario utilizar ```gprof``` para que los datos se encuentren en un idioma legible por el humano.
```
gprof <program>-gp > profile.txt
```
El archivo ```profile.txt``` contiende porcentaje de tiempo por función, tiempo acumulado, número de llamadas, tiempo por llamada, relaciones entre funciones en el call graph.

### 2.1.4. Localidad de Hilos
No basta con crear hilos, también hay que decir dónde se ejecutan. Ese control se llama "afinidad de hilos". Si no fijas la afinidad, el sistema operativo puede mover el hilo de un core a otro, puede cambiarlo de socket, puede hacerlo compartir o no cachñe con otros hilos, puede acabar accediendo a memoria remota NUMA.

El comando ```sched_setaffinity()``` permite decir en que CPUs se puede correr dicho hilo.

Definiciones:
- Afinidad: concepto general de restringir dónde puede ejecutarse un hilo.
- Pinning: Sugiere una fijación más decidida o controlada.

El comando ```taskset``` sirve para fijar la afinidad de un proceso a un conjunto de CPUs.

El coando ```numactl``` sirve para controlar política NUMA de procesos, memoria compartida o asignación de memoria. No solo controla dónde corre el proceso, sino también cómo se asigna memoria.

El comando ```likwid-pin``` sirve para fijar una aplicación secuencial o multihilo a procesadores completo.
   - ```likwid-pin .h```: para ayuda en comandos.
   - ```likwid-pin -p```: muestra ciertos dominios con su mapeo sobre IDs físicos de procesadores. Te dicen cómo se agrupan las CPUs por: 
       - Nodo (N): Incluye todos los sockets, cores e hilos hardware del sistema.
       - Socket (S): En un sistema MultiSocket, cada socket tiene núcleos, cachés internas, memoria local y conexión con otros sockets. Puedes restringir la ejecución a un procesador físico concreto.
       - Dominio NUMA (M): Grupo de CPUS que comparten un acceso "cercano" a una región de memoria. Muchas veces un socket coincide con un nodo NUMA. Puedes restringir la ejecución del hilo dentro de un conjunto de CPUs asociado a una memoria local concreta.
       - Grupo Caché (C): Grupo que comparte el nivel externo de caché (normalmente L3).


### 2.1.5. Ejemplo de Implantación
Ejecutando el comando ```valgrind``` puedes observar cuandos fallos de caché hay en tu programa.
```
gcc -O<X> mmm1.c -o mmm1-<X>

valgrind --tool=cachegrind ./mmm1-<X>
```

Un caso real:
Los arrays en C++ se guardan por filas (cada fila se guarda después de la siguiente). Si en cada iteración accedemos a cada elemento de un array por columnas, la caché no puede guardar varios datos seguidos (porque la caché guarda filas del array). Entonces en cada iteración la caché falla y tiene que buscar información en la memoria local.

Ultimo bucle por columnas (fallo de caché en cada iteración):
```cpp
for (j = 0; j < N; j++)
  for (k = 0; k < N; k++)
    for (i = 0; i < N; i++)
      C[i][j] += A[i][k] * B[k][j];
```

Utimo bucle por filas (menos fallos de caché).
```cpp
for (i = 0; i < N; i++)
  for (k = 0; k < N; k++)
    for (j = 0; j < N; j++)
      C[i][j] += A[i][k] * B[k][j];
```

Esto es cosa del código y la optimización al compilar no lo mejora. Hay que arreglarlo en el código.

Los comandos ```likwid-perfctr -g <grupo>``` son herramientas para medir métricas hardware (las lineas de transmisión de datos tienen sensores, dependiendo de cada ordenador, que miden el tráfico). ```likwid-perfctr -h``` muestra la ayuda. ```likwid-perfctr -a``` muestra las metricas preconfiguradas. ```likwid-perfctr -H -g``` muestra la ayuda de ```-g```.  

El comando ```likwid-perfctr -C N:0 -g FLOPS_DP ./mmm2``` mide las operaciones en coma flotante y el rendimiento computacional.

El comando ```likwid-perfctr -C N:0 -g MEM ./mmm2``` mide el ancho de banda de memoria y el tráfico RAM.

El comando ```likwid-perfctr -C N:0 -g L2CACHE ./mmm2``` mide accesos y fallos de caché, y eficiencia en la jerarquía de la memoria. Puede ser también ```<L3CACHE>```.


## 2.2. Introducción a Programación OpenMP
### 2.2.1. Introducción

OpenMP es un modelo de programación paralela para sistemas de memoria compartida (varios hilos pueden trabajar al mismo tiempo y acceder a una misma zona de memoria común).

La idea es facilitar la escritura de programas multihilo en C/C++ mediante tres elementos:

- Directivas de Compilador: indican al compilador que cierta parte del código debe ejecutarse en paralelo.

```cpp
#pragma omp ...
```

- Fichero que contiene las funciones de la biblioteca OpenMP:

```cpp
#include <omp.h>
```

- Variables entorno como:
```bash
OMP_NUM_THREADS
```

Para saber que versión de "OpenMP" soporta el compilador:
```bash
echo | cpp -fopenmp -dM ! grep -i open
```

La salida dada será algo como ```#define _OPENMP 201511``` significando esto que el compilador soporta OpenMP de noviembre de 2015. Las versiones se pueden ver en [https://www.openmp.org/](https://www.openmp.org/)

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/72770367-2264-498f-8c17-cde5381c70f2" />
</p>

### 2.2.2. Modelo de Ejecución "Fork-Join"
OpenMP usa un modelo llamado fork-join.

Al principio, el programa empieza con un solo hilo llamado "master thread". Cuando el programa llega a una reción paralela, ocurre el fork (el hilo maestro crea equipo de hilos)

```cpp
#pragma omp parallel
{
   /* REGIÓN PARALELA */
}
```

Cuando termina la región paralela ocurre el "join" (los hilos se sincronizan y vuelve a continuar solo el hilo maestro). Al final de cada bloque hay una barrera implícita (todos los hilos deben terminar antes de que el programa continue.

<p align="center">
   <img height="350" alt="image" src="https://github.com/user-attachments/assets/2611b601-766c-49f7-9d23-6056ad9292fc" />
</p>


Todos los hilos pertenecen al mismo proceso por lo que comparten el mismo espacio de direcciones. Esto significa que pueden acceder a variables globales o compartidas. Sin embargo, cada hilo también puede tener sus propias variables privadas. Esto es fundamental porque si varios hilos modifican la misma variable compartida sin control, aparecen condiciones de carrera.

<p align="center">
   <img height="400" alt="image" src="https://github.com/user-attachments/assets/a66daea7-4be1-4dd6-975e-9ceb7ba493aa" />
</p>

La sintaxis básica de OpenMP es la siguiente:

```cpp
#pragma omp construct [clause ...]
{
   ...
}
```

Por ejemplo (crear región paralela con 4 hilos):

```cpp
#pragma omp parallel num_threads(4)
{
   ...
}
```

<p align="center">
   <img height="400" alt="image" src="https://github.com/user-attachments/assets/cd609cd2-c343-4d61-a11b-1d3d456a6226" />
</p>

Un ejemplo sería el siguiente.
- Secuencial:

```cpp
int main()
{
    int ID = 0;
    printf("hello(%d)", ID);
    printf("world(%d)\n", ID);
}
```

- Paralelo:

```cpp
#include <omp.h>

int main()
{
    #pragma omp parallel num_threads(4)
    {
        int ID = omp_get_thread_num();
        printf("hello(%d)", ID);
        printf("world(%d)\n", ID);
    }
}
```

### 2.2.3. Programación e Interacción entre Hilos
Para compilar el programa se puede hacer de dos formas:

- GCC
```bash
gcc -fopenmp -o prog prog.c
```

- Inter
```bash
icc -openmp -o prog prog.c
```

Antes de ejecutar es importante definir la variable de entorno ```export OMP_NUM_THREADS=<NUMERO>```. Si no está definida, el sistema decide.

Las variables de entorno existentes son (útiles para experimentar el rendimiento sin recompilar):
- ```OMP_NUM_THREADS <num>```: Número de hilos.
- ```OMP_DYNAMIC```: Si el sistema ajusta automáticamente los hilos.
- ```OMP_SCHEDULE [<modo>,<num>]```: Cómo repartir iteraciones (<modo> puede ser: static, dynamic, guided, auto).
- ```OMP_NESTED```: Permitir paralelismo anidado.
- ```OMP_STACKSIZE <size>[B|K|M|G]```: Controla el tamaño de la pila de los hilos creados por OpenMP.
- ```OMP_WAIT_POLICY ACTIVE|PASSIVE```: Indica qué hacen los hilos cuando están esperando en una barrera o bloqueo ("espera activa": consume CPU pero reaccione más rápido. "espera pasiva": consume menos CPU, pero tarda más en reaccionar).
- ```OMP_PROC_BIND true|false```: INdica si los hilos se fijan a procesadores concretos. Si está activo, el runtime no mueve los hilos entre porcesadores (puede mejorar el rendimiento porque mantiene mejor la localidad de caché).

Las funciones a utilizar son las siguientes:
- ```omp_get_thread_num()```: ID del hilo.
- ```omp_get_num_threads()```: Nº de hilos.
- ```omp_set_num_threads(n)```: Fijar nº de hilos.

- ```omp_set_schedule()```:
- ```omp_get_schedule()```:
- ```omp_in_parallel()```: Saber si estás en paralelo.

- ```omp_get_wtime()```: Tiempo (para medir rendimiento).
- ```omp_get_wtick()```: Resolución del reloj.

(Control más fino, pero más complejo)
- ```omp_init_lock()```: 
- ```omp_destroy_lock()```:
- ```omp_set_lock()```:
- ```omp_unset_lock()```:


En cuanto a la interacción entre hilos, todos los hilos acceden a las mismas variables globales y los hilos se comunican mediante las variables compartidas. Esto puede producir condiciones de carrera. Debido a eso se usa la sincornización (secciones críticas, variables atómicas, barreras...). Sin embargo, la sincronización es costosa, por lo que hay que usarla lo menos posible.

El catálogo básico de OpenMP es el siguiente:
- ```#pragma omp parallel```: Crea un equipo de threads.

- ```#pragma omp for```: Divide bucles.
- ```#pragma omp sections```: Divide bloques independientes.
- ```#pragma omp single```: Solo un hilo ejecuta.
- ```#pragma omp master```: Solo el hilo maestro ejecuta.
- ```#pragma omp task```: Tareas dinámicas.

- ```#pragma omp critical```: Exclusión mutua.
- ```#pragma omp atomic```: Operación atómica.
- ```#pragma omp barrier```: Todos esperan.

- ```shared(var1,var2,...)```: Variables comunes.
- ```private(var1,var2,...)```: Copia por hilo (sin inicializar).
- ```firstprivate(var1,var2,...)```: Copia inicializada.
- ```lastprivate(var1,var2,...)```: Guarda el último valor.
- ```reduction(var1,var2,...)```: Acumulaciones seguras.

### 2.2.4. Variables

Las variables pueden ser compartidas o privadas:

<p align="center">
   <img height="250" alt="image" src="https://github.com/user-attachments/assets/1674537f-1daf-473c-b80b-27be8918873e" />
</p>

Teniendo dos ficheros (donde uno llama a otro), las variables ```A```, ```index``` y ```count``` son comparitdas, mientras que ```temp``` es privada. ```count``` es compartida ya que al ser "static", no se crea una copia nueva por llamada.

Esto se puede cambiar poniendo:
```cpp
#pragma omp parallel shared(a)
```

o

```cpp
#pragma omp parallel private(b)
```

Por ejemplo (cada hilo obtiene su copia de ```b```):

```cpp
int b = 10;

#pragma omp parallel private(b)
{
    printf("%d\n", b);
}
```

Esta copia no se inicializa con el valor original, por lo que en el ejemplo tiene una valor indefinido. Para que se inicialice utilizaremos ```#pragma omp parallel firstprivate(c)```:

```cpp
int c = 3;

#pragma omp parallel firstprivate(c)
{
    // cada hilo tiene c = 3
}
```

Para devolver el valor tras la región paralela utilizamos ```#pragma omp parallel for lastprivate(i)```. Cada hilo tiene una copia privada de ```i```, pero al final se copia hacia fuera el valor correspondiente a la última iteración lógica del bucle (no la del último hilo).

Se puede cambiar la política por defecto con ```#pragma omp parallel default(shared|shared|none)```.

Ejemplos:

```cpp
void func()
{
    int a = 0;
    float b = 1.5;
    int c = 3;

    #pragma omp parallel shared(a) private(b) firstprivate(c)
    {
        // each thread can access to "a"
        // each thread has its own copy of "b" (undefined)
        // each thread has its own copy of "c" (c=3)
    }

    // "c" is 3 here again
}
```

<p align="center">
   <img height="400" alt="image" src="https://github.com/user-attachments/assets/44af975b-b254-474c-bf8f-eab3f24ac883" />
</p>

### 2.2.5. Sincronización

Consiste en llevar a uno o a varios hilos a un punto conocido y controlado de la ejecución. Sirve para respetar las dependencias de datos.

Hay que evitar la condición de carrera. Las dos formas más comunes son las barreras y los mutex.

- Condición de Carrera: no se sabe el valor de "a".

```cpp
#include <stdio.h>
#include <omp.h>

void main() {
    int a;
    a = 0;

    #pragma omp parallel
    {
        a = a + omp_get_thread_num();
    }

    printf("%d\n", a);
}
```

- Secciones Críticas: Los hilos esperan su turno. Esto reduce el paralelismo.

```cpp
#include <stdio.h>
#include <omp.h>

void main() {
    int a;
    a = 0;

    #pragma omp parallel
    {
        #pragma omp critical 
        a = a + omp_get_thread_num();
    }

    printf("%d\n", a);
}
```

Existen varios tipos de sincronización:

- Alto nivel: ```critical``` (solo un hilo entra a un bloque), ```atomic``` (protege una actualización simple de memoria), ```barrier``` (todos los hilos esperan), y ```ordered``` (fuerza orden secuencial en ciertas partes de un bucle).
- Bajo nivel: ```flush``` (fuerza coherencia/visibilidad de memoria) y ```locks``` (bloqueos explícitos con funciones como ```omp_set_lock()``` y ```omp_unset_lock()```).

Ejemplos:

- Sección Crítica: ```res``` es compartida.
```cpp
float res;

#pragma omp parallel
{
    float B;
    int i, id, nth;

    id = omp_get_thread_num();
    nth = omp_get_num_threads();

    for (i = id; i < niters; i += nth) {
        B = job(i);

        #pragma omp critical
        res += consume(B);
    }
}
```
- Función Atómica: también da exclusión mutua, pero solo para una operación simple sobre memoria.

```cpp
double X = 0.0;

#pragma omp parallel
{
    double B;
    int tmp;

    B = doit();
    tmp = calc(B);

    #pragma omp atomic
    X += func(tmp);
}
```

- Barrera: Espera a que todos los hilos lleguen.

```cpp
#pragma omp parallel
{
    int ID = omp_get_thread_num();

    A[ID] = calc1(ID);

    #pragma omp barrier

    B[ID] = calc2(ID, A);
}

- Código Erróneo: ```iam``` es compartida.

```cpp
#include <stdio.h>
#include <omp.h>

int main()
{
    int iam;

    #pragma omp parallel
    {
        iam = omp_get_thread_num();

        #pragma omp critical
        printf("Hello from %d\n", iam);
    }
}
```

### 2.2.6. Paralelo VS WorkSharing

- Paralelo: varios hilos ejecuten el mismo código dentro de un bloque
```cpp
#pragma omp parallel
{
    printf("Hola\n");
}
```

- WorkSharing: reparte el trabajo entre hilos ya creados. Estos constructos normalmente no tienen una barrera al entrar pero si tienen una barrera implícita al salir (al escribir ```nowait``` después del ```#pragma omp ...``` se puede eliminar la barrera.

Los ejemplos de "WorkSharing" son los siguientes:

```cpp
#pragma omp for
#pragma omp sections
#pragma omp single
#pragma omp task
```

A continuación hablaremos de los bucles.

Se reparten las iteraciones de un bucle entre hilos de un equipo. ```i``` se hace privada para cada hilo. Se pueden combinar con ```#pragma omp parallel for```.

```cpp
#pragma omp parallel
{
    #pragma omp for
    for (i = 0; i < N; i++) {
        compute(i);
    }
}
```

La cláusula ```schedule(...)``` se utiliza así: ```#pragma omp parallel for schedule(static)```. 

- Con ```schedule(static)``` (por defecto) divide las iteraciones bucle en bloques seguidos y se le asigna un bloque a cada thread. Se puede escribir ```schedule(static, chunk)``` siendo ```chunk``` el número de iteraciones por bloque.

- Con ```schedule(dynamic, chunk)``` cada hilo realiza ```chunk``` iteraciones y cuando las termina obtiene las próximas ```chunk``` iteraciones disponibles.

- Con ```schedule(guided, chunk)``` también es dinámico, pero empieza con bloques grandes y va reducioendo el tamaño de los bloques. Reduce el overhead al principio y mejjora el balanceo final.

- Con ```schedule(runtime)``` el reparto no se decide en el código, sino con la variable entorno ```OMP_SCHEDULE``` (ejemplo: ```export OMP_SCHEDULE="dynamic,4"```.

- Con ```schedule(auto)``` el runtime decide que planificación usar.

En caso de bucles anidados, ```#pragma omp parallel for``` solo paraleliza el bucle que tiene debajo. Para combinar ambos bulces (o más) deberemos poner ```collapse(<n>)```.

```cpp
#pragma omp parallel for collapse(2)
for (i = 0; i < N; i++)
    for (j = 0; j < M; j++)
        A[i][j] = i * M + j;
```

Para realizar una reducción de lo calculado en un bucle por varios hilos, es fácil utilizando ```reduction(op:list)```. El comando ```reduction(+:ave)``` crea una variable ```ave_i``` privada por cada hilo la cual está inicializada en el valor neutro de la suma (0). Cada hilo realiza su suma privada (con sus iteraciones del bucle) y finalmente, tras un barrier, suma todas las variables ```ave_i``` en la variable ```ave```.

```cpp
double ave = 0.0, A[MAX];
int i;

#pragma omp parallel for reduction(+:ave)
for (i = 0; i < MAX; i++) {
    ave += A[i];
}

ave = ave / MAX;
```

Las opciones son las siguientes:
```cpp
reduction(+:sum)
reduction(*:prod)
reduction(-:res)
reduction(&:mask)
reduction(|:mask)
reduction(^:mask)
reduction(max:maxval)
reduction(min:minval)
```

Finalmente tenemos las barreras. Se pueden poner con ```#pragma omp barrier``` y también exísten las barreras implícitas (por ejemplo después del bloque ```#pragma omp for``` (esta se puede eliminar con ```#pragma omp for nowait```):

```cpp
#pragma omp parallel shared(A,B,C) private(id)
{
    id = omp_get_thread_num();
    A[id] = compute1(id);

    #pragma omp barrier

    #pragma omp for
    for (i = 0; i < N; i++) {
        C[i] = compute2(i, A);
    }

    #pragma omp for nowait
    for (i = 0; i < N; i++) {
        B[i] = compute3(i, C);
    }

    A[id] = compute4(id);
}
```

### 2.2.7. Uso de 1 solo Hilo
El constructo ```master``` indica que un bloque solo lo ejecuta el hilo maestro, es decir, normalmente el hilo con ID 0. Este comando no tiene barrera implícita, los hilos que no sean máster saltarán a la siguiente instrucción.

```cpp
#pragma omp parallel
{
    compute();

    #pragma omp master
    {
        compute_single();
    }

    #pragma omp barrier

    compute2();
}
```

El constructo ```single``` también hace que solo un hilo ejecute un bloque, pero no tiene por qué ser el maestro. El hilo que ejecuta el bloque es generalmente el primero en llegar. Además, ```single``` si tiene barrera implícita al final (se puede eliminar con ```nowait```).

```cpp
#pragma omp parallel
{
    compute();

    #pragma omp single
    {
        compute_single();
    }

    compute2();
}
```


## 2.3. Tareas OpenMP
### 2.3.1. Introducción
Las tareas sirven para paralelizar programas donde el trabajo no encaja bien en un ```for``` clásico (listas enlazadas, árboles, algoritmos recursivos...). En OpenMP se escribe con ```#pragma omp task```.

El constructor "Task" permite paralelizar código irregular (no se conoce el número de iteraciones o cada iteración tiene una estructura diferente). Varios códigos irregulares son:
- Recorrer una lista enlazada.
- Recorrer un árbol.
- Ejecutar llamadas recursivas.
- Resolver un problema tipo Fibonacci o Sudoku.
- Procesar estructuras de datos irregulares.

La idea es que cuando un hilo encuentre ```#pragma omp task```, se crea una tarea. Esta tarea se puede ejecutar en el momento o quedar pendiente para que el sistema de ejecución de OpenMP la asigne más tarde a algún hilo disponible.

Las ventajas son:
- No hace falta saber de antemano cuántas tareas se crearán (útil en estructuras dinámicas como listas o árboles).
- Las tareas ofrecen un balanceo de carga automático. Si un hilo acaba su trabajo antes que otro, puede tomar otra tarea pendiente de la cola.

Las desventajas son:
- Crear tareas tiene más sobrecarga que repartir un bucle con ```#pragma omp for```. Conviene crear tareas extremadamente pequeñas.
- Sincronizar tareas o intercambiar datos entre ellas puede ser más dificil que en paralelismo de bucles.

Ejemplo donde no se puede utilizar  ```#pragma omp for```:

```cpp
node *p = head;

while (p) {
    process(p);
    p = p->next;
}
```

No se puede utilizar ```#pragma omp for``` ya que no se sabe cuantas iteraciones tiene el bucle. Para ello se tendría que hacer un contador y utilizar un array (el cual es iterable) en vez de un puntero.

```cpp
node *p = head;

while (p!=NULL)
{
   p = p->next;
   count++;
}


p = head;
for (i=0; i<count; i++)
{
   parr[i] = p;
   p = p->next;
}


#pragma omp parallel for
for (i=0; i<count; i++)
{
   process(parr[i]);
}
```

Una terea en OpenMP es una unidad independiente de trabajo (no es lo mismo que hilo). Si tienes 4 hilos y 100 tareas, los hilos van tomando tareas de una cola ejecitándolas poco a poco. 

Una tarea tine 2 cosas:
- Código a ejecutar.
- Entorno de datos: las variables que necesita y si son compartidas o privadas.

Lo normal es crear una región paralela con ```#pragma omp parallel``` y usar una región simple ```#pragma omp single``` para que un solo hilo genere las tareas. Las tareas creadas se colocan en una cola perteneciente al equipo de hilos. Finalmente el planigicador de tareas de OpenMP asigna esas tareas a los distintos hilos.

La sintaxis de las tareas es la siguiente:
```cpp
#pragma omp task [clause ...]
{
    process(p);
}
```

OpenMP decidirá cuando ejecutar dicha tarea. Puede ejecutarla inmediatamente el mismo hilo que la creó, o puede dejarla pendiente para que otro hilo la ejecute después (el orden no es determinista).

### 2.3.2. Sincronización
La finalización de tareas se puede forzar mediante sincronización. Hay dos mecanimso importantes:
- Barreras ```#pragma omp barrier```: Barrera para todos los hilos de la región paralela. Las tareas pendientes deben completarse antes de que los hilos puedan superar ciertos puntos de la sincronización.
- Esperas de Tareas ```#pragma omp taskwait```: El hilo que ejecuta esa linea espera a que terminen las tareas hijas que ha creado previamente.

Ejemplo usando barrera: Se crea una región paralela, pero un solo hilo crea las tareas. Después de ```#pragma omp single``` hay una barrera implícita y los otros hilos se quedan bloqueados hasta que el hilo "single" termine. Las tareas creadas por el hilo "single" son realizadas o por él mismo o por los otros hilos que estan "bloqueados".

```cpp
#pragma omp parallel
{
    #pragma omp single
    {
        printf("A");

        #pragma omp task
        printf("T1");

        #pragma omp task
        printf("T2");

        printf("B");
    }
}
```

Posibles salidas: ```A, B, T1, T2```, ```A, B, T2, T1```, ```A, T1, T2, B```, y ```A, T2, T1, B```. 

Ejemplo usando ```taskwait```: El hilo "single" espera hasta que los demás hilos realicen las tareas que él mismo ha creado.

```cpp
#pragma omp parallel
{
    #pragma omp single
    {
        printf("A");

        #pragma omp task
        printf("T1");

        #pragma omp task
        printf("T2");

        #pragma omp taskwait

        printf("B");
    }
}
```

Posibles salidas: ```A, T1, T2, B```, y ```A, T2, T1, B```. 

En cuanto al uso de variables de las tareas, dependiendo de donde se declaren las variables (globales, fuera de la zona paralela, dentro de la zona paralela, dentro de la tarea...) y de si la zona paralela contempla dichas variables como ```shared()``` o ```private()```, la tarea tendrá variables privadas o compartidas:

```cpp
int a = 1;

void foo() 
{
    int b = 2, c = 3;

    #pragma omp parallel shared(b) private(c)
    {
        int d = 4;

        #pragma omp task
        {
            int e = 5;

            // a is shared      (value: 1)
            // b is shared      (value: 2)
            // c is private     (value: 0 / undefined)
            // d is private     (value: 4)
            // e is private     (value: 5)
        }
    }
}
```

Muchas veces las variables necesitadas dentro de una tarea son obtenidas en otras tareas. Debido a esto habrá que poner alguna especie de barrera entre unas tareas y otras (hasta que no se ejecuten las primeras tareas, no se realiza la siguiente):

```cpp
void foo() {
    int a, b = 2, c = 3;

    #pragma omp parallel
    {
        #pragma omp single
        {
            #pragma omp task
            b = b + 7;

            #pragma omp task
            c = c + 4;

            // algún tipo de barrera como #pragma omp taskwait (no se crea la tarea de abajo hasta que se hagan las de arriba)

            #pragma omp task
            a = b + c;
        }
    }
}
```

### 2.3.3. Dependencias

La cáusula "depend" ```#pragma omp task depend(dependence-type: variable-list)``` indica como una tarea usa una variale. Por ejemplo, la siguiente tarea se ejecutará solo si la tarea anterior tiene ```depend(out:x)```.

```cpp
#pragma omp task depend(in:x)
{
    a = x + 7;
}
```

Esta tarea produce un nuevo valor de ```x```, por lo que se muestra con ```depend(out:x)``` para que justo después se realicen tareas que necesiten ```x```.

```cpp
#pragma omp task depend(out:x)
{
    x = 1;
}
```

Finalmente la cláusula ```depend(inout:x)``` es aquella que necesita leer ```x``` y escribe sobre ```x```:
```cpp
#pragma omp task depend(inout:x)
{
    x++;
}
```

Ejemplo:
```cpp
int main() 
{
    int x, y;

    #pragma omp parallel num_threads(10)
    {
        #pragma omp single nowait
        {
            #pragma omp task depend(out:x) // task1
            {
                x = 1;
            }

            #pragma omp task depend(in:x) depend(out:y) // task2
            {
                y = x + 1;
            }

            #pragma omp task depend(inout:x) // task3
            {
                x++;
            }

            #pragma omp task depend(in:x,y) // task4
            {
                printf("task4 (x+y): %d\n", x + y);
            }
        }
    }
}
```

Usar dependencias en vez de barreras, reduce el tiempo:

<p align="center">
   <img width="939" height="542" alt="image" src="https://github.com/user-attachments/assets/0a203c1d-56df-4e30-8c03-40ad8450ad3f" />
</p>

### 2.3.4. Listas Enlazadas

En el ejemplo de lista enlazada del principio:
```cpp
node *p = head;
while (p)
{
    process(p);
    p = p->next;
}
```

se podrá paralelizar creando una tarea por proceso en la cual cada tarea reciba su propia copia del valor actual de ```p``` en el momento que se crea la tarea. Esto se hace con ```firstprivate(p)```.
```cpp
node *p;

#pragma omp parallel
{
    #pragma omp single
    {
        p = head;
        while (p)
        {
            #pragma omp task firstprivate(p)
            {
                process(p);
            }

            p = p->next;
        }
    }
}
```

Siendo:
- Bloque 1: inicializar ```p```.
- Bloque 2: crear tarea.
- Bloque 3: actualizar ```p```.

El cronograma sería el siguiente:

<p align="center">
   <img width="558" height="575" alt="image" src="https://github.com/user-attachments/assets/d7a3aba3-854c-4b90-84cb-3eaa9132b7a1" />
</p>

### 2.3.5. Bucles
Se pueden paralelizar bucles usando tareas con ```#pragma omp taskloop```. Divide las iteraciones de un bucle en distintas tareas. La cláusula ```grainsize(num)``` controla el tamaño de cada tarea (los "chuncks" tienen entre ```num``` y ```2*num``` iteraciones). La cláusula ```num_tasks(num)``` intenta dividir el bucle en ```num``` tareas.

Ejemplo:
```cpp
int x = 0;
int T = 16, N = 1024;

#pragma omp parallel num_threads(T)
{
    #pragma omp single   // Solo un hilo crea las tareas del bucle.
    #pragma omp taskloop
    for (i = 0; i < N; i++) {
        #pragma omp atomic
        x = x + 1;
    }
}
```

Para usar las cláusulas se hace de la siguiente manera:
```cpp
int TS = 1024;

#pragma omp parallel
#pragma omp single
#pragma omp taskloop grainsize(TS)
for (i = 0; i < N; i++) 
{
    A[i] = A[i] * B[i];
}
```

```cpp
int NT = 4 * omp_get_num_threads();

#pragma omp parallel
#pragma omp single
#pragma omp taskloop num_tasks(NT)
for (i = 0; i < N; i++)
{
    A[i] = A[i] * B[i];
}
```

### 2.3.5. Arquitectura NUMA

NUMA: Non-Uniform Memory Access (Acceso a Memoria no Uniforme).

Aunque en C++ veamos un único espacio de direcciones ```double A[N];``` físicamente la memoria puede estar distribuida entre varios bancos o nodos NUMA.

Si tenemos solo un hilo ejecutando el bucle. Ese hilo inicializa todo el array ```A```.

```cpp
int main()
{
    int i;
    double A[N];

    for (i = 0; i < N; i++)
        A[i] = 0.0;
}
```
Aquí aparece la política "first touch```: una página de memoria se asigna físicamente al nodo NUMA del hilo que la tocapor primera vez (hacer el primer acceso que fuerza su asignación real).

<p align="center">
   <img width="410" height="469" alt="image" src="https://github.com/user-attachments/assets/b7d9d6ab-0329-47cc-9e63-308dba51b9dd" />
</p>

Si estamos en un código en paralelo (por ejemplo, con 2 hilos):

```cpp
int main()
{
    int i;
    double A[N];

    #pragma omp parallel for
    for (i = 0; i < N; i++)
        A[i] = 0.0;
}
```

la política "first touch" hace que como cada hilo hace la mitad de las iteraciones, uno hilo inicializa la primera mitad y otro la otra mitad. Cada página de memoria se asigna al nodo NUMA del hilo que la inicializó por primera vez.

<p align="center">
   <img width="410" height="469" alt="image" src="https://github.com/user-attachments/assets/1a74f646-7a03-49d6-a0eb-21530f79c6a2" />
</p>

## 2.4. OpenMP + SIMD
### 2.4.1. Introducción
SIMD significa Single Instruction, Multiple Data, es decir, una sola instrucción opera sobre últiples datos al mismo tiempo. 

En una ISA escalar tradicional, una instrucción trabaja con valores individuales (```c = a + b```). En SIMD, los operandos son vectores cortos (```c[0:3] = a[0:3] + b[0:3]```). Esto se puede hacer en una sola instrucción vectorial, simempre que los datos esten empaquetados en registros SIMD.

<p align="center">
   <img width="923" height="365" alt="image" src="https://github.com/user-attachments/assets/5753e635-98c9-4a4c-a08d-5b620876288c" />
</p>

No existe un único estándar SIMD. Hay muchas terminologías (SSE, AVX, AVX-512, NEON, AltiVec, etc...). SIMD se ejecuta dentro de un core y dentro de un contexto hardware, mientras que el paralelismo con threads usa varios cores o varios contextos de ejecución. Por eso se dice que el paralelismo por hilos y el paralelismo SIMD son ortogonales (se pueden usar de forma independiente o combinada).

Un registro SIMD no sabe que tipo de datos contiene, la interpretación depende de la instrucción que se use. Cuanto más pequeño es el tipo de dato, más elementos caben en el mismo registro SIMD.

<p align="center">
   <img width="962" height="485" alt="image" src="https://github.com/user-attachments/assets/5dabc8e9-aece-4697-9d77-33e15c08f840" />
</p>

Para aprovechar bien SIMD hace falta paralelismo de grano fino, es decir, muchas operaciones iguales aplicadas a datos distintos.

### 2.4.2. Uso de SIMD

El compilador analiza el código y decide si puede transformarlo automáticamente en instrucciones SIMD (operaciones vectoriales usando SSE, AVX, ACX-512). Sin embargo, el compilador puede no vectorizar si detecta posibles dependencias, accesos complicados a memoria, punteros ambiguos o condiciones difíciles.

GCC activa la vectorización automática con ```-O3```.
```bash
gcc -O3 code.c -o code
```
Con niveles de optimización menores, como ```-O2```, también se puede activar explícitamente usando:
```bash
gcc -O2 -ftree-vectorize code.c -o code
```
Para ver que bucles se han vectorizado
```bash
gcc -O2 -ftree-vectorize -fopt-info-vec-optimized code.c -o code
```
Para ver que bucles no se han vectorizado
```bash
gcc -O2 -ftree-vectorize -fopt-info-vec-missed code.c -o code
```
Generar código en ensamblador ```archivo.s``` para encontrar instrucciones vectoriales como ```addps```, ```vaddps```, ```addpd```, ```vaddpd```, ```vmulpd```, y ```vmovapd```.
```bash
gcc -O2 -S -ftree-vectorize code.c
```

Otra forma es utilizar "intrinsics" del compilador: la auto-vecotirzación es cómoda proque el programador escribe código normal y el compilador decide. Sin embargo, el compilador a veces no vectoriza o genera un código que no es tan bueno como nos gustaría.

Son funciones que se escriben en C/C++, pero que representan instrucciones SIMD concretas del procesador. Es como escribir en ensamblador dentro de C.
```cpp
_mm256_add_pd(a, b)   // Suma vectorial AVX de valores double
_mm_load_ps(p)        // Carga de 4 valores float desde memoria a un registro SEE
```

Las cabezeras son:
```cpp
#include <smmintrin.h>   // Para SSE4
#include <immintrin.h>   // Para AVX2 y AVX-512
```

A demás de incluir las cabeceras, hay que decirle al compilador qué extensión SIMD puede usar:
- Para SSE4:
```bash
gcc -O2 -msse4 code.c -o code
```
- Para AVX2:
```bash
gcc -O2 -mavx2 code.c -o code
```
- Para AVX-512:
```bash
gcc -O2 -mavx512f code.c -o code
```

En cuanto a la memoria, normalmente los primeros elementos del array se encuentran en direcciones inferiores. En esta representación, la memoria menor se encontrará a la izquierda (forma de representarlo):

<p align="center">
   <img width="640" height="108" alt="image" src="https://github.com/user-attachments/assets/7dd64288-01d2-4d80-9339-25d9dbfccc49" />
   <img width="558" height="111" alt="image" src="https://github.com/user-attachments/assets/ab510b5c-ca24-4365-b16b-b18f94717101" />
</p>

Los registros AVX tienen 256 bits. Los tipos de datos usando intrinsics, se representan con:
```cpp
__m256 f;    // float (32 bits cada uno): 256 / 32 = 8 números
__m256 d;    // double (64 bits cada uno): 256 / 64 = 4 números
__m256 i;    // enteros (pueden ser de 8, 16, 32 y 64 bits):  32, 16, 8, o 4 números
```

<p align="center">
   <img width="737" height="225" alt="image" src="https://github.com/user-attachments/assets/97667c2b-9610-46dd-b7d1-a0bc7a3ef4c7" />
</p>

Las instrucciones tienen la siguiente sintaxis:
```cpp
_mm_<intrin_op>_<suffix>   // En SSE
_mm256_<intrin_op>_<suffix>   // En AVX
_mm512_<intrin_op>_<suffix>   // En AVX-512
```

Las operaciones pueden ser: ```load```, ```add```, ```mul```, ```set```, etc.

Ejemplos:
```cpp
// a[] must be 16-byte aligned
float a[4] = {1.0, 2.0, 3.0, 4.0};
__m128 t = _mm_load_ps(a);    // ps: packed (vector), single precision (float)

// a[] must be 32-byte aligned
double a[4] = {1.0, 2.0, 3.0, 4.0};
__m256d t = _mm256_load_pd(a);    // pd: packed (vector), double precision (double)

// se puede cargar un escalar con ss: el vector queda {1.0, 0, 0, 0}
```

Existen instrinsics nativos: directamente una instrucción en ensamblador:
```cpp
_mm_load_ps()       // movaps
_mm_add_ps()        // addps
_mm_mul_pd()        // mulpd
_mm256_load_pd()    // vmovapd
_mm256_add_pd()     // vaddpd
_mm256_mul_pd()     // vmulpd
```

Existien intrinsics multi instrucciones: varias instrucciones en ensamblador:
```cpp
_mm_set_ps()
_mm_set1_ps()
_mm256_set_pd()
_mm256_set1_pd()
```

Macros y Helpers: Funciones auxiliares para operaciones más complejas (reordenar elementos dentro de registros vectoriales, trasponer matrices pequeñas, construir máscaras de permutación...)
```cpp
_MM_TRANSPOSE4_PS()
_MM_SHUFFLE()
```

Para los datos, el alineamiento importa, la dirección de memoria de un dato debe ser múltiplo de cierto tamaño.
```cpp
float A[N] __attribute__((aligned(16)));   // Para SSE
float A[N] __attribute__((aligned(32)));   // Para AVX
float A[N] __attribute__((aligned(64)));   // Para AVX-512
```

Para reservar un array de float, lo habitual es:
```cpp
A = (float *) malloc(N * sizeof(float));
```
Para que esté alineada, usaremos
```cpp
posix_memalign((void **)&A, 16, N * sizeof(float));   // Para SSE
posix_memalign((void **)&A, 32, N * sizeof(double));  // Para AVX
posix_memalign((void **)&A, 64, N * sizeof(double));  // Para AVX-512
```

Para cargar datos, pueden estar alineados o no:
- En SSE:
Si ```p``` es un puntero al primer dato de 4 valores (float) consecutivos y la dirección está alineado a 16 bytes, se carga con:
```cpp
__m128 a = _mm_load_ps(p);
```
Si ```p``` no está alineada a 16 bytes: esto puede ser más costoso porque la CPU tendrá que hacer más trabajo.
```cpp
__m128 a = _mm_loadu_ps(p);

```
- En AVX:
Si ```p``` es un puntero al primer dato de 4 valores (double) consecutivos y la dirección está alineado a 32 bytes, se carga con:
```cpp
__m256d a = _mm256_load_pd(p);
```
Si ```p``` no está alineada a 32 bytes: esto puede ser más costoso porque la CPU tendrá que hacer más trabajo.
```cpp
__m256d a = _mm256_loadu_pd(p);
```

Cargar un escalar con ```ss``` no requiere ningún alineamiento.

Se puede crear la variable SIMD sin utilizar otras variables escalares, sino constantes:

<p align="center">
   <img width="901" height="479" alt="image" src="https://github.com/user-attachments/assets/b19c5c4e-6d0e-42e8-8fa4-0f471e0ca8a0" />
</p>

Se pueden realizar operaciones aritméticas con variables SIMD con:
```cpp
__m128 c = _mm_add_ps(a,b)
__m256d c = _mm256_add_pd(a,b)

__m128 c = _mm_sub_ps(a,b)
__m256d c = _mm256_sub_pd(a,b)

__m128 c = _mm_mul_ps(a,b)
__m256d c = _mm256_mul_pd(a,b)
```

Ejemplos:
Quiero simplificar esto:
```cpp
void addindex(float *x, int n)
{
 int i;
 for (i=0; i<n; i+=4)
 {
   x[i] = x[i] + i;
   x[i+1] = x[i+1] + i+1;
   x[i+2] = x[i+2] + i+2;
   x[i+3] = x[i+3] + i+3;
 }
}
````
En SSE:
```cpp
#include <smmintrin.h>
// n multiple of 4
// x is 16-byte aligned
void addindex_v(float *x, int n)
{
 int i;
 __m128 index, xv;
 for (i=0; i<n; i+=4)
 {
   xv = _mm_load_ps(&x[i]);
   index = _mm_set_ps(i+3,i+2,i+1,i);
   xv = _mm_add_ps(xv,index);
   _mm_store_ps(&x[i],xv);
 }
}
```
En AVX:
```cpp
#include <immintrin.h>
// n multiple of 4
// x is 32-byte aligned
void addindex_v(double *x, int n)
{
 int i;
 __m256d index, xv;
 for (i=0; i<n; i+=4)
 {
   xv = _mm256_load_pd(&x[i]);
   index = _mm256_set_pd(i+3,i+2,i+1,i);
   xv = _mm256_add_pd(xv,index);
   _mm256_store_pd(&x[i],xv);
 }
}
```
### 2.4.3. OpenMP
La forma más facil de usar SIMD (no intrinsecos ni dejar que el compilador lo haga automáticamente) es con OpenMP.

```cpp
#pragma omp simd [clause [, clause] ...]
for (int i = 0; i < n; i++)
    c[i] = a[i] + b[i];
```

```#pragma omp simd``` no crea threads, vectoriza ese bucle dentro de un hilo (no se usan varios cores). Con ese comando el programador le dice al compilador que aunque el compilador no pueda demostrarlo, el bucle es seguro para vectorizar. La directiva OpenMP SIMD se habilita usando la optimización ```-O2``` o ```-O3``` y la opción ```-foenmp```:
```bash
gcc -O2 -fopenmp programa.c -o programa
```

Hay veces en el que un bucle se puede vectorizar pero no paralelizar. En este bucle pasa eso ya que el valor de ```a[i]``` depende de ```a[i+17]```.
```cpp
for (int i = 0; i < n - 17; i++)
    a[i] = c * a[i + 17] + d * b[i];
```

La cláusula ```safelen(N)``` sirve para indicar cuántas iteraciones pueden ejecutarse concurrentemente sin romper una dependencia. Se le dice al compilador algo como "Puedes vectorizar, pero no uses una longitud vectorial mayor que la distancia segura".
```cpp
#pragma omp simd safelen(4)
for (int i = 4; i < n; i++)
    a[i] = a[i] + a[i - 4];
```

La cláusula ```reducion(<op>:<variable>)``` sirve para vectorizar una operación y finalmente unir todos los elementos del vector resultante en una sola variable realizando una operación a todos esos elementos (reducir).
```cpp
float sum = 0;

#pragma omp simd reduction(+:sum)
for (int i = 0; i < n; i++)
    sum += a[i] + b[i];
```

Esto hace lo siguiente:
```
sum_vec[0] += a[0] + b[0]
sum_vec[1] += a[1] + b[1]
sum_vec[2] += a[2] + b[2]
sum_vec[3] += a[3] + b[3]
...
sum = sum_vec[0] + sum_vec[1] + sum_vec[2] + sum_vec[3]
```

La cláusula ```#pragma omp declare simd``` sirve para vectorizar funciones. Esto hace que si tenemos una función ```distsq(a,b)```, no hagamos esto:
```
distsq(a[0], b[0])
distsq(a[1], b[1])
distsq(a[2], b[2])
distsq(a[3], b[3])
```
sino que hagamos esto:
```
distsq([a0,a1,a2,a3], [b0,b1,b2,b3])
```

Ejemplo:
```cpp
#pragma omp declare simd
float min(float a, float b)
{
    return a < b ? a : b;
}

#pragma omp declare simd
float distsq(float x, float y)
{
    return (x - y) * (x - y);
}

void example() 
{
    #pragma omp for simd  // Esto indica que en una parte paralela, se pueden repartir las iteraciones entre hilos y además vectorizar.
    for (int i = 0; i < n; i++)
        d[i] = min(distsq(a[i], b[i]), c[i]);
}
```

En cuanto al paralelismo + SIMD
<p align="center">
   <img width="662" height="266" alt="image" src="https://github.com/user-attachments/assets/8efc4e29-bbc5-4b8d-8758-45da60a2c0f6" />
</p>

Se pueden combinar más cláusulas como:
```cpp
float sum = 0;

#pragma omp parallel for simd reduction(+:sum)
for (int i = 0; i < n; i++)
    sum += a[i] + b[i];
```

Al combinar paralelismo con SIMD aparecen los términos "Remainder Loop" y "Peel Loop", los cuales aparecen ya que la vectorización necesita trabajar con bloques del tamaño del vector. Si al parelelizar las iteraciones elegidas para cada thread no son múltiplos de este tamaño, los threads cogen iteraciones de otros threads para ocupar conseguir que el número de iteraciones sea múltiplo de este tamaño.

<p align="center">
   <img width="899" height="267" alt="image" src="https://github.com/user-attachments/assets/853b5b73-83b6-4ec7-91aa-614e0fa16903" />
</p>

Esto se puede mejorar (para que no existan "Remainder Loop" y "Peel Loop") utilizando la cláusula ```schedule(static,<valor>)``` para que cada hilo obtenga un chunk de ```<valor>``` iteraciones.
```cpp
float sum = 0;

#pragma omp parallel for simd reduction(+:sum) schedule(static,8)
for (int i = 0; i < n; i++)
    sum += a[i] + b[i];
```

OpenMP explota el paralelismo multihilo de memoria compartida (inter-core): reparte el trabajo entra varios cores.

SIMD explota el paralelismo vectorial (intra-core): dentro de cada núcleo, usa registros vectoriales para operar sobre varios datos a la vez.

Para compilar se pueden mezclar:
- Solo OpenMP:
```bash
gcc -fopenmp prog.c -o prog-p
```
- Solo SSE4:
```bash
gcc -msse4 prog.c -o prog-sse
```
- Solo AVX2:
```bash
gcc -mavx2 prog.c -o prog-avx
```
- Mezclas:
```bash
gcc -fopenmp -msse4 prog.c -o prog-psse
gcc -fopenmp -mavx2 prog.c -o prog-pavx
gcc -O2 -fopenmp -mavx2 prog.c -o prog-pavx
```


## 2.5. Introducción a las GPUs
### 2.5.1. Arquitectura
Una GPU es un chip multinúcleo, pero organizado de forma diferente a una CPU.

En una CPU solemos tener pocos núcles potentes (cada uno capaz de ejecutar instrucciones complejas con mucha lógica de control, cachés grandes y optimización para ejecutar pocos hilos muy rápidos).

En una GPU tiene muchísimos núcleos más simples (pensados para ejecutar miles de hilos en paralelo). 

La GPU está organizada en 2 niveles:
- Streaming Multiprocessors (SMs): Grandes bloques de cómputo dentro de la GPU (La GPU tiene varios SMs).
- Cores dentro de cada SM: Cada SM contiene muchos cores. Cada uno es capaz de ejecutar un hilo.

<p align="center">
   <img width="805" height="356" alt="image" src="https://github.com/user-attachments/assets/cb2467de-91b8-47e0-b0d6-e4b22f4a0d56" />
</p>

- Scheduler: Unidad que decide que grupo de hilos se ejecuta en cada momento.

La frase "Able to execute one thread" apunta a un core. Significa que, cada core puede ejecutar un hilo. Pero en GPUs modernas no conviene pensar en hilos aislados, sino en grupos de hilos ejecutándose coordinadamente, especialmente en "warps".

Cada SM tiene recursos internos, pero todos pueden acceder a la "device memory".

<p align="center">
   <img width="715" height="525" alt="image" src="https://github.com/user-attachments/assets/f4cb9d25-8067-4ed0-9dbf-c82337d9fcee" />
</p>

- Cores: Unidades básicas de Cómputo. Cada core realiza operaciones aritméticas o lógicas. En una GPU hay muchos cores porque el objetivo es explotar el paralelismo de datos (aplicar operaciones similares sobre muchos elementos de datos). La GPU no intenta que un único hilo sea extremadamente rápido, intenta ejecutar muchos hilos a la vez.

- Registros: Memorias muy rápidas, normalmente privadas para cada hilo, que sirven para guardar variables locales, índices, resultados intermedios, etc...

- Shared Memory: Memoria compartida por hilos que se ejecutan dentro del mismo SM. Es mucho más rápida que la memoria global, pero también más pequeña. Se uusa cuando varios hilos de un mismo bloque necesitan colaborar o reutilizar datos.

- Texture / L1 Cache: Esta caché está más cerca de los cores que la memoria global. Sirve para acelerar ciertos accesos a memoria. La "L1 cache" es una caché de primer nivel. La "texture cache" históricamente estaba optimizada para patrones de acceso típicos de gráficos, aunque también puede aprovecharse en cómputo general.

- Instruction Unit: es la unidad que emite instrucciones para los hilos. Se relaciona con el concepto de warp, propio de NVIDIA. En NVIDIA, los hilos no se planifican de uno en uno, se agrupan en warps (normalmente de 32 hilos). Los hilos de un warp ejecutan la misma instrucción al mismo tiempo, siguiendo el modelo SIMT (Single Instruction, Multiple Threads).

<p align="center">
   <img width="904" height="455" alt="image" src="https://github.com/user-attachments/assets/1fe1b6e1-c17f-4759-9844-7fa8af936798" />
</p>

En la realidad, la GPU actúa como acelerador y la CPU controla la ejecución y lanza trabajo hacia la GPU.

- Interconnect Network: conecta los SMs con el resto del sistema de memoria. Sirve como red interna para mover datos entre SMs, cachés y memoria global. Es importante porque la GPU necesita alimentar muchos cores con datos constantemente.

- L2 Caché: Compartida a nivel de GPU, no solo dentro de un SM. Está entre los SMs y la memoria global. Su función es reducir accesos costosos a memoria global cuando los datos se reutilizan.

- Memoria Global: Memoria principal de la GPU. Es grande, pero más lenta que registros, shared memory o cachés.

- Constant Memory / Texture Memory: Memoria optimizada para datos constantes que muchos hilos leen y memoria/caché pensada originalmente para gráficos, útil para ciertos patrones de acceso.

- Warp Scheduler: Decide qué warp se ejecuta en cada ciclo. Como un warp tiene varios hilos, el scheduler no elige un hilo individual, sino un grupo de hilos. En NVIDIA, ese grupo suele ser de 32 hilos. Si un warp está esperando datos de memoria, el scheduler puede cambiar rápidamente a otro warp listo para ejecutar. Esto permite ocultar latencias (mientras unos hilos esperan memoria, otros hilos usan las unidades de cómputo).

- L1 Caché, Fetch y Decode: Fetch: buscar la instrucción. Decode: decodificarla. Execution: ejecutarla en las unidades SIMT.

- SIMT Execution Units: EJecutan la misma instruccion sobre múltiples hilos. Es parecido a SIMD, pero con abstracción de hilos. El programador escribe código como si cada hilo fuese independiente, pero internamente la GPU agrupa hilos en warps.

- Instruction Buffer, Scoreboard y Dependency Check/Reorder. Instruction Buffer: almacena instrucciones pendientes. Scoreboard: controla qué instrucciones pueden ejecutarse y cuáles esperan dependencias. Dependency Check/Reorder: detecta dependencias y permite reordenar trabajo para mejorar el uso del hardware.

### 2.5.2. Modelo de Ejecución
La GPU está pensada para ejecutar la misma operación, o una operación muy parecida, sobre muchos datos distintos al mismo tiempo.

<p align="center">
   <img width="699" height="302" alt="image" src="https://github.com/user-attachments/assets/6d2625f1-97ba-4735-8bcb-762f8760d75f" />
</p>

- Kernel: Función que se ejecuta en la GPU. Desde la CPU se lanza un kernel, y ese kernel se ejecuta muchas veces en paralelo mediante muchos hilos.

- Thread Blocks: El kernel no se ejecuta como un único bloque enorme de hilos. Se divide en múltiples bloques de hilos, o thread blocks. Cada bloque contiene varios hilos. La GPU reparte esos bloques entre sus SMs. No siempre un solo bloque se ejecuta en un SM. Un SM puede tener varios bloques residentes, dependiendo de los recursos usados: registros, memoria compartida, número de hilos, etc. Pero un bloque concreto no se reparte entre varios SMs.

- Warps: Dentro de cada thread block aparecen varios "warps". Un warp es un grupo de hilos que se ejecutan de forma sincronizada. Todos los hilos de un warp ejecutan la misma instrucción al mismo tiempo, aunque cada hilo la aplica sobre datos distintos. Esto es el modelo SIMT, (Single Instruction, Multiple Threads).

- Threads: Cada hilo es una unidad lógica de ejecución. Normalmente cada hilo trabaja sobre un elemento de datos, o sobre una pequeña parte del problema.

En cuanto a la comunicación entre hilos, los hilos dentro del mismo bloque pueden comunicarse usando shared memory. Los bloques se ejecutan de forma independiente. No deben depender de que otro bloque se ejecute antes, porque la GPU puede programarlos en cualquier orden. Si dos bloques necesitan compartir información, la forma general es mediante global memory, pero esa comunicación es más costosa y no se sincroniza tan fácilmente dentro de un único kernel. Por eso, al diseñar un kernel, conviene que cada bloque pueda trabajar de manera bastante independiente.

### 2.5.3. Arquitectura CPU-GPU
La GPU actúa como un acelerador hardware supervisado por la CPU. Esto significa que la CPU sigue siendo la encargada principal de dirigir el programa. 

- La CPU: Ejecuta el programa principal, reserva memoria, inicializa datos, copia datos a la GPU, lanza kernels, recupera resultados, continúa la ejecución. La CPU usa memoria principal del sistema, normalmente DDR4.

- La GPU se usa para las partes masivamente paralelas. La GPU usa su propia memoria, GDDR5, que tiene mucho mayor ancho de banda.

<p align="center">
   <img width="689" height="410" alt="image" src="https://github.com/user-attachments/assets/510a0d8c-3102-4c02-ad96-e1287f26fd52" />
</p>

Ambas se comunican por un bus PCIe (16GB/s). El problema es que el ancho de banda PCIe es mucho menor que el ancho de banda interno de la memoria de la GPU. Esto hace que copiar datos entre CPU y GPU sea caro. Por eso no conviene estar copiando datos constantemente. Lo ideal es copiar los datos a la GPU, hacer mucho trabajo allí, y copiar de vuelta solo el resultado necesario.

1. Antes de que la GPU pueda procesar datos, esos datos deben estar en la memoria de la GPU (CPU memory -> PCI bus -> GPU global memory). 

2. Una vez que los datos están en memoria global de la GPU, se lanza el kernel. La CPU envía la orden a la GPU a través del bus PCIe. El kernel llega a la parte superior de la GPU y se ejecuta sobre los recursos internos. Dentro de la GPU, el trabajo se reparte por los SMs.

3. Después de ejecutar el kernel, los resultados están en la memoria global de la GPU. Si la CPU necesita usarlos, hay que copiarlos de vuelta.

Debido a la menor velocidad del PCIe, la GPU es rentable cuando haces mucho cálculo por cada dato transferido.

### 2.5.4. Programación OpenACC

Existen dos formas para usar la GPU como acelerador, pero tienen filosofías distintas.

- OpenACC (Open ACCelerators): Es un estándar de programación para sistemas heterogéneos, es decir, sistemas donde hay más de un tipo de procesador (CPU + GPU). La CPU ejecuta el programa principal y la GPU acelera las partes paralelizables. OpenACC usa un modelo basado en anotaciones o directivas, parecido a OpenMP. Es decir, el programador no escribe directamente kernels CUDA, sino que añade comentarios especiales al código. La ventaja principal de OpenACC es que permite portar código CPU a GPU de forma más progresiva. No obliga a reescribir todo el programa desde cero.

- CUDA (Compute Unified Device Architecture): Es el modelo de programación propio de NVIDIA para sus GPUs. CUDA apareció en 2007 con la arquitectura Tesla de NVIDIA. Es más bajo nivel que OpenACC y se parece mucho más directamente al hardware de NVIDIA. En CUDA, el programador escribe explícitamente funciones que se ejecutan en la GPU, llamadas kernels. CUDA da más control sobre el hardware, pero también exige más trabajo al programador. OpenACC es más declarativo (dices qué quieres paralelizar y el compilador genera parte del trabajo GPU).

OpenACC define 3 niveles de jerarquía:
- Gang: Colección de workers que comparten recursos (en la GPU se corresponde con un "Thread Block"). Los gangs son independientes entre sí. Esto es igual que los thread blocks en CUDA: no podemos asumir que un bloque se ejecuta antes que otro.

- Worker: Subconjunto dentro de un gang (en la GPU se corresponde con un "Warp".

- Vector: Representa los hilos individuales que trabajan en estilo SIMD/SIMT.

### 2.5.5. Directivas OpenACC

La forma general es:
```cpp
#pragma acc directive [clause[,] clause] ...
```

Ejemplos de directivas: kernels, parallel, loop, data...
Ejemplos de cláusulas: copyin, copyout, gang, vector, reduction, private...


La directiva "kernels" (```#pragma acc kernels```) le pide al compilador que genere código GPU. Pero aquí el compilador tiene mucha responsabilidad (el compilador analiza el código, detecta qué bucles son paralelizables, genera uno o más kernels, decide transferencias de datos). El compilador solo paraleliza si puede demostrar que no hay dependencias peligrosas.

```cpp
#pragma acc kernels
{
    // El compilador analiza el bucle, (si es seguro -> Kernel 1)
    for (int i = 0; i < N; i++) { ... }

    // El compilador analiza el bucle, (si es seguro -> Kernel 2)
    for (int j = 0; j < M; j++) { ... }
}
```

La directiva "parallel" (```#pragma acc parallel```) le pide al compilador que genere código GPU, pero con una diferencia importante, el compilador no extrae automáticamente el paralelismo. Eso significa que si dentro de una región "parallel" pones bucles normales sin indicar "loop", esos bucles pueden ejecutarse de forma redundante por todos los gangs. El compilador genera un kernel, pero si no se indica cómo repartir el trabajo, cada gang puede ejecutar el mismo bucle completo. Eso suele ser incorrecto o ineficiente. Normalmente se utiliza ```#pragma acc parallel loop``` para evitar esto.

```cpp
#pragma acc parallel // Only one kernel
{
    // El bucle es ejecutado redundantemente
    for (int i = 0; i < N; i++) { ... }

    // El bucle es ejecutado redundantemente
    for (int j = 0; j < M; j++) { ... }
}
```

En cuanto a "kernels", todo el esfuerzo de paralelización lo hace el compilador. Pero eso tiene un problema: el compilador es conservador. Si no puede garantizar que un bucle es seguro para paralelizar, no lo paraleliza.

En este ejemplo:
```cpp
int N = 1024;
float x[N], y[N];

for (int i = 0; i < N; i++)
    x[i] = 2.0;

#pragma acc kernels
for (int i = 0; i < N; i++)
    x[i] = x[i+1];
```
como el bucle hace ```x[i] = x[i+1];```, el compilador puede sospechar que las iteraciones interfieren entre sí porque todas acceden al mismo array desplazado. Si se ejecutan en paralelo, la iteración ```i = 0``` podría leer ```x[1]``` antes o después de que la iteración ```i = 1``` lo modifique. Eso puede cambiar el resultado (loop-carried dependency), por lo que no es seguro paralelizar sin más.

En este ejemplo:
```cpp
int N = 1024;
float a = 3.0;
float* x = (float*) malloc(N * sizeof(float));
float* y = (float*) malloc(N * sizeof(float));

for (int i = 0; i < N; i++) {
    x[i] = 2.0;
    y[i] = 1.0;
}

#pragma acc kernels
for (int i = 0; i < N; i++)
    y[i] = a * x[i] + y[i];
```

z primera vista parece paralelizable, ya que cada iteración calcula un y[i] distinto. El problema es el aliasing: En C, dos punteros distintos pueden apuntar a la misma zona de memoria. El compilador no siempre puede demostrar que x e y no se solapan. Podría ocurrir algo como ```x = y``` o que ```x``` apunte a una zona dentro de ```y```. Si ```x``` e ```y``` se solapan, entonces una iteración podría escribir en ```y[i]``` y afectar a una lectura de ```x[i]``` de otra iteración. Como el compilador no puede garantizar que no ocurre, puede decidir no paralelizar. Esto se puede evitar poniendo ```restrict``` de la siguiente forma:

```cpp
float* restrict y = (float*) malloc(N * sizeof(float));
```

Esto le dice al compilador que ese puntero es la única forma de acceder a esa región de memora (que ```x``` e ```y``` no apuntan a la misma dirección de memoria).

Debido a que con "kernels", el compilador puede no paralelizar, el programador debe escribir código que ayude al compilador a: evitar dependencias entre iteraciones, evitar aliasing ambiguo, usar restrict cuando proceda, usar directivas más explícitas si hace falta...


La directiva "loops" se puede ejecutar de 3 formas:
- ```#pragma acc kernels loop```: El compilador analiza el bucle y extrae paralelismo si lo considera seguro.
- ```#pragma acc parallel loop```: Aquí el programador afirma que el bucle debe ejecutarse en paralelo.
- ```#pragma acc kernels loop independent```: La cláusula "independent" le dice al compilador que las iteraciones de este bucle son independientes para ayudar al compilador cuando este no puede demostrar la independencia por sí solo.

Diferencias entre regiones "kernel" y "parallel" al usar "loop":
```cpp
#pragma acc kernels
{
    for (int i = 0; i < N; i++)
        a[i] = b[i] * c[i];

    for (int i = 0; i < N; i++)
        d[i] = a[i] + b[i];
}
```
En este caso, como el segundo bucle utiliza ```a``` (cosa que se ha calculado en el bucle anterior), hay una barrera implícita entre ambos bucles y cada bucle es un kernel.

```cpp
{
#pragma acc parallel loop
    for (int i = 0; i < N; i++)
        a[i] = b[i] * c[i];

#pragma acc parallel loop
    for (int i = 0; i < N; i++)
        d[i] = a[i] + b[i];
}
```

Aquí ocurre lo mismo. Como son dos lanzamientos separados, el segundo se ejecuta después del primero. Por eso también hay una separación natural entre ambos (barrera implícita).

```cpp
#pragma acc parallel
{
#pragma acc loop
    for (int i = 0; i < N; i++)
        a[i] = b[i] * c[i];

#pragma acc loop
    for (int i = 0; i < N; i++)
        d[i] = a[i] + b[i];
}
```

En este caso solo hay un kernel (solo una región parallel). Dentro de ese kernel hay dos bucles, y las iteraciones se distribuyen entre gangs. No hay una barrera implícita entre los gangs (entre los dos bucles no hay necesariamente una sincronización global entre todos los gangs). Eso puede ser peligroso en este ejemplo, porque el segundo bucle usa a[i], que se produce en el primero.


Para controlar cuántos bloques de hilos y cuántos hilos por bloque se generan usando OpenACC se utilizan las cláusulas ```gang(<numero_gangs>)``` y ```vector(<threads_por_gang>)```. En las directivas "kernel" y "parallel" las cláusulas son diferentes:

```cpp
int N = 1024;
float a = 3.0;
float x[N], y[N];
for (int i=0; i<N; i++)
{
   x[i] = 2.0;
   y[i] = 1.0;
}
#pragma acc kernels loop gang(1024) vector(128)
for (int i=0; i<N; i++)
   y[i] = a*x[i] + y[i];
```

```cpp
int N = 1024;
float a = 3.0;
float x[N], y[N];
for (int i=0; i<N; i++)
{
   x[i] = 2.0;
   y[i] = 1.0;
}
#pragma acc parallel loop num_gangs(1024) vector_length(128)
for (int i=0; i<N; i++)
   y[i] = a*x[i] + y[i];
```

En este ejemplo se utilizan: 1024 gangs × 128 threads = 131072 threads. Eso son muchos más hilos que iteraciones del bucle. En la práctica, el compilador y el runtime pueden ajustar la distribución o muchos hilos no harán trabajo útil.

Con bucles anidados se pueden separar el bucle externo por "gangs" y el interno por "vectores".
```cpp
#pragma acc parallel loop gang
for (int i = 0; i < N; i++)
    #pragma acc parallel loop vector
    for (int j = 0; j < M; j++)
        y[j] = a*x[i] + y[j];
```

Utilizando esto podemos pasar de un programa no optimizado:
```cpp
#pragma acc parallel loop
for (int i = 0; i < N; i++) {
    for (int j = 0; j < N; j++) {
        float sum = 0;
        for (int k = 0; k < N; k++) {
            sum += A[i][k] * B[k][j];
        }
        C[i][j] = sum;
    }
}
```

a uno optimizado:
```cpp
#pragma acc parallel num_gangs(N) vector_length(128)
{
    #pragma acc loop gang
    for (int i = 0; i < N; i++) {

        #pragma acc loop vector
        for (int j = 0; j < N; j++) {

            float sum = 0;

            #pragma acc loop seq
            for (int k = 0; k < N; k++) {
                sum += A[i][k] * B[k][j];
            }

            C[i][j] = sum;
        }
    }
}
```

La cláusula ```seq``` le dice al compilador que no paralelice ese bucle, que lo ejecute de manera secuencial.



### 2.5.6. Mover datos entre Host y GPU.
Para que la GPU pueda operar sobre datos, esos datos deben estar en la memoria de la GPU. La sintaxis general es: ```#pragma acc data [clause[,] clause] ...```. Esta directiva crea una región de datos. Sirve para indicar qué datos deben copiarse, reservarse o mantenerse en la GPU durante una parte del programa.

Las cláusulas son:
- "copy(list)": Al entrar en la región reserva memoria en GPU y copia datos CPU → GPU. Al salir de la región copia datos GPU → CPU. Se usa cuando una variable es de entrada y salida.

- "copyin(list)": Al entrar en la región reserva memoria en GPU y copia datos CPU → GPU. Al salir de la región, no copia de vuelta. Se usa cuando datos de entrada.

- "copyout(list)": Al entrar en la región reserva memoria en GPU. Al salir de la región, Al salir de la región copia datos GPU → CPU. Se usa cuando datos que se generan en la GPU.

- "create(list)": Reserva memoria en GPU pero no copia datos ni al entrar ni al salir. Se usa para datos temporales que solo existen o solo importan dentro de la GPU.

- "present(list)": Indica que estos datos ya están presentes en la GPU. No copia ni reserva de nuevo. Sirve cuando ya hay una región de datos externa o cuando sabemos que los datos ya fueron transferidos.

Ejemplo:
```cpp
#pragma acc kernels loop copyin(b[0:N], c[0:N]) copyout(a[0:N])
for (int i = 0; i < N; i++)
    a[i] = b[i] * c[i];
```

En el siguiente ejemplo se generan "N" thread blocks (un bloque por iteracion del bucle) y cada warp contiene 32 iteraciones del segundo bucle.
```cpp
int N = 1024, M = 1024;
float A[N][M], B[N][M], C[N][M];

#pragma acc parallel loop gang copyin(C[0:N][0:M], B[0:N][0:M]) copyout(A[0:N][0:M])
for (int i = 0; i < N; i++) 
{
    #pragma acc loop worker
    for (int j = 0; j < M; j += 32) 
    {
        #pragma acc loop worker
        for (int k = 0; k < 32; k++) 
        {
            int col = j + k;
            if (col < M)
                A[i][col] = B[i][col] + C[i][col];
        }
    }
}
```

Si esta región se utiliza varias veces, se hacen varias copias CPU-GPU por PCIe. Esto es muy costoso. Se puede evitar y realizar el traspaso solo una vez utilizando:
```cpp
#pragma acc data copyin(A[0:N][0:M], B[0:N][0:M]) copyout(C[0:N][0:M])
{
    #pragma acc parallel loop gang
    for (int i = 0; i < N; i++) {
        ...
    }
}

Otras cláusulas de "loop" pueden ser:

- ```reduction(op:var)```: Se usa cuando muchas iteraciones contribuyen a una misma variable.
- ```private(list)```: Indica que ciertas variables deben ser privadas para cada hilo.
- ```collapse(num)```: Fusiona varios bucles anidados en un único espacio de iteraciones.