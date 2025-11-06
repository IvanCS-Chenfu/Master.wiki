# Índice

# 1. Introducción
## 1.1. Qué es un Sistema en Tiempo Real
Distintas Definiciones de Tiempo Real:
- Es un sitema de tiempo real si y solo sí responde a eventos externos antes de tiempos finitos conocidos.
- Es un sistema de tiempo real si y solo si su comportamiento produce resultados correctos y a tiempo.
- Es un sistema de tiempo real si y solo si produce una respuesta correcta ante un evento. La respuesta la producirá con una probabilidad dentro de una región de tiempo finita (la probabilidad y la región deben de ser conocidas de antemano). La región no tiene por que ser en tiempos rápidos.

<p align="center">
   <img width="834" height="190" alt="image" src="https://github.com/user-attachments/assets/6f6e4707-632c-472a-a74e-b258d88ea80f" />
</p>

Como se puede observar, parte de la campana de gauss está fuera de la región verde. Eso es normal (hay probabilidad de q no se cumpla el rango de tiempo, sin embargo, sigue siendo de tiempo real). Si la camapana se encuentra totalmente dentro de la región verde, es un proceso "Determinista".

Definiciones:
- Deadline: El mayor tiempo permitido para responder a los eventos (extremo final de la zona verde).
- WCET (Worst Case Execution Time): El peor tiempo que le lleva a un sistema procesar un evento. Si queremos un sistema determinista, tendrá que ser menor que el "Deadline".
- ACET (Average Case Execution Time): El tiempo medio que le lleva a un sistema procesar un evento.
- JITTER: Es la varianza de lo que tarda un sistema en responder.
## 1.2. Clasificaciones
## 1.3. Características

# 2. Lenguaje C
# 3. Tiempo Real con Código Secuencial en CPUs
# 4. Adquisición y Generación de Señales Eléctricas
## 4.1. Introcucción
- Transductores: Sensores y Actuadores. La periferia de la CPU trabaja con señales eléctricas. Los transductores cambian las señales entre el dominio eléctrico y otro.

### 4.1.1. Formas de Leer Datos Externos

- Pooling / Busy-Waiting: Realizo un bucle que observa todo el rato si hay datos. En el caso de que existan los datos los lee. 

Aunque sea muy fácil de programar, este bucle lo ejecuta la CPU. Esto significa que la CPU no puede hacer otra cosa, solo mirar si hay datos en bucle. 

Por otro lado, desde que se da cuenta de que hay un dato hasta que lo lee, hay un "jitter" (retraso desde que el dato está en el exterior hasta que se obtiene).

<p align="center">
   <img width="311" height="310" alt="image" src="https://github.com/user-attachments/assets/ac146493-fbea-4c53-b923-bd04f960b381" />
</p>

- Muestreo de Datos guiado por Interrupciones: Si existe un dato en el exterior, se da una iterrupción asíncrona para avisarnos de que está el dato. Esto tiene un tiempo de latencia y en el momento que se trata la interrupción (con el fin de leer el dato), el prgrama principal deja de funcionar. El "jitter" se minimiza (aunque la latencia total, debido al la interrupción y al prólogo, puede ser mayor que en pooling).

<p align="center">
   <img width="582" height="367" alt="image" src="https://github.com/user-attachments/assets/57f7b4e8-e754-4540-b769-1b782e6b1e9d" />
</p>

## 4.2. Interfaces Digitales
La perferia de la MCU (Unidad Micro Controlador) trabaja con voltajes (en rangos medidos como $[0->5]$V o $[0->3.3]$V), no corrientes. La CPU interpreta el voltaje analógico en bits digitales.

Las salidas digitales tienen buffers (almacenan el último dato dicho por la CPU) pero las entradas no.

La periferia es una circuitería independiente a la CPU (funciona en paralelo). Ambos se comunican a través de registros específicos (como tópicos en ROS2). 

<p align="center">
   <img width="862" height="439" alt="image" src="https://github.com/user-attachments/assets/c3d751f4-7dc4-40e6-ac66-051728982565" />
</p>

En el "[ATmega328P](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf)" existen 3 tipos de registros: 

- Asignar entrada o Salida: Los registros DDRB, DDRC y DDRD de 8 bits cada uno (un bit por cada pin de cada zona B, C o D) son de salida o de entrada si pondremos un "1" o un "0" respectivamente.
- Leer datos externos: Los registros PINB, PINC, PIND de 8 bits cada uno (un bit por cada pin de cada zona B, C o D).
- Escribir datos al exterior: Los registros PORTB, PORTC, PORTD de 8 bits cada uno (un bit por cada pin de cada zona B, C o D).

En esta MCU,los nombres son de tipo ```volatile unsigned char``` pero el compilador los entiende como direcciones en memoria al utilizar el módulo ```#include <avr/io.h>```.

Ejemplo de uso:
```c
DDRB |= (1 << 2) | (1 << 4);
```

- ```|=```: es similar a ```+=``` para las variables numéricas pero con la función lógica "OR" ```|```.
- ```(1 << 2)```: desplaza un bit "1" dos hacia la izquierda (```00000001``` -> ```00000100```).

## 4.3. Gererar Señales Temporizadas
### 4.3.1. PWM

Esta señal es muy util porque con señales digitales, depende del tiempo que esté en alta y en baja, muchos circuitos interpretan esto como una señal analógica. No se suele variar "P", lo que varía es "W".

<p align="center">
   <img width="851" height="182" alt="Captura desde 2025-11-05 13-30-00" src="https://github.com/user-attachments/assets/44b43702-dca5-4357-a765-90f0aa4509f0" />
</p>

$$
\Huge{
duty\clycle = W/P*100
}
$$

### 4.3.2. Timers
Esta periferia es necesaria para producir estas señales. Pre-Escala el reloj de la MCU (o lo deja igual o disminuye la frecuencia) y cuenta cada pulso hasta que se llegue al número deseado (puede ser que el "counter register" sume o reste con cada pulso). 

<p align="center">
   <img width="852" height="381" alt="image" src="https://github.com/user-attachments/assets/39edd62a-fdbb-4090-a0b6-08f49aa07c2a" />
</p>

En el "[ATmega328P](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf)" existen 3 tipos de timers (OC0, OC1 y OC2).

Según la imagen anterior, en esta MCU tenemos 2 acciones por cada timer (aunque ambas tienen la misma cuenta).

- El timer OC0 es normal: Su "counter register" es TCNT0. Sus "comparison register" son OCR0A y OCROB. Sus "configuration registers" son TCCR0A y TCCR0B (Aquí "A" y "B" no tienen nada que ver con los pines).

- El timer OC1 tiene una resolución más fina: Puede contar valores más grandes. Su "counter register" es TCNT1 y es un registro doble (16 bits). Para escribir en ese registro (2 distintas instrucciones), primero el MSB y segundo el LSB. Para leer, primero el LSB y segundo el MSB. Sus "comparison register" son OCR1A y OCR1B (funcionan igual que el TCNT1). Sus "configuration registers" son TCCR1A, TCCR1B y TCCR1C.

- El timer OC2 usa más frecuencias: Velocidades a las que contar. Su "counter register" es TCNT2. Sus "comparison register" son OCR2A y OCR2B. Sus "configuration registers" son TCCR2A y TCCR2B (Aquí "A" y "B" no tienen nada que ver con los pines).

Los timers pueden generar interrupciones cuando se cumplen las igualdades o cuando el "counter register" se desborda.

Para códigos de repetición y timeouts utilizar el módo CTC (Clear Timer on Compare-match) de los timers con el fin de que funcionen a tiempo real. Solo se puede aplicar a los pines "A" de los timers.

Cuando el timer realiza un match, puede actuar de varias maneras (aunque siempre actuará en el siguiente instante de tiempo al match). Nosotros veremos dos:

- Toggle Output: Cambiar la salida de 0 a 1 o viceversa.

<p align="center">
   <img width="861" height="317" alt="image" src="https://github.com/user-attachments/assets/9c82122c-6024-406f-bb51-1c1a9606d57b" />
</p>

$$
\Huge{
period = 2*(OCR#A + 1) * PreScaledPeriod
}
$$

- Set Output: Poner la salida a 1.

<p align="center">
   <img width="1036" height="387" alt="image" src="https://github.com/user-attachments/assets/bb47d064-2ba4-4d00-b40d-b0aaf2c2630b" />
</p>

$$
\Huge{
timeout = (OCR#A + 1) * PreScaledPeriod
}
$$

Para la generación de señales PWMs utilizar el módo PWM Phase Correct Mode de los timers con el fin de que funcionen a tiempo real. Pone a 0 cuando sube y a 1 cuando baja.

<p align="center">
   <img width="855" height="336" alt="image" src="https://github.com/user-attachments/assets/2aab9937-319d-4910-b08c-8a09aa9e626e" />
</p>

## 4.4. Interfaces Analógicas


# 5. Gestión de Interrupciones