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

4. Generación de la señal de entrada, la cual es un escalón con amplitud de 5 volts
```MATLAB
% crea la señal escalón de entrada Vi
% consta de 100 zeros al inicio y posteriormente
% la amplitud cambia a 5 volts a partir durante 1000 instantes
Vi = [zeros(100,1); A*ones(1000,1)];

N = length(Vi); %calcula la longitud de la señal Vi
ts = 0.1e-4;       %intervalo de tiempo 0.01 ms

%vector de tiempo
t = [0:ts:ts*(N-1)]';
```

5. Grafica la señal de entrada _Vi_ para observar su comportamiento

```MATLAB
figure     %crea una nueva ventana para la gráfica
plot(t,Vi,'linewidth',2)  % grafica en el eje horizontal tiempo (t)
                          % y en el eje vertical amplitud (Vi)
xlabel('Tiempo [s]')
ylabel('Amplitud [V]')
```
Sí todo va bien, debieras obtener una gráfica como la siguiente
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/step_in.png)

6. Cálculo del voltaje en el capacitor Vc
```MATLAB
Vc = Vi.*(1-exp(-t./tau));
```

7. Grafica la señal de salida _Vc_ para observar su comportamiento

```MATLAB
figure        %crea una nueva ventana para la gráfica
plot(t,Vc,'r','linewidth',2) 
xlabel('Tiempo [s]')
ylabel('Vc(t) [V]')
```

Sí todo es correcto, debieras obtener una gráfica como la siguiente
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/step_out.png)

8. Cursor para obtener información de la gráfica
En MATLAB es posible obtener información sobre cada punto graficado. Para ello, debes seleccionar la herramienta **Data tips**, la cual aparecerá al acercar el cursor del mouse a la parte superior derecha de la gráfica
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/tips.PNG)

Una vez seleccionado **Data tips**, el cursor cambiara de flecha a cruz cuando se acerca a la línea de la gráfica.

9. Usando la herramienta **Data tips**, ¿qué valor tiene la amplitud del voltaje Vc en un tiempo de 4.6 ms?
**Compara tu respuesta con el cálculo obtenido con la ecuación obtenida en la Diapositiva 12/32 de la Presentación**

***
# ACTIVIDAD
Para comprobar que todo ha funcionado correctamente y has logrado simular el ejercicio. Obtén una captura de pantalla mostrando el **Data tip** en un tiempo de 6.9 ms y envíala al correo del profesor rramirezc@iingen.unam.mx. 
Además incluye, un párrafo de análisis de resultados. Es decir, comparar lo que se obtiene en con el cálculo y con la simulación. Además, ¿qué pasa con el error cuando el tiempo de establecimiento es mayor?
El asunto del correo es **Actividad 1 2020-2**.

### Fecha de entrega: Lunes 23 de marzo de 2020.