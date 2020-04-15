# Medición de resistencia


## Lectura previa
Es importante que antes de comenzar este tutorial hayas leído la presentación sobre **Sensores Resistivos**, la cual puedes descargar [Aquí](https://rgunam.github.io/docs_mei/Sensores_Resistivos.pdf)


***
# Ejercicio
Se pretende medir resistencias entre 100 y 150 ohms usando un puente de Wheatstone alimentado con 10 V. Determine el voltaje de salida con R1 = 10K, tanto el real como el linealizado. 


# Solución analítica
En la Pg. 20 de la presentación sobre [sensores resistivos](https://rgunam.github.io/docs_mei/Sensores_Resistivos.pdf) se detalla paso a paso la solución de las ecuaciones del puente de Wheatstone para obtener los voltajes real y lineal a la salida del puente.

# Simulación
Para comprobar los resultados anteriores emplearemos un simulador con interfaz gráfica.

1. Descargar el simulador

Descargue el simulador [Aquí](https://github.com/rgunam/MeI_UNAM/blob/master/Simulador_PW.zip)

2. Ejecutar el simulador

Descomprima la carpeta y ejecute el archivo `app1_exported.m` (hazlo como cuando ejecutas cualquier otro script de matlab). 
Deberá aparecer una ventana como la siguiente
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/simu.PNG)

3. Introducir los valores del puente de Wheastone para analizar

En el panel del lado izquierdo se encuentran los parámetros del puente con los que deseamos trabajar. En este caso, debemos colocar los valores planteados en el problema.

4. Cálculo del voltaje de salida como función de la resistencia a medir

Al presionar el botón `Calcular` en el panel derecho de la venta, se generará la gráfica del voltaje de salida del puente (eje vertical) y la resistencia a medir (eje horizontal).

5. Análisis de las gráficas

Podemos observar dos curvas, la de color azul corresponde al cálculo del voltaje de salida empleando la ecuación orginal (no lineal) del puente, mientras que en color naranja se observa el voltaje de salida empleando la expresión linealizada.
**ES IMPORTANTE NOTAR QUE HAY UNA DISCREPANCIA ENTRE LAS MEDICIONES**

6. Guardar datos 

Una vez que las gráficas se han generado, podemos guardar la información generada. Al dar click sobre el botón `Guardar datos` nos aparecerá una ventana, en ella debemos dar un nombre al archivo y seleccionar la ruta en donde lo deseamos guardar.

**OBSERVACIÓN: Notaste que la extensión del archivo es .csv?  En este punto, realiza una investigación sobre este tipo de archivos, su significado y utilidad.** 

Ahora puedes abrir el archivo que guardaste con un programa para hojas de cálculo y toma una captura de pantalla del contenido.

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/hoja.PNG)

_La primera columna es el valor de la resistencia Rx, la segunda columna corresponde al voltaje VAB real, y la tercera al voltaje VAB lineal._

7. Análisis de resultados

Finalmente, haremos un análisis de los datos guardados. Para ello, crea un script en blanco de MATLAB y emplearemos un código, el cual lee un archivo con extensión .csv y almacena su contenido en variables típicas de MATLAB.

Abriremos el archivo con la función `csvread` y asignaremos todo su contenido en la variable `D`
```
clear all
close all
clc

D = csvread('datos.csv'); %reemplaza  datos, por el nombre de tu archivo
```
Ahora, con el siguiente fragmento accederemos al contenido de la variable `D`, el cual tiene tantos renglones y columnas como la hoja de cálculo con la que visualizamos previamente su contenido.

```
%accediendo a las columnas
%síntaxis (r,c) r: renglones, c: columnas
% Ejemplo: (:,1) =>  todos los renglones (:), de la primera col (1)
               
%Leemos la primera columna (valor de la resistencia Rx)
RX= D(:,1);   %segunda columna, datos de voltaje

%Leemos la segunda columna (valor del voltaje VAB real)
VAB = D(:,2); %tecerca columna, datos de frecuencia

%Leemos la tercera columna (valor del voltaje VAB lineal)
VABLIN = D(:,3); %tecerca columna, datos de frecuencia

% GRAFICAMOS PARA CORROBORAR
figure
plot(RX, VAB);
hold on
plot(RX, VABLIN);
xlabel('RX [Ohms]')
ylabel('VAB [Volts]')
legend('Real','Lineal')
```
Sí todo está correcto debemos obtener una gráfica similar a la siguiente

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/curva_pw.png)


***

# ACTIVIDAD

1) Repita el ejercicio anterior pero ahora considere 5 volts en la fuente de alimentación. El rango de medida debe ser de 50 a 150 ohms. Fije la resistencia de compensación R en el valor adecuado para encontrar el equilibro del puente de la forma que este esté a la mitad de la escala de salida._(Ayuda: El valor de R debe estar en la mitad del rango [Rx_min, Rx_max]_).

Obtenga las gráficas y guarde los datos para los siguientes valores de las resistencias R1
a) R1 = 100 ohms
b) R1 = 500 ohms
c) R1 = 1000 ohms
d) R1 = 10000 ohms

2) Análisis de los datos

Una vez guardados los cuatro archivos para cada uno de los incisos, respectivamente. Utilice el código del punto 7 para leer cada archivo por separado. Una vez que cada archivo es leído, calcule el error de linealización para cada caso.

Obtenga las conclusiones sobre como modifica R1 la linealidad, y a su vez el error asociado.

3) De solución a la TAREA de la página 23 de la presentación. Note que esta vez el puente está alimentado con una fuente de corriente. Como sugerencia, usen divisores de corriente para el análisis.

**La entrega deberá hacerse en un documento .pdf enviándola al correo del profesor con asunto ACTIVIDAD 4 MeI 2020-2**

**FECHA DE ENTREGA: Viernes 24 de abril de 2020** 
