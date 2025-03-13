# Solución al Problema de persecución: ladrón en bicicleta

## Enunciado del problema
Un ladrón roba una bicicleta y huye con ella a 20 km/h. Un ciclista que lo ve, sale detrás del ladrón tres minutos más tarde a 22 km/h. ¿Al cabo de cuánto tiempo lo alcanzará?

## Ecuaciones usadas

1. **Movimiento rectilíneo uniforme (MRU)**:
   $x = x_0 + v \cdot t$
   - Donde $x$ es posición final, $x_0$ es posición inicial, $v$ es velocidad constante y $t$ es tiempo

2. **Posición del ladrón en función del tiempo**:
   $x_L(t) = v_L \cdot t$
   - Donde $v_L$ es la velocidad del ladrón

3. **Posición del ciclista en función del tiempo**:
   $x_C(t) = v_C \cdot (t - t_0)$
   - Donde $v_C$ es la velocidad del ciclista y $t_0$ es el tiempo de retraso inicial

4. **Condición de alcance**:
   $x_L(t) = x_C(t)$

5. **Ley de conversión entre unidades de tiempo**:
   $1 \text{ hora} = 60 \text{ minutos}$


## Planteamiento
Necesitamos determinar cuándo el ciclista alcanzará al ladrón, considerando que:
- El ladrón viaja a una velocidad constante: $v_L = 20$ km/h
- El ciclista viaja a una velocidad constante: $v_C = 22$ km/h
- El ciclista comienza la persecución 3 minutos (0.05 horas) después que el ladrón

## Resolución matemática

### Paso 1: Definir variables
- $t$ = tiempo (en horas) que tarda el ciclista en alcanzar al ladrón, desde que inicia su persecución
- $d_L$ = distancia recorrida por el ladrón
- $d_C$ = distancia recorrida por el ciclista

### Paso 2: Plantear ecuaciones
Cuando el ciclista alcance al ladrón, habrán recorrido la misma distancia, considerando la ventaja inicial del ladrón:

La distancia recorrida por el **ladrón** será:

$d_L = v_L \cdot (t + 0.05)$

$d_L = 20 \cdot (t + 0.05)$

La distancia recorrida por el **ciclista** será:

$d_C = v_C \cdot t$

$d_C = 22 \cdot t$

### Paso 3: Igualar las distancias
En el momento del alcance, las distancias serán iguales:
$d_L = d_C$

Sustituyendo las ecuaciones:

$20 \cdot (t + 0.05) = 22 \cdot t$

### Paso 4: Resolver la ecuación

$20t + 20 \cdot 0.05 = 22t$

$20t + 1 = 22t$

$1 = 22t - 20t$

$1 = 2t$

$t = 0.5$ horas

### Paso 5: Convertir a minutos
$t = 0.5$ horas = $0.5 \cdot 60$ minutos = $30$ minutos

## Verificación
Comprobemos si el resultado es correcto:

- En 30 minutos (0.5 horas), el ciclista recorre: $22 \cdot 0.5 = 11$ km
- En 33 minutos (0.55 horas), el ladrón recorre: $20 \cdot 0.55 = 11$ km

Efectivamente, el ciclista alcanza al ladrón después de 30 minutos de iniciar su persecución, o 33 minutos después del robo.

## Interpretación gráfica

![image](https://github.com/user-attachments/assets/436a9695-2ea6-49ab-9dbd-d84ae3fd537c)

## Conclusión
El ciclista alcanzará al ladrón después de 30 minutos de iniciar su persecución, lo que equivale a 33 minutos después del robo de la bicicleta.

La diferencia de velocidades (22 km/h - 20 km/h = 2 km/h) permite al ciclista reducir la ventaja inicial del ladrón (1 km) en 30 minutos.