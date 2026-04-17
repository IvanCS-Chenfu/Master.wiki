# Índice
- [1. Paralelismo con Threads](#1-Paralelismo-con-Threads)
   - [1.1. Exclusión Mutua](#11-Exclusión-Mutua)
   - [1.2. Barriers](#12-Barriers)
   - [1.3. Privatización y Reducción en Árbol](#13-Privatización-y-Reducción-en-Árbol)
   - [1.4. Técnica de Padding](#14-Técnica-de-Padding)


- [2. OpenMP](#2-OpenMP)
   - [2.1. Análisis de Rendimiento](#21-Análisis-de-Rendimiento)

# 1. Paralelismo con Threads
## 1.1. Exclusión Mutua
## 1.2. Barriers
## 1.3. Privatización y Reducción en Árbol
## 1.4. Técnica de Padding

# 2. OpenMP
## 2.1. Análisis de Rendimiento
### 2.1.1. Hardware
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