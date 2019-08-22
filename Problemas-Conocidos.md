# Lógica:


### Problema: 
- Descripción detallada.


# Interfaz


### Representación Gráfica de las Ciudades:
- El agregado de ciudades se definió en una ventana donde se debe ingresar su número y sus coordenadas en el canvas donde se dibujará. Debido a esto, si el usuario no tiene presición en su escogencia, ya cuando hayan varias ciudades en el mapa, podrían llegar a traslaparse. Las ciudades son representadas con circulos de un radio de 17 pixeles, que si se agrega uno nuevo puede llegar a ponerse encima de alguno preexistente tapando parcial o completamente el identificador de la ciudad cuando fue añadido. La coordenada que se ingresa en la ventana es del centro del circulo, haciendo que se complique un poco más el saber exactamente donde hubicarlo. Para evitar esto se debió verificar, antes del agregado de cada ciudad en el mapa, la posición de cada uno de las ciudades ya existentes y generar un algoritmo donde se modifique la posición en el mapa de los nodos ya existentes dinámicamente para que estos no se traslapen y se muestren en todo momento. Así se podría facilitar al usuario su uso en las busquedas, además generando un ambiente más amigable. 



### Representación Gráfica de los Caminos:
- El agregado de caminos fue definido, como el agregado de ciudades, en una ventana aparte. Ahí se ingresa la ciudad donde va a iniciar el camino, la ciudad donde este va a terminar y su distancia (peso). El programa verificará que ambas ciudades existan y que la distancia esté dentro del rango definido. Algo que el programa no tomará en cuenta será si este camino pasará a través de otros caminos o ciudades, gráficamente. Como se encuentra construido el programa, primero se grafican los caminos para que estos queden por debajo de las ciudades. Esto significa que si dos caminos se cruzan justo en una ciudad donde no está conectada, visualmente se creerá que esta se encuentra en medio de este camino. Al buscar rutas, esta ciudad no será tomada en cuenta ya que en el grafo, la conexión no existe. Alguna confusión puede llegar a generarse si no se toma esto en cuenta al crear los caminos con las ciudades ya existentes.




