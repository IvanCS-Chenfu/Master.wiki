# Índice

- [0. Tutoriales](#0-Tutoriales)
   - [0.1. Matlab Onramp](#01-Matlab-Onramp)
   - [0.2. Simulink Onramp](#02-Simulink-Onramp)

- [1. Introducción al Modelado](#1-Introducción-al-Modelado)

# 0. Tutoriales
Hablaremos de cosas importantes aprendidas en el tutorial.

## 0.1. Matlab Onramp
- En Comand Windows

    - ```save <NOMBRE_FILE>.mat```: Guarda los datos del Workspace en un archivo con nombre ```<NOMBRE_FILE>```.
    - ```load <NOMBRE_FILE>.mat```: Carga los datos del archivo con nombre ```<NOMBRE_FILE>``` en el Workspace.
    - ```load <NOMBRE_FILE>.mat <NOMBRE_VARIABLE>```: Carga solo la variable ```<NOMBRE_VARIABLE>``` del archivo ```<NOMBRE_FILE>```.

- En Script
    - ```x = [1 2 3]```, ```x = 1:3``` y ```x = linspace(1,3,3)```: Tres formas de hacer el mismmo vector.
    - ```v1([0 0 1 1 0])```: Siendo ```v1``` un vector de 5 elementos, se obtienen solo los valores con de los elementos con un ```1``` lógico.


## 0.2. Simulink Onramp


# 1. Introducción al Modelado
## 1.1. Definiciones

## 1.2. Topología del Modelado
### 1.2.1. Clasificación
- Modelos de Sistemas Cualitativos:
    - Mayor abstracción.
    - Únicamente descripción cualitativa (sin matemáticas).
    - Define la estructura, las interfaces y las funciones del sistema.
    - Formato simple para entederse por todos.
    - El método para modelar debe ser lo menos formal que permita obtener lo necesario.
- Modelos de Sistemas Cuantitativos:
    - Menor abstracción.
    - Descripción cuantitativa (con matemáticas).
    - Define el comportamiento cuantificable (ecuaciones diferenciables, ecuaciones matriciales...)
    - Requiere conocimientos sólidos de ingeniería.
- Modelado de Paradigma
    - Im
## 1.3. Sistemas Eléctricos
## 1.4. Sistemas Mecánicos
## 1.5. Sistemas Electromecánicos