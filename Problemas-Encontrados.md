# Lógica

### Problema: Recorrer un grafo en DrRacket.
- Descripción detallada:
Cómo recorrer/buscar elementos en un grafo en DrRacket? DrRacket permite la modelación de estructuras de datos complejas como árboles y grafos, a partir de listas. Esta posibilidad sin embargo, resulta en la complejidad de simular el recorrido de un grafo al recorrer la lista. Adicionalmente, la aplicación requería que la lógica:
1. No manejara variables globales ni locales.
2. No manejara funciones tales como apply para la aplicación de funciones en los distintos elementos de una lista, ni let, let*, map ni lambda. 
Lo anterior para cumplir de manera estricta con los postulados del paradigma funcional. 

- Intentos de solución sin éxito:
1) Tal como se muestra en la sección "Estructuras de datos desarrolladas" en la wiki del repositorio, implementé un grafo compuesto por nodos que contenían la información de las conexiones. De esta manera, era más realmente un conjunto de conexiones con sus pesos respectivos que un grafo como tal. Este me permitía avanzar por los distintos elementos de la lista y por ende, 'recorrer' el grafo. No obstante, esta manera de manejar era poco eficiente por las razones expuestas también en la misma sección en que se explicó el prototipo y además no se encontraron algoritmos existentes que permitieran por ejemplo encontrar rutas dados dos puntos por parte del usuario, por lo que fue rápidamente descartada.

2) Se procedió a utilizar la versión final de grafo y con ella, el algoritmo detallado en el libro _Introducción a la programació con Scheme_, por Guzman (2006) para recorrer el grafo en profundidad primero y buscar rutas. El resultado fue exitoso, sin embargo, estas soluciones contaban con varias funciones restringidas (lambda, let, y las otras previamente detalladas), por lo que se descartó parcialmente.

- Soluciones encontradas con su solución detallada.
Se consultó la guía The Racket Guide para comprender lo que cada una de las funciones restringidas hace. Los enlaces consultados se encuentran en la sección Bibliografía consultada de esta subsección. Para las funciones apply y map, al ser procesos iterativos, se procedió a reemplazarlas en las funciones que las utilizaban con funciones auxiliares recursivas. Las funciones let, let* dado que no podemos guardar información más que el punto inicial, destino y el grafo mixto, pueden aún así 'recrease' al crear una función auxiliar o secundaria para una función principal y desde esta útlima llamar a la función auxiliar y colocar una lista vacía en esta como un parámetro extra predefinido, que le permita utilizar un parámetro de manera local. Esto finalmente me permitió replantear o rediseñar el algoritmo con base en mis requerimientos.

- Recomendaciones: Es sugerido tener a mano un libro de consulta para facilitar la comprensión de diferentes conceptos que pueden permitirle replantear a futuro problemas y ajustarlos a las condiciones permitidas.

- Conclusiones: 
> La correcta escogencia de una estructura de datos a futuro es vital, pues influyó en la facilidad y recursos con que pudimos encontrar la solución que permitiera recorrer el grafo de manera relativamente eficiente.
> Fue posible representar un grafo mediante un conjunto de listas de listas.
> La correcta comprensión del problema es de suma importancia a la hora de programar, para saber hacia dónde se debe dirigr el los proceses iterativos de construcción de la aplicación.

- Bibliografía consultada: 
> Guzman, J. E. (2006). Introducción a la programació con Scheme. Cartago: Editorial Tecnológica de Costa Rica.


# Interfaz

### Cambio de Grafo Estático a Dinámico
- Descripción detallada: Desde la planeación del proyecto se había llegado a la conclusión de que se tenía que cargar un mapa predefinido. Por lo tanto, por bastante tiempo todo se creó alrededor de que un grafo precargado con ciudades y caminos ya iba a existir y no se podía modificar dentro de la ejecución del programa. Se habían generado condiciones para que la graficación de este grafo estuviese sin complicaciones por medio de condiciones específicas dentro de las funciones que solo iban a funcionar para el grafo especificado, no para alguno generado por el usuario. Luego de cierta consulta se aclaró que el mapa debía ser creado de cero por el usuario, éste debía modificarse dinámicamente y sus ciudades y caminos podían ser agregados en toda la extensión del programa. Nada de esto había sido tomado en cuenta antes de la consulta. 
- Intentos de solución sin éxito.
  -- Se intentó ingresar todos los botones y text-fields en la pantalla principal, pero la pantalla se comenzaba a expandir hasta llegar a pantalla completa después de un máximo de tamaño de la ventana inicial y no se quería que esta cambiara de tamaño más de lo necesario. Se debía cambiar todo el layout ya preestablecido para que esto funcionara, pero se convirtió en más trabajo de la cuenta.
  -- Las soluciones de la graficación de caminos y ciudades que habían sido previstas debían ser modificadas para que funcionaran en todos los casos posibles.
- Soluciones encontradas con su solución detallada.
  -- Se crearon dos botones para separar el agregado de ciudades y caminos. Al presionar cualquiera de estos se crea una ventana pequeña por aparte donde aparecen los text-fields para ingresar la información necesaria para graficarlos.
  -- Se tuvieron que estudiar los casos donde la graficación podría causar problemas si el usuario tiene el control, para así verificar donde puede ser peligroso que esto ocurra y el programa pueda fallar. Se generaron múltiples mensajes de error que previamente verifican el correcto funcionamiento, así el usuario también sabe que puede hacer y que no.
- Recomendaciones.
  -- Coordinar citas de control o, por lo menos, preguntar cómo se encuentra el proyecto puede ayudar a entender, o mirar de otra forma, algo que no se había comprendido cómo tenía que ser.
  -- Leer detenidamente las instrucciones y los requerimientos del proyecto siempre es importante. Así se da una planeación efectiva que generará un resultado efectivo.
- Conclusiones.
  -- Tomar en cuenta segundas opiniones de usuarios y compañeros nunca es mala idea, todo cuenta como retroalimentación.
  -- La planeación al inicio del proyecto es siempre importante, desde ahí se inicia a mantener buenas prácticas a lo largo de la construcción del proyecto.
- Bibliografía consultada para este problemas específico.
  -- Flatt M., Findler R. B. y Clements J. (s.f.) The Racket Drawing Toolkit. v. 7.3 recuperado de https://docs.racket-lang.org/draw/index.html.

### Graficación de Flechas y Distancias
- Descripción detallada: Al graficar los caminos en el mapa (canvas), una flecha con un número a la par de esta simbolizan la dirección y distancia del camino entre las dos ciudades seleccionadas. Al graficarlas, como se debe hacer dinámico el armado del grafo, se definió una función general para graficar las flechas a una cierta distancia del centro de la ciudad. El tamaño de la flecha no fue un problema, lo que complicó su graficación fue que dependiendo de la posición de la ciudades de donde salía y llegaba, por ser una función muy general, no se tomaron todas las precauciones del caso. Las flechas empezaban a graficarse muy cerca de la ruta o sobre ella y la dirección no era apreciable. Las distancias tenían un algoritmo de graficación muy similar a las flechas, solo que se corrían ciertos pixeles más para que se notara su diferencia, Aún con esto, ocurría el mismo problema de las flechas.
- Intentos de solución sin éxito.
  -- Se intentó definir una posición a una distancia específica del camino graficado tanto para posicionar las  flechas como para el número de la distancia pero para ciertos casos se continuaba graficando encima del camino.
- Soluciones encontradas con su solución detallada.
  -- Después de estudiar las combinaciones de posiciones de las ciudades en el mapa, se entendió que habrían cuatro opciones relativamente generales de para qué dirección se graficaría el camino. Gracias a estos cuatro casos se pudo observar a qué posición específica del camino no iban a traslaparse las flechas, la distancia y el camino.
- Recomendaciones.
  -- Hacer las funciones de graficación lo más general posible y solo verificar casos específicos cuando sea estrictamente necesario.
- Conclusiones.
  -- Se pudo llegar a encontrar otra manera de graficar las flechas y la distancia sin que hubiesen complicado tanto su implementación.
- Bibliografía consultada para este problemas específico.
  -- Flatt M., Findler R. B. y Clements J. (s.f.) The Racket Drawing Toolkit. v. 7.3 recuperado de https://docs.racket-lang.org/draw/index.html.

### Graficación de Todas las Rutas
- Descripción detallada: Al inicio se había planeado que al buscar las rutas, siempre saliera la ruta más corta al inicio y si se deseaban observar las demás rutas todas saldrían en el mapa al mismo tiempo. A la hora de probar esta idea se observó que no iba a funcionar. Las rutas no saldrían completas, por lo tanto no se apreciaría de la mejor manera cuando se quieren comparar y verificar sus resultados de distancia total.
- Intentos de solución sin éxito.
  -- Se quería graficar todas las rutas de una vez cuando el usuario lo indicaba pero generaba confusión al observarlas todas juntas en el mismo mapa.
  -- La creación de una ventana aparte para seleccionar cuál ruta se deseaba observar generaba rigidez a la hora de seleccionar las rutas y mostrarlas.
- Soluciones encontradas con su solución detallada.
  -- Se decidió crear dos opciones de búsqueda para resolver este problema. La primera opción es graficar solo la ruta más corta, por lo tanto solo esta se puede ver en el grafo. La otra, sería graficar todas las rutas. En esta, se grafica inicialmente la más corta pero al lado derecho de la pantalla se crearán tantos botones como rutas encontradas en el grafo. Así cada botón mostrará una ruta diferente, se pueden ver todas las rutas posibles por separado y de una manera más ordenada.
- Recomendaciones.
  -- Utilizar botones dinámicos, que aparecen y desaparecen solo cuando se les indica es una buena opción para darle más control al usuario en la aplicación, quitarle rigidez a esta  e, inclusive, ahorrarse cierto espacio en la ventana.
- Conclusiones.
  -- Separar las rutas es mucho más efectivo que mostrar todas a la misma vez. Se genera una sensación de orden y le da el poder al usuario de poder seleccionar la que este desea haciéndolo sentir con más capacidad de controlarla.
- Bibliografía consultada para este problemas específico.
  -- Flatt M., Findler R. B. y Clements J. (s.f.) The Racket Drawing Toolkit. v. 7.3 recuperado de https://docs.racket-lang.org/draw/index.html.