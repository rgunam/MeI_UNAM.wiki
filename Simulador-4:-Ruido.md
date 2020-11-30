# Análisis de Ruido 


## Lectura previa
Es importante que antes de comenzar este tutorial hayas leído la presentación sobre **Ruido**, la cual puedes descargar [Aquí](https://rgunam.github.io/docs_mei/Ruido.pdf)


***
# Ejercicio
Considere una señal de voltaje senoidal a 200 Hz de frecuencia y amplitud de 10 mV pico. La señal es procesada por un sistema de instrumentación el cual añade ruido blanco, cuyo valor inicialmente es de 0.01 mV rms. Realice un programa en MATLAB que simule la señal senoidal sin ruido y con ruido añadido.


# Tutorial paso a paso
1. **Generación de la señal senoidal**

La forma general de una señal senoidal de voltaje es

_V = A*sin(2*pi*f*t);_ 
En donde A es la amplitud, f es la frecuencia y t es el tiempo.

El código MATLAB para definir los parámetros y generar la señal es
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

2. **Generación de la señal de ruido**

```MATLAB
% Ruido blanco -> PDF normal
sigmav = 0.01e-3; % 0.01 mV de ruido
nv = sigmav * randn(1,N); %voltaje de ruido
                          % N=100 muestras de ruido, para que se puedan sumar
                          % con las N muestras de la senoidal
```

3. **Añadiendo el ruido a la señal de voltaje senoidal**

```MATLAB
V = (Vo + nv); % voltaje más ruido
```

3. **Obteniendo las gráficas**
```MATLAB
figure
subplot(2,1,1)
plot(t,Vo)
ylabel('Voltaje (V)')
xlabel('Tiempo (s)')
title ('Señal sin ruido')  % ponemos titulo a la gráfica

subplot(2,1,2)
plot(t,V)
ylabel('Voltaje (V)')
xlabel('Tiempo (s)')
title (['Señal con ruido de:' num2str(sigmav) 'Vrms'])  % ponemos titulo a la gráfica con el valor de la amplitud del ruido (sigmav)
```
Para verificar que nuestro programa funciona correctamente, debemos obtener las siguientes señales

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/ruido_sine.png)

***
# ACTIVIDAD 3

1) Modifique el programa de MATLAB para que éste calcule la relación señal a ruido (S/N) del sistema de instrumentación. (pg. 4 de la presentación 'Ruido').

2) Modifique el programa para ahora considerar las siguientes amplitudes de ruido (variable sigmav) => 
0.05mV, 0.1 mV, 1mV y 5 mV. 
Para cada una de las amplitudes obtenga las gráficas correspondientes de la señales (con ruido) y haga observaciones sobre ellas.
Además, obtenga el cálculo de la relación señal a ruido en cada caso. ¿Como es la S/N conforme aumenta la amplitud del ruido?

**La entrega deberá hacerse en un documento .pdf enviándola al correo del profesor con asunto ACTIVIDAD 3 MeI 2020-2**

**FECHA DE ENTREGA: Miércoles 9 de diciembre de 2020** 