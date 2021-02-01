# Sensor óptico

## Objetivo: 
Diseñar y poner en funcionamiento un sensor óptico con base en un fotodiodo tipo PIN. Desarrollar una interfaz en MATLAB para graficar de forma continua la señal proveniente de la transducción óptica.

***
## Actividad Previa: 

Investigar:

* ¿Qué es un fotodiodo?
* ¿Cuales son los tipos de fotodiodos que existen?
* Principio de funcionamiento de un fotodiodo
* Aplicaciones de los fotodiodos

### Paso 1: Diseño conceptual
Un fotodiodo es un sensor ACTIVO. En general, es un dispositivo capaz de generar una corriente eléctrica dependiendo del número de fotones que inciden sobre su superficie. Así, de forma práctica es necesario medir la corriente eléctrica producida por el fotodiodo. La forma más simple para medir corriente eléctrica está dada por el siguiente circuito

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/current_resistor.png)

En donde, _I_ es una fuente de corriente (o la salida del fotodiodo), y _R_ es un resistor de valor conocido. De acuerdo con la ley de Ohm, la caída de potencial en el resistor es _VR_, el cual podemos medir fácilmente. Entonces, sí este último es medido y _R_ es conocida, la corriente está dada por

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/curr_volt.PNG)

### Paso 2: Circuito para fotodiodo BPW34
Siguiendo la filosofía anterior, para el fotodiodo BPW34 es necesario analizar el siguiente circuito 
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/bpw34.png)

El fotodiodo BPW34 está polarizado en inversa con una fuente de voltaje de 5 volts. La corriente _I_ generada por el fotodiodo es sensada por el resistor _R_, de tal forma que es posible medir el voltaje en este último _VR_, y obtener el valor de la corriente de acuerdo a la ecuación anterior. De esta última es importante notar que entre mayor sea el valor de _R_, mayor será el valor del voltaje medido. En primera instancia se sugiere utilizar una resistencia entre 10 y 50 k.


### Paso 3: Armado del circuito
En forma práctica, realizaremos lo descrito en los pasos anteriores empleando una tarjeta Arduino. En la figura siguiente se muestra el diagrama de conexiones

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/pd_Arduino.png)

**NOTA: Es importante identificar el ánodo (+) y el cátodo (-) del BPW34 de acuerdo con la siguiente figura**
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/bp34_ac.png)


### Paso 4: Interfaz Arduino - MATLAB

De acuerdo con el tutorial [Arduino y MATLAB](https://github.com/rgunam/MeI_UNAM/wiki/Pr%C3%A1ctica-3:-Arduino-y-MATLAB), podemos establecer una conexión directa entre la tarjeta Arduino y MATLAB. La plantilla de código para realizar la lectura del voltaje asociado al fotodiodo,  conectado a la entrada analógica A0 de Arduino es el siguiente

```MATLAB

clear all
close all
clc

a = arduino('COM4','UNO');

N = 1000; %numero de lecturas
t_ini = 1; %tiempo inicial
x=0;



while (t_ini<N) %ciclo para tomar N lecturas
  V = readVoltage(a,'A0');
  %toma la lectura del canal A0 de arduino, el resultado es el voltaje
  %directamente calculado por:
  %volts = (ADC*5)/1023
  
    %esto es para graficar en "tiempo-real"
  x=[x,V];
  plot(x)
  grid on
  t_ini=t_ini+1; %cada ciclo se incrementa la variable de conteo
  drawnow
end

```

**Nota: Recuerda que lo que se gráfica es el voltaje en la resistencia de sensado. Modifica el programa para que dicho voltaje sea convertido a la corriente _I_ que está generando el fotodiodo.**


***
## ACTIVIDAD

Otra forma de medir la corriente generada por un fotodiodo es mediante un circuito convertidor corriente-voltaje, también llamado a**mplificador de transimpedancia (TIA)** . La actividad consiste en construir el circuito TIA para leer la corriente del fotodiodo BPW34, e investigar las ventajas del TIA sobre el medidor con resistencia de sensado.