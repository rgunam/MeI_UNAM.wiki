# Análisis de Ruido 


## Lectura previa
Es importante que antes de comenzar este tutorial hayas leído la presentación sobre **Ruido**, la cual puedes descargar [Aquí](https://rgunam.github.io/docs_mei/Ruido.pdf)


***

# Tutorial paso a paso
1. **Generación de la señal senoidal**

La forma general de una señal senoidal de voltaje es

_V = A*sin(2*pi*f*t);_ 
En donde A es la amplitud, f es la frecuencia y t es el tiempo.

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