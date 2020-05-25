# Filtros

## Lectura previa
Es importante que antes de comenzar este tutorial hayas leído la presentación sobre **Filtros** la cual puedes descargar [Aquí](https://rgunam.github.io/docs_mei/Filtros.pdf)


***
## Ejercicio
Realizar un programa en MATLAB para diseñar, analizar y observar el funcionamiento de algunos filtros. Es importante mencionar que limitaremos el estudio a filtros con aproximación Butterworth, ya que para fines de Instrumentación son suficientemente versátiles. 

El objetivo del programa es generar una señal senoidal contaminada por ruido de alta frecuencia, la señal será filtadra y podremos observar cual es el efecto del filtro sobre la senoidal, así como la respuesta en frecuencia (Diagrama de Bode) del filtro.

# Tutorial paso a paso

**1. Definición de la señal de entrada**

Como señal de entrada definiremos un voltaje senoidal con amplitud _A_ y frecuencia _f_.

```MATLAB
%generación de la señal senoidal
A = 1;    %Amplitud 1V
N = 100; %Número de muestras
ts = 1e-4; %Periodo de muestreo (intervalo entre puntos) de la señal
t = [0:ts:ts*(N-1)]; %vector de tiempo
f = 200; % Frecuencia de la señal (200 Hz)

V = A*sin(2*pi*f*t); %voltaje senoidal sin ruido

```

**2. Señal de ruido**

Como señal de ruido definiremos una secuencia de números aleatorios con distribución Normal de probabilidad.
Sumamos la señal de ruido `nv` al voltaje `V`
```MATLAB
% Generamos una señal de ruido (alta frecuencia > 1000 Hz)
nv = 0.1*randn(1,N);

Vi = nv + V;

```