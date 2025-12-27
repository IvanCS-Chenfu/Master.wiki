# Índice
- [1. Pose](#1-Pose)

- [2. Direct Kinematics](#2-Direct-Kinematics)

- [3. Inverse Kinematics](#3-Inverse-Kinematics)
   - [3.1. Práctica](#31-Práctica)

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
   - [4.7. Práctica](#47-Práctica)

- [5. Control Cinemático](#5-Control-Cinemático)
   - [5.1. Funciones del Control Cinemático](#51-Funciones-del-Control-Cinemático)
   - [5.2. Tipos de Trayectorias](#52-Tipos-de-Trayectorias)
   - [5.3. Generación de Trayectorias Cartesianas](#53-Generación-de-Trayectorias-Cartesianas)
   - [5.4. Selección de Puntos en Trayectorias Cartesianas](#54-Selección-de-Puntos-en-Trayectorias-Cartesianas)
   - [5.5. Inerpolación de Trayectorias](#55-Inerpolación-de-Trayectorias)
   - [5.6. Práctica](#56-Práctica)

- [6. Modelo Cinemático de un Robot con Ruedas](#6-Modelo-Cinemático-de-un-Robot-con-Ruedas)
   - [6.1. Robot Diferencial](#61-Robot-Diferencial)
   - [6.2. Generalización Robots con Ruedas](#62-Generalización-Robots-con-Ruedas)
   - [6.3. Composición y Condiciones de No Deslizamiento](#63-Composición-y-Condiciones-de-No-Deslizamiento)

- [7. Modelo Dinámico de los Robots](#7-Modelo-Dinámico-de-los-Robots)

- [Trabajo Final](https://github.com/DiegoCaruanaMontes/MANIPULADOR-MOVIL/wiki)


# 1. Pose

Todo está explicado [aquí](https://github.com/IvanCS-Chenfu/Manipulator-Robot/wiki/Transformaciones)

# 2. Direct Kinematics

Todo está explicado [aquí](https://github.com/IvanCS-Chenfu/Manipulator-Robot/wiki/Modelo-Cinem%C3%A1tico-Directo)

# 3. Inverse Kinematics
## 3.1. Práctica
### 3.1.1. Introducción
En esta práctica se pide realizar el modelo cinemático inverso del siguiente manipulador. El código a presentar se encuentra en [este enlace](https://github.com/IvanCS-Chenfu/Master/blob/main/Modelado%20y%20Control%20de%20Sistemas%20Mecatr%C3%B3nicos/Primera%20Parte/Practica1/InvKinRRR.m)

<p align="center">
   <img width="516" height="380" alt="image" src="https://github.com/user-attachments/assets/cf448349-1157-418b-b61e-f8ad797be48e" />
</p>

Para ello se creará una función de matlab la cual se devolverá tanto un punto ```A``` (posiviones en $X$ e $Y$ y el ángulo $\varphi$) al que ir como un parámetro ```m``` (si es positivo codo abajo y si es negativo arriba) y devolverá un vector ```Q``` con las posiciones de cada una de las articulaciones.

```Matlab
function [Q] = InvKinRRR(P,m)

# Cuerpo

end
```

### 3.1.2. Parámetros
Obtendremos tanto de los datos del enunciado como los dados por el usuario las longitudes de los eslabones y la matriz de rotación $^{0}R_{3}$

```Matlab
a1 = 20;
a2 = 15;
a3 = 10;

X = P(1);
Y = P(2);
phi = P(3);

PH = [X,Y];
R03 = rotZ(phi);
R03 = R03(1:3, 1:3);
```

### 3.1.3. Muñeca del Manipulador
Con el fin de solucionar este problema, se utilizará la técnica de desacomplo cinemático (separando la articulación 3 de la 1 y la 2 mediante la muñeca). Esto implica saber en que posición se encuentra la muñeca. 

Esto se consigue con la "ecuación 3.1.3.1." la cual resta a la posición del Efector Final la distancia del último eslabón. Como el eje $Z$ del Efector Final se encuentra en el eje $X$ del sistema global, solo obtenemos la culumna $X$ de la matriz de rotación $^{0}R_{3}$.

$$
\Huge{{
P_{muneca} = P_{EfectorFinal} - a_3 * \ ^{0}R_{3} * \ ^{3}X_{3}
}\tag{3.1.3.1}}
$$

```Matlab
PW = [PH(1) ; PH(2) ; 0] - a3*R03*[1 0 0]';

Xw = PW(1);
Yw = PW(2);
```

### 3.1.4. Articulaciones 1 y 2
Una vez realizado el desacoplo cinemático, calculamos los valores de las articulaciones 1 y 2 basándonos el el método gráfico.

<p align="center">
   <img width="510" height="532" alt="Captura desde 2025-11-14 19-05-38" src="https://github.com/user-attachments/assets/673bbf90-5fd1-4b06-abae-1a2313bc027d" />
</p>

- Lineas Grises: Eslabones $a_1$ y $a_2$
- Línea Amarilla: ```R``` en el código.
- Ángulos Verdes: Articulaciones $Q_1$ y $Q_2$
- Ángulo Marrón: ```alpha``` en el código.
- Ángulos Azules: ```beta``` en el código.
- Ángulos Morados: ```gamma``` en el código.


Utilizando el teorema de pitágoras y dadas las posiciones $X$ e $Y$ de la muñeca, podemos obtener el valor de la línea amarilla ```R```

```Matlab
R = sqrt(Yw^2 + Xw^2);
```

Utilizando la función ```atan2``` de Matlab y dadas las posiciones $X$ e $Y$ de la muñeca, podemos obtener el valor del ángulo marrón ```alpha```

```Matlab
alpha = atan2(Yw,Xw);
```

Utilizando el teorema del coseno, el valor de ```R``` y el valor de los eslabones $a_1$ y $a_2$ podemos obtener los ángulos morados ```gamma``` y azules ```beta```.

```Matlab
beta = acos((a1^2+a2^2-R^2)/(2*a1*a2));
gamma = acos((R^2+a1^2-a2^2)/(2*R*a1));
```

Una vez conseguidos todos estos ángulos, podemos calcular el valor de las articulaciones $Q_1$ y $Q_2$. Este valor dependerá de si el manipulador se encuentra con el codo arriba o con el codo abajo. Por ello se utilizará la siguiente sentencia con el fin de separar ambos casos ```if m > 0```.

En el casó verdadero (codo abajo), el valor de las articulaciones se obtendrá con las ecuaciones "3.1.4.1" y "3.1.4.2"

$$
\Huge{{
\theta_1 = alpha - gamma
}\tag{3.1.4.1}}
$$

$$
\Huge{{
\theta_2 = pi - beta
}\tag{3.1.4.2}}
$$

```Matlab
theta1 = alpha - gamma;
Q(1) = theta1;
theta2 = pi - beta;
Q(2) = theta2;
```

En el casó falso (codo arriba), el valor de las articulaciones se obtendrá con las ecuaciones "3.1.4.3" y "3.1.4.4"

$$
\Huge{{
\theta_1 = alpha + gamma
}\tag{3.1.4.3}}
$$

$$
\Huge{{
\theta_2 = -(pi - beta)
}\tag{3.1.4.4}}
$$

```Matlab
theta1 = alpha + gamma;
Q(1) = theta1;
theta2 = -(pi - beta);
Q(2) = theta2;
```

### 3.1.5. Articulación 3
Finalmente se calculará el valor de la articualción 3 en cada uno de los 2 casos anteriores (codo arriba o abajo). Para ello se utilizará la matriz de rotación $^{2}R_{3}$ (la cual es un giro en $Z$) y la función de Matlab ```atan2``` (utilizaremos el seno y el coseno de la matriz $^{2}R_{3}$) 

<p align="center">
   <img width="330" height="118" alt="image" src="https://github.com/user-attachments/assets/d105d2e6-6794-4d48-91db-36e16ba3fef0" />
</p>

Para el cálculo de la matriz $^{2}R_{3}$ se utilizará la "ecuación 3.1.5.1.". 

$$
\Huge{{
^{2}R_{3} = \ ^{0}R_{2}' * \ ^{0}R_{3}
}\tag{3.1.5.1}}
$$

La matriz $^{0}R_{3}$ se obtuvo al principio del problema y la matriz de rotación $^{0}R_{2}$ está formada por los ángulos de las articulaciones 1 y 2. Esta útlima matriz dependerá del caso (codo arriba o codo abajo).

```Matlab
syms theta1 theta2 real
R01 = rotZ(theta1);
R01 = R01(1:3, 1:3);
R12 = rotZ(theta2);
R12 = R12(1:3, 1:3);

% Dentro de cada caso del if

R23 = eval(R02)'*R03;
Q(3) = atan2(R23(2,1),R23(1,1));
```

### 3.1.6. Resultados
Finalmente se comprueba el modelo cinemático inverso en los puntos $A = [30 25 0]$ y $B = [30 5 0]$ propuestos por el enunciado tanto utilizando el codo arriba como el codo abajo.

- Punto A
<p align="center">
   <img width="162" height="95" alt="image" src="https://github.com/user-attachments/assets/f9f4bd8a-efb2-491f-82c4-d3c963fd0bf4" />
   <img width="252" height="161" alt="image" src="https://github.com/user-attachments/assets/ab8c168a-274b-48a4-8f6d-3a357b4a0078" />
   <img width="246" height="160" alt="image" src="https://github.com/user-attachments/assets/58e066d2-ca69-43d5-b59a-2bf0bd92f059" />
</p>

- Punto B 
<p align="center">
   <img width="159" height="87" alt="image" src="https://github.com/user-attachments/assets/b4af784e-cb1f-4730-8572-34ccec25cd26" />
   <img width="252" height="158" alt="image" src="https://github.com/user-attachments/assets/9a715615-d82f-4380-8518-8e0c32dc6117" />
   <img width="254" height="159" alt="image" src="https://github.com/user-attachments/assets/1aa21329-178c-4dd3-8be6-61e81ef6f665" />
</p>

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

## 4.7. Práctica
### 4.7.1. Introducción
En esta práctica se nos pide calcular las velocidades de las articulaciones del manipulador [IRB 120](https://library.e.abb.com/public/f1b3a6bc1c6748998c6efaca9bb86101/3HAC035960%20PS%20IRB%20120-es.pdf?x-sign=MNT9NwE8VeumxBWHWxc1blkU+JihN+k3LWX0bFrYlOVv8YqgpyC2Uz3Ryknc2Vi/) dado parte del código y una función la cual calcula la cinemática inversa del manipulador.

Se pide también saber una gráfica que muestre en que punto el manipulador se encuentra más cerca de una singularidad.

### 4.7.2. Explicación Código Dado
El código dado por la práctica da las matrices de transformación del MCD del manipulador (utilizando variables simbólicas para las articulaciones). 

El Efector Final del manipulador viajará desde una pose $A$ hasta una pose $B$ dadas manteniendo una velocidad lineal de $0.1 m/s$ en el espacio cartesiano. El código devuelve las poses y las velocidades en el espacio cartesiano en cada uno de los instantes de tiempo. 
Se utiliza la función del MCI del manipulador para obtener las posiciones angulares de cada articulación en cada instante de tiempo.

Finalmente grafica las posiciones y las velocidades de cada articulación (en el espacio articular).

### 4.7.3. Cálculo del Jacobiano
Se utilizará el [método geométrico](#43-Jacobiano-por-Métodos-Geométricos) con el fin de obtener el Jacobiano del manipulador. Para ello es necesario las matrices de transformación del MCD del manipulador.

```Matlab
zL=[0 0 1]';
z0=zL;
z1 = T01(1:3,1:3) * zL;
z2 = T02(1:3,1:3) * zL;
z3 = T03(1:3,1:3) * zL;
z4 = T04(1:3,1:3) * zL;
z5 = T05(1:3,1:3) * zL;

p0=[0 0 0]';
p1 = T01(1:3, 4);
p2 = T02(1:3, 4);
p3 = T03(1:3, 4);
p4 = T04(1:3, 4);
p5 = T05(1:3, 4);
p6 = T06(1:3, 4);

J1=simplify([cross(z0,(p6-p0));z0]);
J2=simplify([cross(z1,(p6-p1));z1]);
J3=simplify([cross(z2,(p6-p2));z2]);
J4=simplify([cross(z3,(p6-p3));z3]);
J5=simplify([cross(z4,(p6-p4));z4]);
J6=simplify([cross(z5,(p6-p5));z5]);

JPO=simplify([J1 J2 J3 J4 J5 J6]);
```

### 4.7.4. Obtención de las Velocidades de las Articulaciones

EL código dado por la práctica utiliza la función ```IRB120_IK``` (MCI) para obtener las posiciones angulares de cada articulación en cada intante de tiempo ```k```. Una vez obtenidas, las evaluamos en el jacobiano ```JPO``` compuesto por variables simbólicas.

El código dado devuelve las velocidades en el espacio cartesiano del Efector Final. Se utilizará la ecuación $\dot{q} = J^{-1}* \dot(v)$ con el fin de obtener las velocidades de las articulaciones en cada instante de tiempo ```k```.

Finalmente se obtendrá el determinante de dicho jacobiano en cada instante de tiempo con el fin de ver en qué momento se aproxima más a 0 (cuando el determinante del jacobiano es 0, el sistema se encuentra en una singularidad).

```Matlab
for k=1:length(trajTimePoints)

   Jq=subs(JPO,{q1,q2,q3,q4,q5,q6},{q(k,1),q(k,2),q(k,3),q(k,4),q(k,5),q(k,6)});
   qd(:,k) = Jq\ve(:,k);
   dj(:,k) = det(Jq);

end
```

### 4.7.5. Resultados

[Grabación de pantalla desde 21-11-25 14:33:42.webm](https://github.com/user-attachments/assets/70a1d090-0b75-47f4-8a73-0088565217b0)

<p align="center">
   <img width="930" height="609" alt="image" src="https://github.com/user-attachments/assets/ce91211d-c855-4828-8d63-3d86bf4668ce" />
   <img width="917" height="284" alt="image" src="https://github.com/user-attachments/assets/fb0a26b9-09fa-4412-b425-920f9bf5f19b" />
   <img width="919" height="295" alt="image" src="https://github.com/user-attachments/assets/88953721-5f73-4068-b408-3bd447a83933" />
</p>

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

## 5.6. Práctica  
### 5.6.1. Introducción
Se utiliza el código de la práctica anterior el cual se conseguía la matriz jacobiana del manipulador para obtener tanto la posición como la velocidad de cada una de las articulaciones. 

En esta práctica se pide realizar la interpolación de cada articulación entre los distintos instantes de tiempo. Con esto se obtendrá una mayor cantidad de puntos y se comprobará como funciona el manipulador entre dichos puntos.

Finalmente se pide observar como funciona el efector final del manipulador y comprobar el error que existe entre la pose actual de este y la dada por referencia.

### 5.6.2. Métodos de Interpolación

Se utilizan tres puntos consecutivos y se comprueba si la dirección del punto 1 al 2 ($q_2 - q_1$) es la misma que la del 2 al 3 ($q_3 - q_2$), o una de las direcciones es nula. Después calculo la velocidad del punto medio (2) como la media entre las velocidades entre el punto 1 y 2 ($\frac{q_2 - q_1}{t_2 - t_1}$), y el 2 y el 3 ($\frac{q_3 - q_2}{t_3 - t_2}$).

```Matlab
% CRAIG
function qd = PointsVelCraig(q,t)
% Computing joint velocities of via points using Craig criteria.
% Input data size
    num_joints=size(q,2); num_points=size(q,1);
    % Zero initialization of joint velocities
    qd=zeros(size(q));
    for j=1:num_joints
        for i=2:num_points-1
            if (sign(q(i,j)-q(i-1,j))~=sign(q(i+1,j)-q(i,j))) && (q(i-1,j)==q(i,j)) && (q(i,j)==q(i+1,j))
                qd(i,j)=0;
            else
                qd(i,j) = (1/2)*((q(i+1,j)-q(i,j))/(t(i+1)-t(i))+ (q(i,j)-q(i-1,j))/(t(i)-t(i-1)));
            end
        end
    end
end
```

Se utilizarán dos puntos consecutivos de ```q``` (y sus velocidades ```qd```) para obtener los parámetros ```a```, ```b```, ```c``` y ```d``` del polinomio de tercer grado el cual será utilizado para obtener los ```M``` puntos interpolados entre los dos puntos del principio.

```Matlab
% SPLINE
function [qs,time] = CubicSpline_Interp(q,qd,t,M)
    % Interpolation using cubic spline
    L=length(q);
    time=0;
    qs=q(1,:); % first joint configuration
    for i=1:L-1
        T=t(i+1)-t(i);
        a=q(i,:);
        b= qd(i,:);
        c = (3/T^2)*(q(i+1,:)-q(i,:))-(1/T)*(qd(i+1,:)+2*qd(i,:));
        d = (-2/T^3)*(q(i+1,:)-q(i,:))+(1/T^2)*(qd(i+1,:)+qd(i,:));
        
        temp=linspace(t(i),t(i+1),M);
        temp=temp(2:M);
        time=[time,temp];

        for k=1:M-1
            qtemp(k,:)=a+b*(temp(k)-t(i))+c*(temp(k)-t(i))^2+d*(temp(k)-t(i))^3;
        end
        qs=[qs;qtemp];
    end
end
```

### 5.6.3. Resultados de la Interpolación

Obtenemos los valores interpolados de cada una de las articulaciones dados unos 37 puntos iniciales.

```Matlab
M = 100; % Numero de puntos en la interpolación

% Da una matriz QD(i_tiempo, :) en el que da las velocidades deseadas de las articulaciones en cada instante de tiempo.
QD = PointsVelCraig(q, trajTimePoints);

% Si había 37 puntos ahora habrá aproximadamente M veces más.
% TIME es un vector que da los nuevos tiempos interpolados entre cada instante de tiempo anterior
% QS[i_tiempo, :] son las posiciones nuevas de las articulaciones en cada instante de tiempo
[QS, TIME] = CubicSpline_Interp(q, QD, trajTimePoints, M);
```

Tras realizar esto, la variable ```QS``` tiene los valores interpolados de cada una de las poses de articulaciones. En la siguiente imagen se mostrará los valores de las posiciones tanto antes (círculos) como después (líneas) de la interpolación.

<p align="center">
   <img width="561" height="415" alt="image" src="https://github.com/user-attachments/assets/08078960-6c48-4498-8286-c92959fee6f6" />
</p>

A continuación obtenemos las velocidades de los valores de posición interpolados derivando la variable ```QS``` de la siguiente manera.
```Matlab
D_QS = diff(QS);
D_TIME = diff(TIME); % Es constante debido a que la deferencia entre cada instante de tiempo es la misma.
D_QS = D_QS/D_TIME(1);
D_QS = [D_QS;zeros(1,6)]; % Mismo tamaño que TIME. Vel = 0 al final
```

Mostraremos de nuevo la diferencia entre los valores de velocidad interpolados (líneas) y los obtenidos en la práctica anterior (círculos).
<p align="center">
   <img width="561" height="415" alt="image" src="https://github.com/user-attachments/assets/ca3fd2a4-4186-4852-a2b1-37d42e038701" />
</p>

Finalmente obtendremos las aceleraciones de las articulaciones derivando ```D_QS``` de nuevo.
```Matlab
DD_QS = diff(D_QS(1:end-1,:)); % Quito los ceros añadidos anteriormente
DD_QS = DD_QS/D_TIME(1);
DD_QS = [zeros(1,6); DD_QS]; % Tamaño menor a TIME. Accel = 0 al principio
```

<p align="center">
  <img width="574" height="415" alt="image" src="https://github.com/user-attachments/assets/0fa4f7e4-5468-4d11-8f02-0e343420ee30" />
</p>

### 5.6.4. Resultados del Efector Final
Como último apartado de esta práctica es la comprobación de si movimiento del efector final es igual al querido. Se sabe que al pasar del espacio articualar al espacio de la tarea no existe una linealidad. Al realizar una interpolación lineal en el espacio articular esto no supone una linealidad en el espacio cartesiano, por lo que se observará el error realizado debido a la interpolación.

Se obtendrá el valor de la posición del Efector Final (descritas con variables simbólicas) y se evaluarán los valores de las posiciones de las articulaciones en cada instante de tiempo.

```Matlab
% POSICIÓN
X = p6(1);
Y = p6(2);
Z = p6(3);

L = length(QS);
x_vec = zeros(L,1);
y_vec = ones(L,1);
z_vec = zeros(L,1);
y_ref = y_vec*0.302; % Y target

% Evaluo las variables simbólicas y creo vectores "x(i_tiempo)", "y(i_tiempo)", y "z(i_tiempo)" que muestran 
% la posición del efector final en cada instante de tiempo
for k=1:L
    x_vec(k) = subs(X,{q1,q2,q3,q4,q5,q6},{QS(k,1),QS(k,2),QS(k,3),QS(k,4),QS(k,5),QS(k,6)});
    y_vec(k) = subs(Y,{q1,q2,q3,q4,q5,q6},{QS(k,1),QS(k,2),QS(k,3),QS(k,4),QS(k,5),QS(k,6)});
    z_vec(k) = subs(Z,{q1,q2,q3,q4,q5,q6},{QS(k,1),QS(k,2),QS(k,3),QS(k,4),QS(k,5),QS(k,6)});
end
```

El robot no se mueve en el eje $Y$ teniendo siempre el valor de $0.302 m$. Se graficará el valor de $Y$ respecto a los otros 2 ejes en cada instante de tiempo y se observará si se sigue esa referencia querida.

<p align="center">
   <img width="574" height="408" alt="image" src="https://github.com/user-attachments/assets/f6c4b7e9-da93-4179-8524-7b621c4f4158" />
</p>

Se puede observar que el error debido a la interpolación es de $0.00004 m$. Si se quisiese reducir se deberá aumentar el número de puntos de interpolación. 

Utilizando el jacobiano se pueden obtener las velocidades del efector final en el espacio cartesiano.
```Matlab
v_vec = zeros(L,6);
for k=1:L
    J = subs(JPO,{q1,q2,q3,q4,q5,q6},{QS(k,1),QS(k,2),QS(k,3),QS(k,4),QS(k,5),QS(k,6)});
    v_vec(k,:) = (J*D_QS(k,:)')';
end
```
<p align="center">
   <img width="574" height="408" alt="image" src="https://github.com/user-attachments/assets/f033f1d7-5b31-49ef-a70e-b0d49af8ccfe" />
</p>

Finalmente si derivamos ```v_vec``` obtenemos la aceleración del efector final.

```Matlab
a_vec = diff(v_vec);
a_vec = a_vec/D_TIME(1);
a_vec = [zeros(1,6);a_vec];
a_vec = a_vec(1:end-1,:);
```
<p align="center">
   <img width="554" height="403" alt="image" src="https://github.com/user-attachments/assets/7a06d60d-56ee-4e77-ac77-8f2f7cfbfdc1" />
</p>


# 6. Modelo Cinemático de un Robot con Ruedas
## 6.1. Robot Diferencial

<p align="center">
   <img width="370" height="246" alt="image" src="https://github.com/user-attachments/assets/61b3e637-aa85-431d-baac-2527eb32f9f7" />
</p>

$$
\Huge
{{
\rho = \frac{d (V_{Ry_2} + V_{Ry_1})}{V_{Ry_2} - V_{Ry_1}} 
}\tag{6.1.1}}
$$

$$
\Huge
{{
w_c = \frac{V_Cy}{\rho} = \frac{V_{Ry_1}}{\rho - d} = \frac{V_{Ry_2}}{\rho + d}
}\tag{6.1.2}}
$$

$$
\Huge
{{
V_Cy = \frac{V_{Ry_1} + V_{Ry_2}}{2}
}\tag{6.1.3}}
$$

$$
\Huge
{{
w_c * \rho = V_Cy
}\tag{6.1.4}}
$$

$$
\Huge
{{
w_c = \frac{V_{Ry_2} - V_{Ry_1}}{2d}
}\tag{6.1.5}}
$$

Aunque en cuanto a manipuladores, el Jacobiano relacione velocidades articulares con la velocidad de la herramienta y el MCD relacione las posiciones de las articulaciones con las posiciones de la herramienta, en cuanto a robots móviles llamaremos a lo primero (relación entre velocidades) el MCD.

<p align="center">
   <img width="855" height="514" alt="image" src="https://github.com/user-attachments/assets/a281a7e8-6c46-49fc-a0ac-adafa9294142" />
</p>


## 6.2. Generalización Robots con Ruedas

Supongamos un robot con $N$ número de ruedas. Este robot tendrá un sistema central {$C$}, el sistema de la junta entre el cuerpo y la pata {$F_i$} (desplazamiento), el sistema de la junta entre el cuerpo y la pata {$D_i$} (orientación), el sistema de la rueda {$R_i$}. Podemos suponer que tanto la junta cuerpo-pata puede tener una velocidad angular de $w_{D_i}$ y la junta pata-rueda otra de $w_{R_i}$.

<p align="center">
   <img width="473" height="424" alt="image" src="https://github.com/user-attachments/assets/6d70b3f8-46d1-4d8f-9d14-c48f969b26ee" />
</p>

En este ejemplo existen dos distancias: $d_{R_i}$ (distancia entre la junta cuerpo-pata y la rueda) y $d_{F_i}$ (distancia entre el centro y la junta cuerpo-pata).

Existen también dos ángulos: $\theta_{D_i}$ (ángulo entre de la junta cuerpo-pata respecto al centro) y $\alpha_{R_i}$ (ángulo de la rueda respeto a la junta cuerpo-pata). La suma de estos ángulos será $^{C}\theta_{R_i}$.

Sabiendo esto tenemos estas 3 ecuaciones.

$$
\Huge
{{
^{C}d_{R_i} = Rot (\theta_{D_i}) * d_{R_i} + d_{F_i}
}\tag{6.2.1}}
$$

$$
\Huge
{{
v_c = Rot (\^{C}\theta_{R_i}) * v_{R_i} - w_{R_i} \times \^{C}d_{R_i} + w_{D_i} \times \^{C}d_{F_i}
}\tag{6.2.2}}
$$

$$
\Huge
{{
w_c = w_{R_i} - W_{D_i}
}\tag{6.2.3}}
$$

Pasandolo a matrices obtenemos lo siguiente

$$
\Huge
{
V_C =
\begin{bmatrix} 
v_{cx} \\ 
v_{cy} \\ 
w_c
\end{bmatrix}=
\begin{bmatrix} 
cos(\^{C}\theta_{R_i}) & -sin(\^{C}\theta_{R_i}) & \^{C}d_{Ry_i} & -^{C}d_{Fy_i} \\ 
sin(\^{C}\theta_{R_i}) & cos(\^{C}\theta_{R_i}) & -\^{C}d_{Rx_i} & ^{C}d_{Fx_i} \\ 
0 & 0 & 1 & -1
\end{bmatrix}*
\begin{bmatrix} 
v_{Rx_i} / Radio_i \\ 
v_{Ry_i} / Radio_i \\ 
w_{R_i} \\
w_{D_i}
\end{bmatrix}
}\tag{6.2.4}}
$$

Separando las ruedas en fijas (la junta cuerpo-pata no gira) y rotativas (la junta cuerpo-pata si gira) y sabiendo que las ruedas no tienen velocidad en $Rx_i$, las matrices $J_i$ de ambas serán.

- Ruedas Fijas (non-steering)
$$
\Huge
{
J_i =
\begin{bmatrix} 
-R_i * sin(\^{C}\theta_{R_i}) & \^{C}d_{Ry_i} \\ 
R_i * cos(\^{C}\theta_{R_i}) & -\^{C}d_{Rx_i} \\ 
0 & 1
\end{bmatrix}
}\tag{6.2.5}}
$$

- Ruedas Rotativas (steering)
$$
\Huge
{
J_i =
\begin{bmatrix} 
-R_i * sin(\^{C}\theta_{R_i}) & \^{C}d_{Ry_i} & -d_{Fy_i}\\ 
R_i * cos(\^{C}\theta_{R_i}) & -\^{C}d_{Rx_i} & d_{Fx_i}\\ 
0 & 1 & -1
\end{bmatrix}
}\tag{6.2.6}}
$$

Un ejemplo puede ser el siguiente
<img width="413" height="375" alt="image" src="https://github.com/user-attachments/assets/26451d7a-abcf-4275-872e-4502ac543361" />
<img width="347" height="184" alt="image" src="https://github.com/user-attachments/assets/eaae726a-0174-41f8-af84-a39c8ea125d7" />
<img width="262" height="184" alt="image" src="https://github.com/user-attachments/assets/04c19096-c447-4bf8-98a1-58c76c23ea50" />
<img width="566" height="363" alt="image" src="https://github.com/user-attachments/assets/b5fbf96b-e616-4ac2-91d2-32d176096643" />

## 6.3. Composición y Condiciones de No Deslizamiento
Utilizando el jacobiano calculado anteriomente tanto en el MCD como en el MCI, se pueden dar casos en el que se pidan ciertas velocidades que al efectuarse simultáneamente proboquen que el robot deslice. Para comprobar este error hay que realizar lo siguiente.

- Modelo Cinemático Directo
Creamos un vector con todas las velocidades de las articulaciones sobre las cuales podemos actuar y creamos una matriz jacobiana cuya diagonal esté compuesta por todas las jacobianas de cada rueda.

$$
\Huge
{
\begin{bmatrix} 
I_1 \\ 
I_2 \\ 
\vdots \\
I_N
\end{bmatrix}*V_c=
\begin{bmatrix} 
J_1 & 0 & \ldots & 0 \\
0 & J_2 & \ldots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \ldots & J_N
\end{bmatrix}*
\begin{bmatrix} 
\dot{q_1} \\ 
\dot{q_2} \\ 
\vdots \\
\dot{q_N}
\end{bmatrix}
}\tag{6.3.1}}
$$

Llamaremos a cada matriz de la siguiente manera:

$$
\Huge
{
A * V_c = B * \dot{q}
}\tag{6.3.2}}
$$

Para comprobar y/o evitar el deslizamiento deberemos seguir los siguientes pasos:
1. Comprobar si $\Omega(A) * B = 0$ (Siendo $\Omega(U) = U*(U^T*U)^{-1}*U^T-I$).
2. Si la ecuación anterior es 0, es un sistema determinado (una sola rueda).
3. Si la ecuación es distinta de 0, se calculará $\Omega(A) * B * \dots{q}$ y se igualarán todos sus elementos a 0 para que el robot no deslice.

- Modelo Cinemático Inverso
El procedimiento es prácticamente igual:
1. Comprobar si $\Omega(B) * A = 0$.
2. Si la ecuación anterior es 0, es un sistema determinado (todas las ruedas son giratorias).
3. Si la ecuación es distinta de 0, se calculará $\Omega(B) * A * V_C$ y se igualarán todos sus elementos a 0 para que el robot no deslice.



```matlabFunction(DK, 'Vars', Q, 'File', 'DK.m');```

# 6.4. Práctica 1
## 6.4.1. Introducción
En esta práctica se realizará el modelo cinemático de dos robots tanto en el software "Matlab" como en "Simulink". Una vez realizado el modelo se hará una simulación de 10 segundos dados los siguientes parámetros:

- Velocidad Linear: $1 m/s$
- Velocidad Angular: $0.5 rad/s$
- Radio de las Ruedas: $0.05m$
- Distancia entre ruedas: $0.1m$

### 6.4.2. Diferencial (Matlab)
Para el siguiente robot se considerán sus dos ruedas como activas.

<p align="center">
   <img width="335" height="284" alt="image" src="https://github.com/user-attachments/assets/70c626a6-de2b-4395-8d89-3a1d6b1e9206" /> 
   <img width="473" height="420" alt="image" src="https://github.com/user-attachments/assets/67857f7f-ce35-4e4e-84a0-3154e4c2ed8e" />
</p>

Con el fin de crear la cinemática inversa y directa del robot, se construye el jacobiano sabiendo que las dos ruedas son fijas (non-steering)

<p align="center">
   <img width="532" height="164" alt="image" src="https://github.com/user-attachments/assets/1181038e-ceb8-4c0d-af35-5f2a1de74bc1" />
   <img width="280" height="90" alt="image" src="https://github.com/user-attachments/assets/2afeb8a2-92a6-4bc6-a84f-97c96cbb9f0a" />
</p>

En cuanto al Sistema {$R_1$} los elementos de la matriz Jacobiana serán los siguientes:
```matlab
alphaF1 = 0;
thetaD1 = 0;
alphaR1 = 0;
dR1 = [0 0 0]';
dF1 = [-0.05 0 0]';

CdR1 = rotZ(alphaF1 + thetaD1) * dR1 + dF1
CthetaR1 = alphaF1 + thetaD1 + alphaR1
```

Finalmente se creará el Jacobiano
```matlab
J1 = [-sin(CthetaR1) CdR1(2) ; cos(CthetaR1) -CdR1(1) ; 0 1]
```

En cuanto al Sistema {$R_2} los elementos de la matriz Jacobiana serán los siguientes:
```matlab
alphaF2 = 0;
thetaD2 = 0;
alphaR2 = 0;
dR2 = [0 0 0]';
dF2 = [0.05 0 0]';

CdR2 = rotZ(alphaF2 + thetaD2) * dR2 + dF2
CthetaR2 = alphaF2 + thetaD2 + alphaR2
```

Finalmente se creará el Jacobiano
```matlab
J2 = [-sin(CthetaR2) CdR2(2) ; cos(CthetaR2) -CdR2(1) ; 0 1]
```

Para observar las condiciones de no deslizamiento al usar la cinemática directa utilizaremos la siguiente ilustración para obtener un sistema Consistente

<p align="center">
   <img width="830" height="516" alt="image" src="https://github.com/user-attachments/assets/25e5431d-7ae8-4fd6-9c60-a6bbe9cbb17b" />
</p>

```matlab
syms v1 v2 w1 w2 real
q_dot = [v1 w1 v2 w2]';

A = [eye(3) ; eye(3)];
B = [J1 zeros(3,2) ; zeros(3,2) J2];

e = omega(A)*B*q_dot;   % Para que no haya deslizamiento, cada elemento = 0.
sol = solve([e(2) == 0, e(3) == 0], [w1,w2]);

eval(e);   % Da un vector columna de 0.

x = inv(A'*A)*A'*B*q_dot;
DK = eval(x)
```

Para obtener las velocidades $^{C}V_{C}$ (```x``` en el código) utilizamos la siguiente ecuación:

<p align="center">
   <img width="273" height="66" alt="image" src="https://github.com/user-attachments/assets/25479e46-dbfa-4565-babf-99cd5448f9e2" />
</p>

Finalmente obtenemos este resultado (10 depende de la distancia entre ruedas):
- $V_X = 0$
- $V_Y = V_1/2 + V_2/2$
- $W_Z = 10*V_2 - 10*V_1$

Para observar las condiciones de no deslizamiento al usar la cinemática inversa utilizaremos la siguiente ilustración para obtener un sistema Consistente

<p align="center">
   <img width="877" height="564" alt="image" src="https://github.com/user-attachments/assets/76e1ad41-e6ab-477a-9c2f-b8f489bbc26e" />
</p>

```matlab
syms Vx Vy Wz d real
VC = [Vx, Vy, Wz]';

A = [eye(3) ; eye(3)];
B = [J1 zeros(3,2) ; zeros(3,2) J2];

e = omega(B)*A*VC;
sol = solve([e(1) == 0], [Vx]);

eval(e);   % Da un vector columna de 0.

x = inv(B'*B)*B'*A*VC;
IK = eval(x)
```

Para obtener las velocidades $\dot{q}$ (```x``` en el código) utilizamos la siguiente ecuación:

<p align="center">
   <img width="340" height="107" alt="image" src="https://github.com/user-attachments/assets/80b26eea-6880-478c-8f26-3c44c85296e8" />
</p>

Finalmente obtenemos este resultado (20 depende de la distancia entre ruedas):
- $V_1 = V_Y - W_Z/20$
- $W_1 = W_Z$
- $V_2 = V_Y + W_Z/20$
- $W_2 = W_Z$


### 6.4.3. Triciclo (Matlab)

Para el siguiente robot se considerán dos ruedas como activas y una como "steering".

<p align="center">
   <img width="335" height="284" alt="image" src="https://github.com/user-attachments/assets/bc21f577-f3b2-41af-a93d-bba4485732b0" />
   <img width="473" height="420" alt="image" src="https://github.com/user-attachments/assets/a8080c72-b87e-4eae-a80c-3cde671e98ca" />
</p>

Con el fin de crear la cinemática inversa y directa del robot, se construye el jacobiano sabiendo que dos ruedas son fijas (non-steering) y una es rotativa (steering)

<p align="center">
   <img width="532" height="164" alt="image" src="https://github.com/user-attachments/assets/1181038e-ceb8-4c0d-af35-5f2a1de74bc1" />
   <img width="280" height="90" alt="image" src="https://github.com/user-attachments/assets/2afeb8a2-92a6-4bc6-a84f-97c96cbb9f0a" />
</p>

Para amenizar el cómputo, se crea la siguiente función la cual crea las matrices jacobianas según las imágenes anteriores

```matlab
function J = crear_jacob(alphaF,thetaD,alphaR,dR,dF,steering_flag)

    CdR = rotZ(alphaF + thetaD) * dR + dF;
    CthetaR = alphaF + thetaD + alphaR;
    
    if steering_flag == 1

        J = [-sin(CthetaR) CdR(2) -dF(2); cos(CthetaR) -CdR(1) dF(1) ; 0 1 -1];

    else
    
        J = [-sin(CthetaR) CdR(2) ; cos(CthetaR) -CdR(1) ; 0 1];
    
    end
end
```

En cuanto al Sistema {$R_1$} los elementos de la matriz Jacobiana serán los siguientes:
```matlab
syms d1 real
alphaF1 = 0;
thetaD1 = 0;
alphaR1 = 0;
dR1 = [0 0 0]';
dF1 = [-d1 0 0]';

J1 = crear_jacob(alphaF1,thetaD1,alphaR1,dR1,dF1,0)
```

En cuanto al Sistema {$R_2} los elementos de la matriz Jacobiana serán los siguientes:
```matlab
syms d2 real
alphaF2 = 0;
thetaD2 = 0;
alphaR2 = 0;
dR2 = [0 0 0]';
dF2 = [d2 0 0]';

J2 = crear_jacob(alphaF2,thetaD2,alphaR2,dR2,dF2,0)
```

En cuanto al Sistema {$R_2} los elementos de la matriz Jacobiana serán los siguientes:
```matlab
syms Q d3 d4 real
alphaF3 = 0;
alphaR3 = 0;
thetaD3 = Q;
dR3 = [0 d4 0]';
dF3 = [0 d3 0]';

J3 = simplify(crear_jacob(alphaF3,thetaD3,alphaR3,dR3,dF3,1))
```

Para observar las condiciones de no deslizamiento al usar la cinemática directa utilizaremos la siguiente ilustración para obtener un sistema Consistente

<p align="center">
   <img width="830" height="516" alt="image" src="https://github.com/user-attachments/assets/25e5431d-7ae8-4fd6-9c60-a6bbe9cbb17b" />
</p>

```matlab
syms v1 v2 v3 w1 w2 w3 real
q_dot = [v1 w1 v2 w2 v3 w3 thetaD3]';

A = [eye(3) ; eye(3) ; eye(3)];
B = [J1 zeros(3,2) zeros(3,3) ; zeros(3,2) J2 zeros(3,3) ; zeros(3,2) zeros(3,2) J3];
d1 = 0.05;
d2 = 0.05;
d3 = 0.05;
d4 = 0.05;

DK = inv(A'*A)*A'*B;
DK = eval(DK);

x = DK*q_dot

e = omega(A)*B*q_dot   % Para que no haya deslizamiento, cada elemento = 0.
```

Para obtener las velocidades $^{C}V_{C}$ (```x``` en el código) utilizamos la siguiente ecuación:

<p align="center">
   <img width="273" height="66" alt="image" src="https://github.com/user-attachments/assets/25479e46-dbfa-4565-babf-99cd5448f9e2" />
</p>

La matriz de error ```e``` es tan compleja que no he conseguido sacar unos valores para que se vuelva 0.

Para observar las condiciones de no deslizamiento al usar la cinemática inversa utilizaremos la siguiente ilustración para obtener un sistema Consistente

<p align="center">
   <img width="877" height="564" alt="image" src="https://github.com/user-attachments/assets/76e1ad41-e6ab-477a-9c2f-b8f489bbc26e" />
</p>

```matlab
syms Vx Vy Wz d real
VC = [Vx, Vy, Wz]';

A = [eye(3) ; eye(3) ; eye(3)];
B = [J1 zeros(3,2) zeros(3,3) ; zeros(3,2) J2 zeros(3,3) ; zeros(3,2) zeros(3,2) J3];
d1 = 0.05;
d2 = 0.05;
d3 = 0.05;
d4 = 0.05;

IK = inv(B'*B)*B'*A;
IK = eval(IK);

x = IK*VC
e = omega(B)*A*VC
```

Para obtener las velocidades $\dot{q}$ (```x``` en el código) utilizamos la siguiente ecuación:

<p align="center">
   <img width="340" height="107" alt="image" src="https://github.com/user-attachments/assets/80b26eea-6880-478c-8f26-3c44c85296e8" />
</p>

Al igual que antes, la matriz de error ```e``` es tan compleja que no he conseguido sacar unos valores para que se vuelva 0.


### 6.4.4. Diferencial (Simulink)

Se utilizará el workspace de matlab para calcular las matrices DK e IK de la siguiente manera:
```matlab
DK = [0 0 0 0 ; 1/2 0 1/2 0 ; -10 0 10 0];
IK = [0 1 -1/20 ; 0 0 1 ; 0 1 1/20 ; 0 0 1];
```

El modelo de simulink será el siguiente el cual dada una velocidad angular y lineal querida, la cinemática inversa calculará la velocidad de los joints, la cinemática directa volverá a calcular las velocidad angular y lineal total del robot (y deberá ser igual) y finalmente se integrarán las velocidades para obtener la posición.

<p align="center">
   <img width="1469" height="343" alt="image" src="https://github.com/user-attachments/assets/9c896752-f032-4442-829a-11f54beeb724" />
</p>

Dada una velocidad angular y lineal del robot untilizamos la cinemática inversa de la siguiente manera:

<p align="center">
   <img width="517" height="174" alt="image" src="https://github.com/user-attachments/assets/1bc721b0-4eb3-41a7-9b49-86d8072af762" />
   <img width="820" height="336" alt="image" src="https://github.com/user-attachments/assets/e83274aa-daf3-4fe4-9d24-644fade1c79a" />
</p>

Para obtener las velocidades de las ruedas, eliminamos las dos velocidades angulares de los joints.

<p align="center">
   <img width="410" height="524" alt="image" src="https://github.com/user-attachments/assets/736bb383-6e69-48e9-bd22-f9396271919d" />
   <img width="549" height="342" alt="image" src="https://github.com/user-attachments/assets/44687d01-7187-4306-9fc1-c07531282e50" />
</p>

Estas velocidades de los joints se volverán a convertir en velocidades angular y lineal del robot utilizando la cinemática directa.

<p align="center">
   <img width="514" height="179" alt="image" src="https://github.com/user-attachments/assets/87e9fe89-cb78-4ef9-9ece-9149fbf534c1" />
   <img width="689" height="410" alt="image" src="https://github.com/user-attachments/assets/a4801e6a-6db0-4983-b954-421d3fe70250" />
</p>

Se observa como devuelve los mismos valores que en un principio se daron.

Finalmente se integra dicha velocidad con el fin de obtener la pose del robot.

<p align="center">
   <img width="718" height="354" alt="image" src="https://github.com/user-attachments/assets/bbbb19fc-0d34-4e93-9116-8fe4ea85f3ff" />
   <img width="673" height="302" alt="image" src="https://github.com/user-attachments/assets/37d0574b-ac2c-4533-b37a-705592277dc7" />
</p>

El resultado obtenido es el siguiente

<p align="center">
   <img width="634" height="216" alt="image" src="https://github.com/user-attachments/assets/9f713fb8-70cf-44c5-93c5-13e0f5e55f55" />
   <img width="546" height="357" alt="image" src="https://github.com/user-attachments/assets/2058c598-1f43-43ab-b755-896dd4c60118" />
</p>

Se observa el carácter sinosoidal de las variables $X$ e $Y$ debido al giro (se realiza una circunferencia) y el carácter ascendente del ángulo (ya que el robot no para de girar.

### 6.4.5. Triciclo (Simulink)

Se utilizará el workspace de matlab para calcular las matrices DK e IK de la siguiente manera:
```matlab
A = [eye(3) ; eye(3) ; eye(3)];
B = [J1 zeros(3,2) zeros(3,3) ; zeros(3,2) J2 zeros(3,3) ; zeros(3,2) zeros(3,2) J3];

d1 = 0.05;
d2 = 0.05;
d3 = 0.05;
d4 = 0.05;

DK = inv(A'*A)*A'*B;
DK = eval(DK);
IK = inv(B'*B)*B'*A;
IK = eval(IK);
```

Debido a la rueda giratoria (steering) del sistema {R3}, estas funciones dependen de $Q$ (el ángulo de la rueda giratoria).

El modelo de simulink será el siguiente el cual dada una velocidad angular y lineal querida, la cinemática inversa calculará la velocidad de los joints, la cinemática directa volverá a calcular las velocidad angular y lineal total del robot (y deberá ser igual) y finalmente se integrarán las velocidades para obtener la posición.

<p align="center">
   <img width="1207" height="705" alt="image" src="https://github.com/user-attachments/assets/94b91231-5fed-417d-ba75-af7436f70e01" />
</p>


Dada una velocidad angular y lineal del robot untilizamos la cinemática inversa de la siguiente manera:

<p align="center">
   <img width="522" height="200" alt="image" src="https://github.com/user-attachments/assets/d1be6857-8667-4416-b7e9-cb6d5b877caa" />
   <img width="1163" height="549" alt="image" src="https://github.com/user-attachments/assets/7039df2f-f688-4b10-9ce5-12e8a6762d24" />
</p>

En la ```Matlab Function``` pone lo siguiente:
```matlab
function y = fcn(u)
y = IK(u);
```

Las velocidades lineales y angulares de las 3 ruedas son las siguientes

<p align="center">
   <img width="557" height="362" alt="image" src="https://github.com/user-attachments/assets/b2b17dbb-d0bc-4fae-960d-7622294a4daa" />
   <img width="557" height="362" alt="image" src="https://github.com/user-attachments/assets/5f09b3aa-61a4-4042-8ae2-3db483a238fa" />
</p>

Parece que la rueda del sistema {R3} gira 180º, por eso tiene una velocidad lineal negativa y una velocidad angular que gira la rueda y la para. Esto se comprobará después.

Estas velocidades de los joints se volverán a convertir en velocidades angular y lineal del robot utilizando la cinemática directa.

<p align="center">
   <img width="510" height="528" alt="image" src="https://github.com/user-attachments/assets/ace90d3e-308f-49e7-9a17-eada3e0dc83c" />
   <img width="1171" height="501" alt="image" src="https://github.com/user-attachments/assets/d2c40bdd-7196-42ed-bdb3-6609e9755b18" />
</p>

En la ```Matlab Function``` pone lo siguiente:
```matlab
function y = fcn(u)
y = DK(u);
```

Se observa como devuelve los mismos valores que en un principio se daron.

Finalmente se integra dicha velocidad con el fin de obtener la pose del robot. Esto se hará igual que en le ejercicio anterior, sin embargo, se cambiarán los bloques de Simulink utilizando la matriz de rotación y un producto matricial.

<p align="center">
   <img width="1288" height="395" alt="image" src="https://github.com/user-attachments/assets/5a4e8299-3649-4777-8c7c-87a954b8bb1c" />
   <img width="503" height="364" alt="image" src="https://github.com/user-attachments/assets/d5f536bb-cffa-49ed-9665-3a81f179098f" />
</p>

Se integra tanto las velocidades lineales (para obtener $X$ e $Y$) y la velocidad angular del robot (para obtener $theta$ para la matriz de rotación), como la velocidad angular del sistema {R3} (para obtener $Q$ para las matrices IK y DK).

Se comprueba como $Q$ llega hasta $-\pi rad$ (180º) como dijimos antes.

<p align="center">
   <img width="546" height="358" alt="image" src="https://github.com/user-attachments/assets/b1f5162a-727c-496f-9afe-7608c1612494" />
</p>

El resultado obtenido es el siguiente

<p align="center">
   <img width="650" height="281" alt="image" src="https://github.com/user-attachments/assets/28af946c-53e3-4879-b312-278640c5ed8b" />
   <img width="545" height="358" alt="image" src="https://github.com/user-attachments/assets/bf148729-1274-4736-9861-390ddd024822" />
</p>

Se observa el carácter sinosoidal de las variables $X$ e $Y$ debido al giro (se realiza una circunferencia) y el carácter ascendente del ángulo (ya que el robot no para de girar).

# 7. Modelo Dinámico de los Robots
## 7.1. Introducción
Queremos una relación entre las fuerzas del robot (ejercicdas por actuadores o externas) y su movimiento.

Sabiendo que las variables articulares de los robots son:

- Robot Móvil: $q_{móvil} = [W_x, W_y, W_{\phi}]$
- Robot Manipulador: $q_{manipulador} = [\theta_1, \theta_2, \ldots, \theta_n]$

Modelo Dinámico Directo:

$$
\Huge{{
\ddot{q} = B^{-1}(q) * \big(D(q)\tau -  A^T(q)\lambda - C(q,\dot{q})\dot{q} -G(q) - \tau_d \big)
}\tag{7.1.1}}
$$

Modelo Dinámico Inverso:

$$
\Huge{{
B(q)\ddot{q} + C(q,\dot{q})\dot{q} + G(q) + \tau_d = D(q)\tau - A^T(q)\lambda
}\tag{7.1.2}}
$$

Matrices:

<p align="center">
   <img width="770" height="361" alt="image" src="https://github.com/user-attachments/assets/303bbd42-b305-4c3c-8f41-7b3f97c7e184" />
</p>

## 7.2. Ecuaciones Lagrange-Euler
Cada robot es considerado como un conjunto de $N$ cuerpos rígidos con:

- Masa: $m_i$
- Tensor de Inercia: $I_i$
- Posición del Centro de Masas: $p_i$
- Velocidad Lineal del Centro de Masas: $v_i$
- Velocidad Angular del Centro de Masas: $w_i$
- Grados de Libertad: $q_i$

Energía Cinética:
Ecuación de elementos.

$$
\Huge{{
E_c = \frac{1}{2} * v^2 * m
}\tag{7.2.1}}
$$

Ecuación de matrices.

$$
\Huge{
k_i = \frac{1}{2} \int_{V_i} \big( \ ^0\dot{p}^T * \ ^0\dot{p}) * \rho * dV
}
$$

$$
\Huge{{
k_i = \frac{1}{2} \int_{V_i} \big[ \big( \ ^0\dot{p}_{C_i} + \ ^0 w_i \times \ ^0 [ \ ^{C_i}p] \big)^T  * \big( \ ^0 \dot{p}_{C_i} + \ ^0 w_i \times \ ^0 [ \ ^{C_i}p] \big) * \rho * dV
}\tag{7.2.2}}
$$

Esto se puede dividir en 3 ecuaciones que finalmente se quedan en 2

<p align="center">
   <img width="903" height="548" alt="image" src="https://github.com/user-attachments/assets/369c29d9-580c-45e6-97a9-ab4545ebfba5" />
</p>

Se cambia de marco de referencia

<p align="center">
   <img width="491" height="116" alt="image" src="https://github.com/user-attachments/assets/32c76e38-24d2-43af-b813-4da0f1544452" />
   <img width="461" height="93" alt="image" src="https://github.com/user-attachments/assets/a085df6c-c81b-48f3-805c-42cfa2f29e76" />
</p>

Estas velocidades se pueden realcionar con las velocidades de las articulaciones utilizando el jacobiano (solo los elementos hasta el elemento $j$).

<p align="center">
   <img width="626" height="111" alt="image" src="https://github.com/user-attachments/assets/c9d4840c-eecc-4b6c-8625-911f98975942" />
   <img width="793" height="81" alt="image" src="https://github.com/user-attachments/assets/3d4c9fda-e94a-44b8-8945-280ff8540d96" />
   <img width="541" height="70" alt="image" src="https://github.com/user-attachments/assets/b2e2d47b-88a3-4d89-878d-522784b1a34b" />
   <img width="556" height="91" alt="image" src="https://github.com/user-attachments/assets/3cfc91f4-5896-4d77-8470-1b44623cc506" />
</p>

Con el fin de calcular el tensor de inercia (Ejemplo de uno de los elementos):

<p align="center">
   <img width="330" height="114" alt="image" src="https://github.com/user-attachments/assets/868b3251-52c8-447f-b507-31dfc4ead387" />
   <img width="454" height="223" alt="image" src="https://github.com/user-attachments/assets/bc2a2e2c-5e6b-466e-9bee-e618357161f1" />
   <img width="817" height="59" alt="image" src="https://github.com/user-attachments/assets/f0f34417-992e-4cb1-819e-6b7699a7c007" />
</p>

```matlab
syms l h w x y z real
T=[z^2+y^2, -y*x, -z*x; -x*y, z^2+x^2, -z*y; -x*z, -y*z y^2+x^2]
Ia=int(int(int(T,z,0,h),y,0,l),x,0,w);
pretty(simplify(Ia))
```

Energía Potencial:
Ecuación de elementos.

$$
\Huge{{
E_p = m*g*h
}\tag{7.2.3}}
$$

Ecuación de matrices: Se considera una masa puntual en el centro de masas ($C_i$) y la gravedad es $0^G = {[0, 0, -g]}^T$

$$
\Huge{{
u_i = m_i * \ ^0 G^T * \ ^0 p_{C_i}
}\tag{7.2.4}}
$$

Sabiendo que las ecuaciones de movimiento se calculan de la siguiente manera:

<p align="center">
   <img width="845" height="167" alt="image" src="https://github.com/user-attachments/assets/9b97aa67-86c0-4df1-bdc0-a9eefb80cd75" />
</p>

### 7.2.1. Robot Manipulador

Tienen componente $K$ y $U$ por lo que $L = K - U$. $K$ depende tanto de las posiciones de los elementos como de las velocidades, sin embargo, $U$ solo depende de las posiciones.

<p align="center">
   <img width="356" height="77" alt="image" src="https://github.com/user-attachments/assets/1658ef92-435a-46b6-aca0-f982d67bc6eb" />
   <img width="354" height="104" alt="image" src="https://github.com/user-attachments/assets/2b2ccd20-f325-4571-a3de-dfa412481a0b" />
</p>

Sabiendo que $B(q)$ es una matriz cuadrada utilizamos cada fila para cada $\tau_i$

<p align="center">
   <img width="560" height="94" alt="image" src="https://github.com/user-attachments/assets/8ab4589a-5ab7-42b2-8995-11d4da0f5836" />
   <img width="848" height="88" alt="image" src="https://github.com/user-attachments/assets/d678a5f7-d37b-4cf1-9c04-81424207535a" />
   <img width="233" height="76" alt="image" src="https://github.com/user-attachments/assets/6b354e0c-8b3f-4638-a006-c630f90f4cec" />
</p>

Sabiendo que $J * \frac{dq}{dt} = \frac{dp}{dt} \rightarrow J = \frac{dp}{dq}$

<p align="center">
   <img width="480" height="79" alt="image" src="https://github.com/user-attachments/assets/495346be-4b4a-4cb4-aaaf-d6f308a3db2c" />
</p>

Finalmente:

<p align="center">
   <img width="642" height="266" alt="image" src="https://github.com/user-attachments/assets/efd9cd7d-e65b-4cbe-be44-6ba0c4ecbb9c" />
</p>

Siendo $\tau_d = J(q)^T * F$ (siendo $F$ las fuerzas aplicadas al efector final), y $F_v$ y $F_s$ las matrices de fricción.

### 7.2.2. Robot Móvil

Se mueven en el plano por lo que $U = 0 \rightarrow L = K$

<p align="center">
   <img width="832" height="323" alt="image" src="https://github.com/user-attachments/assets/c5d95cbb-3a4d-422a-9707-6d149dea8b91" />
</p>

Siendo $A(q)$ la matriz de restricciones obtenidas por $A(q) * \dot{q} = 0$

### 7.2.3. Restricciones

Estos multiplicadores ($A$ y $S$) aparecen en la ecuación cuando un sistema mecánico está sometido a restricciones que limitan sus movimientos.

En estos ejemplos se utilizará $B(q) = I_{3 \times 3}$.

Sin utilizar la matriz $A$ podríamos aplicar un torque en una dirección en la que no es posible físicamente.

$$
\huge{
\ddot{q} = \tau + A\lambda
}
$$

Si mi robot se mide por las coordenadas $q = {[x, y, \phi]}^T$ pero no se puede mover en el eje $y$, la matriz $A(q)$ será la siguiente:

$$
\huge{
A(q)=
\begin{bmatrix}
-sin(\phi) \\
cos(\phi) \\
0 
\end{bmatrix}
}
$$

Esto hará que si queremos aplicar un torque de $\tau = {[2, 5, 0]}^T$ sobre un robot con $\phi = 0$, el sistema obligue a tener un $\lambda = -5$ para que se cumpla restingir la aceleración en el eje $y$.

$$
\huge{
\ddot{q} =
\begin{bmatrix}
2 \\
5 \\
0 
\end{bmatrix}+
\begin{bmatrix}
0 \\
-5 \\
0 
\end{bmatrix}=
\begin{bmatrix}
2 \\
0 \\
0 
\end{bmatrix}
}
$$

Para prescindir de $\lambda$ se utiliza la matriz $G$ la cual en vez de seleccionar las direcciones con restricciones, selecciona las direcciones sin restricciones. Se calcula de la siguiente manera:

$$
\huge{
A(q)^T * G(q)^T = 0
}
$$

Si mi robot se mide por las coordenadas $q = {[x, y, \phi]}^T$ pero no se puede mover en el eje $y$, la matriz $G(q)$ será la siguiente:

$$
\huge{
G(q)=
\begin{bmatrix}
cos(\phi) & 0 \\
sin(\phi) & 0 \\
0 & 1 \\
\end{bmatrix}
}
$$

Esta matriz $G(q)$ cumple que $\dot{q} = G(q) * {[v, w]}^T$.

Debido a esto tenemos las siguientes ecuaciones

<p align="center">
   <img width="775" height="51" alt="image" src="https://github.com/user-attachments/assets/f3c74e1a-64a2-4af5-a450-4b210a6dda77" />
   <img width="206" height="50" alt="image" src="https://github.com/user-attachments/assets/1df5c244-0409-4280-8558-77ff138a9732" />
   <img width="533" height="159" alt="image" src="https://github.com/user-attachments/assets/b8e0ab53-3c7f-4f2a-ac52-d3e4177ea5ad" />
</p>

La matriz $S(q)$ utiliza las ecuaciones de movimiento del robot. Transforma las velocidades de las articulaciones en velocidades de las articulaciones usando estas ecuaciones las cuales restringen el movimiento del robot.

$$
\huge{
\dot{q}=
\begin{bmatrix}
cos(\phi) & 0 \\
sin(\phi) & 0 \\
0 & 1
\end{bmatrix}*
\begin{bmatrix}
v \\
w
\end{bmatrix}
}
$$

$$
\huge{
\begin{bmatrix}
v \\
w
\end{bmatrix}=
\begin{bmatrix}
\frac{r}{2} & \frac{r}{2} \\
\frac{r}{2d} & \frac{r}{-2d}
\end{bmatrix}*
\begin{bmatrix}
\dot{\theta_R} \\
\dot{\theta_L}
\end{bmatrix}
}
$$

$$
\huge{
S(q)=
\begin{bmatrix}
cos(\phi) & 0 \\
sin(\phi) & 0 \\
0 & 1
\end{bmatrix}*
\begin{bmatrix}
\frac{r}{2} & \frac{r}{2} \\
\frac{r}{2d} & \frac{r}{-2d}
\end{bmatrix}
}
$$

Su aplicación es pasar de torques a torques pero teniendo las restricciones pertinentes.



## 7.3. Práctica 2
### 7.3.1. Introducción
En esta segunda práctica se realizarña una función la cual dados ciertos parámetros del manipulador, devuelva la dinámica del mismo. Esto se simulará tanto en Matlab como en Simulink dadas unas posiciones iniciales como unas actuaciónes (torques) y se comparará con el caso de condiciones iniciales nulas.

### 7.3.2. Dinámica del Manipulador
El manipulador a utilizar tiene 2 articulaciones de rotación haciendo que sus matrices dinámicas (inercia, coriolis y centrífuga, gravedad, fricción) sean las siguientes:

<p align="center">
  <img width="922" height="402" alt="image" src="https://github.com/user-attachments/assets/e905e230-b75d-4c2e-979e-13174bfeb0c4" />
</p>

Se creará una función la cual dados los parámetros del manipulador, devuelva las velocidades y aceleraciones angulares del manipulador (como si de un espacio de estados se tratase siendo la velocidad y la posición las variables estado).

<p align="center">
   <img width="526" height="74" alt="image" src="https://github.com/user-attachments/assets/ec9590f3-6115-46d4-b0af-f37981456c3d" />
</p>

```matlab
function dx = rr_dynamics(t,x,flag,m1,m2,L1,L2,Fv,tau,g)
% x = [q1; q2; dq1; dq2]

q1  = x(1);
q2  = x(2);
dq1 = x(3);
dq2 = x(4);

c1 = cos(q1);
c2 = cos(q2);
s2 = sin(q2);
c12 = cos(q1+q2);

% B(q)
B = [
        m1*L1^2 + m2*L1^2 + 2*m2*L1*L2*c2 + m2*L2^2  ,  m2*L2^2 + m2*L2*L1*c2 ;
        m2*L2^2 + m2*L2*L1*c2                        ,  m2*L2^2            
    ];

% C(q,dq)*dq
C = [ 
            -m2*L2*L1*s2*(2*dq1 + dq2)*dq2;
            dq1^2*m2*L2*L1*s2
        ];

% G(q)
G = [ 
        (m1*c1*L1 + m2*c12*L2 + m2*c1*L1)*g;
        (m2*c12*L2)*g 
    ];

% Fv*dq
Fv_dq = Fv * [dq1; dq2];

% ddq
ddq = B \ (tau - C - G - Fv_dq);

dx = [dq1; dq2; ddq(1); ddq(2)];
end
```

### 7.3.3. Simulación de la Dinámica (Matlab)
Como se va a simular la dinámica del manipulador en varios casos se creará la siguiente función que dada la pose inicial y las actuaciones (torques) deseadas se creará la siguiente función.

```matlab
function repeticion(x0_i, tau)
    
    % Parámetros
    m1 = 5;
    m2 = 2;
    L1 = 1;  
    L2 = 0.6;
    Fv = [4.5 0; 0 3.5];
    g  = 9.8;
    Tf = 30;
    
    g2r = pi/180;
    r2g = 180/pi;
    
    % Ejecución del Problema
    [Ti,Qi] = ode45('rr_dynamics', [0 Tf], x0_i, [], m1, m2, L1, L2, Fv, tau, g);
    
    figure;

    subplot(2,1,1); % Positions
    plot(Ti,Qi(:,1)*r2g,'-',Ti,Qi(:,2)*r2g,'-.');
    legend('q1','q2');
    grid; title('Joint Positions'); xlabel('seconds'); ylabel('deg');
    
    subplot(2,1,2); % Joint velocities
    plot(Ti,Qi(:,3)*r2g,'-',Ti,Qi(:,4)*r2g,'-.');
    legend('dq1','dq2');
    grid; title('Joint Velocities'); xlabel('seconds'); ylabel('deg/s');

end
```

Esta función utiliza la función ```rr_dynamics``` que se creó en el apartado anterior: ``` [Ti,Qi] = ode45('rr_dynamics', [0 Tf], x0_i, [], m1, m2, L1, L2, Fv, tau, g); ``` y dibuja las gráficas de la velocidad y la posición.

Para distintas combinaciones de valores iniciales y entradas tenemos las siguientes respuestas:
- Torque y posición inicial a 0.

<p align="center">
   <img width="562" height="346" alt="image" src="https://github.com/user-attachments/assets/681fd361-1dff-4bad-a61e-3b521bb3555f" />
</p>

- Torque a 0 y posición inicial a 45º.

<p align="center">
   <img width="562" height="346" alt="image" src="https://github.com/user-attachments/assets/a55094fd-4162-49b5-ad2f-a4cfebfdc7e8" />
</p>

- Torque no Nulo y posición inicial a 0º.

<p align="center">
   <img width="562" height="346" alt="image" src="https://github.com/user-attachments/assets/015a21e7-2097-490c-a9a4-39406ed8ac6a" />
</p>

- Torque y posición inicial no Nulas.

<p align="center">
   <img width="562" height="346" alt="image" src="https://github.com/user-attachments/assets/a0267bb3-563d-46a6-a58f-d9a6d1d05099" />
</p>

### 7.3.4. Simulación de la Dinámica (Simulink) 
Con el fin de simular en el software "Simulink" se creará el siguiente subsistema el cual calcula la aceleración angular de las articulaciones del manipulador dadas las matrices dinámicas del mismo.

<p align="center">
   <img width="703" height="674" alt="image" src="https://github.com/user-attachments/assets/ce10c532-c96f-4c64-8b45-ce708846975e" />
</p>

Cada una de las ```Matlab Functions``` crea las matrices dinámicas del manipulador y crea el torque correspondiente de la siguiente manera:

```matlab
function invB = Calculo_invB(q)

% Entradas
c2 = cos(q(2));

% Parámetros
m1 = 5;
m2 = 2;
L1 = 1;  
L2 = 0.6;



% B(q)
B = [
        m1*L1^2 + m2*L1^2 + 2*m2*L1*L2*c2 + m2*L2^2  ,  m2*L2^2 + m2*L2*L1*c2 ;
        m2*L2^2 + m2*L2*L1*c2                        ,  m2*L2^2            
    ];

invB = inv(B);
```

```matlab
function tauG = Calculo_tauG(q)

% Entradas
c1 = cos(q(1));
c12 = cos(q(1)+q(2));

% Parámetros
m1 = 5;
m2 = 2;
L1 = 1;  
L2 = 0.6;
g  = 9.8;

% G(q)
tauG =  [ 
            (m1*c1*L1 + m2*c12*L2 + m2*c1*L1)*g;
            (m2*c12*L2)*g 
        ];
```

```matlab
function tauC = Calculo_tauG(q,dq)

% Entradas
dq1 = dq(1);
dq2 = dq(2);

s2 = sin(q(2));


% Parámetros
m2 = 2;
L1 = 1;  
L2 = 0.6;

% C(q,dq)*dq
tauC =  [ 
            -m2*L2*L1*s2*(2*dq1 + dq2)*dq2;
            dq1^2*m2*L2*L1*s2
        ];
```

```matlab
function tauF = Calculo_tauF(dq)

% Entradas
dq1 = dq(1);
dq2 = dq(2);

% Parámetros
Fv = [4.5 0; 0 3.5];

% Fv*dq
tauF = Fv * [dq1; dq2];
```

Finalmente dados unos valores arbitrarios de torque o de posiciones iniciales tenemos las mismas gráficas que en el modelo de Matlab.

- Torque y posición inicial a 0.

<p align="center">
   <img width="1288" height="426" alt="image" src="https://github.com/user-attachments/assets/b6ed4c9e-f128-4aae-a8bd-5b5e6632e2d5" />
</p>

- Torque a 0 y posición inicial a 45º.

<p align="center">
   <img width="1288" height="426" alt="image" src="https://github.com/user-attachments/assets/da28c876-cf23-4153-9960-bf5c419e999d" />
</p>

- Torque no Nulo y posición inicial a 0º.

<p align="center">
   <img width="1287" height="421" alt="image" src="https://github.com/user-attachments/assets/1d396d5b-39a6-4840-ac5e-5d40ee518f02" />
</p>

- Torque y posición inicial no Nulas.

<p align="center">
   <img width="1287" height="421" alt="image" src="https://github.com/user-attachments/assets/39c3215e-ccc3-4fc5-bef2-bfd390cec551" />
</p>

# 8. Control de Manipuladores y Robots Móviles
## 8.1. Control No Lineal de Sistemas Mecánicos

El modelo de los Manipuladores y los Robots Móviles suele ser un sistema no lineal y suele describirse de la siguiente manera:

$$
\Huge{{
H(x) * \ddot{x} + h(x, \dot{x}) = u
}\tag{8.1.1}}
$$

- $n$: es el número de articulaciones del robot.
- $[x^T, \dot{x}^T]$: es el vector ($2n \times 1) de los estados del sistema.
- $u$: es el vector ($n \times 1$) de entrada.
- $H(x)$: es una matriz ($n \times n$) positiva definida ($z^T * H(x) * z > 0$ para cualquier valor de $z$ positivo), por lo tanto invertible, que corresponde con la matriz de inercia.
- $h(x, \dot{x})$ es un vector ($n \times 1$) que incluye todo lo demás (coriolis, centrífuga, rozamientos, gravedad...)


Con el fin de cancelar la no linealidad se propone una realimentación no lineal tipo "Dinámica Inversa" o "Computed Torque".

$$
\Huge{{
\hat{H}(x) * v + \hat{h}(x, \dot{x}) = u
}\tag{8.1.2}}
$$

- $\hat{H}(x)$: estimación del modelo real ($\hat{H}(x) = H(x) + \Delta H(x)$)
- $\hat{h}(x, \dot{x})$: estimación del modelo real ($\hat{h}(x, \dot{x} = h(x, \dot{x}) + \Delta h(x, \dot{x})$)
- $v$: entrada de control que se definirá después.

Igualando las ecuaciones (8.1.1) y (8.1.2) podems obtener una expresión parecida a la siguiente.

$$
\Huge{{
\ddot{x} = v + z(x,\dot{x},v) = v + {H(x)}^{-1} * (\Delta H(x) * v + \Delta h(x, \dot{x}))
}\tag{8.1.3}}
$$

Si el modelo fuese perfecto, entonces $\Delta H = 0$ y $\Delta h = 0$ por lo que $\ddot{x} = v$. Sin embargo, en el caso contrario $z$ actúa como un término perturbador no lineal.

En el caso de que queramos seguir una trayectoria ($x_d, \dot{x_d}, \ddot{x_d}$), se propone elegir $v = \ddot{x} + w(e)$ siendo $w(e)$ una ley correctora que se diseñará para que el error tienda a cero.

$$
\Huge{
e =
\begin{pmatrix}
x_d - x \\
\dot{x_d} - \dot{x}
\end{pmatrix}}
$$

Para obtener la derivada del error sabemos los siguiente:

- $e_1 = x_d - x$: su derivada es $\dot{x_d} - \dot{x} = e_2$
- $e_2 = \dot{x_d} - \dot{x}$: su derivada es $\ddot{x_d} - \ddot{x}$. Sabiendo que $v = \ddot{x} + w(e)$  y $\ddot{x} = v + z(x,\dot{x},v)$ tenemos que $\ddot{x} = \ddot{x_d} + w(e) + z$ por lo que $\dot{e_2} = -w(e) - z$.

$$
\Huge{{
\dot{e} =
\begin{pmatrix}
0 & I \\
0 & 0
\end{pmatrix}
*e -
\begin{pmatrix}
0 \\
I
\end{pmatrix}
*w(e) -
\begin{pmatrix}
0 \\
I
\end{pmatrix}*z
}\tag{8.1.4}}
= F * e - G * w(e) - G * z
$$

En el caso de que el modelo sea perfecto ($z = 0$), se elige la opción más simple (control PD) donde $w(e) = -K_P * e_1 - K_D * e_2$. Sabiendo esto podemos reescribir la ecuación (8.1.4) como 

$$
\Huge{{
\dot{e} =
\begin{pmatrix}
0 & I \\
-K_P & -K_D
\end{pmatrix}
*e
= A * e
}\tag{8.1.5}}
$$

Cuando hay incertidumbre ($z \neq 0$) pasamos a una ecuación de error no lineal $\dot{e} = Ae + k(e)$
- $A$: es la parte lineal deseada
- $k(e)$: agrupa lo no lineal (el efecto de $z$ más cualquier término extra que se meta).

El métdo directo de Lyapunov dice cuando el sistema es globalmente (en todo su dominio) asintóticamente estable (va a haber un momento en el que $e(\infty) \rightarrow 0$)

Esto lo hace utilizando la función de energía de Lyapunov $V(e)$ la cual debe cumplir las siguientes ecuaciones e inecuaciones para ser una función de Lyapunov.

- $V(e) > 0$ si $e \neq 0$: energía positiva.
- $V(e) = 0$ si $e = 0$
- $\dot{V}(e) < 0$ si $e \neq 0$: energía decrece.
- $V(e) \rightarrow \infty$ cuando $e \rightarrow \infty$.

Un candidato típico de la función de Lyapunov es la siguiente:
- $V(e) = e^T * Q * e$.
- $\dot{V}(e) = 2e^T*Q*f(e)$: Siendo $\dot{e} = f(e)$

Como $\dot{e} = Ae + k(e)$ entonces:

- $\dot{V}(e) = 2e^T*Q*\dot{e} = \dot{e}^T*Q*e + e^T*Q*\dot{e} = (Ae + k(e))^T*Q*e + e^T*Q*(Ae + k(e)) = e^T (A^T*Q + Q*A) e + 2e^T*Q*k(e)$

Esto divide la ecuación en una parte lineal ($e^T (A^T*Q + Q*A)$) y una parte no lineal ($2e^T*Q*k(e)$)

Se intenta que el término lineal sea "bonito" con una ecuación de Lyapunov

- $(A^T*Q + Q*A) = -P$ obligando que $P = P^T$

Si por ejemplo obligamos a que $P = I$, obtendremos una $Q$ que satisfaga la ecuación anterior.

Finalmente obtendremos $\dot{V}(e) = e^T * P * e + 2e^T*Q*k(e)$. El usuario puede elegir un valor arbitrario de $P$, de $A$, e incluso de parte de $k(e)$ (aunque otra parte sea debido al modelo). Dependiendo de estos valores podremos obtener 3 inecuaciones distintas (ya que $k(e)$ puede tener funciones no lineales que estén actotadas como $tanh(e_i)$ o inecuaciones internas). 

- Si $\dot{V} \geq 0$ o $\dot{V} > 0$: No es función de Lyapunov por lo que no es globalmente asintóticamente estable.
- Si $\dot{V} < 0$: Es función de Lyapunov por lo que es globalmente asintóticamente estable.
- Si $\dot{V} \leq 0$: Se tendrá que utilizar el Teorema de LaSalle para comprobar si es globalmente asintóticamente estable.

Pueden existir ecuaciónes $\dot{V}$ en las cuales la función depende de una perturbación $\alpha$ la cual dependiendo de su valor se encuentre en una u otra inecuación. Esto hace que aunque sea asintóticamente estable, no sea global (Habrá estabilidad dependiendo de la perturbación).

El Teorema de LaSalle dice que en el caso de $\dot{V} \leq 0$ puede que el sistema converja a $e = 0$ o a otro punto $e = a$.
- $\dot{V}(e) = -e^2_2 \leq 0$: Aunque $\dot{V}(e) = 0$, el valor de $e_1$ puede no ser 0, por lo que $V(e) \neq 0$ pero no se moverá ya que $\dot{V}(e) = 0$. 
- $\dot{e_1} = e_2$ y $\dot{e_2} = -e_1$: Oblgiga 100% a que si $\dot{e} = 0 \rightarrow e = 0$.

## 8.2. Práctica 3
### 8.2.1. Introducción
En esta prática se realizará el control de la velocidad y de la posición de una articulación dados unos parámetros requeridos. Para el control se utilizará el siguiente diagrama de bloques el cual representa tanto el funcionamiento de la articulación, como el modelo del motor eléctrico (con su resistencia y sus constantes de proporcionalidad), como las ganancias del controlador.

<p align="center">
   <img width="758" height="294" alt="image" src="https://github.com/user-attachments/assets/8fdf830b-c8c7-4828-955c-8a19eeb89214" />
</p>

Finalmente, utilizando el diagrama de bloques anterior, se realiza el control en el espacio de estados.

### 8.2.2. Espacio de Estados

El espacio de estados obtenido es el siguiente:

<p align="center">
   <img width="747" height="108" alt="image" src="https://github.com/user-attachments/assets/4e997440-d80c-4785-8598-d4757fcc45b8" />
</p>

```matlab
A=[0 1 0;-Kv*Tv*kt*kTV*Kp/Ra/J -(kv*kt+Kv*Tv*kt*kTV)/Ra/J kt*Kv/Ra/J;-kTP*Kp -kTV 0];
B=[0 0;-1/J Kv*Tv*kt*Kp/Ra/J;0 Kp];
C=[1 0 0;0 1 0]; % Salida = [theta, theta_dot]
D=[0 0; 0 0];
```

El cual está formado tanto por parámetros del controlador (```Kv```, ```Kp``` y ```Tv```) como por parámetros físicos de la articulación (```J```, ```Ra```, ```kt``` y ```kv```).

Las constantes del controlador se calculan de la siguiente manera:

<p align="center">
   <img width="348" height="73" alt="image" src="https://github.com/user-attachments/assets/46f83a60-7b9e-4442-90de-c2dd1576acba" />
</p>

```matlab
Kv=(2*shi*wn*kv)/kTV; % Ganancia de velocidad.

Kp=(wn^2*kv)/(kTP*Kv); % Ganancia de posición.

Tv=(Ra*J)/(kv*kt); % Cero del controlador.
```

Estas constantes a su vez están formadas por ciertos parámetros (```shi```, ```wn```, ```kTP``` y ```kTV```) los cuales provienen tanto de la realimentación del diagrama de bloques como de la igualación del diagrama de bloques con un sistema de segundo orden.

A continuación se muestran todos los parámetros a utilizar dados por el enunciado.
```matlab
% Control

shi=0.4; % Coefficiente Amortiguamiento
wn=20; % Frecuencia Natural. 

% Sistema

J=6; % Inercia.
Ra=0.3; % Resistencia de la armadura del motor.
kt=0.5; % Constante tensión-par.
kv=0.5; % Constante de fuerza contraelectromotriz.

% Realimentaciones

kTP=1; % Ganancia en la realimentación de la posición.
kTV=1; % Ganancia en la realimentación de la velocidad.
```

### 8.2.3. Simulacines

Finalmente se realizan las simulaciones para comprobar el correcto funcionamiento de la articulación. 

Se comenzará realizando un "Step" al Espacio de Estados creado en el apartado anterior.

<p align="center">
   <img width="1250" height="518" alt="image" src="https://github.com/user-attachments/assets/b08aa19e-3771-45ef-8ce2-ec5ef2bc7333" />
</p>

Se observará como hay 4 figuras al realizar el "Step" debido a que hay 2 entradas (perturbación ```Tp``` y posición deseada ```theta_r```), mostradas en las columnas, y dos salidas (```theta``` y ```theta_dot```), mostradas en las filas.

Sabiendo esto se comprueba como al realizar un "Step" en la perturbación, la posición tiene un error final de aproximadamente $-0.00039$ y la velocidad empieza con un valor negativo pero tiende a $0$ al final. 

Por otro lado, al realizar un "Step" en la posición deseada se observa como la posición llega a lo requerido con una sobreoscilación de $SO = e^{-\frac{\zeta * pi}{\sqrt{1-\zeta^2}}} = 0.2538$ (como se pidió en un principio) y cómo la velocidad asciende al principio pero tiende a 0 (se estabiliza).

Por otro lado se pedirá que la articulación siga una trayectoria pedida (utilzando un polinomio cúbico en posición) desde $0 rad$ hasta $pi/6 rad$ en $3 seg$.

La entrada al sistema será tanto la posición querida dada por el polinomio cúbico como la perturbación, debido a eso este es el código.

```matlab
% Parámetros
q0 = [0 , 0];  
qf = [pi/6 , 0];

tf = 3;
res = 0.1;      % Resolución de la trayectoria (cada punto a 0.1s)

% Entradas
[T,W]=cubica([0,0],[pi/6,0],3,0.1);   % Tiempos y Trayectoria de cada Tiempo

Upert1 =[150*rand(size(W,2),1),W(1,:)'];    % tau_p = rand y \theta_r = trayectoria
Upert2 =[150*ones(size(W,2),1),W(1,:)'];    % tau_p = 150 y \theta_r = trayectoria
U =[zeros(size(W,2),1),W(1,:)'];    % tau_p = 0 y \theta_r = trayectoria

% Simulación
[Y,T]=lsim(G,U,T);
[Ypert1,T]=lsim(G,Upert1,T);
[Ypert2,T]=lsim(G,Upert2,T);
plot(T,W(1,:),'-',T,Y(:,1)','-*',T,Ypert1(:,1)','-.',T,Ypert2(:,1)','-.')
xlabel('Tiempo (s)');
ylabel('Espacio (rad)');
grid
legend('Planificada','SinPert','ConPertRand','ConPertConst');
```

<p align="center">
   <img width="595" height="269" alt="image" src="https://github.com/user-attachments/assets/bf746401-07c4-4132-85a8-3292822dd349" />
</p>

Se puede comprobar como al no tener perturbación (línea naranja con estrellas) sigue prácticamente la misma trayectoria que la deseada (línea azul). Sin embargo, al actuar con perturbaciones, la articulación sigue la trayectoria desplazándose cierto valor sobre la trayectoria deseada.