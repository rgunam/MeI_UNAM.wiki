# Caracterización dinámica de sistemas de instrumentación

## Lectura previa
Es importante que antes de comenzar este tutorial hayas leído la presentación sobre **Caracterización Dinámica** la cual puedes descargar [Aquí](https://rgunam.github.io/docs_mei/Caracterizacion_Dinamica.pdf)

## Actividad 1. 
El circuito equivalente de un sensor capacitivo de humedad y su etapa de acondicionamiento tienen la siguiente estructura
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/rc.PNG)

Simule la respuesta en el tiempo de dicho circuito en MATLAB.

# Tutorial paso a paso
1. Abra un editor de MATLAB. Esto lo puede realizar tecleando el comando `edit` en el **Command Window** de MATLAB.

**  _Puede ir copiando los fragmentos de código que se muestran e ir ejecutando el programa cada que añada un nuevo fragmento_**

    
2. Inicie el script o programa con el siguiente código
```MATLAB
clear all  % borra todas las variables que estén activas
close all  % cierra las gráficas y cuadros de diálogo
clc        % limpia la ventan de comandos
```
_Nota: Se sugiere que como buena práctica de programación estos tres comandos siempre estén al inicio de un código de MATLAB_

3. Declaración de los parámetros del circuito y de la amplitud del voltaje de entrada 
```MATLAB
R = 10E3; % resitor 10 kilo-Ohms
C = 100E-9; %capacitor 100 nano-Farads
tau = R*C;  %constante de tiempo
A = 5;     % amplitud voltaje de entrada 5 volts
```
