## _Descripción de las funciones implementadas_

A continuación se procede a dar una explicación detallada de las funciones implementadas en el programa WazeTico. Para cada función se detallará:
* Propósito: Nombre y funcionalidad principal
* Parámetros de entrada: lo que se le ingresa a la función (input)
* Valor de retorno (salida): lo que retorna la función (output)
* Restricciones: Los casos que la función no debe analizar para evitar errores.
* Lógica de ejecución: Paso a paso de cómo logra la función su cometido.

## 1) buscaCaminos
* Propósito: Calcula todas las posibles rutas entre dos puntos del grafo mixto.
* Parámetros de entrada: 
    * ini: identificador de ciudad de origen
    * fin: identificador de ciudad de destino
    * grafo: grafo mixto que contiene a ambos puntos seleccionados.
* Salida: lista de rutas acompañados de su peso total por ruta. Ej: 

`> (buscaCaminos 31 32 grafo)`

`'(((31 32) 2) ((31 13 14 72 32) 14) ((31 11 41 71 32) 17))`

Donde: Dicha lista se compone de nodos de la forma: ((ruta) #peso total)