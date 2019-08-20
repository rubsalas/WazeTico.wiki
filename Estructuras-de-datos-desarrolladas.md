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
<p align="center">
  <b>Some Links:</b><br>
  <b>( (Ciudad1 -> Ciudad2 (#peso) )<br/>
  <b>  (Ciudad2 -> Ciudad1 (#peso) y Ciudad3 (#peso)<br/>
  <b>  .<br/>
  <b>  .<br/>
  <b>  .<br/>
  <b>  (Ciudad3 -> Ciudad1 (#peso) ) )<br/>
 
</p>
---


---

Al ser un grafo mixto, se muestran relaciones dirigidas (de la ciudad3 a ciudad1 por ejemplo) y las relaciones bidireccionales o no dirigidas se representan con dos ciudades con relaciones dirigidas entre ellos (como entre ciudad1 y ciudad2).

### Lista de rutas 

Para gestionar las rutas se utilizaron dos versiones de listas de listas, ambas resultaron útiles para distintos propósitos de la progra, por lo que se muestran las ventajas de cada una y los propósitos dentro de la progra.

>Con peso



## Prototipos:

Para modelar el escenario de las ciudades conexas entre sí, inicialmente se pensó en representarlo mediante una lista de listas, que almacenara las diferentes relaciones entre todos los grafos.

De manera que el pseudocódigo sería:

( ( #CiudadOrigen1 #CiudadDestino2 #Peso)<br/> 
 ( #CiudadOrigen2 #CiudadDestino1 #Peso)<br/>
.<br/>
.<br/>
.<br/>
 ( #CiudadOrigen3 #CiudadDestino1 #Peso) )<br/>

Así, se podrían indicar relaciones direccionales y bidireccionales de manera similar que en la versión final del grafo. Sin embargo, en términos de eficiencia, para buscar un nodo en específico, necesito ir recorriendo la lista elemento por elemento para obtener el valor deseado, lo cual genera algunas desventajas:
- Debe recorrer toda la lista siempre para saber los vecinos de un nodo.
- Búsqueda más 'lenta' pues no almacena elementos en un orden en específico.





- lista de rutas sin peso
- rutas

Prototipos de las estructuras.