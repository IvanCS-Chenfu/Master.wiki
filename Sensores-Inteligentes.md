# Índice

- [1. Práctica 1](#1-Práctica-1)

- [2. Práctica 2](#2-Práctica-2)

- [3. Práctica 3](#3-Práctica-3)

- [4. Práctica 4](#4-Práctica-4)

- [5. Práctica 5](#5-Práctica-5)



# 1. Práctica 1
## 1.1. Contexto General
Esta práctica introduce el concepto fundamental de sensor inteligente, entendido como un sistema que integra:

- Sensor físico
- Circuito de acondicionamiento analógico
- Conversión analógico–digital
- Procesamiento y comunicación digital (I2C)

Todo ello se implementa dentro del PSoC4, que permite realizar gran parte del acondicionamiento on-chip, reduciendo componentes externos.

## 1.2. El Sensor Resistivo FSR y su Problemática
Principio de Funcionamiento del FSR (Force Sensing Resistor):
El FSR es un sensor resistivo cuya resistencia
- Disminuye al aumentar la fuerza
- Presenta una relación altamente no lineal entre fuerza y resistencia.

<p align="center">
   <img width="613" height="277" alt="image" src="https://github.com/user-attachments/assets/7a248d59-fe3d-4296-8908-9bfd346bea0d" />
</p>

Experimentalmente (y según hoja de datos), se observa que:
- $R \rightarrow \infty$ cuando no hay fuerza.
- $R$ baja a valores de orden de $k\Omega$ cuando se aplica fuerza.

Esto es problemático porque:
- Un divisor resistivo clásico produce una salida muy poco lineal.
- Se pierde resolución en ciertos rangos de fuerza.

Sin embargo, la conductancia ($G = 1/R$) sí mantiene una relación aproximadamente lineal con la fuerza, lo cual se aprovecha en el acondicionamiento.

## 1.3. Acondicionamiento Mediante Amplificador de Transimpedancia
Un amplificador de transimpedancia convierte una corriente de entrada en una tensión de salida:

$$
V_{out} = V_{ref} - I * R_f
$$

Si la corriente depende de la conductancia del sensor, entonces la salida será aproximadamente lineal con la fuerza.

El circuito ideal produciría tensiones negativas, pero el PSoC solo trabaja entre $0$ y $3.3 V$. Por ello se introduce una referencia de tensión $V_{ref} = 1.2V$.

La expresión final usada en la práctica es:

$$
V_{out} = V_{ref} - (\frac{V_{dd} -  V_{ref}}{R_a}) * R_f
$$

donde:

- $R_a$: resistencia del sensor (FSR).
- $R_f$: resistencia de realimentación.
- $V_dd = 3.3V$

Esta ecuación se deriva analíticamente y se valida experimentalmente

## 1.4. Rango Dinámoco y Elección Óptima de Rf
Análisis del Rango:
- Sin fuerza: $R_a \rightarrow \infty$ por lo que $V_{out} = V_{ref} = 1.2V$
- Con fuerza máxima (pinzas): $R_a = 3.2k\Omega$ por lo que para tener $V_{out} = 0V \rightarrow R_f = 1.8k\Omega$.

Relación con resoución del ADC. Elegir correctamente $R_f$ permite:

- Maximizar el número de cuentas del ADC.
- Mejorar la resolución en fuerza.
- Evitar saturación del operacional.

Este es un ejemplo claro de cómo el acondicionamiento define la calidad de la medida, incluso antes de digitalizar.

## 1.5. Cambio de Topología
Si la resistencia del sensor es aproximadamente lineal con la variable (como ocurre con un potenciómetro), conviene:

- Colocar el sensor como $R_f$.
- Usar una resistencia fija $R_a$ para fijar la corriente.

La corriente queda definida por $I = \frac{V_{dd} - V_{ref}}{R_a}$. La salida $V_{out} = V_{ref} - I * R_f$. Esto produce una relación lineal directa entre salida y resistencia del sensor.

Se usa un potenciómetro lineal de $10 k\Omega$ como sensor. Debido a ello $V_out = 0 \rightarrow R_a = 17.5k\Omega$. Con esta configuración se observa experimentalmente:
- Incrementos casi constantes de cuentas ADC.
- Aproximadamente $220 \Omega$ por centímetro de desplazamiento.
- Buena linealidad global.

## 1.6. Ruido y Promediado en el ADC
El montaje con cables largos introduce:
- Ruido eléctrico.
- Fluctuaciones visibles en la salida.

El PSoC permite reducirlo mediante:
- Promediado de muestras en el ADC (256 muestras).
- Mejora de la estabilidad sin modificar hardware.

Este punto introduce el concepto de filtrado digital básico en sensores inteligentes.

## 1.7. Comunicación I2C
El sistema completo sigue este flujo:
- Sensor - Acondicionamiento - ADC - I2C - USB - PC.

El PSoC principal actúa como esclavo I2C, y el PSoC auxiliar del kit como maestro.

Fundamenteos del bus I2C.
- Dos líneas: SDA (datos) y SCL (reloj)
- Líneas con resistencias pull-up
- Trama compuesta por:
   - Start
   - Dirección + R/W
   - Bytes de Datos
   - ACK/NACK
   - Stop

Los datos enviados corresponden a las variables medidas y se visualizan en Bridge Control Panel.

## 1.8. Conclusión Teórica
Esta práctica demuestra que:
- El sensor por sí solo no es suficiente.
- El acondicionamiento define linealidad, rango y resolución.
- Elegir bien resistencias es tan importante como el ADC.
- El PSoC permite integrar:
   - Analógica.
   - Digital.
   - Comunicación.
- El resultado es un sensor inteligente completo.


# 2. Práctica 2
## 2.1. Objetivo
Mientras que la Práctica 1 se centraba en:
- Rango Dinámico.
- Elección del Acondicionamiento. 
- Visualización y Comunicación.

La Práctica 2 va un paso más allá y aborda el problema real de la medida:
- ¿Con qué exactitud y resolución estoy midiendo realmente?

Para ello se introducen tres ideas clave:
- Linealidad vs resolución.
- Modelado matemático del sensor (termistor).
- Errores reales y su corrección.

Todo esto se enmarca dentro del concepto de sensor inteligente autocorregido.

## 2.2. Acondicionamiento de Sensores Resistivos
Según la nota de aplicación AN211294 (base de la práctica), existen dos métodos básicos:
- Divisor de Tensión ($V_{out} = V_{dd} * \frac{R_s}{R_s + R_{ref}}$):
   - Simple
   - No lineal
   - Resolución Variable según el Rango
- Fuente de Corriente ($V_{out} = I * R_s$):
   - Mejor Linealidad
   - Resolución más Uniforme
   - Requiere más Circuitería

## 2.3. Linealidad no es Resolución.
El potenciómetro de $100 k\Omega$ tiene una relación logarítmica entre:
   - Desplazamiento Mecánico
   - Resistencia Eléctrica.
Esto simula el comportamiento de muchos sensores reales (FSR, termistores, LDR).

Se fija:
- $ I = 25\mu A$
- Rango de tensión de $2.4V$, compatible con el ADC.

La salida cumple $V = I*R$ por lo que:
- La tensión es lineal con la resistencia.
- Pero no con el desplazamiento

Al medir 10 puntos equiespaciados:
- En unas zonas del recorrido hay muchos códigos ADC.
- En otras, muy pocos

Esto demuestra que un ADC uniforme no garantiza resolución uniforme en la variable medida.

Cambiar la escala del Bridge Control Panel a logarítmica no cambia la resolución real, solo la representación gráfica. La resolución depende del modelo sensor–acondicionamiento, no de la visualización.

## 2.4. Termistor NTC como Sensor de Temperatura
Un termistor NTC:
- Reduce su resistencia al aumentar la temperatura.
- Tiene una relación fuertemente no lineal.

Su comportamiento viene descrito por la ecuación de Steinhart–Hart:

<p align="center">
   <img width="577" height="85" alt="image" src="https://github.com/user-attachments/assets/a7240366-8856-4d66-a26f-0adee91a7986" />
</p>

Los coeficientes se obtienen del fabricante y se cargan mediante la herramienta Excel.

Se usa el divisor de tensión:
- Alimentación: 1.2 V
- Divisor: $R_{ref} - R_{NTC}$.

La tensión medida es: $V_{NTC} = V_{dd} * \frac{R_{NTC}}{R_{NTC} + R_{ref}}$.

De aquí se calcula:
- Resistencia.
- Temperatura.

Para que $R_{ref}$ sea óptima, tendrá el valor de $R_{NTC}$ cuando la temperatura se encuentre en el centro del rango (25º, entonces $R_{ref} = 10k\Omega$). Esto maximiza:
- Sensibilidad
- Uso del Rango del ADC.

## 2.5. Correción de Errores: Offset del ADC.
Aunque el ADC debería dar $V_{diff} = 0$, en la práctica:
- Hay errores de offset.
- Aparecen desviaciones sistemáticas.

Para corregirlo se implementa:
- Un canal diferencial adicional.
- Cortocircuitado a tierra

Este valor:
- Se filtra
- Resta a las lecturas reales.

Resultado:
- Corrección automática.
- Sin hardware adicional.
- Típico de sensores inteligentes.

## 2.6. Análisis de Resolución en Temperatura.
Se desea: 
- Rango: [4ºC, 45ºC]
- Resolución: 0.1ºC.

Se calcula el cambio mínimo de tensión correspondiente a 0.1ºC:
$$
\DeltaV = 2.76mV
$$

El ADC trabaja en un rango de 2.4V.

Número de bits necesarios para la resolución deseada:
$$
n = log_2 (\frac{2.4}{2.76mV}) = 10.76 \rightarrow n = 11
$$

El ADC del PSoC es suficiente solo si el acondicionamiento está bien diseñado.

## 2.7. Fuentes de Error en la Medida de Temperatura
### 2.7.1. Error por Resistencia de Referencia
Las resistencias reales tienen:
- Tolerancia ($\pm 1%$)
- Deriva Térmica ($ppm/ºC$)

Esto se traduce directamente en error de temperatura:

<p align="center">
   <img width="169" height="82" alt="image" src="https://github.com/user-attachments/assets/d51f6a94-da20-48bc-9bd1-c78fe46a1985" />
</p>

Error típico obtenido: 0.2ºC - 0.35ºC. Esto es corregible por calibración.

### 2.7.2. Error por Tolerancia del Termistor
El propio termistor tiene tolerancia: ($\pm 1%$). Esto introduce errores del orden de: 0.23ºC. También es calibrable.

### 2.7.3. Error por Disipación Térmica
El termistor se calienta por la corriente que lo atraviesa:

<p align="center">
   <img width="106" height="84" alt="image" src="https://github.com/user-attachments/assets/a8cc3f49-4de7-4603-b59f-e2343fb07143" />
</p>

Máximo error en 25º es alrededor de 0.12ºC. Se reduce bajando la corriente.

### 2.7.4. Error por no Linealidad del ADC 
El ADC presenta:
- Error INL = [−1 LSB, +2.2 LSB]

Este error se traduce en grandes errores de temperatura especialmente en los extremos del rango. Ejemplo, en 4º y en 45º puede haber un error de 3ºC-4ºC.

Este error no es corregible fácilmente y limita la exactitud final.

## 2.8. Conclusión Teórica.
Esta práctica demuestra que:
- La resolución no depende solo del ADC.
- La linealidad del sensor condiciona la resolución.
- El error total es la suma de muchos efectos pequeños.
- El sensor inteligente:
   - Mide.
   - Corrige.
   - Estima su propio error.

Diseñar sensores es tanto analógico y matemático como digital.

# 3. Práctica 3
## 3.1. Sensor Capacitivo y Acondicionamiento
Un sensor capacitivo mide una variable física (humedad, posición, ángulo, proximidad…) a través de la variación de una capacidad eléctrica:
$$
C = \varepsilon \frac{A}{d}
$$

La variable física suele modificar::
- La permitividad ($\varepsilon$)
- El área efectiva (A)
- La distancia entre electrodos (d)

El problema fundamental es que:
- La capacidad es muy pequeña (pF)
- Las capacitancias parásitas son comparables o mayores.
- No se puede medir directamente con un ADC.

Por eso es imprescindible un AFE (Analog Front-End) específico.

## 3.2. Métodos Clásicos para Medir Capacidad
- Medida de Tiempo de Carga.

<p align="center">
   <img width="199" height="77" alt="image" src="https://github.com/user-attachments/assets/775413a6-16f5-4329-a8df-b8e6f5f07240" />
</p>

Si se carga el condensador con una corriente constante "I", y se mide el tiempo "t" hasta alcanzar $V_{ref}$:
<p align="center">
   <img width="120" height="80" alt="image" src="https://github.com/user-attachments/assets/837db66a-7fef-40ed-bb64-af1b372b97d3" />
</p>
   - Es sencillo
   - Es sensible al ruido
   - Es limitado en precisión

- Conversión Sigma-Delta con Conmutación (CapSense).
Es el método implementado por CapSense de Cypress, y el que se usa en la práctica.

Un condensador conmutado a frecuencia ​$F_{SW}$ se comporta como una resistencia equivalente $R_{eq} = \frac{1}{C*F_{SW}}$.

<p align="center">
   <img width="834" height="337" alt="image" src="https://github.com/user-attachments/assets/16ac926f-4c1c-4e27-a342-010df4b00eec" />
</p>

Esto permite transofrmar la capacidad en corriente y usar técnicas de conversión "sigma-delta" muy robustas al ruido.

## 3.3. Arquitectura CapSense del PSoC

El sistema interno contiene:
- Un iDAC (corriente programable).
- Un comparador.
- Un condensador integrador (CMOD).
- Un contador digital.

<p align="center">
   <img width="834" height="351" alt="image" src="https://github.com/user-attachments/assets/50cce728-58b9-4ce8-98c8-421672818efc" />
</p>

Su funcionamiento es:
- El sensor capacitivo drena corriente proporcional a su capacidad.
- El iDAC añade o resta corriente (modulación).
- El comparador decide si hay exceso o defecto.
- El contador integra el resultado en "rawCount".

La salida digitalizada es:

<p align="center">
   <img width="601" height="84" alt="image" src="https://github.com/user-attachments/assets/1ef633f2-30ee-465d-ad5e-c594596f244b" />
</p>

Donde:
- $C_S$: capacidad del sensor.
- $I_{MOD}$: corriente de modulación.
- $I_{COMP}$: corriente de compensación.
- $N$: resolución (bits).
- $F_{SW}$: frecuencia de conmutación

El rango útil es: 
<p align="center">
   <img width="579" height="81" alt="image" src="https://github.com/user-attachments/assets/9f2a60af-5db1-4abd-93a6-ba6696fd4941" />
</p>

## 3.4. Auto-Calibración
El PSoC permite:
- Ajustar automáticamente $I_{MOD}$.
- Ajustar $I_{COMP}$.
mediante la opción IDAC auto-calibration.

Esto compensa:
- Capacidades parásitas.
- Variaciones de proceso.
- Cambios de rango.

Por eso, al programar, el sensor debe estar en capacidad máxima, para que el sistema se calibre correctamente.

## 3.5. Medida Ratiométrica con Condensador de Referencia
Existen errores multiplicativos:
- $V_{DD}$.
- $V_{ref}$.
- $I_{MOD}$.
- $F_{SW}$.

Estos se eliminan usando una medida ratiométrica:
<p align="center">
   <img width="476" height="81" alt="image" src="https://github.com/user-attachments/assets/1aebdb91-f648-40cc-9e31-4d3c04180234" />
</p>

En realidad se mide:

$$
C_{total} = C + C_{parásita}
$$

Por eso se miden los rawCount de offset:
- Sensor desconectado.
- Referencia desconectada.

La ecuación correcta es:
<p align="center">
   <img width="518" height="71" alt="image" src="https://github.com/user-attachments/assets/b3eeeba8-c7e3-4f6c-a009-59308b83bcd1" />
</p>

Esto es clave cuando:
- Hay cables.
- Sensores externos.
- Entorno variable.

## 3.6. Proyecto de Humedad Capacitiva
Cálculo de la Humedad:
- CapSense → rawCount
- rawCount → capacidad
- capacidad → humedad (relación lineal del fabricante) $RH = a * C + b$

Al soplar sobre el sensor:
- Aumenta la humedad.
- Aumenta la capacidad.
- Aumenta el rawCount.

El resultado se visualiza en Bridge Control Panel

Aunque el convertidor es de 16 bits:
- El rango real usado es mucho menor.
- La resolución efectiva depende de $C_{max} - C_{min}$

Esto refuerza la idea que resolución no es igual al número de bits.

## 3.7. Adaptación a Sensor de Ángulo
Se miden con LCR:
- $C_{min} = 10.3pF a 180º$
- $C_{max} = 152pF a 5º$

Se escoge $C_{ref} = 100pF$ (centro del rango). Esto maximiza sensibilidad y resolución.

Se asume relación lineal para calcular el ángulo:

<p align="center">
   <img width="296" height="70" alt="image" src="https://github.com/user-attachments/assets/a6e42fde-f18e-4388-918d-f58f48c211c8" />
</p>

## 3.8. Escritura por I2C: Recalibración
Hasta ahora el maestro solo leía. Ahora, el maestro escribe comandos.

Se añade:
- Un byte de comando (calibra)
- Escritura por I2C.
- Ejecución de auto-calibración sin reprogramar.

Esto permite:
- Cambiar rango.
- Recalibrar en campo.
- Comportamiento típico de sensores industriales.

## 3.9. Experimento Clave de la Práctica
Al recalibrar con capacidad mínima o sin condensador de referencia, el sistema se calibra mal y/o pierde rango dinámico.

Esto demuestra que la calibración depende del contexto físico, y que el sensor inteligente necesita saber cuánto calibrarse y en qué condiciones.

## 3.10. Conclusión Teórica.
Esta práctica cierra el bloque de sensores mostrando que:
- Medir capacidad es medir tiempo, corriente y frecuencia
- El acondicionamiento es mayoritariamente digital
- La calibración es tan importante como el sensor
- El bus I2C no solo sirve para leer datos, sino para controlar el sensor
- Un sensor inteligente:
   - Mide
   - Compensa
   - Se recalibra
   - Comunica

# 4. Práctica 4
## 4.1. Sensores Cuasi-Digitales y Medida de Velocidad.
Muchos sensores industriales no entregan una señal analógica, sino una señal:
- Periódica
- Modulada en frecuencia o periodo.

Ejemplos:
- Enconders
- Sensores Hall
- Sensores Ópticos
- Tacómetros de Ventiladores

## 4.2. Dos Estrategias Fundamentales de Medida
### 4.2.1. Medida de Frecuencia por Cuenta de Ciclos (ventana TG).
Se cuenta el número de ciclos "N" de la señal de entrada durante un tiempo fijo TG:

<p align="center">
   <img width="445" height="231" alt="image" src="https://github.com/user-attachments/assets/d88246bd-f234-4909-b0b7-86676d829ccc" />
</p>

Este método es:
- Muy simple
- Ideal para frecuencias medias-altas
- Ampliamente usado en sistemas embebidos

La resolución viene dada por $n = log_2(N)$ y depende directamente de:
- La frecuencia medida.
- El tiempo de la puerta TG

### 4.2.2. Medida de Periodo por Conteo de Reloj Rápido.
Aquí se mide el tiempo que dura uno (o varios) periodos de la señal:

<p align="center">
   <img width="253" height="203" alt="image" src="https://github.com/user-attachments/assets/99dc7609-3068-4926-a15d-8e265d10b615" />
   <img width="376" height="78" alt="image" src="https://github.com/user-attachments/assets/03577e9c-b1df-4704-ba34-4b361ed33c8b" />
</p>

Donde:
- $f_{clk}$ es el reloj interno (muy estable).
- M es el número de periodos medidos.

Este método es:
- Ideal para frecuencias bajas.
- Más preciso cuando el periodo es grande

Pero introduce una relación no lineal al calcular la frecuencia como inversa del periodo.

## 4.3. Relación Frecuencia–Periodo y Resolución
Un punto clave de la práctica es que medir frecuencia y medir periodo NO son equivalentes debido a $f = \frac{1}{T}$. La conversión introduce una amplificación del error.

Por eso medir frecuencia para obtener periodo, o medir periodo para obtener frecuencia requiere más bits de resolución que medir directamente la magnitud deseada.

## 4.4. Análisis Teórico del Error en la Medida de Frecuencia
Partiendo de:

<p align="center">
   <img width="102" height="83" alt="image" src="https://github.com/user-attachments/assets/18764673-fa88-408d-9600-ccff4fdd0394" />
</p>

el error total es:

<p align="center">
   <img width="243" height="69" alt="image" src="https://github.com/user-attachments/assets/e096bb40-27b9-41fa-9815-2beeaab0f573" />
</p>

En la práctica se asume:
- $dT_G = 0$ (puerta exacta).
- Error de conteo $dN = \pm 1$.
  
<p align="center">
   <img width="213" height="84" alt="image" src="https://github.com/user-attachments/assets/21422f6c-357a-4f49-8764-ed81e8389a24" />
</p>

Conclusión clave: A mayor TG, menor error relativo, pero más lento el refresco. Esto se comprueba experimentalmente con TG = 10 ms, 100 ms y 1 s.

## 4.5. Implementación en el PSoC (método TG)

Antes de contar:
- La señal pasa por un comparador.
- Se convierte en cuadrada.
- Se añade histéresis para evitar flancos falsos.

Esto es crítico en sensores reales con ruido, como el CNY70.

El sistema usa:

- Un Timer que cuenta flancos de entrada
- Un contador TG que define la ventana
- Interrupciones para:
   - Guardar cuentas
   - Detectar overflow
   - Enviar datos por I2C

El valor de frecuencia se calcula como $f = \frac{N}{T_G}$

## 4.6. Resultados Experimentales: Influencia de TG
Los resultados muestran claramente:
- TG Pequeño:
   - Refresco rápido
   - Gran dispersión
- TG Grande:
   - Alta precisión
   - Respuesta Lenta

La tabla de errores confirma exactamente la predicción teórica del error ±1 cuenta.

## 4.7. Método Alternativo: Medida de M ciclos
En este método:
- Se mide el tiempo de M periodos
- Se reduce el error relativo
- El valor se actualiza cada M ciclos

Aumentar M:
- Mejora la precisión
- Aumenta el tiempo de medida

Este método es especialmente útil para:
- Frecuencias bajas
- Señales inestables

## 4.8. Calibración de Cero y Ganancia
En la práctica se detecta que:
- El reloj real no coincide exactamente con el nominal
- Aparecen errores sistemáticos

Se corrige mediante:
<p align="center">
   <img width="227" height="43" alt="image" src="https://github.com/user-attachments/assets/2070207d-4660-46c0-8a43-5fd0b3eb84c5" />
</p>

donde:
- m: error de ganancia
- n: error de offset

Tras la calibración:
- Mejora notable de la exactitud
- Comportamiento lineal del sensor

Esto es una característica típica de sensores inteligentes.

## 4.9. Aplicación real: Medida de la Velocidad de un Ventilador
El sensor detecta:
- El paso de un aspa blanca
- Genera un pulso por vuelta

La señal:
- Es analógica
- Se convierte en cuadrada con un comparador
- Se filtra y estabiliza

La velocidad es proporcional a la frecuecia, por lo tanto:
- Medir frecuencia → relación lineal
- Medir periodo → relación inversa y no lineal

Conclusión final: Para medir velocidad es preferible medir frecuencia, porque:
- La resolución es uniforme.
- La interpretación es directa.
- El error relativo es constante en todo el rango

## 4.10. Conclusión Global
Esta práctica enseña que:
- El acondicionamiento digital también tiene errores
- La resolución depende del método de medida
- El tiempo de medida es una variable de diseño
- La calibración es imprescindible
- La elección entre frecuencia o periodo depende del rango y la aplicación

En conjunto, se completa la visión de sensor inteligente:
- Acondiciona
- Mide
- Estima errores
- Calibra
- Comunica

# 5. Práctica 5
## 5.1. Objetivo
Esta práctica cierra el bloque de la asignatura y supone un salto cualitativo respecto a las anteriores:
- Ya no se mide solo una magnitud
- Ahora se interpreta movimiento y orientación
- Se pasa de modelos físicos explícitos a modelos aprendidos (IA)

El objetivo es comprender:
- Las capacidades y limitaciones de acelerómetros, giróscopos y magnetómetros.
- Por qué ningún sensor inercial es suficiente por sí solo
- Cómo funciona la fusión sensorial clásica
- Cómo la IA puede sustituir al modelo matemático cuando este es complejo o desconocido

## 5.2. Sensores Inerciales
Una IMU (Inertial Measurement Unit) combina tres tipos de sensores.

### 5.2.1. Acelerómetro
Mide aceleración específica, es decir:

<p align="center">
   <img width="263" height="55" alt="image" src="https://github.com/user-attachments/assets/2f542875-3415-46dd-8574-081eb0c7b7a6" />
</p>

En condiciones estáticas:
- Solo mide la gravedad
- Permite obtener roll y pitch

Ventajas:
- No tiene deriva
- Referencia absoluta (gravedad)

Limitaciones:
- No mide yaw
- Muy sensible a vibraciones y aceleraciones lineales

### 5.2.2. Magnetómetro
Mide el vector del campo magnético terrestre.

Permite obtener orientación absoluta en el plano horizontal (yaw)

Ventajas:
- No deriva
- Referencia absoluta

Limitaciones:
- Muy sensible a campos magnéticos externos
- Requiere calibración (offset y ganancia)

falla si el sensor está inclinado sin compensación
### 5.2.3. Giróscopio
Mide velocidad angular por lo que integrando:

<p align="center">
   <img width="184" height="75" alt="image" src="https://github.com/user-attachments/assets/48e98da8-3fc6-4623-8604-e33803d38db2" />
</p>

Ventajas:
- Muy rápido
- No sensible a aceleraciones ni campos magnéticos

Limitaciones:
- Deriva acumulada
- No da orientación absoluta

## 5.3. Algoritmos de Orientación
### 5.3.1. Tiltmeter (solo acelerómetro)
Usa el vector gravedad para obtener:
- Roll
- Pitch
No detecta rotaciones alrededor del eje vertical (yaw)

Características:
- Sin deriva
- Inútil para movimientos rápidos o con aceleraciones adicionales

Este algoritmo ilustra que el acelerómetro solo sirve como inclinómetro en condiciones casi estáticas.

### 5.3.2. 2D Automotive Compass (solo magnetómetro)
Calcula yaw proyectando el campo magnético al plano horizontal.

Características:
- Válido en automoción (vehículo casi horizontal)
- Falla si hay inclinación
- Sensible a interferencias magnéticas

Necesita:
- Calibración de offset
- Corrección de ganancias para obtener una “esfera magnética” ideal

### 5.3.3. Tilt Compensated Compass (Acelerómetro + Magnetómetro)
Usa:
- Acelerómetro → inclinación
- Magnetómetro → orientación horizontal

Permite medir:
- Roll
- Pitch
- Yaw

Pero:
- Aceleraciones lineales siguen afectando
- Campos magnéticos externos siguen siendo un problema

Aquí aparece por primera vez la fusión sensorial clásica.

### 5.3.4. Rotation (solo Giroscopio)
Integra velocidades angulares para obtener orientación.

Características:
- Respuesta rápida
- Insensible a aceleraciones y campos
- Deriva acumulada
- No da orientación absoluta

Este experimento muestra claramente cómo un pequeño offset en el giroscopio genera grandes errores con el tiempo.

### 5.3.5. Gaming Handset (acelerómetro + giroscopio)
El giroscopio da la dinámica

El acelerómetro corrige la deriva en roll y pitch

Características:
- Muy usado en videojuegos
- Yaw sigue sin corregirse
- Aceleraciones lineales fuertes afectan

### 5.3.6. Gyro Stabilized Compass (acelerómetro + magnetómetro + giroscopio)
Es el algoritmo más completo:
- El giroscopio predice
- El acelerómetro corrige roll/pitch
- El magnetómetro corrige yaw

Este esquema es la base de:
- Filtros complementarios
- Filtros de Kalman extendidos (EKF)

Características:
- Orientación completa
- Deriva corregida
- Mayor complejidad
- Aún sensible a interferencias extremas

Este algoritmo representa el estado del arte clásico en fusión sensorial inercial.

## 5.4. Sensores Inerciales como Sensores Inteligentes
Los sensores usados (FXOS8700CQ y FXAS21002C) son sensores inteligentes, porque integran:
- Transductor MEMS
- Acondicionamiento analógico
- ADC
- Filtros digitales
- Comunicación I2C/SPI
- Funciones de procesado interno

Esto reduce:
- Carga del microcontrolador
- Ruido
- Latencia de comunicación

Rango (FSR) y resolución del acelerómetro (14 bits).
- ±2g → alta resolución
- ±8g → menor resolución

<p align="center">
   <img width="279" height="77" alt="image" src="https://github.com/user-attachments/assets/fb9aace1-b431-47b7-b9f6-e7d59b5af36a" />
</p>

- Conclusión clave a mayor rango, peor sensibilidad, aunque se evite saturación.

Frecuencia de Salida (ODR) y número de muestras promediadas internamente (OSR)
- Más ODR / OSR → menos ruido, más consumo y latencia
- Menos ODR / OSR → más ruido, menos consumo

## 5.5. De la Fusión Física a la Fusión con IA
Hasta ahora:
- La fusión se basaba en modelos matemáticos
- Se conocía cómo debía comportarse cada sensor

En la segunda parte de la práctica se cambia el enfoque. No modelamos la física, dejamos que el sistema la aprenda. Esto se hace mediante Machine Learning.

## 5.6. Reconocimiento de Gestos como Problema de Clasificación
Entradas: Señales temporales de la IMU (acelerómetro + giróscopo)

Salidas: Etiqueta de gesto (clase)

Ejemplos:
- Caída
- Círculo
- Parabrisas
- Nada

Esto no es un problema de regresión, sino de clasificación multiclase.

## 5.7. Preprocesado: Clave del Éxito del Modelo
Antes de entrenar:
- Se filtran las señales (paso bajo)
- Se agrupan en ventanas temporales (Contextual Window)

La ventana:
- Define cuánta información temporal ve el modelo
- Demasiado grande → ruido y reposo
- Demasiado pequeña → gesto incompleto

Este punto es crucial, el modelo aprende lo que tú le das, no lo que tú crees que le das.

## 5.8. Entrenamiento y Evaluación del Modelo

Los datos se dividen en:
- Train
- Validation
- Test

El conjunto test es el único que mide el rendimiento real.

Métricas de Evaluación
- Accuracy: porcentaje total de aciertos
- Precision: fiabilidad de una clase detectada
- Recall: cuántos gestos reales detecta
- F1 score: equilibrio entre precision y recall

La matriz de confusión permite ver:
- Qué gestos se confunden
- Si hay sesgos o ruido

En la práctica se observa:
- Confusión entre “Nada” y “Caída”
- Explicable por ruido y corta duración del gesto

## 5.9. Ventajas y Límites de la IA frente a la Fusión Clásica
Ventajas:
- No requiere modelo físico
- Captura relaciones no lineales complejas
- Muy eficaz para patrones temporales (gestos)

Limitaciones:
- Necesita muchos datos bien etiquetados
- Depende del contexto de entrenamiento
- No extrapola bien fuera de lo aprendido
- Puede confundir ruido con señal

Conclusión clave:
La IA no sustituye al sensor, sustituye al modelo.

## 5.10. Conclusión Global
Esta práctica demuestra que:
- Los sensores inerciales tienen limitaciones físicas inevitables
- La fusión sensorial clásica combina referencias absolutas y relativas
- Los filtros (Kalman, complementarios) dependen de buenos modelos
- La IA permite aprender directamente de los datos
- El sensor inteligente moderno:
   - Mide
   - Fusiona
   - Aprende
   - Clasifica
   - Se adapta

En conjunto, esta práctica conecta sensórica, procesamiento de señal y aprendizaje automático, cerrando el ciclo completo de los sensores inteligentes modernos.
