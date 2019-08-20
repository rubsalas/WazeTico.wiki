## Listas de listas:

###  Grafo Mixto (Versión final)

Se implementó un grafo mixto (compuesto por enlaces dirigidos y mutuamente dirigidos -también conocidos como "no dirigidos") a base de listas de listas para simular la siguiente estructura:

![grafoMixto](https://github.com/rubsalas/WazeTico/blob/master/GrafoMixto.png)

De manera que el un nodo tiene un identificador, así como un conjunto de nodos vecinos hacia los que puede o no avanzar. La estructura tiene la siguiente composición:

---
( ( #Ciudad1 (#Ciudad2 vecina #Distancia) )<br/>
( #Ciudad2 (#Ciudad1 vecina #Distancia) (Ciudad3 vecina #Distancia) )<br/>
.<br/>
.<br/>
.<br/>
( #Ciudad3 (#Ciudad1 vecina #Distancia) ) )<br/>  

---

Esta es la estructura utilizada tanto para el manejo lógico como la interfaz gráfica. Para la dirección de un camino se toma al primer elemento del nodo, como la ciudad de partida y las ciudades en su lista de ciudades conexas como las ciudades de partida. De manera que otra manera de interpretar el grafo descrito previamente sería:

---
( (Ciudad1 -> Ciudad2 (#peso) )<br/>
(Ciudad2 -> Ciudad1 (#peso) y Ciudad3 (#peso)<br/>
.<br/>
.<br/>
.<br/>
(Ciudad3 -> Ciudad1 (#peso) ) )<br/>

---

Al ser un grafo mixto, se muestran relaciones dirigidas (de la ciudad3 a ciudad1 por ejemplo) y las relaciones bidireccionales o no dirigidas se representan con dos ciudades con relaciones dirigidas entre ellos (como entre ciudad1 y ciudad2).

### Lista de rutas 

Para gestionar las rutas se utilizaron dos versiones de listas de listas, ambas resultaron útiles para distintos propósitos de la tarea programada, por lo que se muestran las ventajas de cada una y los propósitos dentro del proyecto.

> Con peso:

La ruta con peso tiene como unidad básica una sublista compuesta por un ID de una ciudad y el peso desde un nodo padre (el nodo anterior) o 0 en caso de ser el punto de inicio.

---
( ((#IDCiudad #0) (#IDCiudad #peso) (#IDCiudad #peso)) ;ruta1<br/>
  ((#IDCiudad #0) (#IDCiudad #peso)) ;ruta2<br/>
  ((#IDCiudad #0) (#IDCiudad #peso))) ;ruta3<br/>

---

Esta presenta las siguientes ventajas:
- Provee información del desplazamiento en una ruta. Su dirección y el peso.
- Permite almacenar n cantidad de rutas, al ser una estructura dinamica.

Debido a esto, esta función se utilizó para algoritmos/funciones como las de distanciaTotalRuta, distanciasTotalesRutas, caminoMasCorto, y otras funciones que aprovechan la facilidad que esta estructura da para determinar distancias de las rutas.

> Sin peso:

Esta estructura es visual y lógicamente más simple, similar a la estructura anterior, con la diferencia que no tiene los pesos. Por lo que presenta la ventaja que permite recorrer las rutas con menos operaciones fundamentales.

---
( (#IDCiudad #IDCiudad #IDCiudad) ;ruta1<br/>
  (#IDCiudad #IDCiudad)  ;ruta2<br/>
  (#IDCiudad #IDCiudad) ) ;ruta3<br/>

---

Esta estructura, es la que optamos por utilizar en funciones de la interfaz gráfica para el despliegue o gestión de las rutas.

## Prototipos:

### Grafo mixto

Para modelar el escenario de las ciudades conexas entre sí, inicialmente se pensó en representarlo mediante una lista de listas, que almacenara las diferentes relaciones entre todos los grafos.

De manera que el pseudocódigo sería:

---
( ( #CiudadOrigen1 #CiudadDestino2 #Peso)<br/> 
 ( #CiudadOrigen2 #CiudadDestino1 #Peso)<br/>
.<br/>
.<br/>
.<br/>
 ( #CiudadOrigen3 #CiudadDestino1 #Peso) )<br/>

---

Así, se podrían indicar relaciones direccionales y bidireccionales de manera similar que en la versión final del grafo. Sin embargo, en términos de eficiencia, para buscar un nodo en específico, necesito ir recorriendo la lista elemento por elemento para obtener el valor deseado, lo cual genera algunas desventajas:
- Debe recorrer toda la lista siempre para saber los vecinos de un nodo.
- Búsqueda más 'lenta' pues no almacena elementos en un orden en específico.

Es por esto, que se desistió de esta versión de grafo.

---