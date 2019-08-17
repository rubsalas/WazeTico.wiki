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
* Salida: lista de rutas acompañados de sus pesos por ciudad desde el nodo padre y peso total por ruta. Ej: 

`> (buscaCaminos 61 62 grafo)
`'(((61 21 12 11 31 32 72 62) 27)
`  ((61 21 12 11 31 13 14 72 62) 31)
`  ((61 21 12 11 41 71 32 72 62) 38)
`  ((61 23 22 21 12 11 31 32 72 62) 45)
`  ((61 21 12 11 41 71 32 31 13 14 72 62) 46)
  ((61 23 22 21 12 11 31 13 14 72 62) 49)
  ((61 23 22 21 12 11 41 71 32 72 62) 56)
  ((61 51 52 23 22 21 12 11 31 32 72 62) 63)
  ((61 23 22 21 12 11 41 71 32 31 13 14 72 62) 64)
  ((61 51 52 23 22 21 12 11 31 13 14 72 62) 67)
  ((61 51 52 23 22 21 12 11 41 71 32 72 62) 74)
  ((61 51 52 23 22 21 12 11 41 71 32 31 13 14 72 62) 82))`
