# Filtros

## Lectura previa
Es importante que antes de comenzar este tutorial hayas leído la presentación sobre **Filtros** la cual puedes descargar [Aquí](https://rgunam.github.io/docs_mei/Filtros.pdf)


***
## Ejercicio
Realizar un programa en MATLAB para diseñar, analizar y observar el funcionamiento de algunos filtros. Es importante mencionar que limitaremos el estudio a filtros con aproximación Butterworth, ya que para fines de Instrumentación son suficientemente versátiles. 

El objetivo del programa es generar una señal senoidal contaminada por ruido de alta frecuencia, la señal será filtadra y podremos observar cual es el efecto del filtro sobre la senoidal, así como la respuesta en frecuencia (Diagrama de Bode) del filtro.

# Tutorial paso a paso
## **FILTRO PASA BAJAS**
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

**3. Diseño del filtro**
Diseñaremos un filtro **PASA BAJAS** con frecuencia de corte en 1000 Hz, utilizando una aproximación Butterworth (`butter`) de segundo orden.

```MATLAB
% Diseño del fitro
% IMPORTANTE]= La frecuencia de corte debe estar 
% normalizada: fn=fcorte/fmax

% definimos la frecuencia de corte 
% queremos que solo pasen las señales menores a 1000 Hz
% para así atenuar ("eliminar") al ruido
fcorte = 1000;  %1000 Hz

% definimos la frecuencia de muestrreo fs=1/ts
fs=1/ts;

% definimos la frecuencia maxima dada por
fmax = fs/2;

% la frecuencia normalizada es
fn = fcorte/fmax;

% de orden 2
norden= 2;

```

Con la función `butter` obtenemos los coeficientes del polinomio del filtro

```MATLAB
% Consideremos un filtro con aproximación Butterworth
% la funcion butter devuelve los coeficientes de los polinomios de la
% función del transferencia del filtro

[b_num,a_den] = butter(norden,fn,'low'); %'low' indica pasa bajas


%otras opciones 
% 'high': pasa altas
% 'stop': rechaza banda
% 'bandpass': pasa banda
```

La función `filter` permite aplicar el filtro a la señal de entrada `Vi` y como resultado nos arroja la señal filtrada `Vo`

```MATLAB

% Aplicamos el filtro a la señal Vi y tendremos como resultado Vo
Vo = filter(b_num,a_den,Vi);
% la finción filter aplica el filtro con coeficientes b_num y a_den a la 
% señal de entrada Vi
```

**4. Gráfica de las señales sin filtrar y filtrada**

```MATLAB

figure
plot(t,Vi,'Linewidth',1.5)
hold on
plot(t,Vo,'--','Linewidth',1.5)
xlabel('Tiempo (s)')
ylabel ('Voltaje (V)')
title ('Filtro pasa bajas')
legend ('Señal original','Señal filtrada')

```

El resultado del fragmento de código anterior nos debe arrojar una gráfica como la siguiente
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/lp_filter_time.png)

En la figura podemos observar como la señal original (azul) está contaminada por ruido. Por el contrario, en la señal filtrada (naranja punteada) el ruido ha disminuido. Esto se debe a que el ruido es una señal de alta frecuencia y nuestro filtro solo deja pasar señales de baja frecuencia (menores de 1000 Hz: frecuencia de corte), y por lo tanto la señal senoidal es la que el filtro deja pasar.

**5. Respuesta en frecuencia del filtro**

Para observar el desempeño del filtro, debemos obtener su respuesta en frecuencia. La cual nos permite corroborar que la banda de paso es la deseada. El código de MATLAB es el siguiente
```MATLAB
%Obtenemos la respuesta en frecuencia del filtro con la 
% función freqz 
% G guarda el valor de la función de transferencia 
% frec guarda el vector de frecuencias
[G,frec] = freqz(b_num,a_den,N,fs);

figure
semilogx(frec,abs(G),'k','LineWidth',1.5)
xlabel('Frecuencia (Hz)')
ylabel('Magnitud |G(j\omega)|')
```

El resultado del código anterior nos debe arrojar un diagrama de Bode como el siguiente

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/lp_filter.png)

En el diagrama podemos observar mediante un `Data tip` que la frecuencia de corte corresponde a la deseada, 1000 Hz. Lo podemos saber porque la frecuencia de corte corresponde a 1/sqrt(2)  = 0.7071 de la señal (Pag. 23 de la presentación).
Y así podemos concluir que nuestro filtro funciono correctamente.


***

## **FILTRO PASA ALTAS**

Ahora diseñaremos un filtro muy similar, con aproximación Butterworth, de segundo orden y frecuencia de corte de 1000 Hz, pero está vez será de tipo **PASA ALTAS**. Es decir, solo pasarán las señales con frecuencia mayor a 1000 Hz.

_Nota: El código para generar la señal senoidal y la señal de ruido es el mismo. Por lo que mostraremos solo el código del diseño y análisis del filtro_

**1. Diseño y análisis del filtro**
```MATLAB
% Diseño del fitro
% IMPORTANTE]= La frecuencia de corte debe estar 
% normalizada: fn=fcorte/fmax

% definimos la frecuencia de corte 
% queremos que solo pasen las señales MAYORES a 1000 Hz
% para así atenuar ("eliminar") al ruido
fcorte = 1000;  %1000 Hz

% definimos la frecuencia de muestrreo fs=1/ts
fs=1/ts;

% definimos la frecuencia maxima dada pro
fmax = fs/2;

% la frecuencia normalizada es
fn = fcorte/fmax;

% Consideremos un filtro con aproximación Butterworth
% de orden 2
norden= 2;
```
Con la función `butter` obtenemos los coeficientes del polinomio del filtro

```MATLAB
% Consideremos un filtro con aproximación Butterworth
% la funcion butter devuelve los coeficientes de los polinomios de la
% función del transferencia del filtro

[b_num,a_den] = butter(norden,fn,'high'); %'high' indica pasa altas


```

La función `filter` permite aplicar el filtro a la señal de entrada `Vi` y como resultado nos arroja la señal filtrada `Vo`

```MATLAB

% Aplicamos el filtro a la señal Vi y tendremos como resultado Vo
Vo = filter(b_num,a_den,Vi);
% la función filter aplica el filtro con coeficientes b_num y a_den a la 
% señal de entrada Vi
```

**2. Gráfica de las señales sin filtrar y filtrada**

```MATLAB

figure
plot(t,Vi,'Linewidth',1.5)
hold on
plot(t,Vo,'--','Linewidth',1.5)
xlabel('Tiempo (s)')
ylabel ('Voltaje (V)')
title ('Filtro pasa bajas')
legend ('Señal original','Señal filtrada')

```

El resultado del fragmento de código anterior nos debe arrojar una gráfica como la siguiente
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/hp_filter_time.png)

En la figura podemos observar como la señal original (azul) está contaminada por ruido. Por el contrario, en la señal filtrada (naranja punteada) la señal senoidal ha desaparecido. Esto se debe a que la senoidal es una señal de baja frecuencia respecto al ruido que es de alta frecuencia, y nuestro filtro solo deja pasar señales de alta frecuencia (mayores a 1000 Hz: frecuencia de corte), y por lo tanto la señal de ruido es la que el filtro deja pasar.

**3. Respuesta en frecuencia del filtro**

```MATLAB
%Obtenemos la respuesta en frecuencia del filtro con la 
% función freqz 
% G guarda el valor de la función de transferencia 
% frec guarda el vector de frecuencias
[G,frec] = freqz(b_num,a_den,N,fs);

figure
semilogx(frec,abs(G),'k','LineWidth',1.5)
xlabel('Frecuencia (Hz)')
ylabel('Magnitud |G(j\omega)|')
```

El resultado del código anterior nos debe arrojar un diagrama de Bode como el siguiente

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/hp_filter.png)

En el diagrama podemos observar mediante un `Data tip` que la frecuencia de corte corresponde a la deseada, 1000 Hz. Lo podemos saber porque la frecuencia de corte corresponde a 1/sqrt(2)  = 0.7071 de la señal (Pag. 30 de la presentación).
Y así podemos concluir que nuestro filtro funciono correctamente.


**OBSERVA COMO ES QUE AHORA EL DIAGRAMA DE BODE ES OPUESTO AL FILTRO PASA BAJAS, EN BAJAS FRECUENCIAS LA MAGNITUD DE LA FUNCIÓN DE TRANSFERENCIA ES 0 Y EN ALTAS FRECUENCIAS IGUAL A 1**.


***
# ACTIVIDAD 8

Un sistema de instrumentación procesa una señal senoidal de 500 Hz y 10 volts pico-pico proveniente de un sensor piezoeléctrico. Derivado del acondicionamiento de la señal, se añaden, una señal de ruido de baja frecuencia 60 Hz con amplitud de 5 Volts pico-pico y una señal de alta frecuencia de 1.5 kHz de 1 volt pico-pico. Así la señal total es la suma de las 3 señales anteriores, la de interés a 500 Hz, y dos señales de ruido, 60 Hz y 1.5 kHz. Diseñar una etapa de filtrado con las siguientes características:

1. Periodo de muestreo `ts=1e-4` y `N=500` muestras.

2. Un filtro rechaza banda de **orden 2** con frecuencias de corte de 50 Hz y 70 Hz para eliminar la señal de 60 Hz.

3. La salida del filtro anterior, deberá entrar a un filtro paso bajas de orden 10 y frecuencia de corte necesaria para eliminar la señal de 1.5 kHz, de tal forma que solo pase la señal de 500 Hz. 

_Nota: Deberás seleccionar la frecuencia de corte de acuerdo con lo estudiado previamente._

4. La salida del filtro del **inciso 1**, deberá entrar a un filtro paso altas de orden 10 y frecuencia de corte necesaria para eliminar la señal de 500 Hz, de tal forma que solo pase la señal de 1.5 kHz. 

_Nota: Deberás seleccionar la frecuencia de corte de acuerdo con lo estudiado previamente._


Como resultado del ejercicio deberás mostrar la señales en tiempo (sin filtrar y filtrada) para cada inciso, y la respuesta en frecuencia para cada filtro.

**Formato de entrega:** Enviar un documento .pdf al correo del profesor.

**Fecha de entrega:** Lunes 8 de junio de 2020.