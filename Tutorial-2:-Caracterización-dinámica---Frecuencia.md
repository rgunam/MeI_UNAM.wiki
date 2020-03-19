# Caracterización dinámica de sistemas de instrumentación 
# Respuesta en Frecuencia

## Lectura previa
Es importante que antes de comenzar este tutorial hayas leído la presentación sobre **Caracterización Dinámica** la cual puedes descargar [Aquí](https://rgunam.github.io/docs_mei/Caracterizacion_Dinamica.pdf)


***
## Ejercicio
Un sistema de instrumentación tiene una respuesta caracterizada por una función de transferencia con un polo a
10 kHz y una ganancia de 10 en la zona plana. ¿Cuál es el ancho de banda (BW: Bandwith) a 0.1 dB?

# Tutorial paso a paso
1. **Definición del sistema**

Al contar con un solo polo, el sistema es de primer orden, cuya estructura es

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/tf.PNG)

El código MATLAB para definir los parámetros es
```MATLAB
clear all
close all
clc

K = 10;       % Ganancia estática en la zona plana
fp = 10E3;    % Polo en 10 kHz
wp = 2*pi*fp; % Polo en radianes
tau = 1/wp;   % Polo en segundos (cte. de tiempo)
```