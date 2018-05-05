## **¿Cómo funciona el algoritmo BGP?**
El algoritmo BGP decide cuál es la mejor trayectoria que se debe utilizar para la instalación de la tabla de ruteo de IP y para el reenvío de tráfico. El BGP asigna la primera trayectoria válida como la mejor trayectoria actual, este compara la mejor trayectoria con la trayectoria siguiente en la lista de trayectorias válidas, hasta que alcanza el final de la lista. 
El algoritmo se utiliza para elegir e instalar las mejores rutas en la tabla de enrutamiento del enrutador, para esto, tiene que comparar las múltiples tablas de enrutamiento BGP y elegir la ruta óptima en el enrutador. ( Debido a que la tabla incluye múltiples rutas y porque el enrutador BGP puede recibir numerosas copias de esas rutas de varios proveedores).
La lista de los criterios de selección de la mejor ruta se presenta a continuación en el mismo orden en que BGP los utiliza para seleccionar las rutas óptimas que se inyectarán en la tabla de enrutamiento de IP:
Reglas que se utilizan para determinar cuál es la mejor trayectoria:
* **WEIGHT:** El primer criterio por el enrutador es el weight. Este se establece localmente en el enrutador del usuario. En caso de que haya varias rutas a una determinada dirección IP, BGP siempre selecciona la ruta que tiene el weight mayor.
* **Preferencia local:** Este criterio indica qué ruta tiene preferencia local. El algoritmo de BGP opta por la trayectoria que tiene la preferencia más alta. (El valor predeterminado de preferencia local es 100.)
Red o Agregado: BGP opta por la trayectoria que se originó localmente a través de un agregado o una red, ya que ayuda a ahorrar espacio en la red.
*** AS_PATH más corto:** Este criterio se utiliza en caso de existir trayectorias o rutas similares, en aspectos relacionados con los criterios mencionados anteriormente. (tengan condiciones similares)
* **Tipo de origen más bajo:** Este criterio asigna una mayor preferencia al Protocolo de puerta de enlace exterior (EGP) y una menor preferencia al Protocolo de puerta de enlace interior (IGP).
Discriminador de salida múltiple más bajo (MED): Este criterio da preferencia al valor de MED más bajo. (métrica externa de la ruta).

Atributo discriminador de múltiples salidas:

* **eBGP sobre iBGP:** Este opta o prioriza el eBGP en lugar de iBGP.
*** La métrica IGP más baja:** Este criterio selecciona la ruta con la métrica IGP más baja al siguiente salto BGP.
* **Varias rutas:** Este criterio sirve como indicación de si se deben instalar múltiples rutas en la tabla de enrutamiento.
* **Rutas externas:** Este criterio selecciona la primera ruta recibida (si existen varias rutas)
ID de enrutador más bajo: Este criterio selecciona la ruta que se conecta al enrutador BGP que tiene la ID de enrutador más baja.
* **Lista de clústeres mínimos:** Este criterio selecciona la ruta con la longitud mínima de la lista de clústeres. (en caso de mismo ID de enrutador u originador).
* **Dirección del vecino más bajo:** Este criterio selecciona la ruta, que se origina en la dirección más baja del vecino

BGP está diseñado para intercambiar información de enrutamiento y alcance entre sistemas. Cada speaker de BGP, que se llama un "peer", y este intercambia información de enrutamiento con sus compañeros vecinos en forma de anuncios de prefijo de red. Este analiza todos los datos y establece uno de sus pares como la siguiente parada, para reenviar paquetes para un determinado destino. BGP es responsable de determinar la ruta más adecuada según la información recopilada y la política de enrutamiento de una organización, que se basa en el costo, la fiabilidad, la velocidad, etc.
