# Sistema de instrumentación: Circuito RC

* Paso 1: Arma el circuito eléctrico y su conexión con Arduino, como lo muestra la siguiente figura

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/circuito_rc_arduino.png)

Los valores de los elementos del circuito son _R=10k_ y _C=100uF_. Observa que mediante el pin 8 de arduino, alimentaremos el circuito, mientras que el voltaje en el nodo formado por el resistor y el capacitor, será leído a través del convertidor analógico-digital en el canal `A0`.

* Paso 2: Ancho de banda

Dado que en este caso obtendremos la respuesta en frecuencia del circuito RC, es necesario capturar la información en al menos uno o dos ordenes de magnitud, por debajo y por arriba de la frecuencia de corte del circuito, la cual está dada por 
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/wc.PNG)

y de acuerdo con los parámetros del circuito _tau_=1 segundo, por lo que la frecuencia de corte es _wc_=1 rad/s. Así, necesitamos obtener la respuesta en frecuencia en un intervalo de aproximadamete 0.05 rad/s a 30 rad/s. Dichas frecuencias serán provistas por una señal de tren de pulsos, cuya frecuencia variará en el rango indicado.

* Paso 3: Medición la respuesta en frecuencia

De acuerdo con el circuito del sistema a caracterizar, podemos deducir que la dinámica del sistema está dada por la relación entre el voltaje de salida (voltaje del capacitor), y del voltaje de entrada (tren de pulsos).
Para implementar de forma práctica la medición de la respuesta en frecuencia, es entonces necesario medir el voltaje de salida. Para ello, empleando la comunicación entre SIMULINK y Arduino (ver [Tutorial](https://github.com/rgunam/MeI_UNAM/wiki/Pr%C3%A1ctica-3:-Arduino-y-MATLAB)), realizaremos un diagrama de bloques como el que se muestra a continuación

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/sim_arduino.PNG)

En el modelo de SIMULINK podemos observar que el tren de pulsos generado, será aplicado por el pin 8, mientras que el voltaje del capacitor será medido en el pin A0, y que corresponde con el diagrama del circuito.

* Paso 4: Configuración de parámetros

Antes de comenzar con las mediciones, es necesario establecer algunos parámetros para el funcionamiento del instrumento. 
1. En la línea de comandos de MATLAB, ejecutar las siguientes declaraciones para definir el periodo de la señal, el tiempo de muestreo y el número de muestras.

```MATLAB
T=4;      % Periodo de la señal cuadrada
Ts=0.05;  % Tiempo de muestreo
N=T/Ts;   % Numero de muestras por periodo
```
2. Configurar el bloque de generación de pulsos de acuerdo con la siguiente figura

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/pulse.PNG)

3. Configurar el bloque Digital Write de acuerdo con la siguiente figura

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/dw.PNG)

4. Configurar el bloque Analog Read de acuerdo con la siguiente figura

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/ar.PNG)

5. Configurar el tiempo de ejecución en la barra superior de SIMULINK

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/stop.PNG)

* Paso 5: Ejecución

Para ejecutar el diagrama de bloques sobre nuestra tarjeta Arduino, damos click en `Hardware`-> `Monitor & Tune`
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/run.png)

Este paso puede demorar varios segundos. Primero, obtendremos una ventana sobre el reporte de compilación como la siguiente
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/code_gen.png)

Y posteriormente, observamos que en la parte inferior derecha de la ventana de SIMULINK, el progreso de la ejecución hasta que complete el 100%
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/running.PNG)

En dicha gráfica podemos observar la evolución del voltaje en el capacitor como función del tiempo. Con ella, podemos obtener un estimado de la constante tiempo, sabiendo que ésta representa el tiempo en que la salida tarda en alcanzar el 63.2% del valor final. 
En este caso particular, teóricamente tenemos que _Vfinal_ = 5 v, por lo que, _Vtau_ = 5*0.632 = 3.16 V para _tau_= 1 segundo. 
Sin embargo, experimentalmente en la gráfica podemos observar, el valor estimado es _Vtau_= 3.167 V para _tau_= 1.1 segundos. Lo anterior representa un error de 0.1 segundos entre el valor teórico y experimental, debido, precisamente a la incertidumbre de los valores del resistor y el capacitor del circuito.

* Paso 4: Repite el mismo procedimiento del paso 3 para capacitores _C=10uF_ y _C=47uF_. Asimismo, no olvides obtener el valor estimado de la constante de tiempo, y su voltaje asociado.

* Paso 5: Una vez realizadas las mediciones para tres valores distintos de capacitancia, podemos observar su comportamiento de forma conjunta para confirmar que los resultados son los esperados. Para ello, ejecuta el siguiente código de MATLAB

```MATLAB
%Leemos tres archivos, y los guardamos en las variables SX
S1 = load('cap_10uF');
S2 = load('cap_47uF');
S3 = load('cap_100uF');

%SX tiene almacenados dos vectores: t, y

%Accesamos al contenido de cada SX y guardamos en nuevas variables
% t -> tiempo
% y -> amplitud
t_10uF = S1.t;
t_47uF = S2.t;
t_100uF = S3.t;

Vc_10uF = S1.y;
Vc_47uF = S2.y;
Vc_100uF = S3.y;

figure
plot(t_10uF, Vc_10uF)
hold on
plot(t_47uF, Vc_47uF)
plot(t_100uF, Vc_100uF)
xlabel('Tiempo (s)')
ylabel('Voltaje (V)')
grid on
legend('C=10uF','C=47uF', 'C=100uF')
```
Como resultado, obtendremos una gráfica como la siguiente

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/rc_varios.png)

En donde, es posible observar que la respuesta temporal depende del valor de la capacitancia. Entre mayor es el valor del capacitor, más grande es la constante de tiempo asociada, por lo que la respuesta exponencial se aprecia mayormente cuando la capacitancia aumenta. 

Lo anterior, es indicativo de que hemos diseñado correctamente nuestro instrumento para medir la respuesta temporal, al menos cualitativamente. Para comprobar cuantitativamente los resultados, ahora compararemos los resultados teóricos con los experimentales, empleando el siguiente fragmento de código.

```MATLAB
% Respuestas en el tiempo teóricas
%Caso 1: C= 100uF y R=10k
tau_100uF = 1;
A = 4.9;
y_100uF = A*(1-exp(-t_100uF./tau_100uF));

figure
plot(t_100uF,y_100uF)
hold on
plot(t_100uF,Vc_100uF)

%Caso 2: 
% Realizar lo mismo que en el caso 1 pero con los datos de la segunda
% medición (capacitor 2)


%Caso 3:
% Realizar lo mismo que en el caso 1 pero con los datos de la tercera
% medición (capacitor 3)
```

En dicho código, solo estamos realizando la comparación con el capacitor de 100uF, de tal forma que el resultado debe ser similar a la siguiente gráfica

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/rc_teo_exp.png)

Así, podemos confirmar que las mediciones proporcionadas por nuestro instrumento, son muy cercanas a los valores calculadas teóricamente. 

* Completa el código para realizar la comparación con los capacitores  _C=10uF_ y _C=47uF_.


***
## Actividad
Elabora un documento .pdf en donde expliques breve y concisamente los códigos de Arduino y MATLAB, usados en esta práctica. Además, presenta los cálculos de la constante de tiempo y su voltaje asociado para los tres valores de capacitancia que hayas empleado. El documento deberá mostrar cuatro gráficas
* Respuesta en el tiempo de tres capacitores en una misma figura.
* Respuesta teórica vs experimental del primer capacitor.
* Respuesta teórica vs experimental del segundo capacitor.
* Respuesta teórica vs experimental del tercer capacitor.

Para todos los casos, cada gráfica deberá presentar un breve y concisa discusión sobre las observaciones más importantes.

**Fecha de entrega: Lunes 30 de noviembre de 2020**