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

Y posteriormente, observamos que en la parte inferior derecha de la ventana de SIMULINK, el progreso de la ejecución hasta que complete el 100%, correspondiente a los 40 segundos previamente configurados.
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/running.PNG)


* Paso 6: Análisis de las mediciones

Debido a que las señales de entrada _u_ y de salida _y_, fueron exportadas al Workspace de MATLAB durante la ejecución, es posible analizarlas detalladamente en MATLAB. Para ello, el siguiente fragmento de código permite obtener graficas correspondientes para la entrada y salida, respectivamente.

```MATLAB
tstop=40;
t=0:Ts:tstop;

figure
plot(t,u)
grid on
xlabel('Tiempo (s)')
ylabel('Voltaje entrada (V')


figure
plot(t,y)
grid on
xlabel('Tiempo (s)')
ylabel('Voltaje salida (V')
```
Como resultado, obtendremos las siguientes gráficas

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/input.png)
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/output.png)

En donde, es posible observar que la señal de entrada corresponde a un tren de pulsos con periodo T= 4 segundos, mientras que la señal de salida corresponde al voltaje del capacitor. Posteriormente, para obtener la magnitud de la relación salida/entrada, ejecutamos el siguiente código

```MATLAB
%Trabajamos unicamente con la mitad de 
%los datos para quitar el transitorio de
% la señal de salida
M = length(t);
t_half= round(M/2);
y_half =y(t_half:end);

%Obtenemos el voltaje maximo para la salida
V_max = max(y_half);

%Obtenemos el voltaje mínimo para la salida
V_min = min(y_half);

%Obtenemos la diferencia entre Vmax y Vmin
Delta_V = abs(V_max - V_min);

%Calculamos la magnitud para la salida
Mag_Y = Delta_V/2;

%Calculamos la magnitud para la entrada
Mag_U = 5/2;

%Calculamos la relacion salida/entrada
G = Mag_Y/Mag_U;

%Obtenemos la magnitud de G en db
G_db = 20*log10(G) %Anotamos este valor y su correspondiente frecuencia
frec = 1/T % en Hertz
w = 2*pi*frec % en rad/s
```

Con el código anterior, obtenemos como resultado final la magnitud de la relación salida/entrada `G_db`para una determinada frecuencia `frec` en Hertz o `w` en rad/s..

**NOTA: Es importante anotar los valores de `G_db, T, frec y w*`*.

* Paso 7: Experimento para varias frecuencias
Hasta el momento, solo hemos realizado el análisis para una sola frecuencia, por lo que, es necesario repetir el experimento (Paso 4 a Paso 6), para distintos valores del periodo de la señal de entrada, con ello estaremos calculando la magnitud salida/entrada en un intervalo de frecuencias, correspondiente al ancho de banda. 
En la tabla siguiente se muestran los valores para el rango de frecuencias de interés, los cuales debes configurar tanto en SIMULINK y MATLAB para obtener resultados satisfactorios.
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/tabla_rf.PNG)
**NOTA: Para cada periodo (frecuencia), es importante anotar los valores de `G_db y frec` en las celdas correspondientes de la tabla anterior*.

***
## Actividad
Una vez completa la tabla para los 14 valores de T, graficar en MATLAB los datos obtenidos e un diagrama de Bode. Para ello, puedes hacer uso del siguiente fragmento de código

```MATLAB
Magnitud = [valor1, valor2, valor3, ..., valorn]; %cambiar valori i=1...n, por los valores numéricos registrados en la tabla
w =[w1, w2, w3, ..., wn]; %cambiar el contenido con los valores de w registrados en la tabla

%Calculo teórico de la respuesta en frecuencia de nuestro sistema
tau = 1; %para R=10 k y C=100uF (cambiar por los valores de tu circuito)
H = tf(1, [tau 1]);
[mag, phase, wout] = bode(H); %mag guarda la magnitud
                              %phs guarda la fase 
                              %wout el ancho de banda

%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%5
%Compara respuesta en frecuencia teórica vs experimental
figure
semilogx(w,Magnitud,'o') %diagrama de Bode con datos experimentales
hold on
semilogx(wout,db(mag(:))) %diagrama de Bode teórico
grid on
xlabel('Frecuencia (rad/s)')
ylabel('Magnitud (dB)')
legend('Teórico','Experimental')
```


Elabora un documento .pdf en donde expliques breve y concisamente los resultados obtenidos en esta práctica. Además, presenta la tabla completa con los valores de para los 14 valores de Tcálculos de la constante de tiempo y su voltaje asociado para los tres valores de capacitancia que hayas empleado. El documento deberá mostrar cuatro gráficas
* Respuesta en el tiempo de tres capacitores en una misma figura.
* Respuesta teórica vs experimental del primer capacitor.
* Respuesta teórica vs experimental del segundo capacitor.
* Respuesta teórica vs experimental del tercer capacitor.

Para todos los casos, cada gráfica deberá presentar un breve y concisa discusión sobre las observaciones más importantes.

**Fecha de entrega: Lunes 30 de noviembre de 2020**