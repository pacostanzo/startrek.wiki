# Startrek

## Introducción

En una galaxia lejana, existen tres civilizaciones. Vulcanos, Ferengis y Betasoide. Dominan la predicción del clima mediante un complejo sistema informático que se basa en la posición de dichos cuerpos celestes entre si y  con el sol. 


| Posición | Clima|
| ------------- | ------------- |
| Planetas alineados entre si y con el sol (Coliniales con el sol). | Sequía |
| Si el sol esta dentro del triangulo que conforman los planetas.  | Lluvia  |
| Perímetro del triangulo precipitaciones en mm. | Intensidad de Lluvia |
| Planetas alineados entre si pero no con el sol.  | Condiciones optimas de presión y temperatura.  |
| Palnetas no alineados entre si y sol no dentro del triangulo que conforman esto.  | Clima Normal  |

Se solicita realizar un programa informático que nos permita predecir el clima de los próximos 10 años:
* Saber la cantidad de periodos de sequía en dicho intervalo.
* Saber la cantidad de periodos de lluvia y pico máximo de intensidad.
* Saber la cantidad de periodos de condiciones optimas de presión y temperatura.

## Supuestos

* Se utilizan coordenadas cartesianas derivadas de las coordenadas polares con dos decimales significativos:
    1. x = x0 + r.cos(wt)  
    2. y = y0 + r.sen(wt)
    3. w velociada angular
    4. x0 e y0 posicion del sol (0,0)
    5. R es el radio en km y t tiempo en días.
* El sistema se inicia en el día 1 y se considera que cada año tiene 365 días.

