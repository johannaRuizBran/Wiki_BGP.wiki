
### Ventajas:
<ul>
    <li>Poder administrar ips</li>
    <li>Ofrece alta disponibilidad debido a que Si un provedor colapsa los paquetes son redireccionados a otro nodo de manera automatica </li>
    <li>Es versatil ya que puede usar tanto para la interconeccion de sistemas autonomos(EBGP) como en el enrutamiento interior para un sistema autonomo(IBGP).</li>
     <li> Es un protocolo escalable a los distintos tamaños y tipos de redes.</li>
<li>Cuenta con soporte para , CIDR y .
        <ul>
            <li>VLSM (Variable-Length Subnet Mask )</li>
            <li>CIDR (Classless Inter Domain Routing)</li>
            <li>sumarizaion</li>
        </ul>
    </li>
</ul>

   
### Desventajas 
    <ul> 
       <li>los routers BGP publican las rutas conocidas de un igual BGP a todos sus otros iguales BGP. Por ejemplo, las rutas conocidas a través de EBGP con un ISP se volverán a publicar a los iguales IBGP lo cual podria ocacionar vulnerabilidades o puertas de acceso para ataques de red o conecciones malintencionada.
        </li>
    </ul>
