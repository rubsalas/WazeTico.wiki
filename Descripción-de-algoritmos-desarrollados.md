## Algoritmo de búsqueda de ruta más corta

A continuación un diagrama que sirve para ilustrar el funcionamiento del algoritmos para determinar la ruta más corta entre dos puntos indicados por el usuario (como punto de inicio -ini-, y el punto de destino -fin-). 

![buscaCaminoCorto](https://github.com/rubsalas/WazeTico/blob/master/BuscaCaminoCorto.png)

Tal como lo muestra dicha imagen, el algoritmo inicia su ejecución una vez que percibe un input por parte del usuario y este indica la opción "ruta más corta" en la interfaz del programa. El punto de inicio y el punto de destino se almacenan cada uno en una variable (ini y fin respectivamente) y se utiliza una variable 'global' llamada node-map (grafo). Estos se ingresan como parámetros de entrada de la función buscaCaminoCorto.

Esta última función interactúa con junto con otras funciones auxiliares (buscaCaminoCortoAux, buscaCaminoCortoAux2, buscaCamino3, buscaCamino2, entre otras) para retornar la ruta más corta. Para ver qué hace cada función por separado, sírvase revisar la sección "Descripción de las funciones implementadas". En la esquina inferior derecha puede encontrar el cuadro de simbología para comprender la representación mostrada. La imagen también puede encontrarse ampliada en el repositorio bajo el título "buscaCaminoCorto.png".

## Algoritmo de búsqueda de rutas

Se procede a mostrar un diagrama que sirve para ilustrar el funcionamiento del algoritmos para determinar las rutas entre dos puntos indicados por el usuario (como punto de inicio -ini-, y el punto de destino -fin-). 

![buscaCaminos](https://github.com/rubsalas/WazeTico/blob/master/BuscaCaminos.png)

El algoritmo inicia su ejecución una vez que percibe un input por parte del usuario y este indica la opción "todas las rutas". El punto de inicio y el punto de destino se almacenan cada uno en una variable (ini y fin respectivamente) y se utiliza una variable 'global' llamada node-map (grafo). Estos se ingresan como parámetros de entrada de la función buscaCaminoCorto.

Esta última función interactúa con junto con otras funciones auxiliares (ordenarRutas, distanciasTotalesRutas, distanciaTotalRuta, buscaCamino3, buscaCamino2, entre otras) para retornar la ruta más corta. Para ver qué hace cada función por separado, sírvase revisar la sección "Descripción de las funciones implementadas". En la esquina superior derecha puede encontrar el cuadro de simbología para comprender la representación mostrada. La imagen también puede encontrarse ampliada en el repositorio bajo el título "buscaCaminos.png".