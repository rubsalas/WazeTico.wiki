Listas de listas:
- grafomixto

Se implementó un grafo mixto (compuesto por enlaces dirigidos y mutuamente dirigidos -también conocidos como "no dirigidos") a base de listas de listas para simular la siguiente estructura:

![grafoMixto](https://github.com/rubsalas/WazeTico/blob/master/GrafoMixto.png)

De manera que el un nodo tiene un identificador, así como un conjunto de nodos vecinos hacia los que puede o no avanzar. La estructura tiene la siguiente composición:

`( ( #Ciudad1 (#Ciudad2 vecina #Distancia) )`  
`  ( #Ciudad2 (#Ciudad1 vecina #Distancia) )  
`  .  
`  .  
`  .  
`  ( #Ciudad1 (#Ciudad3 vecina #Distancia) ))  

- lista de rutas con peso
- lista de rutas sin peso
- rutas

Prototipos de las estructuras.
