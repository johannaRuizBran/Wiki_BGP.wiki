## Ventajas y desventajas del algoritmo de enrutamiento BGP

### Ventajas:
    1) Poder administrar ips
    2)Ofrece alta disponibilidad debido a que Si un provedor colapsa los paquetes son redireccionados a otro nodo de manera automatica
    3) Es versatil ya que puede usar tanto para la interconeccion de sistemas autonomos(EBGP) como en el enrutamiento interior para un sistema autonomo(IBGP).
    4) Escoge la mejor trayectoria para cada prefijo de red anunciada, y la instala en la tabla de reenvío 
    5) Es un protocolo escalable a los distintos tamaños y tipos de redes.
    6) Cuenta con soporte para VLSM, CIDR y sumarizaion.
### Desventajas 
    1)los routers BGP publican las rutas conocidas de un igual BGP a todos sus otros iguales BGP. Por ejemplo, las rutas conocidas a través de EBGP con un ISP se volverán a publicar a los iguales IBGP lo cual podria ocacionar vulnerabilidades o puertas de acceso para ataques de red o conecciones malintencionada.

