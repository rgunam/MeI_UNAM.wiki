# Sistema de instrumentación: Circuito RC

* Paso 1: Arma el circuito eléctrico y su conexión con Arduino, como lo muestra la siguiente figura

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/circuito_rc_arduino.png)

Los valores de los elementos del circuito son _R=10k_ y _C=100uF_. Observa que mediante el pin 8 de arduino, alimentaremos el circuito, mientras que el voltaje en el nodo formado por el resistor y el capacitor, será leído a través del convertidor analógico-digital en el canal `A0`.

* Paso 2: Calculo de la constante de tiempo.

Para calcular el valor de la constante de tiempo del circuito RC, emplearemos la siguiente ecuación
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/tau.PNG)