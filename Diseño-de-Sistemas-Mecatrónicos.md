# Índice

- [0. Tutoriales](#0-Tutoriales)
   - [0.1. Matlab Onramp](#01-Matlab-Onramp)
   - [0.2. Simulink Onramp](#02-Simulink-Onramp)

- [1. Introducción al Modelado](#1-Introducción-al-Modelado)
   - [1.1. Definiciones](#11-Definiciones)
   - [1.2. Topología del Modelado](#12-Topología-del-Modelado)
   - [1.3. Sistemas Eléctricos](#13-Sistemas-Eléctricos)
   - [1.4. Sistemas Mecánicos](#14-Sistemas-Mecánicos)
   - [1.5. Sistemas Electromecánicos](#15-Sistemas-Electromecánicos)

- [3. Construcción de un Modelo Físico en SIMSCAPE](#3-Construcción-de-un-Modelo-Físico-en-SIMSCAPE)
    - [3.1. Reglas Generales](#31-Reglas-Generales)
    - [3.2. Modelo Físico](#32-Modelo-Físico)
    - [3.3. Diseño de Bloques con Simscape Language](#33-Diseño-de-Bloques-con-Simscape-Language)
    - [3.4. Modelo Eléctrico](#34-Modelo-Eléctrico)

- [4. Linealización de Sistemas](#4-Linealizaciónde-Sistemas)
   - [4.1. Ventajas e Inconvenientes](#41-Ventajas-e-Inconvenientes)
   - [4.2. Linealización por Series de Taylor](#42-Linealización-por-Series-de-Taylor)
   - [4.3. Linealización por Espacio de Estados](#43-Linealización-por-Espacio-de-Estados)
   - [4.4. Linealización con Simulink](#44-Linealización-con-Simulink)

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

# 3. Construcción de un Modelo Físico en SIMSCAPE
## 3.1. Reglas Generales
### 3.1.1. Pasos
- 1. Crear Modelo Simscape.
- 2. Montaje de la Red.
- 3. Ajuste de Parámetros de cada Bloque de la Red.
- 4. Incorporación de Fuentes.
- 5. Incorporación de Sensores.
- 6. Conexión a Simulink mediante Bloques de Interfaz.
- 7. Simulación del Modelo y Presentación de Resultados

### 3.1.2. Consideraciones Previas
Los diagramas Simscape imitan la disposición de un sistema físico. Se agregan los bloques de las librerías Simscape y se conectan en una red física. Las líneas que conectan los bloques representan las ocnexiones físicas entre componentes del sistema real.

<p align="center">
   <img width="700"  alt="image" src="https://github.com/user-attachments/assets/7a73d034-7aa8-429a-9531-06966e3d9166" />
</p>

Para cada dominio (traslacional, rotacional, eléctrico...) es necesario poner mínimo una referencia.
<p align="center">
   <img height="230" alt="image" src="https://github.com/user-attachments/assets/6c93b557-daca-4c51-a254-a9cc6e8211ab" />
   <img height="230" alt="image" src="https://github.com/user-attachments/assets/1583b3a2-5e78-4189-bdcf-24793f1abeaa" />
</p>

### 3.1.3. Conexión Simulink - Simscape
- Para abrir Simscape desde Matlab, utiliza el comando ```ssc_new``` en el "Command Window" con el fin de asegurarse a utilizar la configuración por defecto recomendada.
- Las ecuaciones de Simscape se resuelven simultáneamente, sin embargo, las de Simulink se resuelven de forma secuencial.
- Los bloques de interfaz que manejan la conexión entre ambos mundos son el ```Simulink-PS Converter``` y el ```PS-Simulink Converter```.

<p align="center">
   <img height="150" alt="image" src="https://github.com/user-attachments/assets/ecd564f8-6a2d-4d32-a7e4-d0bc9c3eed81" />
</p>

## 3.2. Modelo Físico
### 3.2.1. Montaje de la Red
Para obtener los bloques necesarios: Abra _Library Browser >> Simscape >> Foundation Library >> Mechanical >> Traslational Elements_.

<p align="center">
   <img height="120" alt="image" src="https://github.com/user-attachments/assets/b329b5ef-8a15-438a-a9a2-2335c4c4dd19" />
   <img height="200" alt="image" src="https://github.com/user-attachments/assets/438b12e0-b3aa-48cc-bbee-ce533acb11c4" />
</p>

Aquí se pueden encontrar los siguientes bloques.

<p align="center">
   <img  height="90" alt="image" src="https://github.com/user-attachments/assets/3c412987-e589-4a35-83ab-e6064bbb19f5" />
</p>

Estos bloques se pueden colocar en Simulink. Al igual que cualquier bloque de Simulink, se puede rotar con ```Ctrl + R```. En [este ejemplo](https://github.com/IvanCS-Chenfu/Master/blob/main/3.%20Construcci%C3%B3n%20de%20un%20Modelo%20F%C3%ADsico%20en%20SIMSCAPE/Modelo_Fisico.slx) se unirán los bloques como se ve en la siguiente imagen. Para que funcione el modelo, será necesario implementar el bloque ```Solver Configuration``` (este bloque se puede poner en cualquier parte de la red).

<p align="center">
   <img height="230" alt="image" src="https://github.com/user-attachments/assets/2e6e373f-c524-4c78-a977-7571582e7161" />
</p>

Cada bloque de Simscape puede modificar sus valores clicando dos veces sobre él. Por ejemplo, en el bloque de ```Mass``` podemos cambiar el valor de la masa, los valores iniciales y los valores nominales.

<p align="center">
   <img height="275" alt="image" src="https://github.com/user-attachments/assets/c217a0b3-9fc5-484a-b9a3-47b948f7fe2a" />
</p>

### 3.2.2. Incorporación de Fuentes
Para obtener los bloques necesarios: Abra _Library Browser >> Simscape >> Foundation Library >> Mechanical >> Mechanical Sources_.

<p align="center">
   <img height="120" alt="image" src="https://github.com/user-attachments/assets/b329b5ef-8a15-438a-a9a2-2335c4c4dd19" />
   <img height="130" alt="image" src="https://github.com/user-attachments/assets/c161ad02-0dbd-4fa5-ba02-127f3a941712" />
</p>

Aquí se pueden encontrar los siguientes bloques.

<p align="center">
   <img height="80" alt="image" src="https://github.com/user-attachments/assets/edf1f003-ee0b-4db3-af63-0a4f0dfec4b4" />
</p>

En [este ejemplo](https://github.com/IvanCS-Chenfu/Master/blob/main/3.%20Construcci%C3%B3n%20de%20un%20Modelo%20F%C3%ADsico%20en%20SIMSCAPE/Modelo_Fisico.slx) añadiremos el bloque ```Ideal Force Source```. Este bloque aplicará una fuerza al sistema. Esta fuerza es aplicada desde algún sitio, como en nuestro ejemplo queremos aplicar una fuerza externa, pondremos el bloque ```Mechanical Traslational Reference``` como referencia.

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/9ec06f3b-95ee-4694-bf75-ef8c3783cb05" />
</p>

### 3.2.3. Incorporación de Sensores
Para obtener los bloques necesarios: Abra _Library Browser >> Simscape >> Foundation Library >> Mechanical >> Mechanical Sensors_.

<p align="center">
   <img height="120" alt="image" src="https://github.com/user-attachments/assets/b329b5ef-8a15-438a-a9a2-2335c4c4dd19" />
   <img height="125" alt="image" src="https://github.com/user-attachments/assets/03fa6b1d-6286-4ee3-94af-4c88d640dc1a" />
</p>

Aquí se pueden encontrar los siguientes bloques.

<p align="center">
   <img  height="80" alt="image" src="https://github.com/user-attachments/assets/e49b3782-c01c-4cad-9a56-a1b6eb406312" />
</p>

En [este ejemplo](https://github.com/IvanCS-Chenfu/Master/blob/main/3.%20Construcci%C3%B3n%20de%20un%20Modelo%20F%C3%ADsico%20en%20SIMSCAPE/Modelo_Fisico.slx) añadiremos el bloque ```Ideal Traslational Motion Sensor```. Este bloque medirá la distancia  entre dos bloques. Como en nuestro ejemplo queremos medir la distancia respecto a la referencia, pondremos el bloque ```Mechanical Traslational Reference``` como referencia.

<p align="center">
   <img height="300" alt="image" src="https://github.com/user-attachments/assets/37d04704-f200-4be4-8dd0-482785851d13" />
</p>

### 3.2.4. Conexión a Simulink mediante Bloques de Interfaz

Como hemos comentado antes, los bloques de interfaz que manejan la conexión entre ambos mundos son el ```Simulink-PS Converter``` y el ```PS-Simulink Converter```.

<p align="center">
   <img height="400" alt="image" src="https://github.com/user-attachments/assets/60fab546-7e92-4e78-83e6-32a8b3c9e005" />
</p>

Simulink trabaja con unidades y Simscape con magnitudas, en cuanto a la interfaz ```Simulink-PS Convertes``` deberemos poner en que tipo de magnitud deberemos convertir las unidades dadas por Simulink.

<p align="center">
   <img height="220" alt="image" src="https://github.com/user-attachments/assets/2dc2706d-f3fe-483e-a955-b9a0a478488c" />
</p>

### 3.2.5. Simulación del Modelo y Presentación de Resultados
Activamos el modelo presionando el botón ```Run``` de Simulink.

Finalmente vemos los resultados en el ```Scope```.

<p align="center">
   <img height="350" alt="image" src="https://github.com/user-attachments/assets/6b408da3-d67d-46d6-83a2-6ae3a701c70c" />
</p>

Si tras realizar la simulación en Simulink accedemos a _SIMULATION >> REVIEW RESULTS >> Simscape Results_, veremos todos los datos de cada bloque Simscape.

<p align="center">
   <img height="80" alt="image" src="https://github.com/user-attachments/assets/690ab276-6738-4bf7-95df-3e9027e65611" />
</p>

## 3.3. Diseño de Bloques con Simscape Language
### 3.3.1. Introducción
Simscape Language permite crear componentes personalizados mediante programación en formato texto (incluyendo parametrización de datos, definición de conexiones físicas y reglas mediante ecuaciones).

Se pueden reutilizar definiciones de dominios fisicos dadas por Simscape (traslacional, rotacional, eléctrico...) o puede añadir propios dominios y proporcional bilbiotecas de componentes para estos dominios.

### 3.3.2. Creación Archivo Normal

Estos archivos se crearán escribiendo ```sscnewfile('<NOMBRE_ARCHIVO>')``` en el Command Window.

```matlab
component NOMBRE_ARCHIVO
% Simple Simscape component

    parameters
       % Add parameters here
       % p = { value , 'unit' }; % Parameter name
    end
    
    nodes
       % A = package_name.domain_name; % A:left
       % B = package_name.domain_name; % B:right
    end
    
    variables
       % x = { value , 'unit' }; % Through variable name
       % y = { value , 'unit' }; % Across variable name
    end
    
    branches
       % x : A.x -> B.x;
    end
    
    equations
       % Add equations here
       % y == A.y - B.y;
       % x == fcn(y);
    end

end
```

- Sección _component_: Se escribe el nombre del componente. En [este ejemplo](https://github.com/IvanCS-Chenfu/Master/blob/main/3.%20Construcci%C3%B3n%20de%20un%20Modelo%20F%C3%ADsico%20en%20SIMSCAPE/Spring.ssc) ```Spring```

- Sección _parameters_: Listado de los parámetros usados por el componente. El comentario a la derecha ```Parameter name``` dice el nombre del parámetro en el formulario. En [este ejemplo](https://github.com/IvanCS-Chenfu/Master/blob/main/3.%20Construcci%C3%B3n%20de%20un%20Modelo%20F%C3%ADsico%20en%20SIMSCAPE/Spring.ssc) ponen la constante de elasticidad junto a su valor y a su magnitud ```k = {10, 'N*m/rad'}```.

- Sección _nodes_: Dominio físico de cada conector del componente. El comentario ```A:left``` o ```B:right``` define la etiqueta y donde se encontrará las terminales en el bloque (pueden ser ```top``` y ```bottom``` también. En [este ejemplo](https://github.com/IvanCS-Chenfu/Master/blob/main/3.%20Construcci%C3%B3n%20de%20un%20Modelo%20F%C3%ADsico%20en%20SIMSCAPE/Spring.ssc) ```foundation.mechanical.rotational.rotational``` significa que pertenecen al dominio rotacional.

- Sección _variables_: Descripción de los nombres de las variables de tipo ```through``` y ```across```. El comentario define el nombre y el tipo de variable. En [este ejemplo](https://github.com/IvanCS-Chenfu/Master/blob/main/3.%20Construcci%C3%B3n%20de%20un%20Modelo%20F%C3%ADsico%20en%20SIMSCAPE/Spring.ssc) se inicializan las variables y se dicen el tipo magnitud de cada una.

- Sección _branches_: Relación entre las variables de tipo ```through``` y los nodos. En [este ejemplo](https://github.com/IvanCS-Chenfu/Master/blob/main/3.%20Construcci%C3%B3n%20de%20un%20Modelo%20F%C3%ADsico%20en%20SIMSCAPE/Spring.ssc) el torque ```t``` pasa del nodo ```r``` a ```c```.

- Sección _equations_: Reglas físicas en función de las variables y parámetros del componente. En [este ejemplo](https://github.com/IvanCS-Chenfu/Master/blob/main/3.%20Construcci%C3%B3n%20de%20un%20Modelo%20F%C3%ADsico%20en%20SIMSCAPE/Spring.ssc) pasa lo siguiente:
   - Regla ```assert``` devuelve un error si no se cumple la condición interna ```k>0```.
   - Ecuación ```w == r.w-c.w``` establece la velocidad angular del mueble como la diferencia entre ambos nodos.
   - Ecuación ```w = theta.der``` establece ```w``` como la derivada de ```theta```.
   - Eciación ```t == k * theta``` calcula el par del muelle aplicado.

Para aplicarlo en Simscape abra _Library Browser >> Simscape >> Utilities_ y añadir el path del archivo ```.ssc```.

<p align="center">
   <img height="100" alt="image" src="https://github.com/user-attachments/assets/0517772b-f46f-4ff3-8b33-5887761472ff" />
   <img height="100" alt="image" src="https://github.com/user-attachments/assets/0776d410-a7a0-4fc5-89b0-75921205ea82" />
</p>

### 3.3.3. Creación Archivo No Flow
Algunos componentes no son atravesados por ningún flujo real (como los sensores) por lo que resulta innecesario declarar una variable through.

```matlab
component voltage_sensor

   outputs
   V = { 0.0, 'V’ }; % V: bottom
   end

   nodes
   p = foundation.electrical.electrical; % +: top
   n = foundation.electrical.electrical; % -: bottom
   end

   variables
   v1 = { 0, ‘V' };
   end

   equations
   v1 == p.v – n.v;
   V == v1;
   end

end
```
- Sección _outpts_: Se muestra el valor de salida junto a su valor inicial y su magnitud.
- Sección _variables_: No hace falta poner los tipos ya que todas las variables son de tipo Across.
- Sección _ecuations_: La resta entre el voltaje entre los dos nodos es ```v1``` que será igual al voltaje de salida ```V```.

### 3.3.4. Añadir varios Componentes 
Dentro de un mismo archivo ```.ssc``` puedes obtener componentes ya creados por Simscape y conectarlos.

En este ejemplo conectaremos en serie una resistencia y un inductor.

<p align="center">
   <img height="80" alt="image" src="https://github.com/user-attachments/assets/61b8093e-7fdb-4aba-9de9-cca85c10fd0e" />
</p>

```matlab
component circuito_rl

   parameters
   r = { 100.0, ‘Ohm’ }; % Resistor
   l = { 1e-2, ‘H’ }; % Inductor
   end

   nodes
   p = foundation.electrical.electrical; % +: left
   n = foundation.electrical.electrical; % -: right
   end

   components(ExternalAccess=observe)
   rc = foundation.electrical.elements.resistor(R = r);
   rl = foundation.electrical.elements.inductor(l = l);
   end

   connections
   connect(p, rc.p);
   connect(rc.n, rl.p);
   connect(rl.n, n);
   end
end
```
- Sección _components_: Creamos la resistencia y el inductor a partir de componentes ya existentes.
- Sección _connections_: Conecta dos nodos de distintos componentes. En este ejemplo ```p``` con el nodo ```p``` del componente ```rc```, el nodo ```n``` del componente ```rc``` con el nodo ```p``` del componente ```rl``` y el nodo ```n``` del componente ```rl``` con ```n```.

## 3.4. Modelo Eléctrico


# 4. Linealización de Sistemas
## 4.1. Ventajas e Inconvenientes
Todas las variables de los sistemas lineales mantienen una relación lineal entre ellas y tienen una propiedad de linealidad.

<p align="center">
   <img width="295" height="182" alt="image" src="https://github.com/user-attachments/assets/4de2bed3-c1cf-4143-b6d3-f0fac7669928" />
   <img width="787" height="160" alt="image" src="https://github.com/user-attachments/assets/0d174902-30fe-4af1-b734-db854f41f859" />
</p>

Sin embargo, las variables de los sistemas no lineales no guardan esa relacion entre algunas de sus variables.

<p align="center">
   <img width="287" height="171" alt="image" src="https://github.com/user-attachments/assets/cc8965cc-17e2-4b5c-bff9-ee5d90192dc5" />
</p>

En Ingeniería se trabaja en torno a lo que se llama punto de operación. En el entorno de ese punto se puede aproximar de manera razonable por sistemas lineales. Alejarse de dicho punto puede hacer que no se pueda volver al punto de operación debido a la linealización (el dominio real puede tener cambios bruscos y discontinuidades mientras que el linealizado no). Lo más adecuado es linealizar el sistema lejos de cualquier discontinuidad. Lo mejor para descartar un punto es linealizar en puntos cercanos y ver si los resultados son muy diferentes, si es así el punto de operación es fuertemente no lineal o discontinuo (mejor no utilizar).

- Características de la Linealización: Habrá un modelo distinto para cada puntos y cada modelo solo será válido para pequeñas variaciones alrededor del punto. Las variables quedan referidas a un sistema de ejes centrados en el punto de operación.

- Ventajas: Elimina las no linealidades de las ecuaciones.

- Desventajas: Hay errores de cálculo fuera del punto de operación. Hay tantas aproximaciones lineales como puntos de operación.


## 4.2. Linealización por Series de Taylor
En esta parte se irá comentando la teoría mientras se realiza un ejemplo.
$$
\Huge
{{
F_{em} - G = Mx^{''}
}\tag{4.2.1}}
$$

Teoría: En el caso de un sistema estático cuyo modelo es representado por una función $F$ no lineal se aplicará el método de perturbaciones considerando cada punto $p$ como la suma del punto de operación mas una perturbación $p = p_0 + \delta p$.

$$
\Huge
{{
F(x,x^{''},i) = k \frac{i^2}{x^2} - Mg - Mx^{''} = 0
}\tag{4.2.2}}
$$

Quiero linealizar sobre el punto en reposo $p_0 = (x_0, x^{''}_0, i_0)$ donde $x^{''}_0 = 0$ (ya que es un punto en reposo).

$$
\Huge
{{
k \frac{i^2_0}{x^2_0} - Mg - Mx^{''}_0 = 0 \rightarrow i_0 = \sqrt{{\frac{Mg}{k}}}x_0 \rightarrow p_0 = (x_0, 0, \sqrt{{\frac{Mg}{k}}}x_0)
}\tag{4.2.3}}
$$

Teoría: Utilizamos la serie de Taylor solo con el término de la primera derivada (aproximación tangente) obteniendo $F(p) = F(p_0 + \delta p) \approx F(p_0) + F^'(p_0) \delta p$. Las variables dentro de $p$ pueden ser distintas ($x$ y $i$) e incluso derivadas de otras ($x$ y $x^{''}$).

Linealizamos $F(x,x^{''},i)$ en torno a $p_0$.

$$
\Huge
{{
F(x,x^{''},i) - F(x_0,x^{''}_0,i_0) \approx  \delta x \frac{\partial F}{\partial x}\Big|_{p=p_0} + \delta x^{''} \frac{\partial F}{\partial x^{''}}\Big|_{p=p_0} + \delta i \frac{\partial F}{\partial i}\Big|_{p=p_0} = 0 \rightarrow -2k \frac{i^2_0}{x^3_0} \delta x - M \delta x^{''} + 2k \frac{i_0}{x^2_0} \delta i = 0
}\tag{4.2.4}}
$$

Sabiendo que $\delta x = x - x_0$, que $\delta x^{''} = x^{''} - x^{''}_0 = x^{''}$ y que $\delta i = i - i_0$ tenemos la ecuación $F(x,x^{''},i)$ linealizada.

$$
\Huge
{
-2k \frac{i^2_0}{x^3_0} x + 2k \frac{i^2_0}{x^2_0} - M \delta x^{''} + 2k \frac{i_0}{x^2_0} i - 2k \frac{i_0^2}{x^2_0} = 0
}
$$

$$
\Huge
{
-2k \frac{i^2_0}{x^3_0} x - M \delta x^{''} + 2k \frac{i_0}{x^2_0} i} = 0
}\tag{4.2.5}}
$$

## 4.3. Linealización por Espacio de Estados
Teniendo las ecuaciones $4.2.2$ y la $4.3.1$ tenemos las variables de estados siguientes: $x_1 = x$, $x_2 = \dot{x_1}$, $x_3 = i$, $u = e$ y $y = x_1$.

$$
\Huge
{{
e = Ri + Li^'
}\tag{4.3.1}}
$$

Teoría: El espacio de estados se muestra de la siguiente forma:

$$
\Huge
{{
f = \frac{dx}{dt} = Ax + Bu
}\tag{4.3.2}}
$$
$$
\Huge
{{
h = y = Cx + Du
}\tag{4.3.3}}
$$

Las ecuaciones que tratan estas variables de estado son las siguientes:

$$
\Huge
{
f_1 = \dot{x_1} = x_2
}
$$
$$
\Huge
{
f_2 = \dot{x_2} = \frac{k}{M} \frac{x^2_3}{x^2_1}-g
}
$$
$$
\Huge
{
f_3 = \dot{x_3} = -\frac{k}{M} x_3 + \frac{1}{L} u 
}
$$
$$
\Huge
{
h = x_1
}
$$

En los puntos de equilibrio $p_e$, todos las ecuaciones $f_i = 0$. Entonces: $x_2e = 0$, $\frac{x_3e}{x_1e} = \sqrt{\frac{Mg}{k}}$ y $u_e = R x_3e$.

Teoría: Finalmente, creo las nuevas matrices del espacio de estados utilizando la linealización por Series de Taylor.

$$
\Huge
{{
A =
\begin{bmatrix}
\frac{\partial f_1}{\partial x_1} & \frac{\partial f_1}{\partial x_2} & \frac{\partial f_1}{\partial x_3} \\
\frac{\partial f_2}{\partial x_1} & \frac{\partial f_2}{\partial x_2} & \frac{\partial f_3}{\partial x_3} \\
\frac{\partial f_3}{\partial x_1} & \frac{\partial f_3}{\partial x_2} & \frac{\partial f_3}{\partial x_3}
\end{bmatrix}\Big|_{p=p_e}
}\tag{4.3.4}}
$$

$$
\Huge
{{
B =
\begin{bmatrix}
\frac{\partial f_1}{\partial u} \\
\frac{\partial f_2}{\partial u} \\
\frac{\partial f_3}{\partial u}
\end{bmatrix}\Big|_{p=p_e}
}\tag{4.3.5}}
$$

$$
\Huge
{{
C =
\begin{bmatrix} 
\frac{\partial h}{\partial x_1} & \frac{\partial h}{\partial x_2} & \frac{\partial h}{\partial x_3}
\end{bmatrix}\Big|_{p=p_e}
}\tag{4.3.6}}
$$

$$
\Huge
{{
D =
\begin{bmatrix} 
\frac{\partial h}{\partial u}
\end{bmatrix}\Big|_{p=p_e}
}\tag{4.3.7}}
$$

Tras realizar la linealización mediante Series de Taylor, las variables que queden sueltas serán los valores del punto de operación $p_0$ queridos.
## 4.4. Linealización con Simulink