# Índice
- [1. Introducción al Control Borroso](#1-Introducción-al-Control-Borroso)

- [2. Teoría de Conjuntos Borrosos](#2-Teoría-de-Conjuntos-Borrosos)

- [3. Reglas e Inferencia Borrosa](#3-Reglas-e-Inferencia-Borrosa)

- [4. Control Borroso](#4-Control-Borroso)

- [5. Modelado NeuroBorroso](#5-Modelado-NeuroBorroso)

- [6. Estabilidad de Sistemas de Control Borroso](#6-Estabilidad-de-Sistemas-de-Control-Borroso)

- [8. Introducción a la Inteligencia Computacional](#8-Introducción-a-la-Inteligencia-Computacional)
   - [8.1. La Inteligencia Artificial]
   - [8.2. Enfoque Simbólico de la IA]
   - [8.3. Inductivo de la IA: La inteligencia Computacional]

- [9. Redes Neuronales Recurrentes](#9-Redes-Neuronales-Recurrentes)
   - [9.1. Introducción a las Redes Neuronales Recurrentes](#91-Introducción-a-las-Redes-Neuronales-Recurrentes)
   - [9.2 La Red de Hopfied Discreta](#92-La-Red-de-Hopfied-Discreta)
   - [9.3. La Red de Hopfield como Memoria Asociativa Dinámica](#93-La-Red-de-Hopfield-como-Memoria-Asociativa-Dinámica)
   - [9.4. La Red de Hopfield en Problemas de Optimización](#94-La-Red-de-Hopfield-en-Problemas-de-Optimización)

- [10. Redes Neuronales Competitivas y Autoorganizadas](#10-Redes-Neuronales-Competitivas-y-Autoorganizadas)

# 1. Introducción al Control Borroso
## 1.1. Lógicas Bivaluadas y Multivaluadas

- Lógica Bivaluada: Desde los inicios de los tiempos, la respuesta de si un objeto pertenece a un conjunto solo tiene dos respuestas (verdadero o falso). En el ejemplo, una persona alta es la que pasa un umbral.

<p align="center">
   <img width="327" height="196" alt="image" src="https://github.com/user-attachments/assets/cbd8565b-9658-4666-b22a-087d3d85f9df" />
</p>

- Lógica Multivaluada: La pertenencia del objeto al conjunto puede tener valores intermedios (grado de pertenencia). En el ejemplo hay ciertos puntos en los que la persona es o baja o alta, pero hay puntos medios en los que está pasando de un conjunto al otro.

<p align="center">
   <img width="343" height="196" alt="image" src="https://github.com/user-attachments/assets/86152adb-b636-4b3e-a5f4-736b2ccffb5e" />
</p>

- Lógica Difusa: Generalización de la lógica multivaluada. Se basa en el significado de los datos y no en la precisión de los mismos.

<p align="center">
   <img width="825" height="373" alt="image" src="https://github.com/user-attachments/assets/3f7af55e-6eeb-46d4-811a-6bf55e00cbea" />
</p>

Existe una diferencia entre probabilidad y grado de pertenencia. No es lo mismo beberse una botella de con un líquido potable con un grado de pertenencia de 0.8 (muy parecida a líquidos potables), que una botella cuya probabilidad de que sea potable sea del 0.8.

Existe un Principio de Incompatibilidad en el cual se dice que un sistema complejo no puede realizarse de forma absolutamente precisa.
- Representación de la Información Imprecisa: se propone la teoría de conjuntos difusos y describir la relación entre la entrada y salida como SI-ENTONCES (si la entrada hace esto, entoces la salida hace esto).
- Regla Composicional de Inferencia: se necesita una forma de combinar información para obtener nuevos hechos.

No se debe aplicacr la lógica difusa por cumplir alguno de los siguientes casos:
- Como sustituto del conocimiento o la formación.
- Cuando en realidad no se sabe que aplicar.
- Cuando se carece de datos, imprecisos o no.
- Si el conocimiento de los expertos es solo aparente.
- Cuando no se sabe aplicar soluciones convencionales.

# 2. Teoría de Conjuntos Borrosos
## 2.1. Tipos de Conjuntos Borrosos

<p align="center">
   <img width="765" height="253" alt="image" src="https://github.com/user-attachments/assets/0e58b5e7-69a5-4b2c-a912-2e8ed16fa830" />
   <img width="739" height="253" alt="image" src="https://github.com/user-attachments/assets/6476b60b-cf3d-4508-a02d-583706caab60" />
   <img width="811" height="249" alt="image" src="https://github.com/user-attachments/assets/3060ebf2-dff5-450a-927f-c751b145ce58" />
   <img width="811" height="253" alt="image" src="https://github.com/user-attachments/assets/90a650bd-2098-40a1-945e-765f94a492db" />
   <img width="805" height="341" alt="image" src="https://github.com/user-attachments/assets/ac588ae7-4269-40e9-84d7-7de68333e7b4" />
   <img width="837" height="568" alt="image" src="https://github.com/user-attachments/assets/3f81fed4-b010-45a2-8d21-8f46abd5baaf" />
   <img width="778" height="443" alt="image" src="https://github.com/user-attachments/assets/fab09e8b-6104-495e-b2f3-0915022c9b07" />
   <img width="836" height="468" alt="image" src="https://github.com/user-attachments/assets/7920d3b6-484c-4748-99f4-558756eb4f13" />
   <img width="842" height="316" alt="image" src="https://github.com/user-attachments/assets/ca7dd9d9-6725-48c7-bb2b-9db43a0fd104" />
   <img width="842" height="316" alt="image" src="https://github.com/user-attachments/assets/4dfaa242-3392-4c7d-8f80-bb17e36e6186" />
   <img width="851" height="395" alt="image" src="https://github.com/user-attachments/assets/7f50a301-bf54-41af-b30b-365f17d45b3e" />
</p>

## 2.2. Operadores de Conjuntos

<p align="center">
   <img width="691" height="443" alt="image" src="https://github.com/user-attachments/assets/47bf57bb-0fe2-48eb-a006-b000e2d433de" />
</p>

A parte de conseguir los operadores AND y OR anteriores con máximos y mínimos, se pueden utilizar Normas Triangulares (T-Normas y S-Normas)

Las S-Normas se utilizan para funciones tipo OR.
- Suma Algebraica: $S_{as}(a,b) = a+b-ab$
- Suma Encerrada: $S_{bs}(a,b) = min(1, a+b)$.
- Suma Drástica: 1 cuando "a" y "b" son mayores que 0. En el caso de que uno de los valores sea 0, $S_{ds}$ es igual al valor del otro.

Se sabe que: $S_{max} < S_{as} < S_{bs} < S_{ds}$.

Las T-Normas se utilizan para funciones tipo AND.
- Producto Algebraico: $T_{ap}(a,b) = a*b$
- Producto Encerrado: $T_{bp}(a,b) = max(0, a+b-1)$.
- Producto Drástico: 0 cuando "a" y "b" son menores que 1. En el caso de que uno de los valores sea 1, $T_{dp}$ es igual al valor del otro.S

Se sabe que: $T_{dp} < T_{bp} < T_{ap} < T_{min}$.

<p align="center">
   <img width="576" height="444" alt="image" src="https://github.com/user-attachments/assets/f4601cad-51da-431e-947b-db5d04d61aab" />
</p>

En cuanto al operador Complemento existen:
- NOT: $1-a$
- Operador de Complemento Sugeno: $N_s(a) = \frac{1-a}{1+s*a}$ donde $s$ es un valor que curva la función.
- Operador de COmplemento de Yager: $N_w(a) = (1-a^w)^{1/w}$ donde $w$ es un valor positivo que curva la función.

## 2.3. Funciones de Pertenencia
Teniendo un conjunto de valores $X = [1, 3, 5, 7, 9, 11]$ cuyos valores en el espacio difuso son $A = [0.0, 0.2, 0.5, 0.8, 1, 1]$, tenemos:

- Soporte: Todos aquellos valores de $X$ cuyo valor de $A$ correspondiente es mayor que 0. $supp(A) = [3, 5, 7, 9, 11]$.
<p align="center">
   <img width="527" height="292" alt="image" src="https://github.com/user-attachments/assets/baf653da-703e-4530-af3a-369a16575992" />
</p>

- Núcleo: Todos aquellos valores de $X$ cuyo valor de $A = 1$. $ker(A) = [9, 11]$
<p align="center">
   <img width="527" height="292" alt="image" src="https://github.com/user-attachments/assets/2056e716-bdaa-4c2b-ab59-6b073c437b5b" />
</p>

- Altura: Es el mayor valor de $A$. $hgt(A) = 1$.
- Corte Alpha: Dado un valor de $alpha$, por ejemplo $0.4$, el corte son todos los valores de $X$ cuyos valores de $A$ superan a $alpha$. $acut(A,alpha) = [5, 7, 9, 11S]$ 
- Punto de Cruce: Igual que el Corte Alpha pero siento $alpha = 0.5$.
<p align="center">
   <img width="527" height="292" alt="image" src="https://github.com/user-attachments/assets/e5c61e9f-81ae-4b62-beb1-8d7ca43da728" />
</p>

## 2.4. Extensión Cilíndrica y Proyección

Cuando tenemos 2 conjuntos de valores del espacio borroso "A" y "B", cada uno en variables no relacionadas "X" e "Y", entonces tenemos las funciones: $\eta_A(x)$ y $\eta_B(y)$. Si queremos realizar un control borroso sobre ambas variables a la vez, deberemos aplicar la Extensión cilíndrica, es decir, volver cada función en una función de 2 variables tal que:

- $\eta_{Ac}(x,y) = \eta_A(x)$ para cualquier valor de $y$.
- $\eta_{Bc}(x,y) = \eta_B(y)$ para cualquier valor de $x$.

Las funciones que representan las intersecciones y uniones de estos conjuntos serán:

- $\eta_{A \cap B}(x,y) = min(\eta_{Ac}(x,y) , \eta_{Bc}(x,y))$
- $\eta_{A \cup B}(x,y) = max(\eta_{Ac}(x,y) , \eta_{Bc}(x,y))$

La intersección coincide con el concepto de producto cartesiano: $\eta_{A \cap B}(x,y) = \eta_{A \cross B}(x,y)$

<p align="center">
   <img width="528" height="402" alt="image" src="https://github.com/user-attachments/assets/23c65ccb-74cc-4d8e-ba14-a5097c455c86" />
</p>

Por otro lado, si queremos pasar un conjunto difuso en 2 variables a uno en 1 variable, se utiliza la proyección.

- Proyección sobre X: $\eta_{R_x}(x) = max(\eta_R(x,y))$ sujeto a $Y$.
- Proyección sobre Y: $\eta_{R_y}(y) = max(\eta_R(x,y))$ sujeto a $X$.

<p align="center">
   <img width="842" height="277" alt="image" src="https://github.com/user-attachments/assets/999985d9-bb79-4c85-a754-2444964e8bb9" />
</p>

## 2.5. Compuestas y No Compuestas:

- Las funciones bidimensionales compuestas son aquellas que se pueden escribir como combinación de funciones unidimensionales. Por ejemplo $\eta_A(x,y) = T(\eta_{A_1}(x),\eta_{A_2}(y))$

<p align="center">
   <img width="452" height="202" alt="image" src="https://github.com/user-attachments/assets/ecb2ded6-1208-4b1f-8d35-6933376bd985" />
</p>

- Las funciones no compuestas no se pueden escribir como combinación de funciones unidimiensionales.

## 2.6. Modificaciores linguísticos.

<p align="center">
   <img width="631" height="244" alt="image" src="https://github.com/user-attachments/assets/63f56568-c1c5-47c1-bfe0-f8cbf5407260" />
   <img width="715" height="220" alt="image" src="https://github.com/user-attachments/assets/dad8c07d-ce34-4869-84f3-7ee778fa76c2" />
   <img width="688" height="312" alt="image" src="https://github.com/user-attachments/assets/1f3a3867-d9a6-45d7-a88e-78477acd29bc" />
</p>

Operadores para los modificadores

<p align="center">
   <img width="696" height="431" alt="image" src="https://github.com/user-attachments/assets/d805fccf-d521-4e61-9d28-f1ee1a58d740" />
   <img width="574" height="460" alt="image" src="https://github.com/user-attachments/assets/0c5f03ba-cb2b-425c-bd7e-fdef27a8d5aa" />
   <img width="574" height="460" alt="image" src="https://github.com/user-attachments/assets/073f5396-80e1-4e5c-975f-eb44263b9809" />
   <img width="785" height="545" alt="image" src="https://github.com/user-attachments/assets/35b9c9ef-8fcf-45f8-ab78-7a865af1c9e9" />
</p>


# 3. Reglas e Inferencia Borrosa
## 3.1. Reglas

Una regla es una relación entre variables de entrada (antecedentes) y variables de salida (consecuente). Si "Premisa", entonces "Conclusión". 

EL formato típico a utilizar es: si $X_1$ es $A_1$, y $X_2$ es $A_2$, y $\ldots$ y $X_n$ es $A_n$ entonces $Y$ es $B$. Para estas relaciones "y" (AND) y "entonces", se emplea el mínimo o el producto cartesiano difuso.

<p align="center">
   <img width="441" height="44" alt="image" src="https://github.com/user-attachments/assets/be9090ad-1dd3-4976-839c-df426adc719a" />
   <img width="256" height="43" alt="image" src="https://github.com/user-attachments/assets/ef5b9fab-1232-4916-8b45-7ca4c2be8a01" />
</p>

La regla se convierte en una "superficie" (o "hipersuperficie") en el espacio ($x_1$, $x_2$, $\ldots$, $x_n$, $y$).

EL grado dado por $\eta_R$ es cuánto de verdadero es que se cumpla la premisa y la conclusión a la vez.

Por ejemplo: Regla: "Si la temperatura es alta entonces la velocidad del ventilador es alta".
- $\eta_{T_{Alta}}(temp) = 0.7$
- $\eta_{Vel_{Alta}}(2) = 0.2$ y $\eta_{Vel_{Alta}}(5) = 0.9$

Entonces:
- $\eta_R(x,2) = min(0.7,0.2) = 0.2$: El grado de que se cumpla la regla es bajo.
- $\eta_R(x,5) = min(0.7,0.9) = 0.7$: El grado de que se cumpla la regla es alto.

En casi todos los sitemas reales no se tiene una regla, sino que se tienen "m" reglas. Esto se modela como la unión (OR) de todas las reglas. La sentencia OR se modela con el máximo.

Por ejemplo:
- Regla 1: "Si la temperatura es alta entonces la velocidad del ventilador es alta".
- Regla 2: "Si la temperatura es baja entonces la velocidad del ventilador es baja".

Entonces:
$\eta_R(x,y) = max(\eta_{R_1}(x,y), \eta_{R_2}(x,y))

## 3.2. Inferencia Borrosa
Tenemos las siguientes variables:
- $A'$: cómo de compatible es el valor de entrada con los términos lingüísticos.
- $R$: cómo conecta la entrada con la salida
- $B'$: qué salida difusa se deduce.

Debido a eso tenemos:

<p align="center">
   <img width="461" height="60" alt="image" src="https://github.com/user-attachments/assets/5c7d6cbb-f955-4346-922a-e7a110cedde2" />
</p>

Sabiendo que $\eta_R(x,y) = min(\eta_A(x), \eta_B(y))$:

<p align="center">
   <img width="541" height="55" alt="image" src="https://github.com/user-attachments/assets/17d71457-e0e3-4c98-b4f0-27b2abf60a67" />
</p>

Para cada valor de "x" se mira cuanto se cumple el echo "A'" y la relación "R" a la vez (mínimo). Quedándote con el mejor "x" posible (máximo sobre "x") produces $\eta_{B'}(y)$

Un ejemplo:
- $\eta_{A'}(1) = 0.6$ y $\eta_{A'}(5) = 0.2$.
- $\eta_R(1,y) = 0.5$ y $\eta_R(5,y) = 0.9$
Sabiendo eso tenemos:
- $\eta_{B'}(y) = max(min(0.6,0.5) , min(0.2,0.9)) = 0.5$: Hay solo 2 mínimos porque solo hay 2 valores de "x".

<p align="center">
   <img width="667" height="260" alt="image" src="https://github.com/user-attachments/assets/856af8d6-cc80-4633-b808-f43c98cbe72f" />
</p>

El orden es el siguiente:
- Tenemos una relación "R" en $X \cross Y$ (una superficie).
- Extensión cilíndrica del hecho "A'"
- Se realiza la intersección (mínimo) de las dos anteriores.
- Se realiza una proyección sobre Y (máximo sobre X)

<p align="center">
   <img width="718" height="547" alt="image" src="https://github.com/user-attachments/assets/7daeb73b-47a5-43e2-8cc2-004df2f1b83b" />
   <img width="308" height="46" alt="image" src="https://github.com/user-attachments/assets/689dbb67-515b-40fa-b1ab-eeeb515854a0" />
</p>

Cómo hemos dicho antes, en los sitemas reales hay varias reglas, por lo que se realizará el máximo de todos los valores obtenidos.

$\eta_{B'}(y) = máx (\eta_{{B'}_j})$

Esto en tiempo real es constoso tanto computacionalmente como en espacio de memoria (todas las superficies R(x,y)).

Debido a ello se calcula un grado de activación (fring strength) por regla y se usa para cortar el consecuente.

El grado de activación ($\alpha$) es el máximo de la intersección y corta el consecuente (B) de la siguiente manera.

<p align="center">
   <img width="252" height="29" alt="image" src="https://github.com/user-attachments/assets/a005b668-9ee0-453f-9867-165359eff41d" />
   <img width="206" height="36" alt="image" src="https://github.com/user-attachments/assets/1b8089ef-ea3d-41cd-bdab-7ab1ecde8b64" />
   <img width="644" height="362" alt="image" src="https://github.com/user-attachments/assets/07bc9309-bf19-4020-9bea-4240b290dd45" />
</p>

Si existen 2 hechos, $\alpha$ será el mínimo de los dos $\alpha_i$.

<p align="center">
   <img width="802" height="340" alt="image" src="https://github.com/user-attachments/assets/99d91ce7-eaef-4434-9946-bffdc02e9451" />
</p>

Si existen dos reglas, se obtendrá el valor máximo de los valores de las reglas.

<p align="center">
   <img width="820" height="365" alt="image" src="https://github.com/user-attachments/assets/f426f2e0-79c2-4081-a6a1-3034fff6e671" />
</p>

## 3.3. Sistemas de Inferencia Borrosa

Un sistema de Inferencia Borrosa necesita:
- Base de Reglas Borrosas
- Mecanismo de Inferencia (regla composicional)
- Fuzzificador (etiqueta números reales con palabras)
- Defuzzificador (devuelve un número real)

<p align="center">
   <img width="868" height="371" alt="image" src="https://github.com/user-attachments/assets/b5a5abfb-e2cb-4370-81c4-905547f66d07" />
</p>

Fuzzificar es pasar de un número (por ejemplo 70ºC) a clases borrosas (por ejemplo: "baja" = 0.1, "media" = 0.6 , y "alta" = 0.4).

El Fuzzificador de Mamdani dice lo siguiente:

Un valor "x" pertenece conjunto borroso $A_1$ ($\eta_{A_1} = 1$) si $x = a$. En caso contrario, $\eta_{A_1} = 0$

Esto es útil para reducir el espacio y por lo tanto la memoria y el proceso de computación ya que eliminamos una dimensión de "R".

<p align="center">
   <img width="326" height="52" alt="image" src="https://github.com/user-attachments/assets/d428c417-60e2-475b-8f44-1c0a25345e53" />
   <img width="350" height="51" alt="image" src="https://github.com/user-attachments/assets/0b3395cf-a9c4-46c7-a21d-e1cdcd30b816" />
   <img width="280" height="53" alt="image" src="https://github.com/user-attachments/assets/f1537061-6f58-4423-a511-c455b504f4d5" />
</p>

Como $\eta_A(x_0)$ es un valor exacto, se realiza el recorte del consecuente con $\alpha = \eta_A(x_0)$. En la siguiente imagen, a parte de eso, al existir varias reglas se realiza el máximo.

<p align="center">
   <img width="542" height="413" alt="image" src="https://github.com/user-attachments/assets/c337bc7a-3ebf-485f-8dda-fc254a9e27f6" />
</p>

EJEMPLO:
<p align="center">
   <img width="713" height="553" alt="image" src="https://github.com/user-attachments/assets/29afe07d-1daf-455e-aac8-8b86d26d2289" />
</p>

Teniendo un valor de 3 de servicio y 8 de comida tenemos el siguiente resultado de propina a dar.

Una vez obtenido el resultado viene el proceso de Deffuzificación. Al resultado anterior se le realizará alguna de las siguientes acciones para obtener un valor numérico.

- Centro de Gravedad:

<p align="center">
   <img width="761" height="518" alt="image" src="https://github.com/user-attachments/assets/ba5ccf7f-c368-4388-a4e0-83911db8d57a" />
</p>

- Centro de Sumas: Calcula centros de cada conjunto recortado. Los combina ponderados por su altura. 

<p align="center">
   <img width="763" height="544" alt="image" src="https://github.com/user-attachments/assets/28d63233-837d-4292-b82f-16f5b4842a86" />
</p>

- Altura: 

<p align="center">
   <img width="371" height="499" alt="image" src="https://github.com/user-attachments/assets/d4ed0eed-42f8-4d60-a6fc-9df80e06ebc8" />
</p>

- Centro del Area Mayor: Se elige el centro del conjunto con mayor área.

<p align="center">
   <img width="708" height="242" alt="image" src="https://github.com/user-attachments/assets/9da85913-3579-4387-9030-d4e1d0998e29" />
</p>

- Primero del Máximo

<p align="center">
   <img width="766" height="242" alt="image" src="https://github.com/user-attachments/assets/b5f4770f-00cb-4bf3-83b5-b73a7307ed69" />
</p>

# 4. Control Borroso
## 4.1. Controladores de tipo Mamdani
Utiliza el producto en las fases de intersección e implicación en vez del mínimo para mejorar la curvatura.

<p align="center">
   <img width="539" height="397" alt="image" src="https://github.com/user-attachments/assets/b4778a2a-65a5-4181-b118-035322f5b265" />
   <img width="539" height="397" alt="image" src="https://github.com/user-attachments/assets/0e49a1d2-4fe8-40fe-b096-3fffff4fa2c8" />
   <img width="417" height="195" alt="image" src="https://github.com/user-attachments/assets/2ebb3497-5a5e-4b39-8de9-b409a7c15cb7" />
</p>

Ejemplo de 1 entrada y 1 salida.

<p align="center">
   <img width="815" height="440" alt="image" src="https://github.com/user-attachments/assets/26ea51d7-22df-497f-804d-2c4e9839ea94" />
   <img width="726" height="542" alt="image" src="https://github.com/user-attachments/assets/911a8f5f-5b4a-4bda-ad06-9d18e42599bc" />
</p>

En la segunda imagen cada gráfica de cada clase (por ejemplo "service") está en una fila mientras que en la primera están todas las clases en la misma gráfica (todas las clases de "X"). La segunda imagen no tiene nada que ver con la primera, es solo para ver el proceso. La gráfica final de la primera imágen "curva de entrada/salida" es el resultado del centroide del resultado de la agregación para cualquier valor de "x". Se puede observar que al utilizar el método del centroide, el mínimo y el máximo de "y" nunca se dan.

Ejemplo de 2 entradas y 1 salida.

<p align="center">
   <img width="819" height="461" alt="image" src="https://github.com/user-attachments/assets/af563951-8ffa-4a55-8437-4e19d0e3b61c" />
</p>

En este caso, como la sentencia de las reglas es "Y", se realiza el mínimo. Ejemplo:
- Teniendo un $x_0$, tiramos a grande con $0.7$ y a pequeño con $0.3$.
- Teniendo un $y_0$, tiramos a grande con $0.6$ y a pequeño con $0.4$.

<p align="center">
   <img width="392" height="232" alt="image" src="https://github.com/user-attachments/assets/72758214-40ed-42c0-bcdd-42c39b978a6c" />
</p>

## 4.2. Controladores de Tipo Sugeno
En este tipo de controladores, la conclusión es una función y no una clase lingüística.

<p align="center">
   <img width="796" height="421" alt="image" src="https://github.com/user-attachments/assets/bba41e2d-7019-4620-81c8-d05be9687d6a" />
   <img width="520" height="483" alt="image" src="https://github.com/user-attachments/assets/0368f323-53e5-4e13-ae58-077baa65a2b7" />
</p>

Por ejemplo:
- $X = 2$
- Si "X" es pequeño, entonces $Y = 0.1 X + 6.4$, si "x" es mediano, entonces $Y = -0.5 X + 4$, y si "X" es grande, entonces $Y = X - 2$,
- $\eta_{pequeño}(2) = w_1 = 0.2$, $\eta_{medio}(2) = w_2 = 0.8$, y $\eta_{grande}(2) = w_3 = 0$
- $y_1 = 6.6$, $y_2 = 3$, y $y_3$ no importa ya que $w_3 = 0$
- $y = \frac{0.2*6.6+0.8*3}{0.2+0.8} = 3.72$

Una de 2 entradas se vería así

<p align="center">
   <img width="873" height="483" alt="image" src="https://github.com/user-attachments/assets/1b52dbc0-9bb9-436d-bc6f-c13bdff74070" />
</p>

## 4.3. Controladores de Tipo Tsukamoto

Más interpretable que Sugeno y más eficiente que Mamdani. Utiliza una función borrosa pero esta debe ser monótona creciente o monótona decreciente.

<p align="center">
   <img width="547" height="335" alt="image" src="https://github.com/user-attachments/assets/5bc993d7-5cdd-4137-bd0e-a0c4ce26eba1" />
   <img width="525" height="529" alt="image" src="https://github.com/user-attachments/assets/e23fbf3a-7794-4f2d-bdde-5ee25f34e493" />
</p>

## 4.4. Particiones del Espacio de Entrada

Se trata de dividir el espacio en regiones donde ciertas etiquetas tienen mayor pertenencia. En cada región unas reglas se activan más que otras (predominio de una regla).

Dividir el espacio en muchas regiones implica:
- Más reglas
- Más parámetros
- Más coste computacional
- Más dificil de diseñar o entrenar

Las 3 estrategias son:
- Partición en rejilla (grid): Defines varios conjuntos en $X_1$ y otros en $X_2$ y combinas todos con todos.

<p align="center">
   <img width="431" height="415" alt="image" src="https://github.com/user-attachments/assets/2a5fb560-8892-41c4-b984-d914d7d5466d" />
</p>

- Partición en árbol (tree): En vez de combinarlas se hace como en un árbol de decisión. Primero divides por $X_1$ y dentro de cada rama decides si necesitas dividir por $X_2$. Por ejemplo: Si la temperatura es baja quieres una salida baja (sin importar la humedada), pero si la temperatura es alta, el valor de salida dependerá de la humedad.

<p align="center">
   <img width="339" height="299" alt="image" src="https://github.com/user-attachments/assets/8036c757-2479-4056-bcff-34dedc07d7f7" />
</p>

- Partición Dispersa (scatter): No intentas cubrir todo el "tablero", solo defines reglas en las zonas donde realimente ocurren los datos.

## 4.5. Sistemas Borrosos Adaptativos y Neuroborrosos
- Sistema Borroso Adaptativo
Dispone de un mecanismo para modificarse a sí mismo. Esto se realiza para mejorar prestaciones, compensar cambios en la planta, reducir el error...

Se puede modificar:
- Antecedentes: funciones de pertenencia de entrada.
- Consecuentes: salida de cada regla.
- Reglas: estructura.

El método más sencillo es modificando los "Consecuentes", es decir, las reglas se mantienen fijas pero se ajustan la forma de los conjuntos de salida (Mamdani) o los coeficientes de las funciones (Sugeno).

- Sistemas Neuroborrosos
Combina estructura borrosa con aprendizaje tipo red neurnal. Se programa con datos. Cada capa de la red corresponde con una operación borrosa.

ANFIS es un algoritmo para identificar los parámetros de un controlador tipo Sugeno con una salida. Utiliza el descenso de gradiente para los antecedentes y mínimos cuadrados para los consecuentes (sistema híbrido). Utiliza una planta real para comparar el error y modificar sus parámetros.

## 4.6. Práctica Calefacción
### 4.6.1. Objetivo
En esta práctica se pide realizar un Controlador Difuso de Mamdani con el fin de controlar la calefacción de un invernadero. Para ello se disponen de dos sensores:
- Temperatura: rango de [0, 40]ºC
- Humedad: rango de [0, 100]%

Dependiendo de los datos medidos por los sensores se actuará con una caldera de gas realizando incrementos o decrementos de temperatura que van de [-15, 15]ºC

### 4.6.2. Variables de Estado (entradas)
Se requiere considerar 5 etiquetas lingüísticas para cada una de las variables de entrada.
- Muy Baja (MB).
- Baja (B).
- Normal (N).
- Alta (A).
- Muy Alta (A).

Para las clases se utilizarán tanto tipos triangulares como trapezoidales de la siguiente forma:

- Temperatura
<p align="center">
   <img width="496" height="285" alt="image" src="https://github.com/user-attachments/assets/e22a4595-b9a7-4792-80b9-9a0728d283d8" />
   <img width="242" height="337" alt="image" src="https://github.com/user-attachments/assets/afecc5db-6870-4223-bf77-b8bf150b5951" />
   <img width="511" height="239" alt="image" src="https://github.com/user-attachments/assets/fe61bb3c-fded-4d50-91d3-b26a1a6fff4a" />
</p>
- Humedad
<p align="center">
   <img width="500" height="285" alt="image" src="https://github.com/user-attachments/assets/c6569967-2c65-41b5-ad71-1ba80f088022" />
   <img width="237" height="322" alt="image" src="https://github.com/user-attachments/assets/54f4a151-bc2d-4b89-95fa-59c40af0ea3e" />
   <img width="511" height="239" alt="image" src="https://github.com/user-attachments/assets/702c7e75-85a1-4edd-a9af-a5999dbb4f29" />
</p>

### 4.6.3. Variable de Control (salida)
Se requiere considerar 7 etiquetas lingüísticas para cada la variable de salida.
- Bajada Grande (BG).
- Bajada Normal (BN).
- Bajada Pequeña (BP).
- Mantener (M).
- Subida Pequeña (SP).
- Subida Normal (SN).
- Subida Grande (SG).

Para las clases se utilizarán solamente tipos triangulares de la siguiente forma:

<p align="center">
   <img width="501" height="334" alt="image" src="https://github.com/user-attachments/assets/f2b20ab6-f4dc-4833-90d5-d1db1c496044" />
   <img width="238" height="333" alt="image" src="https://github.com/user-attachments/assets/58ec2425-8084-4099-bc31-618edb1a989a" />
   <img width="558" height="266" alt="image" src="https://github.com/user-attachments/assets/350a0bb6-7a43-43b0-9eee-ad13425b8f75" />
</p>

### 4.6.4. Partición del Espacio de Entrada (reglas difusas)
Para ello, la práctica da una tabla mostrando las salidas queridas dependiendo de las configuraciones de entrada (realiza una partición en rejilla).

<p align="center">
   <img width="460" height="265" alt="image" src="https://github.com/user-attachments/assets/62833023-d52a-4aaa-8a90-98e29564598f" />
</p>

Esto se aplica de la siguiente manera:
<p align="center">
   <img width="850" height="616" alt="image" src="https://github.com/user-attachments/assets/e520f8a2-e7c4-41df-85a1-ffd77c10c76c" />
</p>

### 4.6.5. Resultados Mamdani

Para que sea un controlador de Mamdani, se debe cumplir lo siguiente:
- Operación AND: mínimo.
- Operacion OR: máximo.
- Implicación: mínimo.
- Aggregación: máximo.
- Defuzzificación: centroide.

<p align="center">
   <img width="276" height="316" alt="image" src="https://github.com/user-attachments/assets/5b9a8f01-cb79-49b1-a827-0f6730903a3a" />
</p>

Se puede observar como para un valor de 20ºC y 63% de humedad, se activan las reglas 14 y 15 (son las únicas cuyos clases de entrada tienen grados de pertenencia son distintos a 0), finalmente calculando un centroide con valor negativo.

<img width="877" height="107" alt="image" src="https://github.com/user-attachments/assets/b3e87898-164d-468f-ab82-f9b904d31fca" />
<img width="257" height="55" alt="image" src="https://github.com/user-attachments/assets/d5e01671-6de2-4e7e-9435-74d6e77eb12b" />

Para valores altos y bajos de temperatura la actuación de la caldera es negativa y positiva respectivamente. Sin embargo, se puede observar que al usar el centroide como método de defuzzificación, nunca se llega a los extremos del rango (-15 y 15).
 
<p align="center">
   <img width="886" height="737" alt="image" src="https://github.com/user-attachments/assets/cf7fb223-b01c-4a03-a0fa-b10a4e0e9e6a" />
</p>

### 4.6.6. Resultados Cambiando Métodos

Cambiando los métodos ("AND", "OR", etc) obtenemos un implicación más suave que en el apartado anterior.

<p align="center">
   <img width="864" height="100" alt="image" src="https://github.com/user-attachments/assets/0469b013-ad85-4788-80d3-1b9f19e8b23f" />
   <img width="243" height="53" alt="image" src="https://github.com/user-attachments/assets/ed7cf13f-ed88-4a04-8086-319b61714b6c" />
</p>

Sin embargo, el camio no es muy apreciable al observar la superficie.
<p align="center">
   <img width="891" height="740" alt="image" src="https://github.com/user-attachments/assets/79dff6b1-a45c-4287-8394-37cd5d04b8ba" />
</p>

## 4.7. Práctica Sugeno
### 4.7.1. Objetivo
En esta práctica se pide realizar un Controlador Difuso de Sugeno con el fin de analizar la salida del controlador con distintas entradas. Para ello se disponen de dos entradas:
- X: rango de [-5, 5]
- Y: rango de [-5, 5]

### 4.7.2. Variables de Estado (entradas)
Se requiere considerar 2 etiquetas lingüísticas para cada una de las variables de entrada.
- Pequeño.
- Grande.

Para las clases se utilizarán tanto tipos "S-shaped" como "Z-shaped" de la siguiente forma:

- X
<p align="center">
   <img width="501" height="217" alt="image" src="https://github.com/user-attachments/assets/56d63b51-55c8-44f5-ac0b-e38d0ac00289" />
   <img width="234" height="331" alt="image" src="https://github.com/user-attachments/assets/60deaff0-46bc-428b-a930-69179362be79" />
   <img width="414" height="161" alt="image" src="https://github.com/user-attachments/assets/5bb74502-b406-40f0-8879-f1c02dbeed7a" />
</p>
- Y
<p align="center">
   <img width="501" height="217" alt="image" src="https://github.com/user-attachments/assets/0d2b2077-3c6b-416d-a6c2-4906b1c8dbe0" />
   <img width="234" height="331" alt="image" src="https://github.com/user-attachments/assets/e0c1fed8-b81e-4741-8bcd-6b629b76c23e" />
   <img width="414" height="161" alt="image" src="https://github.com/user-attachments/assets/03131b48-404a-4103-bdf1-cddaa0dde728" />
</p>

### 4.7.3. Saliza "Z" Sugeno
Para la salida del controlador difuso se escribirán las 4 ecuaciones lineales correspondiente a cada una de las reglas especificadas por el enunciado.

<p align="center">
   <img width="165" height="126" alt="image" src="https://github.com/user-attachments/assets/43e49d5b-3fcc-4fe7-8278-3c35bb5227fd" />
</p>

Para ello se tendrá encuenta que una función $z = a*x + b*y + c$ se escribirá como un vector de la siguiente manera: $[a, b, c]$.

<p align="center">
   <img width="503" height="262" alt="image" src="https://github.com/user-attachments/assets/bb0ac3ea-b468-4fa7-8cdf-474bdc6045c3" />
</p>

### 4.7.4. Reglas Difusas
Finalmente, teniendo las reglas deseadas por el enunciado:

<p align="center">
   <img width="698" height="120" alt="image" src="https://github.com/user-attachments/assets/d9f911af-582b-4bba-b8e5-f9dce83f32f2" />
</p>

se relacionan en matlab de la siguiente manera:

<p align="center">
   <img width="854" height="127" alt="image" src="https://github.com/user-attachments/assets/df109ad8-955a-45ab-a13e-ded203b8fecf" />
</p>

### 4.7.7. Resultados Sugeno
Se comprueba que la superficie sea igual a la que da el enunciado.

<p align="center">
   <img width="886" height="736" alt="image" src="https://github.com/user-attachments/assets/ccb4b750-fef0-4dfb-bed9-0139371d4151" />
   <img width="436" height="345" alt="image" src="https://github.com/user-attachments/assets/9298da4e-7d3e-4f5d-bf31-e165d885a40e" />
</p>

## 4.8. Práctica Tomar Curva
### 4.8.1. Objetivo
En esta práctica se pide realizar un Controlador Difuso de Sugeno con el fin de controlar la velocidad angular de un robot móvil teniendo en cuenta ciertas distancias y el ángulo del mismo. Para ello se disponen de cuatro entradas:
- Distancia al Inicio de la Curva: rango de [0, 150]cm
- Distancia a la Barrera Interior: rango de [0, 150]cm
- Ángulo: rango de [-90, 90]º
- Distancia a la Barrera Exterior: rango de [0, 150]cm

<p align="center">
   <img width="170" height="162" alt="image" src="https://github.com/user-attachments/assets/7dc8967a-1644-4a5e-abef-c84bd8022862" />
</p>

Esta pŕactica se realizará en código por lo que tras crear el "fis" de la siguiente manera:
```matlab
fis = sugfis("Name","CarBendSugeno");

fis.AndMethod = "min"; 
fis.OrMethod  = "max";
fis.ImplicationMethod = "prod"; 
fis.AggregationMethod  = "sum";
```

se crean las entradas:

```matlab
fis = addInput(fis,[0 150],"Name","dis_curva");   % distancia al inicio curva
fis = addInput(fis,[0 150],"Name","dis_dentro");   % distancia a barrera interior
fis = addInput(fis,[-90 90],"Name","angulo");  % ángulo
fis = addInput(fis,[0 150],"Name","dis_fuera");   % distancia a barrera exterior
```

### 4.8.2. Variables de Estado (entradas)
Se requiere considerar distintas etiquetas lingüísticas para cada una de las variables de entrada.

Para las clases se utilizarán tanto tipos "triangulares" como "trapezoidales" de la siguiente forma:

- Dis_Curva
<p align="center">
   <img width="577" height="154" alt="image" src="https://github.com/user-attachments/assets/9ed99b0a-f66b-4ec5-8769-21d2c118c4b6" />
</p>

```matlab
% distancia al inicio curva
fis = addMF(fis,"dis_curva","trimf",[0 0 50],"Name","small");
fis = addMF(fis,"dis_curva","trimf",[30 60 90],"Name","medium");
fis = addMF(fis,"dis_curva","trapmf",[70 140 150 150],"Name","big");
```

<p align="center">
   <img width="336" height="194" alt="image" src="https://github.com/user-attachments/assets/7ed577de-2689-4511-acec-fd175cf21c83" />
</p>

- Dis_Dentro
<p align="center">
   <img width="584" height="130" alt="image" src="https://github.com/user-attachments/assets/8be7e9c3-672a-4da2-b079-8068c4c8821d" />
</p>

```matlab
% distancia a barrera interior
fis = addMF(fis,"dis_dentro","trimf",[0 0 40],"Name","small");
fis = addMF(fis,"dis_dentro","trapmf",[20 80 150 150],"Name","big");
```

<p align="center">
   <img width="336" height="194" alt="image" src="https://github.com/user-attachments/assets/a3a848c9-9ee9-4a71-a863-267476d6dbd9" />
</p>

- Ángulo
<p align="center">
   <img width="564" height="141" alt="image" src="https://github.com/user-attachments/assets/0e982802-e421-4526-b785-6ed6fee567b2" />
</p>

```matlab
% ángulo
fis = addMF(fis,"angulo","trapmf",[-90 -90 -60 -20],"Name","outwards");
fis = addMF(fis,"angulo","trimf",[-30 0 30],"Name","forward");
fis = addMF(fis,"angulo","trapmf",[20 60 90 90],"Name","inwards");
```

<p align="center">
   <img width="336" height="194" alt="image" src="https://github.com/user-attachments/assets/83d4c1cc-f17e-4285-8bf7-38ce63ce9c3c" />
</p>

- Dis_Fuera
<p align="center">
   <img width="578" height="139" alt="image" src="https://github.com/user-attachments/assets/725c9826-0c86-4fd6-a711-f63fc3788b9e" />
</p>

```matlab
% distancia a barrera exterior
fis = addMF(fis,"dis_fuera","trimf",[0 0 40],"Name","small");
```

<p align="center">
   <img width="336" height="194" alt="image" src="https://github.com/user-attachments/assets/e469d0c1-0867-4536-be07-518f67d250fd" />
</p>

### 4.8.3. Saliza "Z" Sugeno
Para la salida del controlador difuso se escribirán las 20 ecuaciones lineales correspondiente a cada una de las reglas especificadas por el enunciado.

<p align="center">
   <img width="392" height="407" alt="image" src="https://github.com/user-attachments/assets/8c6511bf-342d-47ce-adb0-033b83831323" />
</p>

Para ello se tendrá encuenta que una función $z = p_1*x_1 + p_2*x_2 + p_3*x_3 + p_4*x_4 + p_0$ se escribirá como un vector de la siguiente manera: $[p_1, p_2, p_3, p_4, p_0]$.

```matlab
P = [
  3.000  0.000  0.000 -0.045 -0.004
  3.000  0.000  0.000 -0.030 -0.090
  3.000 -0.041  0.004  0.000  0.000
  0.303 -0.026  0.061 -0.050  0.000
  0.000 -0.025  0.070 -0.075  0.000
  3.000 -0.066  0.000 -0.034  0.000
  2.990 -0.017  0.000 -0.021  0.000
  1.500  0.025  0.000 -0.050  0.000
  3.000 -0.017  0.005 -0.036  0.000
  0.053 -0.038  0.080 -0.034  0.000
 -1.220 -0.016  0.047 -0.018  0.000
  3.000 -0.027  0.000 -0.044  0.000
  7.000 -0.049  0.000 -0.041  0.000
  4.000 -0.025  0.000 -0.100  0.000
  0.370  0.000  0.000 -0.007  0.000
 -0.900  0.000  0.034 -0.030  0.000
 -1.500  0.000  0.005 -0.100  0.000
  1.000  0.000  0.000 -0.013  0.000
  0.000  0.000  0.000  0.006  0.000
  0.000  0.000  0.000 -0.010  0.000
];

% Crear 20 MFs de salida
for i = 1:20

    p0 = P(i,1);
    p1=P(i,2);
    p2=P(i,3);
    p3=P(i,4);
    p4=P(i,5);

    fis = addMF(fis,"eta","linear",[p1 p2 p3 p4 p0],"Name",sprintf("R%d",i));
end
```

### 4.8.4. Reglas Difusas
Finalmente, teniendo las reglas deseadas por el enunciado:

<p align="center">
   <img width="790" height="401" alt="image" src="https://github.com/user-attachments/assets/3873c84b-aa04-49f3-9b57-cc188b2a6d0c" />
</p>

se relacionan en matlab de la siguiente manera:

```matlab
% Cada fila de "ruleList" es: f_in_1, f_in_2, f_in_3, f_in_4, f_out, weight, AND/OR
% dis_curva (f_in_1) = small, medium, big
% dis_dentro (f_in_2) = small, big
% angulo (f_in_3) = outwards, forward, inwards
% dis_fuera (f_in_4) = small
ruleList = [
              0 0 1 1  1  1 1   % R1
              0 0 2 1  2  1 1   % R2
              1 1 1 0  3  1 1   % R3
              1 1 2 0  4  1 1   % R4
              1 1 3 0  5  1 1   % R5
              1 2 1 0  6  1 1   % R6
              1 2 2 0  7  1 1   % R7
              1 2 3 0  8  1 1   % R8
              2 1 1 0  9  1 1   % R9
              2 1 2 0  10  1 1  % R10
              2 1 3 0  11  1 1  % R11
              2 2 1 0  12  1 1  % R12
              2 2 2 0  13  1 1  % R13
              2 2 3 0  14  1 1  % R14
              3 1 1 0  15  1 1  % R15
              3 1 2 0  16  1 1  % R16
              3 1 3 0  17  1 1  % R17
              3 2 1 0  18  1 1  % R18
              3 2 2 0  19  1 1  % R19
              3 2 3 0  20  1 1  % R20
          ];

fis = addRule(fis,ruleList);
```

### 4.8.7. Resultados 
- Reglas Activadas.
De las 20 reglas descritas, al utilzar la entrada $x = [10, 30, 0, 50]$ se activarán solo las reglas que no tengan valores nulos en sus funciones de pertencia. En este caso la regla 4 y 7.

<p align="center">
   <img width="592" height="49" alt="image" src="https://github.com/user-attachments/assets/21756bf0-9d75-480b-9889-d9e5d8aa0333" />
   <img width="592" height="49" alt="image" src="https://github.com/user-attachments/assets/aefaafae-b9d6-40b3-a6c6-4a36621213bc" />
   <img width="112" height="51" alt="image" src="https://github.com/user-attachments/assets/7ab3bd66-e7ab-43e4-800e-4ceceeef8ba0" />
</p>

El giro medio da un valor de $\eta = 2.2518$.

- Valores de las Funciones de Pertenencia.
Se observa que para la misma entrada se obtienen los siguientes grados de pertenencia:
   - Dis_Curva:
<p align="center">
   <img width="160" height="54" alt="image" src="https://github.com/user-attachments/assets/211f74bf-32e2-413f-a3d4-5bd64ed31346" />
   <img width="99" height="49" alt="image" src="https://github.com/user-attachments/assets/ed3f745b-a0ee-47e0-b867-d970a141f715" />
   <img width="99" height="49" alt="image" src="https://github.com/user-attachments/assets/fae1822f-f657-40d6-b951-aafe8f908025" />
   <img width="99" height="49" alt="image" src="https://github.com/user-attachments/assets/5ad04ec7-b813-4b27-980e-9978018206d6" />
</p>
   - Dis_Dentro:
<p align="center">
   <img width="159" height="35" alt="image" src="https://github.com/user-attachments/assets/c434408f-a3a2-44d4-86b0-4ab8a4c7ddc8" />
   <img width="99" height="49" alt="image" src="https://github.com/user-attachments/assets/b4fcf558-ce4d-4b08-924c-831b78e90875" />
   <img width="99" height="49" alt="image" src="https://github.com/user-attachments/assets/787bce64-e60d-4e0f-8b20-55deb6a32542" />
</p>
   - Ángulo:
<p align="center">
   <img width="162" height="49" alt="image" src="https://github.com/user-attachments/assets/44a0b7b1-a902-475c-a906-0a1965768264" />
   <img width="99" height="49" alt="image" src="https://github.com/user-attachments/assets/a205804c-7e27-4c07-9246-59b4101f6bca" />
   <img width="99" height="49" alt="image" src="https://github.com/user-attachments/assets/c2e48642-76ef-4a6c-b3ee-c88676c41e57" />
   <img width="99" height="49" alt="image" src="https://github.com/user-attachments/assets/8f7724ac-ad52-4d55-83d2-2bf7e1a010e7" />
</p>
   - Dis_Fuera:
<p align="center">
   <img width="141" height="26" alt="image" src="https://github.com/user-attachments/assets/4c8ef057-3b8f-4b60-becf-8e47ae5dc24c" />
   <img width="99" height="49" alt="image" src="https://github.com/user-attachments/assets/c60cf7ac-1c61-4f6a-99d0-82c38af5f3b4" />
</p>

- Velocidad de Rotación Aplicada
Como se ha comentado antes, al ejecutar el comando:
```
x = [10 30 0 50];
eta = evalfis(fis, x)
```

se obtiene un valor de $\eta = 2.2518$.
- Distintas Configuraciones
La siguiente gráfica muestra como para cada valor de $x_i$ (siendo las otras entradas constantes), varía el valor de la velocidad angular $\eta$.

<p align="center">
   <img width="666" height="384" alt="image" src="https://github.com/user-attachments/assets/f8014bb1-cdbc-4924-be9a-20b73dfc52f6" />
</p>

   - Dis_Curva: Se comprueba como la función $\eta$ se puede dividir en 3 partes correspondiendo cada una en una de las clases difusas de dicha entrada. Se puede comprobar como cuanto más cerca se encuentra de la curva (menor $x_1$), el valor de $\eta$ aumenta.

   - Dis_Dentro: Se comprueba como la función $\eta$ se puede dividir en 2 partes correspondiendo cada una en una de las clases difusas de dicha entrada. Se puede comprobar como cuanto más cerca se encuentra del borde interior (menor $x_2$), el valor de $\eta$ disminuye. Se comprueba también que para valores nulos del grado de pertenencia a "small", el valor de $\eta$ se vuelve constante.

   - Ángulo: Se comprueba como la función $\eta$ se puede dividir en 3 partes correspondiendo cada una en una de las clases difusas de dicha entrada. Se puede comprobar como cuanto más positivo es el ángulo del robot móvil (mayor $x_3$), el valor de $\eta$ disminuye.

   - Dis_Fuera: Se comprueba como la función $\eta$ se puede dividir en 2 partes correspondiendo cada una en una de las clases difusas de dicha entrada ("small" y "nada"). Se puede comprobar como cuanto más cerca se encuentra del borde exterior (menor $x_4$), el valor de $\eta$ aumenta.


## 4.9. Práctica PI
### 4.9.1. Objetivo
En esta práctica se pide realizar un Controlador Difuso de Mamdani con el fin de realizar un control PI con el fin de que una planta llegue a la referencia pedida (en este caso una función "Step"). Para ello se disponen de dos entradas:
- Error: rango de [-1, 1]
- Derivada del Error: rango de [-1, 1]

Aunque parezca un controlador PD (debido al uso de la derivada del error), la salida del controlador FIS será un incremento de la actuación de la planta ($dU$), por lo que al integra dicha salida, el controlador FIS actúa como un controlador PI. 

Esta pŕactica se realizará en código por lo que tras crear el "fis" de la siguiente manera:
```matlab
fis = mamfis("Name","PI");

fis.AndMethod = "min"; 
fis.OrMethod  = "max";
fis.ImplicationMethod = "min"; 
fis.AggregationMethod  = "max";
fis.DefuzzificationMethod  = "centroid";
```

se crean las entradas:

```matlab
fis = addInput(fis,[-1 1],"Name","e");      % Error
fis = addInput(fis,[-1 1],"Name","de");     % Integral del Error
```

### 4.9.2. Variables de Estado (entradas)
Se requiere considerar 5 etiquetas lingüísticas para cada una de las variables de entrada.
- Negativo Grande (NG).
- Negativo Pequeño (NP).
- Normal (Z).
- Positivo Pequeño (PP).
- Positivo Grande (PG).

Para las clases se utilizarán tanto triangulares de la siguiente forma:

- Error
```matlab
fis = addMF(fis,"e","trimf",[-1 -1 -0.5],"Name","NG");
fis = addMF(fis,"e","trimf",[-1 -0.5 0],"Name","NP");
fis = addMF(fis,"e","trimf",[-0.5 0 0.5],"Name","Z");
fis = addMF(fis,"e","trimf",[0 0.5 1],"Name","PP");
fis = addMF(fis,"e","trimf",[0.5 1 1],"Name","PG");
```
<p align="center">
   <img width="695" height="179" alt="image" src="https://github.com/user-attachments/assets/1a5a2047-adee-4c0c-9014-b85b18adca69" />
</p>

- Derivada del Error
```matlab
fis = addMF(fis,"de","trimf",[-1 -1 -0.5],"Name","NG");
fis = addMF(fis,"de","trimf",[-1 -0.5 0],"Name","NP");
fis = addMF(fis,"de","trimf",[-0.5 0 0.5],"Name","Z");
fis = addMF(fis,"de","trimf",[0 0.5 1],"Name","PP");
fis = addMF(fis,"de","trimf",[0.5 1 1],"Name","PG");
```
<p align="center">
   <img width="695" height="179" alt="image" src="https://github.com/user-attachments/assets/4ba3ea8d-f4d5-4359-8ca7-423f214bb253" />
</p>

### 4.9.3. Variable de Control (salida)
Para la variable de salida se utilizarán las 5 mismas etiquetas que para las variables de entrada.

```matlab
fis = addOutput(fis,[-10 10],"Name","DeltaU");

fis = addMF(fis,"DeltaU","trimf",[-1 -1 -0.5],"Name","NG");
fis = addMF(fis,"DeltaU","trimf",[-1 -0.5 0],"Name","NP");
fis = addMF(fis,"DeltaU","trimf",[-0.5 0 0.5],"Name","Z");
fis = addMF(fis,"DeltaU","trimf",[0 0.5 1],"Name","PP");
fis = addMF(fis,"DeltaU","trimf",[0.5 1 1],"Name","PG");
```

### 4.9.4. Partición del Espacio de Entrada (reglas difusas)
Para ello, la práctica da una tabla mostrando las salidas queridas dependiendo de las configuraciones de entrada (realiza una partición en rejilla).

<p align="center">
   <img width="708" height="262" alt="image" src="https://github.com/user-attachments/assets/9f21b01b-65a9-467d-8abf-4a842de85689" />
</p>

Esto se aplica de la siguiente manera:
```matlab
ruleList = [
              1 1  1  1 1;
              1 2  1  1 1;
              1 3  1  1 1;
              1 4  2  1 1;
              1 5  3  1 1;
              2 1  1  1 1;
              2 2  1  1 1;
              2 3  2  1 1;
              2 4  3  1 1;
              2 5  4  1 1;
              3 1  1  1 1;
              3 2  2  1 1;
              3 3  3  1 1;
              3 4  4  1 1;
              3 5  5  1 1;
              4 1  2  1 1;
              4 2  3  1 1;
              4 3  4  1 1;
              4 4  5  1 1;
              4 5  5  1 1;
              5 1  3  1 1;
              5 2  4  1 1;
              5 3  5  1 1;
              5 4  5  1 1;
              5 5  5  1 1
            ];

fis = addRule(fis,ruleList);
```

### 4.9.5. Resultados PI
El Controlador PI se realizará de la siguiente manera (utilizando el FIS creado en matlab).

<p align="center">
   <img width="835" height="224" alt="image" src="https://github.com/user-attachments/assets/1022f853-90be-43ee-a78f-cede3fd3c40f" />
</p>

Finalmente nuestro sistema sería el siguiente:

<p align="center">
   <img width="835" height="224" alt="image" src="https://github.com/user-attachments/assets/b931c80e-8c4e-4fa4-a607-59178b58e9ee" />
</p>

El resultado obtenido ante la referencia "Step" es:

<p align="center">
   <img width="553" height="369" alt="image" src="https://github.com/user-attachments/assets/bddc22f1-aff0-4891-b7af-f84fa2e5b4be" />
</p>

# 5. Modelado NeuroBorroso
## 5.1. Ejercicio 1
### 5.1.1. Objetivo
En esta práctica se pide que dados unos puntos del (X, Y), un modelo neuroborroso sea entrenado con el fin de crear una función que pase por todos esos puntos.

Para ello se utilizarán puntos de la función $y = 0.6*sin(\pi*x) + 0.3*sin(3\pi*x) + 0.1*sin(5\pi*x)$ tanto para entrenar el modelo como para validarlo.

```matlab
_puntos = 51;
x = linspace(-1,1,n_puntos)';

y = 0.6*sin(pi*x) + 0.3*sin(3*pi*x) + 0.1*sin(5*pi*x);

data = [x y];

trndata = data(1:2:n_puntos,:);  % impares -> train
chkdata = data(2:2:n_puntos,:);  % pares  -> validation
```

<p align="center">
   <img width="534" height="350" alt="image" src="https://github.com/user-attachments/assets/7f2ea6a7-dcb1-40ae-8252-d7ec14dc1421" />
</p>

### 5.1.2. Crear el FIS
El entrenamiento consiste en modificar las funciones "MFs" del FIS con el fin de que se adapten a los datos entregados. En este ejercicio se utilizarán 5 "MFs" del tipo "campana generalizada".

```matlab
numMFs  = 5;
mfType  = 'gbellmf';     % campana generalizada

fismat = genfis1(trndata, numMFs, mfType);
```
<p align="center">
   <img width="531" height="360" alt="image" src="https://github.com/user-attachments/assets/497cecd2-de07-4b73-803f-3e5aba988551" />
</p>

### 5.1.3. Entrenamiento del Modelo
Con el fin de entrenar el Modelo Neuroborroso se utilizará ANFIS. En este caso se entrenará el modelo 40 épocas.
``` matlab
numEpochs = 40;

[fismat1, trnErr, ss, fismat2, chkErr] = anfis(trndata, fismat, numEpochs, NaN, chkdata);
```

Se puede comprobar como el RMSE de los datos se reduce a prácticamente 0.

<p align="center">
   <img width="565" height="361" alt="image" src="https://github.com/user-attachments/assets/3b523ef1-e14d-4a55-8006-36e6b6afc2fb" />
</p>

Como se observa en la imágen siguiente, las funciones de pertenencia varían de la siguiente manera:

<p align="center">
   <img width="565" height="361" alt="image" src="https://github.com/user-attachments/assets/5d3e58af-e76f-42b9-a17a-c3775d63fe7f" />
</p>

### 5.1.4. Resultados
Se observa la función creada por el modelo y se comprueba si los puntos utilizados coinciden en la función.

<p align="center">
   <img width="583" height="300" alt="image" src="https://github.com/user-attachments/assets/77f902f2-e223-4d12-8932-e5fae6ff718f" />
</p>

El cambio de la función FIS ha sido el siguiente:
<p align="center">
   <img width="464" height="422" alt="image" src="https://github.com/user-attachments/assets/8001f305-639e-4724-b572-c0068bc4563d" />
</p>

Aunque el entrenamiento ha sido bueno, la función del modelo no es exáctamente igual a la querida. Sin embargo el error es mínimo.
<p align="center">
   <img width="833" height="533" alt="image" src="https://github.com/user-attachments/assets/8d6c6704-6f98-4a0e-81b4-b833c7ed75f5" />
</p>

## 5.2. Ejercicio 1
### 5.2.1. Objetivo
Entrenar un modelo Neuroborroso como en el ejercicio anterior e implementar dicho modelo en Simulink. Se comprobará como un pequeño error en la función no lineal dada por el modelo, al introducirla en un sistema dinámico, el error se acentúa.

Para ello se utilizará el mismo procedimiento que el del ejercicio anterior, pero siguiente la función $y = -2x-x^2$.

### 5.2.2. Uso del Mismo Procedimiento.
Al realizar el entrenamiento de la misma manera que en el ejercicio anterior (mismo número de épocas, mismo número de funciones de pertenencia...), el error en este caso es bastante mayor.

<p align="center">
   <img width="566" height="354" alt="image" src="https://github.com/user-attachments/assets/e0a06e90-8ff7-4b54-80b8-b1089e625ed2" />
</p>

Esto se puede observar también en las gráficas de salida.

<p align="center">
   <img width="565" height="364" alt="image" src="https://github.com/user-attachments/assets/7ca139f0-481a-43ed-9f6a-243cbb3cc502" />
   <img width="565" height="364" alt="image" src="https://github.com/user-attachments/assets/f9b905c9-ab54-42f8-a874-53b5fec57154" />
</p>

### 5.2.3. Implementación en Simulink
El enunciado pide un sistema dinámico tal que $\ddot{x} = -0.6*\dot{x} + f(x)$ donde $f(x) = -2x - x^2$.

<p align="center">
   <img width="870" height="629" alt="image" src="https://github.com/user-attachments/assets/c8ee7665-590b-4449-bfea-6bd4643d264e" />
</p>

Al final, debido al error mostrado, se puede observar como el modelo real no tiene nada que ver con el dado por el FIS.

<p align="center">
   <img width="560" height="367" alt="image" src="https://github.com/user-attachments/assets/4dd86a08-efd9-4920-8b23-47ef6d2395a6" />
</p>

### 5.2.4. Mejora del Modelo
Para reducir el error del modelo FIS, se utilizan 11 funciones de pertenencia y 60 épocas.
<p align="center">
   <img width="560" height="356" alt="image" src="https://github.com/user-attachments/assets/e38dac4f-b7da-4d8b-8349-c9b71cae957d" />
</p>

Esto reduce el error drásticamente:
<p align="center">
   <img width="560" height="356" alt="image" src="https://github.com/user-attachments/assets/5cee8c6a-e8a2-425f-b4b5-9c2d11f9594e" />
   <img width="560" height="356" alt="image" src="https://github.com/user-attachments/assets/effd8167-9d0a-4586-94f4-901c555e38db" />
</p>

Finalmente el resultado del sistema dinámico dado en simulink es el siguiente:
<p align="center">
   <img width="560" height="356" alt="image" src="https://github.com/user-attachments/assets/3a4d04c1-460c-472d-b4af-7074f30fc898" />
</p>

# 6. Estabilidad de Sistemas de Control Borroso
# 7. Videos Youtube Redes Neuronales Artificiales
[video](https://www.youtube.com/watch?v=HaSNxHCYyf0)
## 7.1. Ventajas
- Aprendizaje Adaptativo: Tiene un periodo de entrenamiento en el que obtiene los datos de la información dada por el usuario y obtiene un patrón.
- Autoorganización: Durante su entrenamiento cambian las formas en las que las neuronas se conectan entre ellas.
- Tolerancia a Fallos: Tiene cierta flexibilidad (presenta soluciones aunque no se le presenten todos los datos).
- Operación en Tiempo Real: Una red neuronal ya entrenada tarda muy poco tiempo en ejecutarse.
- Fácil Inserción en la Tecnología Existente: Es fácil de utilizar en cualquier tecnología existente.

## 7.2. Neuronas Biológicas

<p align="center">
   <img width="604" height="377" alt="image" src="https://github.com/user-attachments/assets/98151c21-dc1a-4230-be68-55c98aa0906d" />
</p>

- Dendritas: La neurona obtiene información del exterior.
- Axón: Las neuronas generan una salida al exterior (otra neurona o a un órgano).
- Botones (pie): Multiplexan la salida para entregar la misma salida a varios elementos.
- Sinópsis: Conexion entre varias neuronas (hay un espacio entre ellas por el que se envían neurotransmisores o descargas eléctricas). En el cerebro hay aproximadamente 10000 conexiones por cada neurona.
   - Sinópsis Excitadora: Lo recibido hace que la neurona aumente su estado (se cargue).
   - Sinópsis Inhibidora: Lo recibido hace que la neurona disminuya su estado (se descargue).
   - Sinópsis Neutra: Lo recibido no afecta a la neurona.
   - Cuando una neurona se carga hasta un umbral, envía una señal de activación por su axón.

## 7.3. Neuronas Artificiales

<p align="center">
   <img width="592" height="281" alt="image" src="https://github.com/user-attachments/assets/14032912-5aed-4d68-8794-ad5183e4d9f5" />
</p>

- Conexiones de entrada ($x_j$): La neurona recibe $N$ valores de entrada. Este valor será un número que se encontrará en un intervalo (puede ser el intervalo $[-\infty, \infty]$.
- Pesos de las Conexiones ($w_ji$): Cada valor de entrada entará multiplicada por un peso. El subíndice $ji$ significa que ese es el peso de la rama que va desde la neurona $j$ hasta la neurona $i$.
   - Si $w_ji > 0$: Excitadora.
   - Si $w_ji < =$: Inhibitoria.
   - Si $w_ji = 0$: Neutra.
- Entrada Neta: Es la suma de lo que le llega finalmente a la neurona. Sigue la siguiente ecuación $\sum_{j=1}^{N}(w_ji * x_j)$.
- Función de Activación: Regla matemática la cual tiene como entrada la entrada neta. Si el valor es mayor a un Umbral de Activación, la neurona se activa. Las funciones pueden ser escalón, identidad, lineal mixta, ReLU, etc.
- Función de Salida: Tiene como entrada el valor de la función de activación y devuelve la salida de la neurona $y_i$. Este valor se puede multiplexar. Las funciones pueden ser escalón, mixta, sigmoidal, Gauss, etc.

Una Red Neuronal Artificial (RNA) común se ve así (siendo cada bloque negro una neurona).

<p align="center">
   <img width="608" height="371" alt="image" src="https://github.com/user-attachments/assets/af4791ad-565f-45fa-ba99-d154b21b99d1" />
</p>

Los componentes de una RNA son: 
- La capa de Entrada tendrá tantas neuronas como entradas queremos darle al sistema.
- La capa de Salida tendrá tantas neuronas como salidas queremos darle al sistema.
- Las capas Ocultas tendrán tantos niveles y tantas neuronas por nivel como lo exija el problema (si el problema es complejo se necesitarán más). Existen distintos modelos de RNA los cuales dan una idea de como utilizarlos.

## 7.4. Modelos de RNA
El modelo de RNA a elegir depende de: 
- El tipo de Información E/S: Pueden manejar valores binarios o valores continuos dentro de un rango. De esto dependerá la Función de Activación y la Función de Salida a elegir. Es importante saber el Tipo de Asociación de Información E/S.

   - Heteroasociativa (Aprendizaje Supervisado): Se le dan a la RNA un conjunto de patrones de entrada y una salida deseada para cada patrón. Mi RNA tiene que aprender a asociar los datos de entrada con las salidas deseadas.

<p align="center">
   <img width="556" height="182" alt="image" src="https://github.com/user-attachments/assets/69b3bf46-ce19-44c5-a12e-d98a85a75094" />
</p>

   - Autoasociativa (Aprendizaje No Supervisado): Se le dan a la RNA un conjunto de patrones de entrada. Mi RNA tiene que aprender a diferenciar y a agrupar los patrones.

<p align="center">
   <img width="1071" height="319" alt="image" src="https://github.com/user-attachments/assets/75d4c5d2-1f3f-41e2-b84c-e92be93e2be2" />
</p>

- La topología de la red
   - Cantidad de Capas: Multicapa, Bicapa o Monocapa

<p align="center">
   <img width="625" height="431" alt="image" src="https://github.com/user-attachments/assets/b4e9303a-538b-4c2c-94c2-978016b5ae1a" />
</p>

   - Cantidad de Neuronas por Capa.
   - Tipo y Grado de Conectividad entre Neuronas: Es total si cada neurona de una capa anterior se conecta con todas las neuronas de la siguiente capa. Es parcial si no lo hace (esto se hace cuando en las capas ocultas hay tantas neuronas que la memoria RAM no puede tratar todos lo pesos).

   - Formas de Conexión: Puede existir la propagación hacia alante o hacia atrás (neuronas de la misma capa, de la capa anterior o a sí misma).

- La estrategia de entrenamiento a utilizar.
   - Supervisado: Un agente externo suministra información extra al algoritmo para que pueda aprender.
   - No Supervisado: Solo se suministran los datos de entrada y la RNA aprende a clasificar los datos.
   - Off-line: Una vez aprendido, no olvida lo aprendido pero no aprende cuando va funcionando.
   - On-line: Una vez aprendido, cuando esté siendo utilizado seguirá aprendiendo.

<p align="center">
   <img width="1328" height="596" alt="image" src="https://github.com/user-attachments/assets/fad4d723-32aa-4e13-a878-39e47cfdca15" />
</p>

   - Por Corrección de Error: Se ajustan los pesos de la red para minimizar el error entre una salida deseada y la dada por la RSA.
   - Estocástico: Los pesos se cambian al azar.
   - Por Refuerzo: Se busca minimizar el error pero utilizamos una función la cual da una valoración de la salida dada por la red (Es como el juego de frío, templado o caliente).
   - Hebbiano: Se basa en las neuronas del gusto, el olfato y el oido.
   - Competitivo / Cooperativo: Las neuronas hacen un trabajo conjunto para realizar una ordenación global y finalmente compiten entre ellas para realizar un ajuste fino.

## 7.6. RNA Perceptrón
El perceptrón es una RNA monocapa y neurona única.

<p align="center">
   <img width="961" height="333" alt="image" src="https://github.com/user-attachments/assets/bbc00dee-0b72-4cea-89aa-a1ade7dce0f6" />
</p>

Es una RNA de tipo Corrección de Error (Supervisado y Off-line). Se basa en aprendizaje por repetición hasta conseguir un error máximo querido.

<p align="center">
   <img width="335" height="344" alt="image" src="https://github.com/user-attachments/assets/93e77e66-833a-46dd-90d1-14d4ca6f3160" />
</p>

Lo que realiza este proceso es separar 2 patrones (naranja y azul). Ajustará los pesos de sus dos entradas con el fin de pasar de la linea de la primera imagen a la de la segunda.

<p align="center">
   <img width="318" height="287" alt="image" src="https://github.com/user-attachments/assets/c13f90bc-a9d7-4bdb-bf74-412708f4d5d0" />
   <img width="644" height="556" alt="image" src="https://github.com/user-attachments/assets/030885e4-fda3-4161-a8e8-43b3c427d02e" />
</p>

En un principio la red neuronal obtiene un patrón, dice que es naranja, comprueba que en realidad debería ser azul y finalmente ajusta los pesos para intentar que la próxima vez ese patrón sea azul.

Un ejemplo práctico sería el siguiente. Queremos realizar una puerta AND con una neurona. La neurona empezará así.

<p align="center">
   <img width="937" height="318" alt="image" src="https://github.com/user-attachments/assets/17b9eb61-1dfb-4a8d-a2ff-0ac19baeb6bb" />
</p>

- La suma neta es igual a: $Net = x_1 * w_1 + x_2 * w_2 - \theta$
- La función de Activación es igual a la identidad: $A(Net) = Net$
- La función de Salida es igual al escalón: $S(A) = 0 si A <= 0$ o $S(A) = 1 si A > 0$.

Tenemos las entradas $x_1 = 1$ y $x_2 = 0$ (esto debería dar $y_d = 0$). Utilizando las funciones anteriores tenemos que: $1 * 0.5 + 0 * 0.5 - 0.2 = 0.3 > 0 \rightarrow y = 1$. 

Como hay un error ajustamos el peso con la siguiente ecuación $\Delta W_i = (Y - Y_d) * X_i * \alpha$ (siendo $\alpha$ el coeficiente/tasa de entrenamiento). Ajustamos el peso con un valor de $\alpha = 0.3$: $\Delta W_1 = (1 - 0) * 1 * 0.3 = 0.3 \rightarro W_1 = 0.5 - 0.3 = 0.2$ y $\Delta W_2 = (1 - 0) * 0 * 0.3 = 0 \rightarro W_2 = 0.5 - 0 = 0.5$. Este proceso se repite hasta que con las entradas $x_1 = 1$ y $x_2 = 0$ obtengamos el valor querido. Cuando esto se obtenga, pasamos al siguiente patrón (por ejemplo $x_1 = 0$ y $x_2 = 1$). Finalmente se comprueban todos los patrones por si al modificar los últimos pesos se ha creado un error en patrones anteriores.

Un valor de $\alpha$ hará que tarde más en aprender un patrón pero es más complicado que lo olvide al aprender patrones nuevos.

- Recomendaciones de Perceptrón
   - Utilizar el valor del umbral $\theta$ como un peso más que se pueda cambiar.
   - Se suele trabajar solo con valores binarios.
   - Conveniente usar un $\alpha$ entre 0.05 y 0.3.
   - Normalmente los valores de $w_i$ se encuentran entre -0.5 y 0.5.

## 7.6. RNA Back Propagation (MultiPerceptrón)

[PDF Percepción.pdf](https://github.com/user-attachments/files/23696309/Tema.9.pdf)

Ejemplo (Puerta XOR). Vamos a utilizar la función de activación sigmoidal.

<p align="center">
   <img width="609" height="258" alt="image" src="https://github.com/user-attachments/assets/c3ea5524-de50-434b-afe3-81932d9bb2a2" />
</p>

- La suma neta es igual a: $Net = \sum_{j=1}^{N}(w_ji * x_j) - \theta$
- La función de Activación es igual a la identidad: $A(Net) = \frac{1}{1 + e^{-Net}}$
- La función de Salida es igual al escalón desplazado: $S(A_6) = 0 si A_6 <= 0.5$ o $S(A_6) = 1 si A_6 > 0.5$.

Empezaremos con estos valores ($N$ son los valores de $\theta$).

<p align="center">
   <img width="807" height="376" alt="image" src="https://github.com/user-attachments/assets/c89dc455-8bd4-4fb6-957b-98cb04537efb" />
   <img width="295" height="444" alt="image" src="https://github.com/user-attachments/assets/f0aeaf1b-3a0b-4eba-8f70-d9af2621565a" />
</p>

Los primeros valores de entrada serán $x_1 = 1$ y $x_2 = 1$ (queriendo un resultado deseado de $y_d = 0$).

<p align="center">
   <img width="609" height="250" alt="image" src="https://github.com/user-attachments/assets/842e8d1a-d281-4871-8bfa-2f78d7d96975" />
</p>

Propagamos el error hacia atrás viendo cómo actúa cada peso sobre el error final. El gradiente de cada neurona se calcula como $\delta_K = F'(Net_k) * \sum (\delta_j * w_kj)$ siendo $F'(Net_k) = y_k * (1-y_k)$.

Un ejemplo puede ser: $\delta_1 = F'(Net_1) * (\delta_3 * w_13 + \delta_4 * w_14 + \delta_5 * w_15)$.

Con esto calculamos el nuevo peso $w_jk(t+1) = w_jk(t) + \alpha * \delta_K * y_j$

<p align="center">
   <img width="818" height="384" alt="image" src="https://github.com/user-attachments/assets/e849fe0d-c6cd-440f-946d-59b9ceae0e3e" />
</p>

Al igual que en el perceptrón, se ejecuta este proceso hasta que el error sea 0. Cuando esto ocurra se pasa a los siguientes valores de entrada para aprender un nuevo patrón. Esto provoca que se pueda olvidar patrones antiguos, por lo que hay que volver a empezar hasta que todo esté correcto.

https://github.com/user-attachments/assets/8fabcf83-7b55-40c8-b90f-142710669b78

La función sigmoidal es buena para valores de entrada y salida binarios. Sin emabrgo, para utilizar valores reales es mejor utilizar una función Gausiana o la Tangente Hiperbólica.

Hay veces que la RNA puede estancarse en un mínimo de la función de coste/error sin que esa sea la solución. En este caso se debe probar:
- Normalizar los datos de entrada/salida: Los rangos de presiones, temperatura y humedad son totalmente diferentes. Normalizar es reducir al promedio y dividir entre la varianza. $x_i' = \frac{x_i - x_{media}}{\sigma^2}$. Si una red se entrena con datos normalizados se le deben introducir datos normalizados.
- Modificar los parámetros de Aprendizaje: $0.05 < \alpha < 0.3$ o un $\alpha$ adaptativo que según vaya bajando el error, $\alpha$ también disminuya ($\frac{1}{F''(x)}$. Se recomienda que los pesos iniciales se encuentren entre 0 y 0.5. Se tiene que tener en cuenta que si una red se entrena poco puede ser que el error sea mayor, sin embargo, si la red se entrena demasiado aprenderá demasiado sobre los ejemplo y no tendrá capacidad de generalizar en otros casos.
- Utilizar otros pesos iniciales
- Modificar el orden en que se ingresan los patrones.
- Añadir neuronas ocultas y/o capas: No hay regla/método general para definir la cantidad de capas ni de neuronas a utilizar. Se suelen añadir si no se llega al resultado y eliminar si el tiempo es demasiado largo. Separar el número de neuronas en 2 capas ocultas el apredizaje tiende a ser un poco más rápido. Suele ser prueba y error, sin embargo, hay algoritmos que calculan las cantidades óptimas de neuronas como algoritmos genéticos, AutoMLP o Cota de Baum & Haussier ($N > \frac{32W}{\varepsilon} * ln(\frac{32M}{\varepsilon})$).

## 7.10. Evaluación de una RNA
Una vez entrenada la RNA comprobaremos si con patrones diferentes a los usados durante el entrenamiento, funciona correctamente. Utilizaremos la Matriz de Confusión. Esta matriz puede aumentar el tamaño si hay más salidas.

<p align="center">
   <img width="721" height="369" alt="image" src="https://github.com/user-attachments/assets/6bc5202b-9c3c-4956-b45a-a47d98df9051" />
   <img width="479" height="236" alt="image" src="https://github.com/user-attachments/assets/150f6897-da5e-4ecb-ad20-569e21f35546" />
</p>

- Exactitud: $E = \frac{VP+VN}{VP+VN+FP+FN}$. Ejemplo anterior = 91%.
- Precisión: $P = \frac{VP}{FP}$. Ejemplo anterior = 50%.
- Recuperación: $R = \frac{VP}{VP+FN}$. Ejemplo anterior = 11%.
- F1 Score: $F1 = 2 *  \frac{P*R}{P+R}$ o $F\beta = \frac{P*R}{\beta^2P+R}$. $\beta$ indica quien tiene más peso entre $P$ y $R$.

## 7.11. Redes de Hopfield
Es una RNA que utiliza el método Hebbiano (aprendizaje no supervisado y off-line) y monocapa. Las salidas de cada una de las neuronas de la capa son entradas de todas las demás neuronas menos la suya.

<p align="center">
   <img width="863" height="490" alt="image" src="https://github.com/user-attachments/assets/3b6682bd-7753-4ae5-b2b9-8bac714e5720" />
</p>

Estas neuronas son similares a las neuronas biológicas que tratan la meoria asociativa (acordarse de alguien por oler un perfume, acordarte de un temario por comer chicle de ese sabor...). En cuanto al sistema artificial, esto hará que teniendo un patrón perturbado o parecido a uno de los patrones aprendidos, el sistema devolverá el patrón que más se asemeje entre los aprendidos.

Utilizaremos el ejemplo de 4 entradas (cuatro cuadrados) y queremos aprender 2 patrones (los cuadrados claros son -1 y los oscuros 1).

<p align="center">
   <img width="820" height="263" alt="image" src="https://github.com/user-attachments/assets/e92621ec-6b02-46b9-afa1-5283aed92a36" />
</p>

Para crear los pesos de cada una de las neuronas utilizaremos el siguiente producto vectorial $Patron_i^T\times Patron_i$. Obtendremos una matriz a la que le quitaremos la diagonal ya que las neuronas no tienen como entrada sus propias salidas. Si en el ejemplo $Patron_1 = [1, \ 1, -1, -1]$ y $Patron_2 = [-1, -1, \ 1, \ 1]$ obtenemos las siguientes matrice.

$$
\begin{pmatrix}
1 \\
1 \\
-1 \\
-1
\end{pmatrix} \times
\begin{pmatrix}
1 & 1 & -1 & -1
\end{pmatrix} =
\begin{pmatrix}
1 & 1 & -1 & -1 \\
1 & 1 & -1 & -1 \\
-1 & -1 & 1 & 1 \\
-1 & -1 & 1 & 1
\end{pmatrix} \rightarrow
\begin{pmatrix}
0 & 1 & -1 & -1 \\
1 & 0 & -1 & -1 \\
-1 & -1 & 0 & 1 \\
-1 & -1 & 1 & 0
\end{pmatrix}
$$

$$
\begin{pmatrix}
-1 \\
-1 \\
1 \\
1
\end{pmatrix} \times
\begin{pmatrix}
-1 & -1 & 1 & 1
\end{pmatrix} =
\begin{pmatrix}
1 & 1 & -1 & -1 \\
1 & 1 & -1 & -1 \\
-1 & -1 & 1 & 1 \\
-1 & -1 & 1 & 1
\end{pmatrix} \rightarrow
\begin{pmatrix}
0 & 1 & -1 & -1 \\
1 & 0 & -1 & -1 \\
-1 & -1 & 0 & 1 \\
-1 & -1 & 1 & 0
\end{pmatrix}
$$

Para que mi red neuronal aprenda ambos patrones sumaremos las 2 matrices conseguidas anteriormente.

$$
\begin{pmatrix}
0 & 1 & -1 & -1 \\
1 & 0 & -1 & -1 \\
-1 & -1 & 0 & 1 \\
-1 & -1 & 1 & 0
\end{pmatrix} +
\begin{pmatrix}
0 & 1 & -1 & -1 \\
1 & 0 & -1 & -1 \\
-1 & -1 & 0 & 1 \\
-1 & -1 & 1 & 0
\end{pmatrix} =
\begin{pmatrix}
0 & 2 & -2 & -2 \\
2 & 0 & -2 & -2 \\
-2 & -2 & 0 & 2 \\
-2 & -2 & 2 & 0
\end{pmatrix}
$$

Esta será la matriz de pesos.

<p align="center">
   <img width="766" height="431" alt="image" src="https://github.com/user-attachments/assets/9196e5e1-af73-4f21-ba01-dbc3614fd936" />
</p>

Dado ahora un patrón diferente a los 2 aprendidos, comprobamos que patrón de los aprendidos es el más parecido.
<p align="center">
   <img width="247" height="230" alt="image" src="https://github.com/user-attachments/assets/6679458b-9df2-4554-bb1f-107c008c8504" />
</p>

$$
\begin{pmatrix}
-1 & -1 & 1 & 1
\end{pmatrix} \times
\begin{pmatrix}
0 & 2 & -2 & -2 \\
2 & 0 & -2 & -2 \\
-2 & -2 & 0 & 2 \\
-2 & -2 & 2 & 0
\end{pmatrix} = 
\begin{pmatrix}
2 & 6 & -2 & -2
\end{pmatrix} \rightarrow
\begin{pmatrix}
1 & 1 & -1 & -1
\end{pmatrix}
$$

Sin embargo, si el patrón dado es exáctamente igual de parecido a varios patrones aprendidos, el sistema no es capaz de estabilizarse. Tras varias iteraciones volvería al mismo punto de partida. 

<p align="center">
   <img width="275" height="220" alt="image" src="https://github.com/user-attachments/assets/4eb72e1b-962f-45fa-ade5-f3a3e0b57cfe" />
</p>

Los patrones a memorizar deben ser ortogonales, es decir, deben ser diferentes uno del otro en $\frac{N}{2}$ componentes (siendo $N$ el número de neuronas).

Se pueden almacenar y recuperar
- Con un error nulo: $<= \frac{N}{4ln(N)}$ patrones
- Con un error mínimo: $< 0.15N$ patrones.


## 7.12. Repaso
[video](https://www.youtube.com/watch?v=G64rneL9BZI)

# 8. Introducción a la Inteligencia Computacional
## 8.1. La Inteligencia Artificial
## 8.2. Enfoque Simbólico de la IA
## 8.3. Inductivo de la IA: La inteligencia Computacional
### 8.3.1. Sistemas Difusos
### 8.3.2. Computación Evolutiva
### 8.3.3. Sistemas Basados en Inteligencia Colectiva
### 8.3.4. Redes Neuronales Artificiales

# 9. Redes Neuronales Recurrentes
## 9.1. Introducción a las Redes Neuronales Recurrentes
Se caracterizan por crear bucles en las neuronas mediante conexiones recurrentes. Pueden existir neuronas que se conectan consigo mismas (autoconexiones), conexiones entre neuronas de una misma capa, e incluso conexiones de neuronas de una capa con neuronas de capas anteriores.

La idea es evolucionar los datos de la red desde un estado inicial hasta que las activaciones de todas las neuronas no se modifiquen (punto estable).

## 9.2 La red de Hopfied Discreta
Al no comunicarse cada neurona consigo misma, la diagonal de la matriz es 0. Los valores que trata la red de Hopfield son 2: 1 y -1. El valor de los estados de las neuronas siguen la siguiente nomenclatura $s(t)$, siendo $t = 0$ el instante inicial.

La actualización de los valores puede ser secuencial (asíncrona) o en paralelo (síncrona). En la secuencial, en cada iteración se elige aleatoriamente una neurona (que sea distinta a la anterior) y se actualiza su valor. En paralelo, se actualizan simultáneamente todas las unidades.

Las salidas de la neurona devolverán un valor dependiendo si la suma neta de las entradas da un valor mayor o menor a un umbral $\theta_i$.

Se pretende que cada elemento del sumatorio de la suma neta sea positivo. Por ello se intentará que $w_{ij} > 0$ si $s_i * s_j = 1$ (concordancia entre estados) y se intentará que $w_{ij} < 0$ si $s_i * s_j = -1$ (discordancia entre estados).

La matriz es simétrica ya que $w_{ij} = w_{ji}$ por ello, como cada peso se cuenta doblemente, querremos minimizar: $ E(k) = \frac{1}{20} * \sum_{i=1}^N \sum_{j=1}^N (w_{ij}*s_i(k)*s_j(k)) - \sum_{i=1}^N \theta_i*s_i(k)$. El estado de la energía debe o decrecer o mantenerse igual $E(k+1) <= E(k)$. Con esto se consigue que en un número finito de pasos, el estado corresponada a un mínimo local de la función de energía.

## 9.3. La red de Hopfield como Memoria Asociativa Dinámica
## 9.4. La red de Hopfield en Problemas de Optimización

# 10. Redes Neuronales Competitivas y Autoorganizada
No supervisado: información en bruto sin saber nada más

## 10.1. Redes Neuronales Competitivas no Supervisadas
Parecidas a K-Medias
Medidas de similitud -> Error cuadrático (la más tipica)
- Competitiva: Proceso de competición (entre las neuronas ganará la que esté más cerca) (como el k-means)
- Mapas Autoorganizados: No solo aprende la que gana sino también las vecinas

En todo tipo de algoritmo de aprendizaje hay que tener en cuanta la topología de la red, la dinámica de la computación y el teorema

En esta, las entradas son los parámetros (número de neuronas de entradas) y las salidas son los clusters (número de salidas). La salida será todo a 0 menos la que gana que estará a 1.

<img width="650" height="548" alt="image" src="https://github.com/user-attachments/assets/fe6d3bc0-1c0c-4a3e-8a1b-4cba87ab52ce" />

El valor inicial de las neuronas se suele utilizar el valor de los parámetros de N muestras

Época: Cada vez que se introduce todo a la red neuronal.

Potencial sináptico (no tengo que aprenderme la fórmula): Se calcula el potencial sináptico a cada neurona de salida. Gana el que tenga mayor valor. Solo se activa la mayor y las demas 0.

Regla de aprendizaje: Agrupa los patrones de entrada en N clases. Los centroides serán los pesos sinápticos de la red.

\eta es la tasa de aprendizaje: Si eta es 1, el peso sináptico es el nuevo valor más cercano. Si eta es 0, el peso sináptico es igual al anterior. Un valor medio coje un valor entre ambos. Es mejor que eta vaya cambiando de 1 a 0 respecto al tiempo.


## 10.2. Teoria de la Resonancia Adaptativa
No se dice a priori el número de grupos. A la red le dices: Vas a empezar por K y si necesitas más vas añadiendo. ART1: Solo para binarios. ART2: para todo.

Gana la de mayor h.

La topología es igual.

Utiliza un patrón de vigilancia. Si la distancia es menor a una cantidad dicha, es de ese grupo. Si tenemos un radio grande, pocos grupos, si tenemos un radio pequeño, muchos grupos.

## 10.3. Redes Neuronales Autoorganizadas

En los anteriores las neuronas están aisladas. En este, hay un nexo de unión entre los pesos sinápticos. Si se mueve un centro se mueven algo los demás.

Hay competición, gana una. Sin embargo hay una cooperación (tirando de las otras con una teoría de vecindad).

La topología es rara, todas las entradas se conectan con todas las neuronas. Estas neuronas están conectadas. Sirve para bajar de dimensión a las entradas.

Hay una relación de vecindad: 1 cuando están pegadas, 0.5 si es la siguiente y 0 si es la siguiente.

Eta modifica tanto la que gana como a los vecinos mediante la funcion de vecindad.

En todos los métodos tiene relación con los datos de entrada ¿?¿?¿?

# [Bibliografía](https://github.com/user-attachments/files/25096713/Tema.9.pdf)
