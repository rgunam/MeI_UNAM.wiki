# Conexión entre Arduino y MATLAB: Configuración

* Paso 1: Descarga el complemento para Arduino de la siguiente [página](https://la.mathworks.com/hardware-support/arduino-matlab.html), dando click en el botón _Get support package_

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/ard_mat_download.PNG)

Se descargará un archivo llamado `arduinoio.mlpkginstall`

* Paso 2: Ejecutar el archivo `arduinoio.mlpkginstall`y aceptar la licencia en dando click en el botón `I Accept`. Dar click en `Next`, y esperar a que la instalación finalice.
Casi al final de la instalación, aparecerá la siguiente leyenda `Your Hardware Support Package requires configuration`, dar click en `Install Now` y abrirá una nueva ventana.

* Paso 3: Instalación de controladores o _drivers_. Dado que Arduino es hardware externo, es necesario instalar los drivers asociados. En la ventana Arduino USB Driver Installation, activar la casilla `Enable installation of Arduino USB Driver` y dar click en `Next`.

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/arduino_driver.png)

* Paso 4: Asimismo, deberás aceptar la configuración `Arduino Hardware Setup`, para ello asegurate que tu arduino se encuentre conectado mediante el cable USB a la computadora, seleccionar la opción `Yes` y dar click en `Next`.

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/hw_setup.png)

En la siguiente ventana, `Connect Arduino via USB and choose your connection type`,selecciona la opción USB y da click en `Next`.
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/hw_setup_2.png).

**IMPORTANTE**
* Paso 5: Configuración del Servidor Arduino

Este paso es fundamental para el correcto funcionamiento ya que establece una conexión entre MATLAB y Arduino, mediante la descarga de un programa a la memoria de este último.

1. En la opción `Choose board`, debes seleccionar el modelo de Arduino que tengas. Por ejemplo UNO, se refiere a Arduino UNO.

2. En la opción `Choose port` debes seleccionar el número del puerto de comunicaciones (COM), que el sistema operativo le asignó a tu tarjeta. 
Si te parece más de una opción en la lista debes verificar en el administrador de dispositivos de Windows, que puerto se asignó (Click derecho en Inicio - Administrador de Dispositvos - Puertos (COM y LPT). Ahí deberás encontrar `Arduino UNO (COM3)`, por ejemplo.

3. Seleccionar las librerías que deberán incluirse en el `server` como lo muestra la siguiente imagen.
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/arduino_setup.png).

Finalmente, dar click en el botón `Program`.

Sí todo estuvo correcto, deberá aparecer la leyenda `Success! Click Next to procceed`. Y dar click en el botón `Next`.

* Paso 6: Verificar la conexión
En la siguiente ventana dar click en el botón `Test connection`, y deberá a aparecer una ventana como la siguiente:
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/test_conn.png)

Dar click en `Next` y posteriormente en `Finish`.

**IMPORTANTE: Si en algún momento queremos repetir este procedimiento, desde la linea de comandos de MATLAB, debemos teclear el comando `arduinosetup`**

## Probando la Conexión

1. Desde la ventana de comandos de MATLAB, creamos un objeto `arduino` con la siguiente sintaxis
```MATLAB
a = arduino('COMX','UNO')
```

En donde `X` es el número del puerto COM, y `UNO` es el modelo de la tarjeta. Recuerda que debes verificar el número de puerto y cambiar, sí es necesario, el modelo de la tarjeta que tengas.

Es probable que este proceso requiera de algunos segundos o minutos, MATLAB lo indicará en tal caso con la siguiente leyenda

```MATLAB
Updating server code on board Uno (COM3). This may take a few minutes.
```

Finalmente deberán aparecer las propiedades del objeto creado 

```MATLAB
arduino with properties:

                  Port: 'COM3'
                 Board: 'Uno'
         AvailablePins: {'D2-D13', 'A0-A5'}
  AvailableDigitalPins: {'D2-D13', 'A0-A5'}
      AvailablePWMPins: {'D3', 'D5-D6', 'D9-D11'}
   AvailableAnalogPins: {'A0-A5'}
    AvailableI2CBusIDs: [0]
             Libraries: {'I2C', 'SPI', 'Servo'}
```

Finalmente podemos conocer las funciones de alto nivel que MATLAB nos ofrece para Arduino, tecleando el comando
```MATLAB
methods(a)
```
Y nos aparecerá el siguiente listado
```MATLAB
Methods for class arduino:

addon              readDigitalPin     shiftRegister      writePWMVoltage    
configurePin       readVoltage        spidev             
device             rotaryEncoder      ultrasonic         
i2cdev             scanI2CBus         writeDigitalPin    
playTone           servo              writePWMDutyCycle  

Methods of arduino inherited from handle.
```
***
## Nuestro primer programa
La "ventaja" de establecer la conexión entre MATLAB y Arduino de esta manera, radica en que no es necesario realizar programas independientes para ambas plataforma. En vez de ello, podemos emplear funciones de alto nivel directamente desde MATLAB para trabajar con Arduino.

Realicemos un programa simple en donde leeremos el voltaje de un potenciómetro de acuerdo con el siguiente circuito

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/pot_arduino.png)

Una vez armado el circuito anterior, creamos un script de MATLAB con el siguiente contenido
```MATLAB
clear all
close all
clc

a = arduino('COM3','UNO');

N = 200; %numero de lecturas

t_ini = 1; %tiempo inicial

x=0;

while (t_ini<N) %ciclo para tomar N lecturas
  voltaje = readVoltage(a,'A0');
  %toma la lectura del canal A0 de arduino, el resultado es el voltaje
  %directamente calculado por:
  %volts = (ADC*5)/1023
  
  %esto es para graficar en "tiempo-real"
  x=[x,voltaje];
  plot(x)
  grid on
  t_ini=t_ini+1; %cada ciclo se incrementa la variable de conteo
  drawnow
end
```

En el código, podemos observar que la función `voltaje = readVoltage(a,'A0');` es la encarga de realizar la lectura del voltaje conectado en la terminal A0. Las demás funciones son propias de MATLAB.

Sí todo salió bien, debe aparecer una figura de MATLAB en donde podemos visualizar las `N` lecturas y su evolución en tiempo real. Por ejemplo, una vez que la figura se abra, podemos girar el potenciometro para observar gráficamente como cambia el voltaje con cada movimiento del cursor del potenciometro. El resultado de dicha acción debe ser similar a la gráfica siguiente:

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/plot_pot.png)

***
# ACTIVIDAD

SIMULINKes un ambiente de programación mediante bloques, asociado a MATLAB. De forma similar a la instalación del complemento de ARDUINO-MATLAB, esta vez realice el procedimiento para instalar el complemento de Arduino para SIMULINK. 

**Entregable**: Realice un video-tutorial con menos de 5 minutos de duración para explicar el proceso de instalación y configuración.