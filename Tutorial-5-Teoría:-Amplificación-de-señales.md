# Amplificadores operacionales

## Lectura previa
Es importante que antes de comenzar este tutorial hayas leído la presentación sobre **Amplificación de señales** la cual puedes descargar [Aquí](https://rgunam.github.io/docs_mei/Amplificadores.pdf)


***
## Ejercicio
Realizar un programa en MATLAB para simular el funcionamiento de las configuraciones básicas de amplificadores operacionales con la finalidad de observar su desempeño en términos de la señal de entrada y la señal de salida. 

# Tutorial paso a paso

**1. Definición de la señal de entrada**

Como señal de entrada definiremos un voltaje senoidal con amplitud _A_ y frecuencia _f_.

El código MATLAB para definir la señal es el siguiente
```MATLAB
clear all
close all
clc

%generación de la señal senoidal
A = 1;    %Amplitud 1 volt
N = 100; %Número de muestras
ts = 1e-4; %Periodo de muestreo (intervalo entre puntos) de la señal
t = [0:ts:ts*(N-1)]; %vector de tiempo
f = 200; % Frecuencia de la señal (200 Hz)

Vi = A*sin(2*pi*f*t); %voltaje senoidal de entrada
```

**2. Amplificador Inversor**

La configuración de un amplificador inversor se muestra en la siguiente figura. Para simular su funcionamiento requerimos definir la ganancia _K_ mediante dos resistores _R1_ y _R2_. 

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/opamp_inv.PNG)


El código MATLAB para el amplificador inversor es el siguiente
```MATLAB

%Simulación de la operación de un amplificador inversor
R1 = 100; %[Ohms]
R2 = 1000; %[Ohms]
K = R2/R1; %Cálculo de la ganancia
Vo = -K*Vi;
```

El resultado lo podemos visualizar graficando el voltaje de entrada y el voltaje de salida en una misma figura. Para ello, el código es el siguiente 
```MATLAB
figure
plot(t,Vi,'Linewidth',1.5)
hold on
plot(t,Vo,'--','Linewidth',1.5)
xlabel('Tiempo (s)')
ylabel ('Voltaje (V)')
legend ('Entrada','Salida')

```
Lo cual nos dará una gráfica como la siguiente
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/inversor.png)

En la figura podemos hacer dos observaciones importantes:
* La señal de salida es 10 veces más grande que la señal de entrada, debido a que la ganancia que seleccionamos fue _K_=10.

* La señal de salida está invertida respecto a la entrada, esto es, presenta un desfasmiento de 180°. 

 _Prueba al amplificador con diferentes valores de ganancia para corroborar su funcionamiento!_


***
**3. Amplificador no Inversor**

La configuración de un amplificador no inversor y su ecuación se muestran en la siguiente figura. Para simular su funcionamiento requerimos definir la ganancia _K_ mediante dos resistores _R1_ y _R2_. 

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/opamp_noinv.PNG)


El código MATLAB para el amplificador no inversor y su gráfica es el siguiente
```MATLAB
%Simulación de la operación de un amplificador NO inversor
R1 = 100; %[Ohms]
R2 = 1000; %[Ohms]
K = 1 + (R2/R1); %Cálculo de la ganancia
Vo = K*Vi;

figure
plot(t,Vi,'Linewidth',1.5)
hold on
plot(t,Vo,'--','Linewidth',1.5)
xlabel('Tiempo (s)')
ylabel ('Voltaje (V)')
legend ('Entrada','Salida')

```
Como resultado obtenemos una gráfica como la siguiente
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/noinversor.png)

Del resultado podemos hacer dos observaciones importantes:
* La señal de salida es 11 veces más grande que la señal de entrada, debido a que la ganancia que seleccionamos fue _K_=11.

* La señal de salida NO está invertida respecto a la entrada, esto es, está en fase con la señal de entrada. 

 _Prueba al amplificador con diferentes valores de ganancia para corroborar su funcionamiento!_

***
**4. Seguidor de voltaje**

La configuración de un amplificador en modo seguidor de voltaje es la siguiente

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/seguidor1.PNG)


El código MATLAB para el seguidor de voltaje es
```MATLAB
%Simulación de la operación de un amplificador seguidor de voltaje
K = 1 ; %Cálculo de la ganancia
Vo = K*Vi;

figure
plot(t,Vi,'Linewidth',1.5)
hold on
plot(t,Vo,'--','Linewidth',1.5)
xlabel('Tiempo (s)')
ylabel ('Voltaje (V)')
legend ('Entrada','Salida')

```
Como resultado obtenemos una gráfica como la siguiente
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/seguidor.png)

Del resultado podemos hacer la siguiente observación importantes:
* La señal de salida es idéntica que la señal de entrada.

 _Recuerda que aunque el seguidor de voltaje parece ser muy simple, su uso como acoplador de impedancias es fundamental en instrumentación!_

***
**5. Amplificador Diferencial**

La configuración de un amplificador diferencial y su ecuación se muestran en la siguiente figura. Para simular su funcionamiento requerimos, DOS votlajes de entrada, y además definir la ganancia _K_ mediante dos resistores _R3_ y _R4_. 

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/opamp_dif.PNG)


El código MATLAB para el amplificador diferencial y su gráfica es el siguiente
```MATLAB
%Simulación de la operación de un amplificador diferencial
%necesitamos dos señales de entrada

Vi_1 = 0.1*sin(2*pi*f*t); %voltaje senoidal 
Vi_2 = 0.5*sin(2*pi*f*t); %voltaje senoidal 
R3 = 100; %[Ohms]
R4 = 1000; %[Ohms]
K = (R4/R3); %Cálculo de la ganancia
Vo = K*(Vi_2 - Vi_1);

figure
plot(t,Vi_1,'Linewidth',1.5)
hold on
plot(t,Vi_2,'Linewidth',1.5)
plot(t,Vo,'--','Linewidth',1.5)
xlabel('Tiempo (s)')
ylabel ('Voltaje (V)')
legend ('Entrada 1','Entrada 1','Salida')
```
Como resultado obtenemos una gráfica como la siguiente
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/diferencial.png)

Del resultado podemos hacer dos observaciones importantes:
* La señal de salida es 10 veces más grande que la RESTA de las señales de entrada, debido a que la ganancia que seleccionamos fue _K_=10, y la diferencia de las señales de entrada es _Vi2 - V_i1 = 0.4.

* La señal de salida NO está invertida respecto a la entrada, esto es, está en fase con la señal de entrada. 

 _Prueba al amplificador con diferentes valores de ganancia y de amplitudes de las señales de entrada para corroborar su funcionamiento!_

***
# ACTIVIDAD 7
Investigar el funcionamiento de dos configuraciones más del amplificador operacional:
1. AMPLIFICADOR DE INSTRUMENTACIÓN

2. AMPLIFICADOR DE TRANSIMPEDANCIA ó CONVERTIDOR CORRIENTE-VOLTAJE.

En ambos casos, deducir su ecuación característica (voltaje de salida en función de la entrada) a partir del análisis del circuito. Es decir, realizar el análisis completo como en la presentación. 
Además, deberás investigar cuales son sus aplicaciones más comunes en el área de instrumentación.

Simular el funcionamiento de ambos amplificadores mediante un programa de MATLAB, mostrar el código y las gráficas resultantes.

**Formato de entrega:** Enviar un documento .pdf al correo del profesor.

**Fecha de entrega:** Miércoles 20 de mayo de 2020.