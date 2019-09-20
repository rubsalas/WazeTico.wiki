# Trabajo en conjunto

domingo 08/09/2019: 7: 30 pm -> [REUNIÓN DE PLANIFICACIÓN]
* Definimos historias de usuario
* Plan de iteraciones y responsables de tareas

Jueves 12/09/2019: 8 pm - 11 pm: [REUNIÓN GRUPAL - Rubén y Fabián] - Nos reunimos a programar, verificar logros:
* Se avanzó con el desarrollo del servidor. Servidor y cliente en C, lograron conectarse.

Viernes 13/09/2019 5 - 7 pm: [REUNIÓN GRUPAL - Rubén y Nayib]
* Se definió los distintos formatos para el envío de los JSON, así como algunos aspectos importantes a la hora de aplicaciój

Martes 17/09/2019 8:45 pm - 5:30 ap del sábado: [Consulta Profe y reunión de programación]
- Aclaramos dudas respecto a la progra. 
- Servidor logra conectarse y enviar mensajes interpretados por el cliente.
- Interfaz amigable con el jugador.
- Diseñamos flujos de ejecución del juego

Jueves 19/09/2019 8:45 pm - 5:30 ap del viernes: [Reunión de programación]
- Unión del servidor / cliente 
- Documentación externa.

# Fabián

Jueves 8/08/2019
Reunión para definir historias de usuario y plan de iteraciones. Definimos el grafo mixto a implementar tanto para lógica como para interfáz.

Sábado 10/08/2019:
10 am - 11 am: 
creación de dos propuestas de estructuras de datos para manejar el grafo mixto.
investigación sobre el recorrido de un grafo.

6:00 pm - 12:00 pm
Creación de función que recorre grafo y halla una ruta entre dos puntos dados mediante recursión.

Lunes 12/08/2019:
[REUNIÓN GRUPAL] 8:00 pm - 12: pm. Creación de función que halla todas las rutas entre dos puntos mediante recursión y de la función que haya la ruta más corta.

Martes 13/08/2019:
REUNIÓN - DISCORD: 10 pm - 11 pm:
Dimos reporte de primer iteración, reajustamos planes para lograr la segunda iteración y cumplir con lo que hizo falta de la primera.

Jueves 15/08/2019:
10 am - 11 am - Ajuste salida de la función buscaCaminoCorto para que se facilitara la graficación.

3 pm - 8 pm: [REUNIÓN GRUPAL] 
* Ajuste salida de función buscaCaminos para que se facilitara la graficación.
* Investigué la importación de módulos (provide/require) para unir interfáz con lógica.
* Creé funciones insertarElementoOrdenado y ordenarRutas para que las rutas generadas por buscaCaminos, se mostraran en orden creciente según el peso total de cada ruta.

Viernes 16/08/2019
10 pm 16/08 - 12:00 am

Sábado 17/08/2019
12:00 am - 1:30 am: documentación técnica. Descripción de funciones implementadas.

7:00 - 7:45: Documentación técnica. Descripción de las estructuas de datos implementadas.

7:45 pm - 8:30 pm: [REUNIÓN CON EL PROFESOR]
- Aclaramos dudas respecto a documentación y la progra.
Sobre la progra:
- El grafo debe construirse por el usuario (grafo dinámico)

Sobre la documentación:
- Para la descripción de las funciones implementadas de deben documentar todas las funciones (considerando, entradas, salidas, restricciones y propósito)

- Para la descripción de estructuras utilizadas debemos incluir los prototipos de estructuras antes de la versión final.

8:30 pm - 9 pm [REUNIÓN GRUPAL]
- Consideramos retirar el curso :P.
- Decidimos agarrar el toro por los cuernos.
- Redistribuímos responsabilidades.

9 pm - 12 am:
- Creé función agregarCiudad
- Reajusté funciones vecinos y extender para que reconocieran la posibilidad de correr en ciudades sin vecinos.

Domingo 18/08/2019
12 am - 2:00 am:
- Creé función agregarCamino
- Un poco de documentación interna para las funciones creadas.

Lunes 19/08/2019: 7:00 pm ->
* Modificaciones a funciones agregarCiudad y caminos
* Documentación externa (funciones implementadas)

Martes 20/08/2019: 9:00 pm ->
* Profe anuncia que se extiende el tiempo. Fui feliz.

Miércoles 21/08/2019: 8:00 pm -> 3:00 AM Jueves 22/08/2019
* Documentación externa: Estructuras de datos implementadas, plan de iteraciones, documentaciǿn interna.

Jueves 22/08/2019
* 6:00 -> terminar de unir cosas junto con Rubén mientras pongo este proyecto y mi semestre en riesgo por ir usando mi compu en el bus.

# Rubén

Jueves 08/08/19
- Planeamiento
  - Historias de Usuario
  - Features
  - Repartición de Tareas
  - Plan de Iteraciones

Lunes 12/08/19
- Se inició con el GUI
- Investigación sobre racket/gui
- Creación de la ventana inicial.
- Se establece el layout y los widgets necesarios (por ahora).
- Se empiezan a mostrar los nodos.
- Lectura del grafo para mostrar las aristas al inicio de la aplicación.

Martes 13/08/19
- Cambio de layout de botones, se agregan radio buttons y el botón de "New Path".
- Se inician a mostrar mensajes e instrucciones en text-box.
- Se crea la ventana inicial con sus respectivos botones.
- Se pueden observar flechas indicando la dirección de los caminos de una sola dirección.

Jueves 15/08/19
- Definición de text-fields para destinos.
- Guardado en variables y verificación del imput.
- Uso de archivo aparte con lógica de manejo de grafos.
- Se da la búsqueda de las rutas a través de la interfaz.
- Corrección de ventana inicial.
- Se generan mensajes de error.
- Ingreso de información de rutas seleccionadas en text-field.
- Búsquedas diferenciadas, se llaman a procesos diferentes si son todas las rutas o solo la más corta.
- Se muestra la ruta más corta gráficamente.
- Se muestran las demás rutas al presionar un botón que las represente.

Viernes 16/08/19
- Se añaden botones al costado para poder observar cada ruta por separado.
- Se muestra siempre al inicio, luego de la búsqueda, el camino más corto.
- Se agrega el peso de cada camino gráficamente.
- Se agrega el número de cada nodo en sí mismo.
- Corrección de tamaño y posición de los nodos en canvas.
- Se añade funcionalidad al botón "Nuevos Destinos".
- Eliminación de los botones creados al buscar nuevamente.
- Reconfiguración de text-fields al buscar nuevamente.
- Se deshabilita la búsqueda hasta presionar para buscar nuevamente.
- Cambios en labels de botones.

Domingo 18/08/19
- Cambio en layout de botones.
- Se añaden funciones de verificación para agregar una nueva ciudad.
- Se genera una conexión con el grafoDinámico en archivo de lógica.
- Se crea una nueva ventana pequeña para el agregado de un nuevo camino.
- Se generan las verificaciones para el correcto funcionamiento del agregado.
- Se conecta con el archivo de lógica para modificar grafoDinámico.
- Se brindan instrucciones y errores en text-box para que el usuario verifique los agregados.
- Se elimina gráficamente el grafo inicial por cambio de representación del proyecto (Error de interpretación).

Lunes 19/08/19
- Guardado de grafo cada vez que se añade una ciudad o camino, se queda en archivo de interfaz.
- Se guardan las posiciones indicadas en una lista separada.
- Se crea un grid para saber dónde posicionar el nodo por el usuario en mapa.
- Agregado de ciudades queda funcional, solo faltan verificar condiciones.
- Agregado de caminos queda funcional, solo faltan verificar condiciones.
- Se grafican los nodos luego de agregarse.
- Se grafican los caminos luego de agregarse.
- Cambio en nodos gráficamente.
- Se deshabilitan botones si no se pueden usar (deberían usar) y se crean condiciones para habilitarlos.
- Inicio de verificación de errores en tiempo de ejecución.

Martes 20/08/19
- Habilitación y deshabilitación de botones o procesos que no han cumplido ciertos requisitos par evitar un mal funcionamiento.
- Correcciones en gráfico de rutas y nodos.
- Se verifica que no existan inconsistencias en cuanto a repetir ciudades y caminos entre ellas.
- Se eliminan las flechas luego de haber sido graficadas y haber cambiado el camino a ser de dos vías.
- Se aclaran dudas con el profe acerca de documentación e implementación de interfaz.
- Se generan casos específicos para la graficación de las flechas que muestran la dirección de los caminos.
- Se genera una lista de distancias para que estos puedan ser graficados.
- Se generan casos específicos para la graficación, ya que en ciertos casos las distancias no pueden graficarse adecuadamente.

Miércoles 21/08/19
- Inicio de construcción del Manual del Usuario. Se utilizan ejemplos para formar el formato de este.
- Se analizan las partes necesarias que el Manual debería de llevar y se subdivide el programa para esto.
- Se analizan los problemas encontrados y conocidos que se generaron en la construcción de la interfaz.
- Se pasa la bitácora a digital en GitHub. 

Jueves 22/08/19 (Día de Entrega)
- Se terminan de afinar detalles de implementación de interfaz.
- Se corrigen aspectos de verificaciones y errores.
- Se genera el diseño de la pantalla principal.
- Se trabaja en la documentación técnica.
- Se comienza con el manual de usuario.
- Se hace el último commit en GitHub.