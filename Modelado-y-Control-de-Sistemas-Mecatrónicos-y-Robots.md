# Índice
- [1. Pose](#1-Pose)

- [2. Direct Kinematics](#2-Direct-Kinematics)

- [3. Inverse Kinematics](#3-Inverse-Kinematics)

- [4. Differential Kinematics](#4-Differential-Kinematics)

# 1. Pose

# 2. Direct Kinematics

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
## 4.3. Jacobiano por Métodos Geométricos
### 4.3.1. Denavit-Hartenberg 1 (DH1)
### 4.3.2. Denavit-Hartenberg 2 (DH2)
# 4.4. Jacobiano por Propagación de Velocidades
### 4.4.1. Denavit-Hartenberg 1 (DH1)
### 4.4.2. Denavit-Hartenberg 2 (DH2)