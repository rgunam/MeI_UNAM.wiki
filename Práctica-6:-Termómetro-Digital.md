# Termómetro Digital

## Objetivo: 
Diseñar y poner en funcionamiento un termómetro digital con base en un termistor. Desarrollar una interfaz en MATLAB para graficar de forma continua la temperatura sensada por el instrumento.

***
## Actividad Previa: 

Investigar:

* ¿Qué es un termistor?
* ¿Cuales son los tipos de termistores que existen?
* Ecuación de Steinhart-Hart
* Rangos de operación y aplicaciones de los termistores.

### Paso 1: Diseño conceptual
Dado que un termistor es un sensor de tipo resistivo, es necesario medir el valor de la resistencia eléctrica asociada a la variación de temperatura. Para ello, implementaremos el esquema de medición a través de un divisor de voltaje de la forma:

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/divisor2.png)

En donde _V1_ será el voltaje proporcionado por la tarjeta Arduino, NTC es el sensor y _Rs_ una resistencia de valor conocido. Así, el voltaje en la salida del divisor _V2_ está dado por

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/div_anal.PNG)

Sin embargo, nos interesa conocer el valor de la resistencia _R_ asociada al NTC, por lo que despejando a R obtenemos que

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/r_divisor.PNG).

Una vez calculado el valor de _R_, entonces podemos sustituirla en la ecuación de Steinhart-Hart para obtener el valor de temperatura _T_.

### Paso 2: Arma el siguiente circuito
Una vez realizado el análisis del termómetro, es necesario armar el divisor de voltaje y conectarlo con la tarjeta Arduino como se muestra a continuación:

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/NTC_arduino.png)

### Paso 3: Interfaz Arduino - MATLAB

De acuerdo con el tutorial [Arduino y MATLAB](https://github.com/rgunam/MeI_UNAM/wiki/Pr%C3%A1ctica-3:-Arduino-y-MATLAB), podemos establecer una conexión directa entre la tarjeta Arduino y MATLAB. Bajo dicha filosofía, la plantilla de código para realizar la lectura del divisor de voltaje conectado a la entrada analógica A1 de Arduino es el siguiente

```MATLAB

clear all
close all
clc

a = arduino('COM4','UNO');

N = 1000; %numero de lecturas
t_ini = 1; %tiempo inicial
x=0;

%Parámetros del termómetro Digital

V1 = 5; %Voltaje de entrada
Rs = 10000; % Resistencia conocida



while (t_ini<N) %ciclo para tomar N lecturas
  V2 = readVoltage(a,'A1');
  %toma la lectura del canal A0 de arduino, el resultado es el voltaje
  %directamente calculado por:
  %volts = (ADC*5)/1023
  
  % Conversión de voltaje a resistencia
  R = Rs * ((V1/V2) - 1);
  
  % Escribir AQUÍ la ecuación de Steinhart-Hart para convertir
  % de Resistencia a Temperatura
  

  Tc = T - 273.15; % Convierte a °C
  
  
  
  
  %esto es para graficar en "tiempo-real"
  x=[x,Tc];
  plot(x)
  grid on
  t_ini=t_ini+1; %cada ciclo se incrementa la variable de conteo
  drawnow
end

```

### Paso 4: Pruebas de funcionamiento.

Para probar que el termómetro funcione correctamente, basta con comparar las lecturas de nuestro dispositivo con las de uno de referencia. Además, puedes incrementar la temperatura del sensor frotando su superficie con las llemas de los dedos. 


***
## ACTIVIDAD

1. Responder breve y concisamente las preguntas de la actividad previa.
2. Completar correctamente el código de MATLAB para obtener lecturas de temperatura en °C.
3. Mostrar la gráfica resultante del termómetro digital considerando 2000 datos e induciendo variaciones de temperatura para observar la rapidez de respuesta del instrumento.
4. Escribir conclusiones al respecto.

**Fecha de Entrega: Miércoles 11 de mayo de 2022**
