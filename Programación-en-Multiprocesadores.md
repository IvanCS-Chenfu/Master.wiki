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

- Recursos Paralelos: Los que permiten aumentar el rendimiento cuando añades más trabajo concurrente.
- Recursos Compartidos: Son los que varios núcleos, sockets o aceleradores usan a la vez, y por eso pueden saturarse.

<p align="center">
   <img width="943" height="475" alt="image" src="https://github.com/user-attachments/assets/392a8886-daba-4616-88b0-ffb04c037d04" />
</p>

Ejemplo:

<p align="center">
   <img width="969" height="288" alt="image" src="https://github.com/user-attachments/assets/a2cc76d7-559d-4823-9f8f-6a475bd6bbbc" />
</p>

En la imagen se observan dos "Sockets" o dominios de cómputo prinicpales, cada uno con varios núcleos dentro.

- 4. Socket / Dominio ccNUMA: Procesador instalado en la placa. Cada socket suele tener varios nuvleos, cachés privadas y compartidas, interfaz hacia memoria, enlaces con otro sockets, y accesos a dispositivos externos. "ccNUMA" significa "cache-coherent" (aunque haya varias cachés y varias memorias cercanas a distintos sockets, el hardware mantiene coherencia entre copias de datos) y "Non-Uniform Memory Access" (el tiempo de acceso a memoria no es uniforme). Esto quiere decir que un hilo que se ejecuta en un socket accede más rápido a la memoria "cercana" a ese socket que a la memoria "remota" conectada a otro socket.

- 1. Unidades de Ejecución / SIMD Units: Dentro de cada núcleo 