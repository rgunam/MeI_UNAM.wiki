# Práctica 1 - Estimación del valor de un resistor

Objetivo:
El alumno implementará de forma práctica el problema de estimación del valor de un resistor mediante la medición de señales de voltaje y propondrá el mejor método para aproximar el valor estimado al valor real del resistor en cuestión.

## Materiales
* Tarjeta Arduino UNO y cable USB
* Resistencias de 100 Ohms y 10 kOhms.
* Cables para alambrar
* Protoboard


***
## Procedimiento

### **Paso 1**: Análisis del circuito para estimación de un resistor media un circuito divisor de voltaje.

La figura siguiente muestra un circuito divisor de voltaje, con una fuente _Vi_, un resistor de valor desconocido _R_ y un resistor de valor conocido _Rs_, también llamado _Resistor Shunt_.

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/divisor.png)

En donde, de acuerdo con la ley de voltajes de Kirchoff tenemos que

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/lk.png)

Sin embargo, la corriente _I_ que fluye por ambos resistores. Sí medimos el voltaje _V2_ y conocemos el valor de _Rs_ entonces sustituimos la expresión de _I_ en la segunda ecuación anterior para obtener a _V2_ de la siguiente manera

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/analisis.png)

Finalmente, despejamos a la resistencia incógnita _R_ y obtenemos un modelo para estimar su valor

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/esimR.png)

### **Paso 2**: Construcción del circuito

Procedemos a armar el circuito del diagrama anterior usando los materiales necesarios y con el apoyo de la siguiente figura.

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/Practica1_Estimacion_Resistencia.png)

### **Paso 3**: Programación de Arduino

Descarga el sketch para Arduino [Aquí](https://github.com/rgunam/MeI_UNAM/blob/master/data/p1_estimacion.ino). El código realiza `N=500` mediciones de los canales analógicos `A0` y `A5` de la tarjeta Arduino, en donde mediremos los voltajes _V1_y _V2_. Finalmente, las `N` lecturas son enviadas a través del puerto UART, hacia la computadora, con el formato `voltaje1,voltaje2`, seguido de un salto de línea.
Para verificar que el sketch está funcionando correctamente, abriremos el **Monitor Serie** del IDE de Arduino, 

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/monserie.png)

Si todo es correcto, la ventana del monitor serie deberá mostrar los datos de los voltajes medidos con la siguiente estructura

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/serie_volts.png)

### **Paso 4**: Comunicación con MATLAB e implementación del estimador.  

Los datos mostrados en la figura anterior, deberán ahora ser capturados de forma automática con MATLAB. Para ello, es necesario descargar [aquí]([Aquí](https://github.com/rgunam/MeI_UNAM/blob/master/data/p1_estimacion_mlab.m) el script que realiza dicha tarea. (Antes de continuar cierra la ventana del Monitor Serie del IDE de Arduino)
El programa realiza la recepción vía UART de los `N=500` datos asociados a las lecturas de voltaje que realiza Arduino. En esta ocasion, MATLAB es el encargado de manejar directamente el puerto de comunicaciones `COM` para recibir los datos con estructura `voltaje1,voltaje2`, convertirlos a su formato numérico, graficarlos y realizar la estimación de la resistencia.

** *NOTA: Es importante verificar que la velocidad de transmisión (115200) sea la misma tanto en Arduino como en MATLAB**

Ejecutamos el programa, y después de algunos segundos aparecerá una ventana con la gráfica de los voltajes _V1_ y _V2_, tal y como se muestra a continuación

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/v1v2.png)

Lo anterior, hace referencia a que MATLAB ha capaz de capturar 500 lecturas de los dos voltajes, y almacenarlas en dos vectores. Con ello, es posible ahora, hacer un sin fin de operaciones. 

Particularmente, nuestro interés está en obtener el valor del resistor _R_, por lo que, en el código implementamos dos variantes.

El primero de ellos `R_hat_1`, realiza la estimación tomando el promedio del cociente entre _V1_ y _V2_
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/r_hat_1.png)

Mientras que, el segundo `R_hat_2`, realiza la estimación dividiendo el promedio de _V1_ entre el promedio de _V2_
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/r_hat_2.png)

Como resultado, al implementar ambos estimadores, obtendremos una gráfica como la siguiente
![](https://github.com/rgunam/MeI_UNAM/blob/master/img/rhat.png)

En donde, claramente, podemos apreciar que existe una discrepancia entre ambos estimadores, siendo ésta debida a un error de sesgo. 

**Reflexión**
Aunque ambos estimadores parecen tener un comportamiento similar en sus expresiones, su comportamiento experimental no es igual debido a la presencia de errores aleatorios o ruido, lo cual, tiene implica que el tratamiento estadístico de los datos no es indistinto al realizar el cociente de promedios y el promedio de cocientes.


***
## Actividad
Elabora un documento .pdf en donde expliques breve y concisamente los códigos de Arduino y MATLAB, usados en esta práctica. Además, mide con un multímetro el valor de la resistencia _R_ y compáralo con los estimadores obtenidos. Elabora una conclusión sobre cual de los dos métodos es el que más aproxima el valor de la resistencia, y justifica tu respuesta.