# Caracterización dinámica de sistemas de instrumentación 
# Respuesta en Frecuencia

## Lectura previa
Es importante que antes de comenzar este tutorial hayas leído la presentación sobre **Caracterización Dinámica** la cual puedes descargar [Aquí](https://rgunam.github.io/docs_mei/Ruido.pdf)


***
## Ejercicio
Sea una señal senoidal de voltaje con frecuencia de 200 Hz y amplitud de 10 mV pico. La señal es procesada por un sistema de instrumentación el cual añade ruido blanco, cuya amplitud es inicialmente de 0.05 mV. Realice un programa en MATLAB que simule las condiciones del problema. 

# Tutorial paso a paso
1. **Generación de la señal senoidal**

Al contar con un solo polo, el sistema es de primer orden, cuya estructura es

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/tf.PNG)

El código MATLAB para definir los parámetros es
```MATLAB
clear all
close all
clc

%generación de la señal senoidal
A = 10e-3;    %Amplitud 10 mV
N = 100; %Número de muestras
ts = 1e-4; %Periodo de muestreo (intervalo entre puntos) de la señal
t = [0:ts:ts*(N-1)]; %vector de tiempo
f = 200; % Frecuencia de la señal (200 Hz)

Vo = A*sin(2*pi*f*t); %voltaje senoidal sin ruido
```

2. **Vector de frecuencias**

Dado que se realizará un análisis en frecuencia, es necesario definir un vector con puntos de frecuencia, los cuales serán evaluados en la función de transferencia

```MATLAB
%vector de frecuencias logarítimicamente espaciado en Hz
f = logspace (2,5,100); % desde 1x10^2 Hz (100 Hz): Primer argumento
                        % hasta  1x10^5 Hz (100 kHz) : Segundo argumento
                        % en 100 puntos: tercer argumento
                        
%vector de frecuencias logarítimicamente espaciado en rad/s
w = 2*pi*f;
```

3. **Función de transferencia**

La función de transferencia es el cociente del numerador y el denominador definidos como

```MATLAB
num = K;
den = 1 + j*w*tau;

G = num./den; % Función de transferencia, es un número complejo
```

4. **Magnitud y fase de la función de transferencia**

Dado que `G` es un número complejo, es necesario obtener su magnitud y fase

```MATLAB
Mag_G = abs(G);      %calcula la magnitud 
Fase_G = angle(G);   %angle(.) devuelve el ángulo en radianes
```

5. **Diagrama de Bode**

Para visualizar gráficamente la respuesta en frecuencia del sistema, es necesario graficar la magnitud y la fase de la función de transferencia como función de la frecuencia, es decir, el diagrama de Bode

```MATLAB
% subplot permite colocar múltiples graficas en una figura
figure
subplot(2,1,1)
semilogx(w,Mag_G)  %semilogx: grafica con eje horizontal en escala logarítimica (frecuencia en radianes)

subplot(2,1,2)
semilogx(w,Fase_G); %semilogx: grafica con eje horizontal en escala logarítimica (frecuencia en radianes)

```
El resultado de la ejecución del programa deber ser el siguiente

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/frec_resp.png)

***
# ACTIVIDAD 2

De solución a los siguientes ejercicios, obtenga la respuesta punto a punto incluyendo gráficas y cálculos según sea el caso. La entrega deberá hacerse en un documento .pdf enviándola al correo del profesor con asunto **ACTIVIDAD 2 MeI 2020-2**

1. Modifique el programa de MATLAB para que:

  1.1. Grafique el diagrama de Bode como función de la frecuencia pero esta vez en Hz.

  1.2. Grafique la fase de la función de transferencia en grados y no en radianes

  1.3  Muestre un `Data tip` de acuerdo con los datos obtenidos en los cálculos de la Presentación, es decir para mostrar 
       la frecuencia en donde el error es 0.1 dB.

2. Tomando como base el programa anterior, modifique las partes relevantes para dar solución a la segunda parte del ejercicio:

   El mismo sistema de instrumentación procesa señales cuya fase varía de 0 a 45°, ¿cuál es el BW con un error menor del 1%?

_Nota: En este caso es necesario cambiar el rango de frecuencias para que éste vaya de 10 Hz a 100 kHz_

  2.1  Muestre un `Data tip` de acuerdo con los datos obtenidos en los cálculos de la Presentación, es decir para mostrar 
       la frecuencia en donde el error es menor al 1%

**Para los puntos anteriores es necesario dar una breve explicación de los resultados obtenidos y su comparación con los cálculos teóricos obtenidos en la presentación**

**FECHA DE ENTREGA: Viernes 27 de marzo de 2020** 