# Sistema de instrumentación: Circuito RC

* Paso 1: Arma el circuito eléctrico y su conexión con Arduino, como lo muestra la siguiente figura

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/circuito_rc_arduino.png)

Los valores de los elementos del circuito son _R=10k_ y _C=100uF_. Observa que mediante el pin 8 de arduino, alimentaremos el circuito, mientras que el voltaje en el nodo formado por el resistor y el capacitor, será leído a través del convertidor analógico-digital en el canal `A0`.

* Paso 2: Calculo de la constante de tiempo.

Para calcular el valor de la constante de tiempo del circuito RC, emplearemos la siguiente ecuación
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/tau.PNG)

y de acuerdo con los parámetros del circuito es igual a 1 segundo, teóricamente. Obtenga la constante te tiempo también para dos capacitores más, _C=10uF_ y _C=47uF_.

* Paso 3: Medición la respuesta en el tiempo

De acuerdo con el circuito del sistema a caracterizar, podemos deducir que la dinámica del sistema está dada por la relación entre el voltaje de salida (voltaje del capacitor), y del voltaje de entrada (escalón).
Para implementar de forma práctica la medición de la respuesta en el tiempo, es entonces necesario medir el voltaje de salida. Para ello, empleando la comunicación entre MATLAB y Arduino (ver [Tutorial](https://github.com/rgunam/MeI_UNAM/wiki/Pr%C3%A1ctica-3:-Arduino-y-MATLAB)), escribiremos el siguiente código de MATLAB

```MATLAB

clear all
close all
clc

a = arduino('COM3','UNO');


i = 0; 
y=0;
t=0;
t0=0; %tiempo inicial
tFinal = 5;

% Señal de entrada de tipo ESCALON
writeDigitalPin(a,'D8',0);
pause(5);
writeDigitalPin(a,'D8',1);
voltaje = 0;
while (t(end) < tFinal)
        tic;
        voltaje = readVoltage(a, 'A0'); %lectura de voltaje
        t_muestreo = toc; 
        % Registramos el tiempo en el que la medicIión se realiza
        t0 = t0 + t_muestreo;
        y = [y, voltaje]; %guardamos los datos de amplitud (voltaje)
        t = [t, t0];   %guardamos los datos de tiempo
        i = i + 1;
end

figure
plot(t,y)
grid on
xlabel('Voltaje (V)')
ylabel('Tiempo (s)')

%guardamos los vectores de tiempo "t", y amplitud "y"
save ('cap_100uF.mat', 't','y'); %cambiar 100uF por el valor del capacitor que se esté
                     %midiendo


```