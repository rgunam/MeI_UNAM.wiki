# Termómetro Digital

## Objetivo: 
Diseñar y poner en funcionamiento un termómetro digital con base en un termistor. Desarrollar una interfaz en MATLAB para graficar de forma continua la temperatura sensada por el instrumento.

***
## Actividad Previa: Investigar:

* ¿Qué es un termistor?
* ¿Cuales son los tipos de termistores que existen?
* Ecuación de Steinhart-Hart
* Rangos de operación y aplicaciones de los termistores.

### Paso 1: Diseño conceptual
Dado que un termistor es un sensor de tipo resistivo, es necesario medir el valor de la resistencia eléctrica asociada a la variación de temperatura. Para ello, implementaremos el esquema de medición a través de un divisor de voltaje de la forma:

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/divisor2.png)

En donde _V1_ será el voltaje proporcionado por la tarjeta Arduino, NTC es el sensor y _Rs_ una resistencia de valor conocido. Así, el voltaje en la salida del divisor _V2_ está dado por

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/div_anal.PNG)

Sin embargo, nos interesa conocer el valor de la resistencia _R_ asociada al NTC, por lo que despejando a R obtenemos que

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/r_divisor.PNG).

Una vez calculado el valor de _R_, entonces podemos sustituirla en la ecuación de Steinhart-Hart para obtener el valor de temperatura _T_.

### Paso 2: Arma el siguiente circuito
Una vez realizado el análisis del termómetro, es necesario armar el divisor de voltaje y conectarlo con la tarjeta Arduino como se muestra a continuación:

![](https://github.com/rgunam/MeI_UNAM/blob/master/img/NTC_arduino.png)

### Paso 3: Código de Arduino

```C

int NTCPin = 1;
int valor;
float V2;
float V1= 5.0;
int Rs = 10000;
float logR, R, T, Tc;


void setup() {
Serial.begin(115200);
}

void loop() {

  valor = analogRead(NTCPin);
  V2 = valor *V1 /1023.0;
  R = Rs* ((V1/V2) -1);
  
  // T = ECUCACIÓN DE STEINHART-HART


  Tc = T - 273.15; // Conversión a °C


  Serial.println(T);
  delay(500);
}

```

### Paso 4: Lectura de datos con MATLAB