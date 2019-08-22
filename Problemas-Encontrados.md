# Lógica

### Problema: 
- Descripción detallada.
- Intentos de solución sin éxito.
- Soluciones encontradas con su solución detallada.
- Recomendaciones.
- Conclusiones.
- Bibliografía consultada para este problemas específico.


# Interfaz

### Cambio de Grafo Estático a Dinámico
- Descripción detallada: Desde la planeación del proyecto se había llegado a la conclusión de que se tenía que cargar un mapa predefinido. Por lo tanto, por bastante tiempo todo se creó alrededor de que un grafo precargado con ciudades y caminos ya iba a existir y no se podía modificar dentro de la ejecución del programa. Se habían generado condiciones para que la graficación de este grafo estuviese sin complicaciones por medio de condiciones específicas dentro de las funciones que solo iban a funcionar para el grafo especificado, no para alguno generado por el usuario. Luego de cierta consulta se aclaró que el mapa debía ser creado de cero por el usuario, éste debía modificarse dinámicamente y sus ciudades y caminos podían ser agregados en toda la extensión del programa. Nada de esto había sido tomado en cuenta antes de la consulta. 
- Intentos de solución sin éxito.
  -- Intento de ingresar todos los botones y text-fields en la pantalla principal-> se expande la pantalla 
    después de cierto tamaño. Se debía cambiar todo el layout ya preestablecido.
  -- Soluciones de grafico de caminos y ciudades que habían sido previstas deben ser modificadas para que 
    funcionarán para todos los casos posibles.
- Soluciones encontradas con su solución detallada.
  -- Creación de ventanas por separado de las agregaciones.
  -- Se tuvieron que estudiar los casos donde la graficación podría causar problemas si el usuario tiene el 
    control.
- Recomendaciones.
  -- Consultar como se encuentra el proyecto con el profe
  -- Leer detalladamente
- Conclusiones.
  -- Tomar en cuenta segundas opiniones.
  -- Planeación al inicio del proyecto.
- Bibliografía consultada para este problemas específico.
  -- Flatt M., Findler R. B. y Clements J. (s.f.) The Racket Drawing Toolkit. v. 7.3 recuperado de 
     https://docs.racket-lang.org/draw/index.html

### Graficación de Flechas y Distancias
- Descripción detallada: Al graficar los caminos en el mapa (canvas), una flecha con un número a la par de esta simbolizan la dirección y distancia del camino entre las dos ciudades seleccionadas. Al graficarlas, como se debe hacer dinámico el armado del grafo, se definió una función general para graficar las flechas a una cierta distancia del centro de la ciudad. El tamaño de la flecha no fue un problema, lo que complicó su graficación fue que dependiendo de la posición de la ciudades de donde salía y llegaba, por ser una función muy general, no se tomaron todas las precauciones del caso. Las flechas empezaban a graficarse muy cerca de la ruta o sobre ella y la dirección no era apreciable. Las distancias tenían un algoritmo de graficación muy similar a las flechas, solo que se corrían ciertos pixeles más para que se notara su diferencia, Aún con esto, ocurría el mismo problema de las flechas.
- Intentos de solución sin éxito.
  -- Se intentó definir una posición a una distancia específica del camino graficado tanto para posicionar las 
     flechas como para el número de la distancia pero para ciertos casos se continuaba graficando encima del camino
- Soluciones encontradas con su solución detallada.
  -- Después de estudiar las combinaciones de posiciones de las ciudades en el mapa, se entendió que habrían 
     cuatro opciones relativamente generales de para qué dirección se graficaría el camino. Gracias a estos 
     cuatro casos se pudo observar a qué posición específica del camino no iban a traslaparse las flechas, la 
     distancia y el camino.
- Recomendaciones.
  -- Hacer las funciones de graficación lo más general posible y solo verificar casos específicos cuando sea 
     estrictamente necesario.
- Conclusiones.
  -- Se pudo llegar a encontrar otra manera de graficar las flechas y la distancia sin que hubiesen complicado 
     tanto su implementación.
- Bibliografía consultada para este problemas específico.
  -- Flatt M., Findler R. B. y Clements J. (s.f.) The Racket Drawing Toolkit. v. 7.3 recuperado de 
     https://docs.racket-lang.org/draw/index.html

### Graficación de Todas las Rutas
- Descripción detallada: Al inicio se había planeado que al buscar las rutas, siempre saliera la ruta más corta al inicio y si se deseaban observar las demás rutas todas saldrían en el mapa al mismo tiempo. A la hora de probar esta idea se observó que no iba a funcionar. Las rutas no saldrían completas, por lo tanto no se apreciaría de la mejor manera cuando se quieren comparar y verificar sus resultados de distancia total.
- Intentos de solución sin éxito.
  -- Graficar todos las rutas de una vez cuando el usuario lo indique.
  -- Creación de una ventana aparte para seleccionar cuál ruta se desea observar.
- Soluciones encontradas con su solución detallada.
  -- Finalmente, se decidió crear dos opciones de búsqueda para resolver este problema. La primera opción es 
     solo graficar solo la ruta más corta, por lo tanto solo esta se puede ver en el grafo. La otra, sería 
     graficar todas las rutas. En esta, se grafica inicialmente la más corta pero al lado derecho de la pantalla 
     se crearán tantos botones como rutas encontradas en el grafo. Así cada botón mostrará una ruta diferente, 
     podían ver todas las rutas posibles por separado y mucho más ordenado.
- Recomendaciones.
  -- Utilizar botones dinámicos, que aparecen y desaparecen solo cuando se les indica es una buena opción para 
     darle más control a la aplicación, quitarle rigidez e, inclusive, ahorrarse cierto espacio.
- Conclusiones.
  -- Separar las rutas es mucho más efectivo que mostrar todas a la misma vez, da una sensación de orden y le da 
     el poder al usuario de poder seleccionar la que este desea.
- Bibliografía consultada para este problemas específico.
  -- Flatt M., Findler R. B. y Clements J. (s.f.) The Racket Drawing Toolkit. v. 7.3 recuperado de 
     https://docs.racket-lang.org/draw/index.html

