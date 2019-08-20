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

## Funciones auxiliares

1) **agregarCiudad**
* **Propósito**: Agrega una ciudad (ID) al grafo mixto.
* **Parámetros de entrada**: 
    * id: identificador de ciudad 
    * grafo: grafo mixto al que agregar ciudad
* **Salida**: grafo mixto con ciudad agregada.

Ej: 

`> (agregarCiudad 31 grafo)`<br/>
`'((31 ())`

* **Restricciones**:
    * El ID de la ciudad no repetirse con alguno de los presentes en el grafo mixto.
    * Deben siempre indicarse un valor numérico para el id de la ciudad.
    * Siempre debe proveerse a la función todos los parámetros de entrada.
    * El grafo debe ser compuesto por listas de listas.

---

2) **agregarCamino**
* **Propósito**: Agrega una conexión de un nodo existente en el grafo mixto a otro.
* **Parámetros de entrada**: 
    * ini: identificador de ciudad de origen existente en grafo.
    * fin: identificador de ciudad de destino existente en grafo.
    * peso: distancia entre ciudad de inicio a ciudad final.
    * grafo: grafo mixto que contiene a ambos puntos seleccionados.
* **Salida**: grafo mixto con camino agregado. 

Ej: 

`> (agregarCamino 31 32 8 grafo)`<br/>
`'((31 (32 8)))`

* **Restricciones**:
    * Los elementos ini y fin deben ser elementos del grafo mixto.
    * Deben siempre indicarse un valor numérico para los elementos ini, fin y peso.
    * Siempre debe proveerse a la función todos los parámetros de entrada.
    * El grafo debe ser compuesto por listas de listas.

---

3) **modificarConexionesCiudad**
* **Propósito**: Agrega un nodo a la lista de conexiones de una ciudad.
* **Parámetros de entrada**: 
    * id: nodo compuesto por #IDciudad y peso.
    * lista: lista de vecinos.
* **Salida**: lista de rutas acompañados de su peso total por ruta. Ej: 

`> (modiciarConexionesCiudad (32 10) Vecinos31)`<br/>
`'(((31 (32 10)))`

Donde: Dicha lista de vecinos se compone de nodos de la forma: ((ruta) #peso total).

* **Restricciones**:
    * id debe ser consecuente con el tipo de nodos id que componen la lista.
    * Deben siempre indicarse un valor numérico para los elementos del id, no deben ingresarse nodos vacíos.
    * Siempre debe proveerse a la función todos los parámetros de entrada.

---

4) **solucion?**
* **Propósito**: Indica si una ruta sin peso ha llegado al fin deseado.
* **Parámetros de entrada**: 
    * fin: id de la ciudad de destino.
    * ruta: ruta - lista de IDs de ciudades.
* **Salida**: boolean, donde true (#t) comprueba que la ruta finaliza con el elemento fin, y (#f) que la ruta termina con cualquier otro elemento.

Ej: 

`> (solucion 32 '(32 23 12 31))`<br/>
`#t`

* **Restricciones**:
    * Deben siempre indicarse un valor numérico para los elementos del id, no deben ingresarse rutas vacías.
    * Siempre debe proveerse a la función todos los parámetros de entrada.

---

5) **solucion2?**
* **Propósito**: Indica si una ruta sin peso ha llegado al fin deseado.
* **Parámetros de entrada**: 
    * fin: id de la ciudad de destino.
    * ruta: ruta - lista de IDs de ciudades.
* **Salida**: boolean, donde true (#t) comprueba que la ruta finaliza con el elemento fin, y (#f) que la ruta termina con cualquier otro elemento.

Ej: 

`> (solucion 32 '((32 8) (23 2) (12 10) (31 2)))`<br/>
`#t`

* **Restricciones**:
    * Deben siempre indicarse un valor numérico para los elementos del id, no deben ingresarse rutas vacías.
    * Siempre debe proveerse a la función todos los parámetros de entrada.

---

6) **vecinos**
* **Propósito**: Indica los vecinos de un nodo.
* **Parámetros de entrada**:
    * ele: id de la ciudad de destino.
    * grafo: ruta - lista de IDs de ciudades.
* **Salida**: boolean, donde true (#t) comprueba que la ruta finaliza con el elemento fin, y (#f) que la ruta termina con cualquier otro elemento.

Ej: 

`> (vecinos 32 '((32 ((23 12) (31 19))))`<br/>
`((23 12) (31 19))`

* **Restricciones**:
    * El grafo no puede ser nulo.
    * Deben siempre indicarse un valor numérico para los elementos del id, no deben ingresarse rutas vacías.
    * Siempre debe proveerse a la función todos los parámetros de entrada.

---

7) **miembro?**
* **Propósito**: Indica si un nodo es parte de una ruta.
* **Parámetros de entrada**:
    * ele: id de la ciudad de destino.
    * lista: lista con ids de las ciudades que componen la ruta.
* **Salida**: boolean, donde true (#t) comprueba que el elemento es parte de la lista.

Ej:

`> (miembro? '(23 12) '((23 12) (31 19)))`<br/>
`#t`

* **Restricciones**:
    * La lista no debe ser nulo.
    * El elemento a verificar debe ser del mismo tipo que los elementos que componen la lista.
    * Siempre debe proveerse a la función todos los parámetros de entrada.

---

8) **miembro2?**
* **Propósito**: Me indica si un nodo es parte de una ruta con peso, SIN considerar el peso.
* **Parámetros de entrada**:
    * ele: id de la ciudad de destino.
    * lista: lista con ids de las ciudades que componen la ruta.
* **Salida**: boolean, donde true (#t) comprueba que el elemento es parte de la lista.

Ej:

`> (miembro2? '(23 10) '((23 12) (31 19)))`<br/>
`#t`

* **Restricciones**:
    * La lista no debe ser nulo.
    * El elemento a verificar debe ser del mismo tipo que los elementos que componen la lista.
    * Siempre debe proveerse a la función todos los parámetros de entrada.

---

9) **extender2**
* **Propósito**: extiende una ruta hacia los nodos vecinos del grafo de prueba sin mostrar el peso de cada movimiento desde el inicio.
* **Parámetros de entrada**:
    * ruta: ruta de ids de ciudades.
    * grafo: grafo mixto compuesto por las ciudades y sus conexiones.
* **Salida**: ruta(s) extendida hacia los nodos vecinos o bien una lista vacia en caso que la ruta no se pueda extender.

Ej:

`> (extender2 '(i) gg)`<br/>
`'((b i) (a i))`

* **Restricciones**:
    * La ruta no debe ser nula.
    * Siempre debe proveerse a la función todos los parámetros de entrada.

---

10) **extender3**
* **Propósito**: Extiende una ruta hacia los nodos vecinos sin mostrar el peso de cada movimiento desde el inicio.
* **Parámetros de entrada**:
    * ruta: ruta de ids de ciudades.
    * grafo: grafo mixto compuesto por las ciudades y sus conexiones.
* **Salida**: ruta(s) extendida hacia los nodos vecinos o bien una lista vacia en caso que la ruta no se pueda extender.

Ej:

`> (extender3 '(51) grafo)`<br/>
`'((52 51))`

* **Restricciones**:
    * La ruta no debe ser nula.
    * Siempre debe proveerse a la función todos los parámetros de entrada.

---

11) **extender4**
* **Propósito**: Extiende una ruta hacia los nodos vecinos mostrando el peso de cada movimiento desde el inicio.
* **Parámetros de entrada**:
    * ruta: ruta de ids de ciudades.
    * grafo: grafo mixto compuesto por las ciudades y sus conexiones.
* **Salida**: ruta(s) extendida hacia los nodos vecinos o bien una lista vacia en caso que la ruta no se pueda extender.

Ej:

`> (extender4 '((51 0)) grafo)`<br/>
`'(((52 9) (51 0)))`

* **Restricciones**:
    * La ruta no debe ser nula.
    * Siempre debe proveerse a la función todos los parámetros de entrada.

---

12) **reverseTotal**
* **Propósito**: Revierte los elementos de un conjunto de rutas.
* **Parámetros de entrada**:
    * rutaAux: lista en el que se guardara las rutas invertidas.
    * ruta: rutas a invertir.
* **Salida**: rutas invertidas.

Ej:

`> (reverseTotal '() '((51 12 21) (32 34 23)))`<br/>
`'((23 34 32) (21 12 51))`

* **Restricciones**:
    * La rutaAux debe ser nula como parámetro de entrada.
    * Siempre debe proveerse a la función todos los parámetros de entrada.

---

13) **buscaCaminosP**
* **Propósito**: busca todas las rutas de un punto a otro para el grafo de prueba gg.
* **Parámetros de entrada**:
    * ini: ID de ciudad de origen.
    * fin: ID de ciudad de destino.
    * grafo: grafo mixto con ciudades y conexiones.
* **Salida**: lista de listas con rutas de un punto a otro.

Ej:

`> (buscaCaminosP 'i 'a gg)`<br/>
`'((i b d a) (i b c a) (i a))`

* **Restricciones**:
    * ini y fin deben ser los identificadores de las ciudades de origen y destino deseados respectivamente.
    * Siempre debe proveerse a la función todos los parámetros de entrada.

---

14) **buscaCaminos2**
* **Propósito**: Busca las rutas de un punto a otro sin peso.
* **Parámetros de entrada**:
    * ini: ID de ciudad de origen.
    * fin: ID de ciudad de destino.
    * grafo: grafo mixto con ciudades y conexiones.
* **Salida**: lista de listas con rutas de un punto a otro.

Ej:

`> (buscaCaminos2 51 72 grafo)`<br/>
`'((51 52 23 22 21 12 11 31 13 14 72)`<br/>
`  (51 52 23 22 21 12 11 31 32 72)`<br/>
`  (51 52 23 22 21 12 11 41 71 32 72)`<br/>
`  (51 52 23 22 21 12 11 41 71 32 31 13 14 72)`<br/>
`  (51 52 23 61 21 12 11 31 13 14 72)`<br/>
`  (51 52 23 61 21 12 11 31 32 72)`<br/>
`  (51 52 23 61 21 12 11 41 71 32 72)`<br/>
`  (51 52 23 61 21 12 11 41 71 32 31 13 14 72))`<br/>

* **Restricciones**:
    * ini y fin deben ser los identificadores de las ciudades de origen y destino deseados respectivamente.
    * Siempre debe proveerse a la función todos los parámetros de entrada.

---

15) **buscaCaminos3**
* **Propósito**: Busca las rutas de un punto a otro con su peso de traslado.
* **Parámetros de entrada**:
    * ini: ID de ciudad de origen.
    * fin: ID de ciudad de destino.
    * grafo: grafo mixto con ciudades y conexiones.
* **Salida**: lista de listas con rutas de un punto a otro con su peso de traslado.

Ej:

`> (buscaCaminos3 51 11 grafo)`<br/>
`'(((51 0) (52 9) (23 8) (22 8) (21 5) (12 3) (11 2))`<br/>
`((51 0) (52 9) (23 8) (61 9) (21 4) (12 3) (11 2)))`<br/>

* **Restricciones**:
    * ini y fin deben ser los identificadores de las ciudades de origen y destino deseados respectivamente.
    * Siempre debe proveerse a la función todos los parámetros de entrada.

---

16) **distanciaTotalRuta**
* **Propósito**: Retorna peso/distancia total de una ruta.
* **Parámetros de entrada**:
    * num: variable que suma el total de las distancias individuales.
    * ruta: lista con ids de conexiones y sus respectivos pesos.
* **Salida**: numero - distancia total de una ruta.

Ej:

`> (distanciaTotalRuta 0 '((72 0) (32 4) (31 2) (13 1) (14 3)))`<br/>
`10`<br/>

* **Restricciones**:
    * num siempre debe ser cero, pues es el valor a partir del cual suma los pesos individuales de las conexiones.
    * ruta DEBE incluir pesos individuales por nodo.

---

17) **distanciasTotalesRutas**
* **Propósito**: Retorna peso/distancia total de un conjunto de rutas.
* **Parámetros de entrada**:
    * ruta: lista con ids de conexiones de cada ruta y sus respectivos pesos.
* **Salida**: lista con distancia total por ruta.

Ej:

`> (distanciasTotalesRutas '(((72 0) (32 4) (31 2) (13 1) (14 3)) ((72 0) (14 6)) ((72 0) (62 10) (14 7))))`<br/>
`'(10 6 17)`<br/>

* **Restricciones**:
    * rutas DEBE incluir pesos individuales por nodo.
    * rutas no puede ser un elemento vacío.

---

18) **menorLista**
* **Propósito**: determina la posicion en una lista de rutas, donde se encuentra el elemento que representa (la ruta) con distancia más corta.
* **Parámetros de entrada**:
    * lista: lista con distancias totales de rutas.
* **Salida**: posicion (numero, de 0 indicando posición inicial, hasta n-1, con 'n' como el numero de elementos en la lista).

Ej:

`> (menorLista '(10 6 17))`<br/>
`1`<br/>

* **Restricciones**:
    * lista debe incluir pesos totales por ruta.
    * lista no puede ser un elemento vacío.

---

19) **buscaCaminoCorto**
* **Propósito**: retorna la ruta (lista con ids de ciudades) más corta entre dos puntos seleccionados en un grafo mixto, junto con el peso total de dicha ruta.
* **Parámetros de entrada**:
    * ini: id de ciudad que representa el origen de la ruta.
    * fin: id de ciudad de destino.
    * grafo: grafo mixto que contiene id ciudadesy sus conexiones entre sí.
* **Salida**: lista con ids de ciudades indicando la ruta más corta por la que puede pasar, junto con el peso total de la ruta.

Ej:

`> (buscaCaminoCorto 51 72 grafo)`<br/>
`'((51 52 23 22 21 12 11 31 32 72) 43)`<br/>

* **Restricciones**:
    * ini y fin deben ser del tipo de indicador presente también en el grafo para las ciudades.
    * grafo no puede ser un elemento vacío.
    * todos los parámetros deben ser ingresados.

---

20) **buscaCaminos**
* **Propósito**: retorna las rutas entre dos puntos seleccionados en un grafo mixto, junto con el peso total de cada ruta contiguo a esta.
* **Parámetros de entrada**:
    * ini: id de ciudad que representa el origen de la ruta.
    * fin: id de ciudad de destino.
    * grafo: grafo mixto que contiene id ciudadesy sus conexiones entre sí.
* **Salida**: lista rutas por las que se puede llegar desde ini a fin, junto con el peso total de cada ruta.

Ej:

`> (buscaCaminoCorto 51 72 grafo)`<br/>
`'(((51 52 23 61 21 12 11 31 32 72) 43)`<br/>
`  ((51 52 23 22 21 12 11 31 32 72) 43)`<br/>
`  ((51 52 23 61 21 12 11 31 13 14 72) 47)`<br/>
`  ((51 52 23 22 21 12 11 31 13 14 72) 47)`<br/>
`  ((51 52 23 61 21 12 11 41 71 32 72) 54)`<br/>
`  ((51 52 23 22 21 12 11 41 71 32 72) 54)`<br/>
`  ((51 52 23 61 21 12 11 41 71 32 31 13 14 72) 62)`<br/>
`  ((51 52 23 22 21 12 11 41 71 32 31 13 14 72) 62))`<br/>

* **Restricciones**:
    * ini y fin deben ser del tipo de indicador presente también en el grafo para las ciudades.
    * grafo no puede ser un elemento vacío.
    * todos los parámetros deben ser ingresados.

---

21) **insertarElementoOrdenado**
* **Propósito**: insertar de manera creciente ids de rutas (con peso) en una lista, de acuerdo al id de la ciudad y no el peso.
* **Parámetros de entrada**:
    * ele: elemento a ingresar.
    * lista: lista de elementos (generalmente rutas).
* **Salida**: lista con elementos ordenados.

Ej:

`>(insertarElementoOrdenado '(41 10) (cadar grafo))`<br/>
`'((52 9) (41 10))`<br/>

* **Restricciones**:
    * ele debe ser una sublista compuesta por el id de una ciudad y el peso respectivo desde su nodo padre.
    * lista debe estar compuesta por dichas sublistas.
    * todos los parámetros deben ser ingresados.

---

22)  **ordenarRutas**
* **Propósito**: tomar un conjunto de rutas acompañadas por sus pesos (generadas por buscaCaminos) y ordenarlas de manera creciente, según el peso total.
* **Parámetros de entrada**:
    * rutas: rutas sin peso acompañadas del peso total por ruta.
    * rutasOrdenadas: lista en la que se van a ir insertando rutas ordenadas por peso.
* **Salida**: lista con rutas ordenadas por peso de ruta.

Ej:

`>(ordenarRutas '(((51 52 23 22 21 12 11 31 13 14 72) 47)((51 52 23 61 21 12 11 41 71 32 72) 54)((51 52 23 22 21 12 11 41 71 32 72) 10)((51 52 23 61 21 12 11 41 71 32 31 13 14 72) 12)((51 52 23 22 21 12 11 41 71 32 31 13 14 72) 62)) '())`<br/>
`'(((51 52 23 22 21 12 11 41 71 32 72) 10)`<br/>
`  ((51 52 23 61 21 12 11 41 71 32 31 13 14 72) 12)`<br/>
`  ((51 52 23 22 21 12 11 31 13 14 72) 47)`<br/>
`  ((51 52 23 61 21 12 11 41 71 32 72) 54)`<br/>
`  ((51 52 23 22 21 12 11 41 71 32 31 13 14 72) 62))`<br/>

* **Restricciones**:
    * rutasOrdenadas debe ser una lista vacía, pues es la variable en la que se insertaran los elementos de parámetro rutas de manera ordenada por pesos de ruta.
    * todos los parámetros deben ser ingresados.

---