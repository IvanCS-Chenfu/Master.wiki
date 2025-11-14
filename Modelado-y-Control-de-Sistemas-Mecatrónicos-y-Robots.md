# Índice
- [1. Pose](#1-Pose)

- [2. Direct Kinematics](#2-Direct-Kinematics)

- [3. Inverse Kinematics](#3-Inverse-Kinematics)

- [4. Differential Kinematics](#4-Differential-Kinematics)
   - [4.1. Introducción](#41-Introducción)
   - [4.2. Jacobiano por Diferenciación Directa](#42-Jacobiano-por-Diferenciación-Directa)
   - [4.3. Jacobiano por Métodos Geométricos](#43-Jacobiano-por-Métodos-Geométricos)
        - AQUÍ TENGO QUE EXPLICAR DE DONDE VIENEN LAS FÓRMULAS
   - [4.4. Jacobiano por Propagación de Velocidades](#44-Jacobiano-por-Propagación-de-Velocidades)
   - [4.5. Análisis del Jacobiano](#35-Análisis-del-Jacobiano)
        - [4.5.1. Singularidades](#451-Singularidades)
        - [4.5.2. Redundancia](#452-Redundancia)
        - [4.5.3. Estática](#453-Estática)
   - [4.6. Inversa del Jacobiano](#46-Inversa-del-Jacobiano)

- [5. Control Cinemático](#5-Control-Cinemático)
   - [5.1. Funciones del Control Cinemático](#51-Funciones-del-Control-Cinemático)
   - [5.2. Tipos de Trayectorias](#52-Tipos-de-Trayectorias)
   - [5.3. Generación de Trayectorias Cartesianas](#53-Generación-de-Trayectorias-Cartesianas)
   - [5.4. Selección de Puntos en Trayectorias Cartesianas](#54-Selección-de-Puntos-en-Trayectorias-Cartesianas)
   - [5.5. Inerpolación de Trayectorias](#55-Inerpolación-de-Trayectorias)


# 1. Pose

Todo está explicado [aquí](https://github.com/IvanCS-Chenfu/Manipulator-Robot/wiki/Transformaciones)

# 2. Direct Kinematics

Todo está explicado [aquí](https://github.com/IvanCS-Chenfu/Manipulator-Robot/wiki/Modelo-Cinem%C3%A1tico-Directo)

# 3. Inverse Kinematics

# 4. Differential Kinematics
## 4.1. Introducción
Teniendo las velocidades y las posiciones angulares de las articulaciones de nuestro manipulador (espacio articular) queremos pasarlas a las velocidades cartesianas (espacio cartesiano).

## 4.2. Jacobiano por Diferenciación Directa
Realizado ya el Modelo Cinemático Directo (DKM), tenemos una matriz de transformación $T_N^0$ (sinedo $N$ el número de la última articulación del manipulador).

Esta matriz tiene el siguiente aspecto:

$$
\Huge{
T_N^0 =
\begin{bmatrix} 
r_{11} & r_{12} & r_{13} & X(q_1,q_2,\ldots,q_N) \\ 
r_{21} & r_{22} & r_{23} & Y(q_1,q_2,\ldots,q_N) \\ 
r_{31} & r_{32} & r_{33} & Z(q_1,q_2,\ldots,q_N) \\ 
0 & 0 & 0 & 1 
\end{bmatrix}}
$$

Las funciones $X$, $Y$ y $Z$ son aquellas que dan la posición del Efector Final del manipulador y dependen de todas las articulaciones.
La matriz $R$ (compuesta de todos los $r_{ij}$), es una matriz que da los ángulos $\phi$, $\theta$ y $\psi$ del Efector Final y que depende también de todas las articulaciones.

Dicho esto, tenemos lo siguiente:

$$
\Huge{X(q_1,q_2,\ldots,q_N)}
$$
$$
\Huge{Y(q_1,q_2,\ldots,q_N)}
$$
$$
\Huge{Z(q_1,q_2,\ldots,q_N)}
$$
$$
\Huge{\phi(q_1,q_2,\ldots,q_N)}
$$
$$
\Huge{\theta(q_1,q_2,\ldots,q_N)}
$$
$$
\Huge{\psi(q_1,q_2,\ldots,q_N)}
$$

El jacobiano por definición tiene en cada uno de sus elementos la derivada parcial de todas las funciones respecto a todas las variables.

$$
\Huge{
J =
\begin{bmatrix} 
\frac{\partial y_1}{\partial x_1} & \frac{\partial y_1}{\partial x_2} & \ldots & \frac{\partial y_1}{\partial x_N} \\ 
\frac{\partial y_2}{\partial x_1} & \frac{\partial y_2}{\partial x_2} & \ldots & \frac{\partial y_2}{\partial x_N} \\ 
\vdots & \vdots & \ddots & \vdots \\ 
\frac{\partial y_M}{\partial x_1} & \frac{\partial y_M}{\partial x_2} & \ldots & \frac{\partial y_M}{\partial x_N}
\end{bmatrix}}
$$

Por lo que en nuestro caso, el jacobiano se calculará de la siguiente manera:

$$
\Huge{
J =
\begin{bmatrix} 
\frac{\partial X}{\partial q_1} & \frac{\partial X}{\partial q_2} & \ldots & \frac{\partial X}{\partial q_N} \\ 
\frac{\partial Y}{\partial q_1} & \frac{\partial Y}{\partial q_2} & \ldots & \frac{\partial Y}{\partial q_N} \\ 
\vdots & \vdots & \ddots & \vdots \\ 
\frac{\partial \psi}{\partial q_1} & \frac{\partial \psi}{\partial q_2} & \ldots & \frac{\partial \psi}{\partial q_N}
\end{bmatrix}}
$$

Finalmente tenemos la ecuación para conseguir nuestro propósito.

$$
\Huge{
v = J * \dot{q}
}
$$

## 4.3. Jacobiano por Métodos Geométricos
Realizado ya el Modelo Cinemático Directo (DKM), tenemos todas las matrices de transformación $T_1^0$, $T_2^0$, $\ldots$, $T_N^0$ (sinedo $N$ el número de la última articulación del manipulador).

Estas matrices tienen el siguiente aspecto:

$$
\Huge{
T_i^0 =
\begin{bmatrix} 
R_i^0 & P_i^0 \\ 
0 & 1 
\end{bmatrix}}
$$

Los elementos del Jacobiano siempre serán los mismos independientemente del método utilizado al calcular el DKM.

$$
\Huge{
j =
\begin{bmatrix} 
d_1^0 & d_2^0 & \ldots & d_N^0 \\ 
\Omega_1^0 & \Omega_2^0 & \ldots & \Omega_N^0 
\end{bmatrix}}
$$

El cálculo de $d_i^0$ y de $\Omega_i^0$ dependerá de si hemos utilizado DH1 o DH2.

Antes de empezar con los cálculos, siempre empezaremos con estas tres premisas:

$$
\Huge{
P_0^0 =
\begin{bmatrix} 
0 \\ 
0 \\ 
0
\end{bmatrix}}
$$

$$
\Huge{
z_0^0 =
\begin{bmatrix} 
0 \\ 
0 \\ 
1
\end{bmatrix}}
$$

$$
\Huge{
z_i^0 = R_i^0 * z_0^0
}
$$

### 4.3.1. Denavit-Hartenberg 1 (DH1)
Cálculos:
- Si la articulación $q_i$ es una articulación de revolución ($\theta_i$).

$$
\Huge{
d_i^0 = z_{i-1}^0 \times (P_N^0-P_{i-1}^0)
}
$$

$$
\Huge{
\Omega_i^0 = z_{i-1}^0
}
$$

- Si la articulación $q_i$ es una articulación pristmática ($d_i$).

$$
\Huge{
d_i^0 = z_{i-1}^0
}
$$

$$
\Huge{
\Omega_i^0 = 0
}
$$

### 4.3.2. Denavit-Hartenberg 2 (DH2)
Cálculos:
- Si la articulación $q_i$ es una articulación de revolución ($\theta_i$).

$$
\Huge{
d_i^0 = z_i^0 \times (P_N^0-P_i^0)
}
$$

$$
\Huge{
\Omega_i^0 = z_i^0
}
$$

- Si la articulación $q_i$ es una articulación pristmática ($d_i$).

$$
\Huge{
d_i^0 = z_i^0
}
$$

$$
\Huge{
\Omega_i^0 = 0
}
$$

# 4.4. Jacobiano por Propagación de Velocidades
### 4.4.1. Denavit-Hartenberg 1 (DH1)
### 4.4.2. Denavit-Hartenberg 2 (DH2)

# 4.5. Análisis del Jacobiano
Muchas veces, por la configuaración del robot, el jacobiano no será cuadrado, es decir, el rango de $J$ no será máximo. Esto suele ocurrir cuando el número de grados de libertad del brazo robótico es distinto a 6, aunque también puede ocurrir si la disposición física de las articulaciones no puede permitir actuar en una de las coordenadas cartesianas (poner varias articulaciones en el mismo eje, poner articulaciones prismáticas...).

<p align="center">
   <img height="270" alt="image" src="https://github.com/user-attachments/assets/a676b10d-cbac-41bb-9479-10a033458ffe" />
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/2bc83dc8-2108-4d8a-8a48-48bc9e59916c" />
</p>

El ejemplo de la imagen anterior, no puede actuar linearmente en el eje $Z$ ni angularmente en los ejes $X$ e $Y$.

# 4.5.1. Singularidades

- Pérdida de Movilidad: El Efector Final no puede moverse en ciertas direcciones del espacio cartesiano.
- Multiples Soluciones a la Inversa: En puntos singulares, hay infinitas convinaciones de velocidades articulares que producen el mismo movimiento cartesiano.
- Amplificación de Velocidades: Cerca de una singularidad, una pequeña velocidad cartesiana en el Efector Final puede requerir grandes velocidades articulares (movimientos bruscos o inestables).

Tipos de Singularidades

- Singularidades de Frontera: Ocurren en los límites del trabajo (por ejemplo, si tienes el brazo estirado como máximo te puedes mover siguiendo una esfera, pero no te puedes mover perpendicularmente a dicha esfera).

- Singularidades Internas: Son causadas por las alineaciones de los ejes (por ejemplo, si en el ejemplo superior las articulaciones $0$ y $2$ están en el mismo eje ($a_1$ y $a_2$ se superponen), no puedo moverme en la dirección en la que se encuentran los eslabones $a_1$ y $a_2$ sin moverme perpendicularmente primero.

# 4.5.2. Redundancia
# 4.5.3. Estática


# 5. Control Cinemático
## 5.1. Funciones del Control Cinemático
Las trayectorias y objetivos dichos por el usuario deben ser logrados a tiempo. Las trayectorias deben elegirse acorde a las restricciones físicas del manipulador, a lo suave que lo queremos, a la precisión...

- Espacio/Dominio Articular (EA): Todas las posibles posiciones de las articulaciones del robot.
- Espacio/Dominio Operacional/Tarea (EO): La pose del efector final en coordenadas cartesianas y orientación.

Para viajar entre espacios utilizamos la cinemática directa (MCD) e indirecta (MCI). Una linea o curva entre 2 puntos en un espacio no significa una linea o curva entre esos puntos en el otro espacio. Es decir, si en una linea en el EO cojo 2 puntos y estos puntos crean una curva en el EA,los puntos de la curva del EA no corresponden con puntos de la linea del EO

<p align="center">
   <img height="180" alt="image" src="https://github.com/user-attachments/assets/1b59bd0f-af05-4479-ad76-727e1adfeec2" />
   <img height="180" alt="image" src="https://github.com/user-attachments/assets/372330e7-436f-4b79-b281-6688f0d00238" />
   <img height="180" alt="image" src="https://github.com/user-attachments/assets/7ab2c437-6c21-49e4-97cc-a230a75e1c62" />
</p>

Cuantos más puntos cojamos en la linea del EO (y del EA al usar MCI), menor será el error sobre la linea.

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/f6180404-af18-4490-adae-fed37c190f15" />
</p>

## 5.2. Tipos de Trayectorias
Hay varias formas de generar trayectorias.
- Movimiento Eje a Eje: Primero muevo una articulación y cuando termino muevo la siguiente.

<p align="center">
   <img height="180" alt="image" src="https://github.com/user-attachments/assets/4336794f-e99a-45d7-b57a-ba257985b6d5" />
</p>

- Movimiento simultáneo de los ejes: Todas las articulaciones empiezan el movimiento al mismo tiempo pero no terminan en el mismo momento.

<p align="center">
   <img height="180" alt="image" src="https://github.com/user-attachments/assets/7c0ec10e-fb65-4568-ac71-939fd20c29cf" />
</p>

- Movimiento Simultáneo Temporal: Todas las articulaciones empiezan y terminan a la vez.

<p align="center">
   <img height="180" alt="image" src="https://github.com/user-attachments/assets/94a9099c-cf52-4be3-a866-bf7550e12d0d" />
</p>

- Movimiento Rectilineo: Un movimiento rectilíneo en el EO puede implicar grandes aceleraciones y velocidades en el EA.

<p align="center">
   <img height="180" alt="image" src="https://github.com/user-attachments/assets/79e9daa5-8040-48c9-9c58-e29cf2535f08" />
</p>

## 5.3. Interpolación de Puntos
Con el fin de obtener más puntos entre 2 puntos

## 5.5. Inerpolación de Trayectorias
