# Análisis del error aleatorio en los sistemas de instrumentación

## Lectura previa
Es importante que antes de comenzar este tutorial hayas leído la presentación sobre **Caracterización Dinámica** la cual puedes descargar [Aquí](https://rgunam.github.io/docs_mei/Tutorial_Error_Aleatorio.pdf)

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
```MATLAB
%Análisis de la secuencia aleatoria con la función fitdist
%devuelve los valores de la PDF que se ajustan a la secuencia
%de datos aleatorios
params=fitdist(y,'Normal');
```