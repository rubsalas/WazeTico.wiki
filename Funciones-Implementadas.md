## _Descripción de las funciones implementadas_

A continuación se procede a dar una explicación detallada de las funciones implementadas en el programa WazeTico. Para cada función se detallará:
* **Propósito**: Nombre y funcionalidad principal
* **Parámetros de entrada**: lo que se le ingresa a la función (input)
* **Valor de retorno (salida)**: lo que retorna la función (output)
* **Restricciones**: Los casos que la función no debe analizar para evitar errores.
* **Lógica de ejecución**: Descripción de algoritmos desarrollados. Paso a paso de cómo logra la función su cometido.

## 1) **buscaCaminos**
* **Propósito**: Calcula todas las posibles rutas entre dos puntos del grafo mixto.
* **Parámetros de entrada**: 
    * ini: identificador de ciudad de origen
    * fin: identificador de ciudad de destino
    * grafo: grafo mixto que contiene a ambos puntos seleccionados.
* **Salida**: lista de rutas acompañados de su peso total por ruta. Ej: 

`> (buscaCaminos 31 32 grafo)`

`'(((31 32) 2) ((31 13 14 72 32) 14) ((31 11 41 71 32) 17))`

Donde: Dicha lista se compone de nodos de la forma: ((ruta) #peso total)

* **Restricciones**:
    * Los elementos ini y fin deben ser elementos del grafo mixto.
    * Deben siempre indicarse un valor numérico para los elementos ini y fin.
    * Siempre debe proveerse a la función todos los parámetros de entrada.
    * El grafo debe ser compuesto por listas de listas.

* **Lógica de ejecución**:

1. El algoritmo utiliza una función recursiva llamada _**buscaCaminosAux2**_, esta se encarga de analizar un conjunto de rutas provisionales con los siguientes pasos:

   1.1. Genera un conjunto de caminos provisionales, cuyo primer elemento es una lista que contiene a ini.

   1.2. Condición base: Ya no hay más rutas provisionales?

   1.3. Es el ultimo elemento de esta primer ruta del conjunto de rutas provisionales igual a 'fin'?
 
       1.3.1. Si es así -> recorra la función elimiando esta ruta provisional y agréguela a la lista definitiva de rutas que llegan al final (total).
 
       1.3.2. Tome la última ruta de las rutas provisionales y extiéndala (si ya los nodos no tienen nodos adyacentes, entonces la función _**extender3**_ retorna una lista vacía).

2. Una vez obtenidas todas las rutas que llegan desde el nodo inicial al nodo final en el grafo mixto, ejecuto la función _**distanciasTotalesRutas**_ y recursivamente voy sumando las distancias de nodo padre a nodo hijo hasta que llego al nodo final, para tener el total de distancia de la ruta, y de esta manera para cada ruta.

3. Por medio de la función _**buscaCaminosAux**_ utilizo las salidas de ambas funciones descritas previamente para generar una lista definitiva compuesta nodos de la forma ((ruta) #peso total de ruta).

4. Una vez que genero la lista definitiva, utilizo la función _**ordenarRutas**_ para generar una nueva lista, creada a partir de la lista definitiva pero cuyas rutas se van agregando de manera creciente según el peso total de la ruta, así el primer elemento de la lista es la ruta con más corta y el último la ruta más larga.

## 2) **buscaCaminoCorto**
* **Propósito**: Calcula la ruta más corta entre dos puntos del grafo mixto.
* **Parámetros de entrada**: 
    * ini: identificador de ciudad de origen
    * fin: identificador de ciudad de destino
    * grafo: grafo mixto que contiene a ambos puntos seleccionados.
* **Salida**: ruta acompañada de su peso total. Ej: 

`> (buscaCaminos 31 32 grafo)`

`'(((31 32) 2)`

Donde: Dicha lista se compone de nodos de la forma: ((ruta) #peso total)

* **Restricciones**:
    * Los elementos ini y fin deben ser elementos del grafo mixto.
    * Deben siempre indicarse un valor numérico para los elementos ini y fin.
    * Siempre debe proveerse a la función todos los parámetros de entrada.
    * El grafo debe ser compuesto por listas de listas.

* **Lógica de ejecución**:

1. El algoritmo utiliza una función recursiva llamada _**buscaCaminos3**_, esta se encarga de analizar un conjunto de rutas provisionales con los siguientes pasos:

   1.1. Genera un conjunto de caminos provisionales, cuyo primer elemento es una lista que contiene a ini.

   1.2. Condición base: Ya no hay más rutas provisionales?

   1.3. Es el ultimo elemento de esta primer ruta del conjunto de rutas provisionales igual a 'fin'?
 
       1.3.1. Si es así -> recorra la función elimiando esta ruta provisional y agréguela a la lista definitiva de rutas que llegan al final (total).
 
       1.3.2. Tome la última ruta de las rutas provisionales y extiéndala (si ya los nodos no tienen nodos adyacentes, entonces la función _**extender3**_ retorna una lista vacía).

2. Una vez obtenidas todas las rutas que llegan desde el nodo inicial al nodo final en el grafo mixto, ejecuto la función _**distanciasTotalesRutas**_ y recursivamente voy sumando las distancias de nodo padre a nodo hijo hasta que llego al nodo final, para tener el total de distancia de la ruta, y de esta manera para cada ruta.

3. Utilizo la funcion _**menorLista**_ para determinar la posición de la ruta con el menor peso (comparando los pesos totales de las rutas de manera recursiva).

3. Por medio de la función _**buscaCaminoCortoAux2**_ utilizo las salidas de _**menorLista**_ y _**buscaCaminos3**_ previamente discutidas para generar una lista definitiva compuesta la ruta más corta y su peso total respectivo: ((ruta) #peso total de ruta).



Descripción para las demás funciones (Propósito, entradas/salidas, restricciones).