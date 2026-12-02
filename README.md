# Segregacion-Social
Politicas del modelo de Segregacion social

Abrir el modelo original Segregation (File > Models Library > Sample Models > Social Science > Segregation) sin modificar su código ni su interfaz. Evalúe mediante simulación cómo la oferta de vivienda (density) y las campañas de integración cultural (%-similar-wanted) 
afectan la segregación espacial (percent-similar) y el malestar social (percent-unhappy). 

Generación de Datos (BehaviorSpace) 

En Tools > BehaviorSpace, cree un experimento llamado politicas_segregacion con los siguientes parámetros y exportarlo en formato Table como segregation_politicas.csv: 

-Variables: ["density" [70 85 95]] y ["%-similar-wanted" [30 50 70]] 

-Repeticiones: 5 corridas por combinación (45 en total). 

-Reporteros: percent-similar, percent-unhappy, ticks (marcando Measure runs at every step). 

-Condición de parada: percent-unhappy = 0 | Límite de tiempo: 200 ticks. 

Análisis y Filtrado en Python (pandas) 
Cargue segregation_politicas.csv (skiprows=6) y responda mediante código: 

-Estado final: Filtre el DataFrame para quedarse únicamente con el último tick registrado de cada corrida ([run number]). 

-Bloqueo urbano: Filtre las corridas donde percent-unhappy > 0 al llegar al tick 200 e identifique qué combinación de variables impide el equilibrio. 

-Comparativa: Agrupe los estados finales por density y %-similar-wanted, calculando el promedio de percent-similar y de ticks. 

-Política óptima: Filtre las combinaciones que logran estabilidad total (percent-unhappy == 0) y segregación moderada (percent-similar < 75), ordenándolas de menor a mayor según el tiempo de estabilización (ticks).

# Analisis del modelo

Las variables density y %-similar-wanted son la densidad poblacional, mientras este valor sea mas alto entonces se tendra una mayor poblacion (agentes naranjas y azules), y %-similar-wanted es el porcentaje de aceptacion de cada persona (agente), mientras mas alto sea este valor mas dificil sera encontrar una apceptacion o satisfaccion de una parsona hacia otra.

A continuacion se ve un ejemplo del modelo con una densidad de 90% y %-similar-wanted a 30%, se puede observar que la simulacion tiende al equilibrio rapido ya qeu los agentes naranjas buscaran a los de su mismo color, lo mismo con los azules y la aceptacion es de solo 30% (no seran muy exigientes para buscar a sus semejantes)

![Simulación en NetLogo](animacion_ss.gif)


Cambiando la variable %-similar-wanted a 70%, la simulacion muestra que los agentes tardan mas tiempo en encontrar a sus semejantes porque son mas exigientes

![Simulación en NetLogo](animacion_ss2.gif)


Creamos el experimento para este modelo y lo guardamos como tablas en un archivo .csv

![Simulación en NetLogo](experimento1.PNG)

# Analisis de datos

A continuacion se tiene el siguiente script en python para comparar los distintos escenarios y encontrar la politica optima.

```python
import pandas as pd

# cargar datos omitiendo las 6 filas de metadatos
df = pd.read_csv("segregacion_social_table.csv", skiprows=6)

# estado final: ultimo tick registrado de cada corrida
df_final = df.groupby("[run number]", as_index=False).last()

# bloqueo urbano: corridas con personas que no estan felices o insatisfechas en el tick 200
bloqueo = df_final[(df_final["percent-unhappy"] > 0) & (df_final["ticks"] >= 200)]
print("=== BLOQUEO URBANO (SIN EQUILIBRIO EN TICK 200) ===")
print(bloqueo[["density", "%-similar-wanted"]].drop_duplicates())

# comparativa general por combinacion
comparativa = df_final.groupby(["density", "%-similar-wanted"], as_index=False)[
    ["percent-similar", "ticks", "percent-unhappy"]
].mean()
print("\n=== COMPARATIVA DE POLÍTICAS ===")
print(comparativa)

# politica optima: estabilidad total y segregacion < 75%, ordenada por rapidez
optima = comparativa[
    (comparativa["percent-unhappy"] == 0) & (comparativa["percent-similar"] < 75)
].sort_values(by="ticks")

print("\n=== POLÍTICA ÓPTIMA ===")
print(optima)
```

Como se puede observar en la salida del prorgama en BLOQUEO URBANO (SIN EQUILIBRIO EN TICK 200)la density a 95% y %-similar-wanted a 70% no se tiene un equilibrio en 200 ticks, tal cual como sucedio en las simulacion previas que se realizo, para la salida === COMPARATIVA DE POLÍTICAS ===  si compara la politicas, el 
Como se puede observar en la salida del prorgama en BLOQUEO URBANO (SIN EQUILIBRIO EN TICK 200)la density a 95% y %-similar-wanted a 70% no se tiene un equilibrio en 200 ticks, tal cual como sucedio en las simulacion previas que se realizo, para la salida === COMPARATIVA DE POLÍTICAS ===  si compara la politicas, el percent-similar (que significa que porcentaje de personas semejantes a ti tienes a tu alrededor) que esta entre los valores 70 - 99, configuramos el experimento para 200 ticks pero la simulacion termina cuando percent-unhappy es cero, es decir cuando todos estan satisfechos en sus nuevos lugares y no necesitan moverse mas. En esta parte de la salida se puede observar en la ultima fila antes de === POLÍTICA ÓPTIMA === donde se tiene density 95, %-similar-wanted 70% percent-similar 97.226892, ticks 200,  y percent-unhappy 3.650719 y es justamente lo que notamos en la primera parte de la salida, a diferencia con las filas anteriores a esta donde se ve que se llega al equilibrio (percent-unhappy = 0) con menos ticks.

Finalmente podemos ver la salida === POLÍTICA ÓPTIMA === donde se toma los resultados de escenarios, ambos tienen la misma %-similar-wanted = 30 pero con density distintas 85 y 70, sin embargo podemos notar que el percent-similar es casi el mismo 73.639744 y 71.931259, es decir que con solo %-similar-wanted = 30 las personas encuentran a sus semejantes aunque se tenga una densidad poblacional distinta.

![Simulación en NetLogo](salida_codigo.gif)