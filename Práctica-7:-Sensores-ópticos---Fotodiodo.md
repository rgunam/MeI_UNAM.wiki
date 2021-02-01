# Sensor óptico

## Objetivo: 
Diseñar y poner en funcionamiento un sensor óptico con base en un fotodiodo tipo PIN. Desarrollar una interfaz en MATLAB para graficar de forma continua la señal proveniente de la transducción óptica.

***
## Actividad Previa: 

Investigar:

* ¿Qué es un fotodiodo?
* ¿Cuales son los tipos de fotodiodos que existen?
* Principio de funcionamiento de un fotodiodo
* Aplicaciones de los fotodiodos

### Paso 1: Diseño conceptual
Un fotodiodo es un sensor ACTIVO. En general, es un dispositivo capaz de generar una corriente eléctrica dependiendo del número de fotones que inciden sobre su superficie. Así, de forma práctica es necesario medir la corriente eléctrica producida por el fotodiodo. La forma más simple para medir corriente eléctrica está dada por el siguiente circuito

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/current_resistor.png)

En donde, _I_ es una fuente de corriente (o la salida del fotodiodo), y _R_ es un resistor de valor conocido. De acuerdo con la ley de Ohm, la caída de potencial en el resistor es _VR_, el cual podemos medir fácilmente. Entonces, sí este último es medido y _R_ es conocida, la corriente está dada por

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/curr_volt.PNG)
