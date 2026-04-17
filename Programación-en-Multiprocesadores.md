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

<img width="1030" height="762" alt="image" src="https://github.com/user-attachments/assets/1d716893-ca4e-4f76-9fdd-b3ae1a0dcced" />
