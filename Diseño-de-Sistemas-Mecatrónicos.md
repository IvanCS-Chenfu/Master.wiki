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

- [5. Trabajo Manipulador RRR](#5-Trabajo-Manipulador-RRR)
   - [5.1. Introducción](#51-Introducción)
   - [5.2. Modelo Simscape Multibody del Robot](#52-Modelo-Simscape-Multibody-del-Robot)
   - [5.3. Motores](#53-Motores)
   - [5.4. Resultados](#54-Resultados)
   - [5.5. Conclusiones](#55-Conclusiones)

- [6. Electrónica](#6-Electrónica)

- [7. Modelado de Sistemas Fotovoltaicos](#7-Modelado-de-Sistemas-Fotovoltaicos)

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
Clasificación I:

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
    - Implementar el modelo con ciertos supuestos de abstracción.
    - Se necesitan paradigmas de modeloado que permitan el modelado multidominio (Modelado basado en energía: formalismo LAGRANGE. Modelado basado en puertos (redes KIRCHHOFF).

Clasificación II:
- Modelos Mentales: Son los propios de las personas (imprecisos, difíciles de comunicar y borrosos).
- Modelos Físicos: Costosos en tiempo y dinero.
   - Modelos Estáticos: A escala o de imitación.
   - Modelos Dinámicos: Analogías o prototipos.
- Modelos Simbólicos:
   - No Matemáticos: Ligüísticos (verbales o escritos), o gráficos y esquemáticos (mapas, diagramas de flujo...)
   - Matemáticos: relaciones entre distintas variables del sistema a modelar (ecuaciones).

Clasificación III:
- Modelos de Sistemas Matemáticos
   - Base General: Ecuaciones algebraicas diferenciales (DAE). Más general, resultado automático del modelado físico modular.
   - Modelo Simplificado: Ecuaciones diferenciales ordinarias (ODE). Resultante de la manipulación de modelos DAE, el más popular pero no del todo general.
   - Descripción del Comportamiento Especial: Modelos de Eventos discretos-continuos híbridos.
- Fidelidad del Modelo
   - Abstracción "correcta" o nivel de detalle (fidelidad)
   - Modelo de Alta Fidelidad: muchos detalles, muy representativo y muy complejo (no lineal, de alto orden)
   - Modelo de Baja Fidelidad: menos detalle, representativo moderado y menos complejo (lineal, de bajo orden)
   - Se necesita un compromiso entre ambos.

Etapas a Seguir para Crear un Modelo Matemático.
- Descomponer el Sistema en Subsistemas
- Aplicar leyes de conservación (masa, momento, energía...) en cada subsistema y de las ecuaciones características de cada elemento.
- Particularización de las expresiones obtenidas para los valores de los elementos.

Etapas a Seguir para Crear un Modelo Computerizado
- Determinación del Modelo Matemático
- Programación de las ecuaciones en un software apropiado (Simulink, modelica...)


## 1.3. Sistemas Eléctricos, Electronicos, Mecánicos y Electromecánicos
Mirar PDF, es una tontería.

# 2. Modelado de Redes Físicas
## 2.1. Variables de Potenica y Energía

<p align="center">
   <img width="542" height="475" alt="image" src="https://github.com/user-attachments/assets/ff2b69aa-6d6b-4c69-b88a-bc3fd2b72cec" />
   <img width="869" height="615" alt="image" src="https://github.com/user-attachments/assets/0c2c7260-db2a-4abe-b412-750a46802e32" />
</p>

- Potencia Instantánea: $P = e * f$.
- Desplazamiento Generalizado: $q = \int f(t) dt$
- Momento Generalizado: $p = \int e(t) dt$

Las cajas amarillas (CBE) representan elementos que almacenan energía (muelles, inductancias, capacitancias, masas...)
- Energía Potencial (ejemplo muelle): $V(q) = \int e(q) dq$. Muelle: $e = k * q$. Energía: $V(q) = \frac{1}{2} * k * q^2$.
- Energía Cinética (ejemplo Masa): $T(q) = \int f(p) dp$. Masa: $f = p/m$. Energía: $T(p) = \frac{p^2}{2m} = \frac{1}{2}v^2*m$.

La transformada de Legendre premite describir la Misma energia usando variables de potencia (e o f) en lugar de variables de energía (q o p). A veces es más natural describir un sistema con q (posición, carga) y otras veces con e (fuerza, tensión). La transformada de Legendre es el cambio de coorenadas energéticas.

<p align="center">
   <img width="575" height="580" alt="image" src="https://github.com/user-attachments/assets/327acb84-2eff-4063-8dcf-21907eeb8d32" />
   <img width="844" height="581" alt="image" src="https://github.com/user-attachments/assets/4c1e6082-55aa-4f7a-a75e-5cda653729e5" />
</p>

## 2.2. Modelos basados en el Concepto de Multi-Puerto
En los sistemas multipuerto, cada elemento (eléctrico, mecánico...) se representa como una caja con 2 o más puertos.

<p align="center">
   <img width="605" height="161" alt="image" src="https://github.com/user-attachments/assets/7ded296a-bb1a-48b2-ae6a-64fc4c460fe9" />
</p>

Existen elementos generadores y consumidores (2 puertos) y transformadores (4 puertos)

<p align="center">
  <img width="578" height="273" alt="image" src="https://github.com/user-attachments/assets/557dba48-ee2e-42ab-8ffa-dfd238e261c5" />
</p>

- Elementos Generadores y Consumidores

<p align="center">
   <img width="859" height="466" alt="image" src="https://github.com/user-attachments/assets/2523f6ed-7b13-4e65-85af-58a96e32eceb" />
</p>

- Elementos Transformadores

<p align="center">
   <img width="815" height="558" alt="image" src="https://github.com/user-attachments/assets/e337d668-5631-4d8c-8a84-75f78f4129f7" />
</p>

A los elementos multipuerto se le pueden aplicar 2 leyes de conservación:
- Ley de Conservación de Flujo (through): La suma de las cantidades de flujo (entrantes, salientes) es 0 para cualquier tiempo.
- Ley de Conservación de Esfuerzo (across): La suma de las diferencias de esfuerzo en cualquier trayectoria cerrada dentro de la red es 0.

<p align="center">
   <img width="447" height="229" alt="image" src="https://github.com/user-attachments/assets/33a2fb56-91e5-4f73-bbd0-0c1dba0042ec" />
</p>

Reglas de Construcción:
- Potencial Común: Elementos con potenciales comunes están conectados en paralelo.
- Flujo Común: Elementos con flujos comúnes están conectados en serie.

<p align="center">
   <img width="352" height="283" alt="image" src="https://github.com/user-attachments/assets/1123a3f1-29c7-4c38-9568-5c53e3ad15e8" />
   <img width="440" height="335" alt="image" src="https://github.com/user-attachments/assets/3506fef1-b4fc-49b3-bb68-c11a3882debe" />
</p>

Hay que tener cuenta la conexión del elemento masa (referencia inercial) y los transductores (paso entre dominios). En física, cualquier referencia no acelerada puede tomarse como referencia inercial (se puede aplicar Ley de Newton).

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



# 5. Trabajo Manipulador RRR
## 5.1. Introducción

En este trabajo de la asignatura de Diseño de Sistemas Mecatrónicos perteneciente al Máster en Ingeniería Mecatrónica se realiza el modelado en Simscape de un robot de 3 articulaciones y un péndulo conectado al efector final del mismo.

El resultado del brazo robótico deberá ser el siguiente.

<p align="center">
   <img width="399" height="417" alt="image" src="https://github.com/user-attachments/assets/c33f0b71-91aa-49c1-ade5-76450c80e22a" />
</p>

## 5.2. Modelo Simscape Multibody del Robot
### 5.2.1. Base
El enunciado de dicho trabajo nos dice que el área de la base del brazo debe ser de $25 \times 25 cm^2$ con una altura de $1 cm$.

<p align="center">
   <img width="738" height="230" alt="image" src="https://github.com/user-attachments/assets/2292c4ff-6fc4-4286-85d6-0a6d6f74fada" />
</p>

Se bajará el centro de la base $0.5 cm$ respecto al sistema {World}.
<p align="center">
   <img width="296" height="516" alt="image" src="https://github.com/user-attachments/assets/a551c309-03aa-43eb-beca-8aed390206b7" />
   <img width="670" height="151" alt="image" src="https://github.com/user-attachments/assets/854c2fa4-7964-4fc8-adfa-4fd5e19f85bc" />
</p>

### 5.2.2. Motores
Según el enunciado del trabajo, el físico de los motores se modela como cilindros de $5 cm$ de radio y $10 cm$ de altura.

<p align="center">
   <img width="739" height="234" alt="image" src="https://github.com/user-attachments/assets/c78771a1-3721-40e1-9cb6-167e26267f8a" />
</p>

En cuanto al motor como actuador se representará como una articulación de revolución. Sobre ella se actuará aplicando un par y se recibirá tanto la velocidad angular como la posición de la misma. Finalmente utilizaremos tanto el par como la velocidad angular en la interfaz rotacional de multibody con el fin de conectar la articulación de revolución con el modelo del motor el cual se comentará más tarde.

<p align="center">
   <img width="395" height="332" alt="image" src="https://github.com/user-attachments/assets/d2fe22ef-e7e5-4caf-b334-a8eb3a7a4d25" />
   <img width="365" height="258" alt="image" src="https://github.com/user-attachments/assets/6bb9dca4-dfeb-4e0c-939a-c4786235ef4f" />
</p>

El desplazamiento visto en la imagen anterior coloca el centro del cilindro del motor 1 a $5 cm$ del sistema de referencia {World}.
Las rotaciones vistas en la imagen anterior giran $+- 90º$ el sistema de referencia sobre el eje Y con el fin de hacer que la rotación se realice sobre el eje deseado.

### 5.2.3. Eslabones
El enunciado pide que los eslabones tengan una sección de $2 /times 2 cm^2$. Las longitudes dependerán de cada eslabón.

<p align="center">
   <img width="684" height="218" alt="image" src="https://github.com/user-attachments/assets/31084ac8-ea9b-46e3-9417-bbc90238358e" />
</p>

Estos eslabones se colocarán en el modelo de la siguiente manera.

<p align="center">
   <img width="225" height="197" alt="image" src="https://github.com/user-attachments/assets/16457ea7-32a5-4f33-b496-d93387ee61de" />
</p>

El primero de los desplazamientos observados en la imagen anterior sitúa el centro del eslabón en el lugar deseado y tras colocar el eslabón se mueve el sistema al extremo de este.

### 5.2.4. Efector Final
Según el enunciado se pide que el efector final sea un cubo de $5 cm$ de lado.

<p align="center">
   <img width="778" height="236" alt="image" src="https://github.com/user-attachments/assets/e5a82a4c-798f-4aa4-bbd5-215a65b38eb3" />
</p>

### 5.2.5. Péndulo
Como comenta el enunciado, una cuerda se conectará al efector final con un ```spherical joint```. 

<p align="center">
   <img width="690" height="225" alt="image" src="https://github.com/user-attachments/assets/92d878ea-e90d-4cfe-8a84-d4db49b54062" />
</p>

Al extremo de dicha cuerda se encontrará una esfera de $3 cm$ de radio y $0.8 Kg$ de masa.
<p align="center">
   <img width="712" height="255" alt="image" src="https://github.com/user-attachments/assets/80b5ea34-26f6-460b-b092-088ff4c8788c" />
</p>

Esta esfera deberá tener colisión con el eslabón 3.
<p align="center">
   <img width="611" height="284" alt="image" src="https://github.com/user-attachments/assets/a72dd715-9acb-4ee4-bfb6-63bbf44c4154" />
</p>

### 5.2.6. Conexión total
El modelo de Simscape Multibody se agrupa en un subsitema de Simulink el cual tendrá como entradas los nodos ```C``` y ```R``` de cada uno de los motores y las posiciones angulares de los motores como salidas (con el fin de realizar el control PI).

<p align="center">
   <img width="860" height="335" alt="image" src="https://github.com/user-attachments/assets/1fd79b5e-61cf-410e-9540-8a7adcd76f93" />
   <img width="1282" height="180" alt="image" src="https://github.com/user-attachments/assets/99b1b518-4cdc-4981-8aa3-72ab6bf6d6ab" />
</p>

En las siguientes imagenes se muestran las conexiones entre elementos de una manera más detallada.

<p align="center">
   <img width="941" height="449" alt="image" src="https://github.com/user-attachments/assets/45e46ff9-2a71-4e2d-818a-f59c8be6b597" />
   <img width="937" height="326" alt="image" src="https://github.com/user-attachments/assets/fd60503c-114d-4ed3-a272-2d74dca6d187" />
   <img width="936" height="357" alt="image" src="https://github.com/user-attachments/assets/7984f094-3c5b-4b3f-9811-32b621b1288e" />
   <img width="879" height="361" alt="image" src="https://github.com/user-attachments/assets/0f66c276-262f-4f41-8d22-c587ae3f169e" />
</p>

## 5.3. Motores
### 5.3.1. Modelo de los Motores
Los modelos de los motores se encuentran en distintos subsistemas teniendo como entrada el ángulo deseado y el actual en radianes y como salida los nodos ```C``` y ```R```.
<p align="center">
   <img width="900" height="586" alt="image" src="https://github.com/user-attachments/assets/26c12936-2cec-4d91-9354-e5e7fb7109c1" />
</p>

Los subsitemas están formados por un controlador PI el cual devuelve un voltaje proporcional a los errores (integral y proporcional) entre el ángulo querido y el actual. Utilizando una resistencia de $1 \Omega$, una inductancia de $10^{-6} H$, una constante de proporcionalidad de $0.1 Vs/rad$ y una reductora de $1:50$ tenemos el modelo del motor creado.

<p align="center">
   <img width="971" height="302" alt="image" src="https://github.com/user-attachments/assets/086b1183-60be-4d91-829e-360462a4cf44" />
</p>

### 5.3.2. Control PI de los Motores
Con el fin de crear el mejor controlador PI utilizaremos la herramienta PID TUNNER de Simulink. Se irá creando cada controlador uno a uno, es decir, se bloquearán todas las articulaciones excepto una y se realizará el controlador para dicha articulación. Esto se repetirá para cada articulación.

Con el fin de bloquear una articulación realizaremos lo siguiente:
- Pondremos como parámetro de entrada el movimiento de la articulación
<p align="center">
   <img width="672" height="75" alt="image" src="https://github.com/user-attachments/assets/f67a670d-63e5-4641-89b2-d686948b26aa" />
</p>

- Se le introducirá un valor de 0 al movimiento y se comentará la interfaz entre Simscape Multibody y Simscape. Con el fin de introducir el valor de 0 al movimiento se le incluirá al bloque ```Simulink-PS Converter``` un filtro de segundo orden.

<p align="center">
   <img width="188" height="351" alt="image" src="https://github.com/user-attachments/assets/c3656ebb-f3f8-4c8d-9bb9-39d1f54370ab" />
</p>

A continuación se observarán las respuestas ante escalón de cada uno de los motores dadas por la herramienta PID TUNNER una vez realizado el control PI.

- Motor 1
<p align="center">
   <img width="756" height="657" alt="image" src="https://github.com/user-attachments/assets/07973cff-56be-4942-a542-62e6b9de3bfe" />
</p>

- Motor 2
<p align="center">
   <img width="756" height="657" alt="image" src="https://github.com/user-attachments/assets/7db34d69-f913-49fa-99e2-65149a9664de" />
</p>

- Motor 3
<p align="center">
   <img width="756" height="657" alt="image" src="https://github.com/user-attachments/assets/6ed9b927-f758-45bf-9924-ed90ff3f9cae" />
</p>

## 5.4. Resultados

[Grabación de pantalla desde 20-11-25 20:01:39.webm](https://github.com/user-attachments/assets/19dc6a43-e2f8-410f-901b-d39f984e8bab)

<p align="center">
   <img width="558" height="368" alt="image" src="https://github.com/user-attachments/assets/40bd9f1e-703e-4cb0-8e11-41dad4f5f5c6" />
</p>

<p align="center">
   <img width="558" height="368" alt="image" src="https://github.com/user-attachments/assets/0787113a-b8b5-4f8c-b2c8-dc4ad9996a5a" />
</p>

<p align="center">
   <img width="558" height="368" alt="image" src="https://github.com/user-attachments/assets/e50be1a8-ca4f-40a0-8ab5-2f25e2b9c9e0" />
</p>

## 5.5. Conclusiones

# 6. Electrónica

# 7. Modelado de Sistemas Fotovoltaicos

Problemas:
- Variabilidad instantánea: Pega un subidón o una bajada en un momento.
- Drante un momento del día.
- No todos los días da lo mismo.
[fuente](https://demanda.ree.es/visiona/peninsula/demandaau/total/2025-08-15)

<p align="center">
   <img width="553" height="405" alt="image" src="https://github.com/user-attachments/assets/52b98779-6877-4e51-9cdf-1efcddfaaefa" />
</p>

Ventajas:
- [Precio](https://www.omie.es/)

<p align="center">
   <img width="1156" height="354" alt="image" src="https://github.com/user-attachments/assets/5188e162-c886-453e-871c-ab325ee91c17" />
</p>

Necesitamos sacar el punto de máxima potencia

<p align="center">
   <img width="482" height="340" alt="image" src="https://github.com/user-attachments/assets/160a49eb-10e9-4656-bc4f-deb367693262" />
</p>


## 7.1. Práctica 
[Enlace](https://es.mathworks.com/matlabcentral/fileexchange/93235-microgrid-dynamic-operation?s_tid=FX_rc3_behav)

### 7.1.0. Imagenes Práctica
#### 7.1.0.1. MicroRed
Batería

<img width="1133" height="599" alt="image" src="https://github.com/user-attachments/assets/6dfd603c-6a3b-45e9-aaeb-5d911d6cdc5a" />

Planta Solar

<img width="1127" height="505" alt="image" src="https://github.com/user-attachments/assets/1c8230ab-618b-4d2d-a5b3-51f3292bc85d" />

#### 7.1.0.2. Red Grande

Carga

<img width="745" height="474" alt="image" src="https://github.com/user-attachments/assets/4f05911e-3380-496f-afb4-ad4c5ba5e25e" />

Red
<img width="400" height="230" alt="image" src="https://github.com/user-attachments/assets/a3669558-9f1d-49cf-bf2c-de2511af4503" />

### 7.1.1. De 0s a 1s
#### 7.1.1.1. Planta Fotovoltaica
<p align="center">
   <img width="938" height="259" alt="image" src="https://github.com/user-attachments/assets/4dcc5909-5e90-418c-84a8-d5a822e3b667" />
   <img width="335" height="138" alt="image" src="https://github.com/user-attachments/assets/cdcff7dd-27e7-4789-a29c-8d01ab85d23b" />
</p>

En el primer segundo se observa como la irradianza ejercida sobre la planta fotovoltaica es de $500 W/m^2$. Se observa como dicha irradiancia provoca que la planta de unos $800A$ y unos $650V$ (aproximadamente $500kW$). El conversor Boost utiliza un DC de 0.36 para elevar la tensión a unos $1000V$. Se utilizará un inversosr para introducir dicha pontencia en la red.

<p align="center">
   <img width="638" height="690" alt="image" src="https://github.com/user-attachments/assets/1943c95a-8cb6-45b3-aa14-b238f1353ba5" />
   <img width="638" height="690" alt="image" src="https://github.com/user-attachments/assets/7a0ffd96-9213-43e3-8d84-7d66f575f951" />
</p>

#### 7.1.1.2. BEES

<p align="center">
   <img width="628" height="196" alt="image" src="https://github.com/user-attachments/assets/3c61e250-b7aa-4167-8b97-40e4b082dc26" />
   <img width="164" height="100" alt="image" src="https://github.com/user-attachments/assets/5ee2ba13-267d-474c-9a70-e63e5452126d" />
</p>

Se observa como la potencia (activa y reactiva) emitida en la red por la batería es aproximadamente de $0kW$ y $0kvar$. Se puede comprobar ya que la intensidad emitida por la batería es aproximadamente $0A$. El SOC de la batería desciende lentamente debido a pérdidas internas.

<p align="center">
   <img width="633" height="683" alt="image" src="https://github.com/user-attachments/assets/ab1f7936-9272-460b-b56c-39446768ea64" />
   <img width="633" height="683" alt="image" src="https://github.com/user-attachments/assets/8bed1f10-a997-4464-99ae-b60f7c9c859b" />
</p>

#### 7.1.1.3. Red y Carga

<p align="center">
   <img width="240" height="155" alt="image" src="https://github.com/user-attachments/assets/bb826e51-41b8-470e-a816-c456a8483f7f" />
   <img width="154" height="126" alt="image" src="https://github.com/user-attachments/assets/883cc962-a23d-4f5e-93bf-68b80caecba5" />
</p>

Como la carga requiere una potencia de aproximadamente $750kW$ y la planta fotovoltaica suministra $500kW$, la red debe suministrar otros $250kW$.

<p align="center">
   <img width="633" height="683" alt="image" src="https://github.com/user-attachments/assets/ec73e08c-e68e-4f9e-9d82-88fa71b01fa7" />
</p>

### 7.1.2. De 1s a 2s
#### 7.1.2.1. Planta Fotovoltaica
<p align="center">
   <img width="938" height="259" alt="image" src="https://github.com/user-attachments/assets/4dcc5909-5e90-418c-84a8-d5a822e3b667" />
   <img width="335" height="138" alt="image" src="https://github.com/user-attachments/assets/cdcff7dd-27e7-4789-a29c-8d01ab85d23b" />
</p>

Durante esta parte se observa como la irradianza ejercida sobre la planta fotovoltaica baja hasta $100 W/m^2$. Esto provoca que la planta de unos $150A$ y unos $600V$ (aproximadamente $90kW$). El conversor Boost utiliza un DC de 0.39 para elevar la tensión a unos $1000V$. Se utilizará un inversosr para introducir dicha pontencia en la red.

<p align="center">
   <img width="637" height="691" alt="image" src="https://github.com/user-attachments/assets/1ee789f0-e5f4-45f1-9f3a-6cf43df63122" />
   <img width="637" height="691" alt="image" src="https://github.com/user-attachments/assets/c4b2490c-c892-4a65-871d-e722aca6eeae" />
</p>

#### 7.1.2.2. BEES

En el BEES no se observa ningún cambio.

#### 7.1.2.3. Red y Carga

<p align="center">
   <img width="240" height="155" alt="image" src="https://github.com/user-attachments/assets/bb826e51-41b8-470e-a816-c456a8483f7f" />
   <img width="154" height="126" alt="image" src="https://github.com/user-attachments/assets/883cc962-a23d-4f5e-93bf-68b80caecba5" />
</p>

Al disminuir la potencia suministrada por la planta fotovoltaica (a aproximadamente $90kW$), la red debe suministrar más potencia para poder conseguir suministrar la potencia necesaria ($640kW$ para llegar a los $750kW$ queridos).

<p align="center">
   <img width="637" height="691" alt="image" src="https://github.com/user-attachments/assets/83be9830-e1a7-4345-b525-25bb004cdcbd" />
</p>

### 7.1.3. De 2s a 3s
#### 7.1.3.1. Planta Fotovoltaica

La planta fotovoltaica no presenta ningún cambio.

#### 7.1.3.2. Red y Carga

<p align="center">
   <img width="240" height="155" alt="image" src="https://github.com/user-attachments/assets/bb826e51-41b8-470e-a816-c456a8483f7f" />
   <img width="154" height="126" alt="image" src="https://github.com/user-attachments/assets/883cc962-a23d-4f5e-93bf-68b80caecba5" />
</p>

En esta parte de la práctica se activa una carga mayor a la anterior ascendiendo la potencia activa y la reactiva requerida. La red se encarga de suministrar el déficit de potencia activa.

<p align="center">
   <img width="637" height="691" alt="image" src="https://github.com/user-attachments/assets/fed7c0fd-ceab-4e95-b3f7-5ff73c834b76" />
</p>

#### 7.1.3.3. BEES

<p align="center">
   <img width="628" height="196" alt="image" src="https://github.com/user-attachments/assets/3c61e250-b7aa-4167-8b97-40e4b082dc26" />
   <img width="164" height="100" alt="image" src="https://github.com/user-attachments/assets/5ee2ba13-267d-474c-9a70-e63e5452126d" />
</p>

Se observa como la potencia reactiva que la carga necesita es suministrada por la batería. Como la potencia reactiva no implica transferencia neta de energía real (el balance medio es 0), la batería no se descarga (quitando las pérdidas internas).

<p align="center">
   <img width="637" height="691" alt="image" src="https://github.com/user-attachments/assets/ef894feb-bec0-447c-a7d6-f97a199a693f" />
   <img width="637" height="691" alt="image" src="https://github.com/user-attachments/assets/8775edf5-9039-4b55-80a2-1efbdbbf609d" />
</p>


### 7.1.4. De 3s a 4s
#### 7.1.4.1. Planta Fotovoltaica
<p align="center">
   <img width="938" height="259" alt="image" src="https://github.com/user-attachments/assets/4dcc5909-5e90-418c-84a8-d5a822e3b667" />
   <img width="335" height="138" alt="image" src="https://github.com/user-attachments/assets/cdcff7dd-27e7-4789-a29c-8d01ab85d23b" />
</p>

Se observa como la irradianza ejercida sobre la planta fotovoltaica es de $900 W/m^2$. Se observa como dicha irradiancia provoca que la planta ascienda a unos $1400A$ y unos $650V$ (aproximadamente $900kW$). El conversor Boost utiliza un DC de entre 0.3 y 0.4 para elevar la tensión a los $1000V$ de la red. Se utilizará un inversosr para introducir dicha pontencia en la red.

<p align="center">
   <img width="637" height="691" alt="image" src="https://github.com/user-attachments/assets/bad91c81-eab7-4de6-9ac4-62db76b358ee" />
   <img width="637" height="691" alt="image" src="https://github.com/user-attachments/assets/850e6885-0720-495b-8f86-1c97a8ea4a5a" />
</p>

#### 7.1.4.2. BEES

No aplica

#### 7.1.4.3. Red y Carga

<p align="center">
   <img width="240" height="155" alt="image" src="https://github.com/user-attachments/assets/bb826e51-41b8-470e-a816-c456a8483f7f" />
   <img width="154" height="126" alt="image" src="https://github.com/user-attachments/assets/883cc962-a23d-4f5e-93bf-68b80caecba5" />
</p>

Como la potencia suministrada por la planta fotovoltaica ($900kW$) es superior a la requerida por la carga ($800kW$) la diferencia será suministrada a la red ($100kW), por ello el signo negativo de la potencia amarilla.

<p align="center">
   <img width="637" height="691" alt="image" src="https://github.com/user-attachments/assets/fb89ac7f-4a9c-4406-a8d7-7aa5a93e91b7" />
</p>


### 7.1.5. De 4s a 5s
#### 7.1.5.1. Planta Fotovoltaica

Igual que la anterior

#### 7.1.5.2. BEES

<p align="center">
   <img width="628" height="196" alt="image" src="https://github.com/user-attachments/assets/3c61e250-b7aa-4167-8b97-40e4b082dc26" />
   <img width="164" height="100" alt="image" src="https://github.com/user-attachments/assets/5ee2ba13-267d-474c-9a70-e63e5452126d" />
</p>

Se observa como la potencia activa es negativa ($500kW$), esto quiere decir que la batería se está cargando. Se puede comprobar ya que la intensidad emitida por la batería es también negativa (aproximadamente $500A$) y El SOC de la batería asciende.

<p align="center">
   <img width="637" height="691" alt="image" src="https://github.com/user-attachments/assets/729f55ea-4737-42da-89d3-2c1090ed705c" />
   <img width="637" height="691" alt="image" src="https://github.com/user-attachments/assets/d0cd32f9-368b-455b-89d2-ba1801515725" />
</p>

#### 7.1.5.3. Red y Carga

<p align="center">
   <img width="240" height="155" alt="image" src="https://github.com/user-attachments/assets/bb826e51-41b8-470e-a816-c456a8483f7f" />
   <img width="154" height="126" alt="image" src="https://github.com/user-attachments/assets/883cc962-a23d-4f5e-93bf-68b80caecba5" />
</p>

Se observa que se está suministrando en la red potencia tanto de las placas fotovoltaicas como de la propia red. Esta potencia se está emplenado tanto en actuar en la carga como en cargar la batería.

<p align="center">
   <img width="637" height="691" alt="image" src="https://github.com/user-attachments/assets/07f31878-9d7a-4ac6-81a4-215004d82af1" />
</p>
