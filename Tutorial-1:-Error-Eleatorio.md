# Análisis del error aleatorio en los sistemas de instrumentación

## Lectura previa
Es importante que antes de comenzar este tutorial hayas leído el documento sobre **Análisis del error aleatorio** la cual puedes descargar [Aquí](https://rgunam.github.io/docs_mei/Tutorial_Error_Aleatorio.pdf)

## Ejercicio
Generación de señales aleatorias en MATLAB

**Paso 1: Definición de parámetros de la señal** 

Definiremos una señal con `N` muestras y amplitud `A` de 2 volts.

```MATLAB
N=1000; %Número de muestras
A=2; %amplitud de la señal de ruido
```

**Paso 2: Generación de la señal que contiene números aleatorios** 

La señal de aleatoria se llamará `y`, la cual contendrá números aleatorios distribuidos normalmente. Para ello, usamos la función `randn(N,1)`.


```MATLAB
y=A*randn(N,1); %genera una secuencia de N números aleatorios 
                  %con distribución normal
```

**Paso 3: Graficamos la señal para observar su comportamiento** 
```MATLAB
%gráfica de la secuencia
figure
plot(y)
```

Deberá aparecer una ventana con una gráfica como la siguiente 

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/randn_signal.png)

En donde se puede apreciar que la amplitud máxima de la señal es +-6 (eje vertical) y hay 1000 muestras (eje horizontal).

**Paso 4: Análisis de la secuencia aleatoria** 

Para realizar el análisis, emplearemos la función `fitdist` de MATLAB, la cual realizará el ajuste de los datos en la señal `y` a una función de densidad de probabilidad (PDF). En este caso, la PDF será 'Normal', y el resultado será guardado en la variable `params`.

```MATLAB
%Análisis de la secuencia aleatoria con la función fitdist
%devuelve los valores de la PDF que se ajustan a la secuencia
%de datos aleatorios
params=fitdist(y,'Normal');
```

**Paso 5: Imprimimos los resultados en la consola** 

La variable `params` almacena el resultado de los parámetros al realizar el ajuste, por lo que dicha variable tiene asociados los objetos `mu` (valor medio) y `sigma` (desviación estándar), de la señal aleatoria `y`.

Para imprimir dichas variables, es necesario el siguiente fragmento de código

```MATLAB
%Imprime el valor medio
media = params.mu; %guardamos el objeto mu de params en la variable media
desv  = params.sigma; %guardamos el objeto sigma de params en la variable desv
sprintf('El valor medio es %d:',media)

%Imprime la desviación estándat
sprintf('La desviación estándar es %d:',desv)
```

**Paso 5: Histograma** 

Finalmente, y dado que es importante analizar estadísticamente al error aleatorio, graficamos el histograma asociada a la variable `y`.
A las barras de un histograma se les denomina _bins_, por lo que debemos definir cuantos _bins_ tendrá nuestro histograma.

```MATLAB
%Generación del histograma de la secuencia de números aleatorio
bins=10; %Divisiones del número total de muestras: N/bins

%gráfica del histograma y la PDF juntas
figure
pd=histfit(y,bins,'Uniform');
```

Así, obtendremos una gráfica como la siguiente 

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/hist_randn.png)

En donde podemos observar 10 barras en el histograma, y en rojo la PDF Gaussiana que mejor se ajusta.

***
# ACTIVIDAD
1. Realice un script en MATLAB que verifique los resultados obtenidos en las gráficas del tutorial.
2. Investigue la diferencia entre las funciones `rand` y `randn` de MATLAB.
3. Modifique el programa para que esté considere `N=21000` muestras y una ampltiud de 10 para dos secuencias, una con distribución normal y otra con distribución uniforme.
4. Para ambas secuencias, obtenga el cálculo de los valores $\sigma$ y $\mu$. 
   ***IMPORANTE**: La distribución uniforme no puede ajustarse a una función puesto que no tiene como variables independientes a `sigma` y `mu`. El calculo para dicha secuencia deberá hacerse con las funciones `mean` y `std` de MATLAB.
5. Obtenga el histograma de ambas secuencias, considerando 50 bins.

**Los resultados de los puntos solicitados en la actividad, así como las observaciones y conclusiones obtenidas, deberán entregarse en un documento pdf a través de la plataforma Teams.**

### Fecha de entrega: Lunes 19 de octubre de 2020.