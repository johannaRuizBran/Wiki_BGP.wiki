
### Ventajas:
<ul>
    <li>Poder administrar ips</li>
    <li>Ofrece alta disponibilidad debido a que si un provedor colapsa los paquetes son redireccionados a otra ruta que direccione al nodo destinatario de manera automatica </li>
    <li>Es versatil ya que puede usar tanto para la interconeccion de sistemas autonomos(EBGP) como en el enrutamiento interior para un sistema autonomo(IBGP).</li>
     <li> Es un protocolo escalable a los distintos tamaños y tipos de redes.</li>
<li>Cuenta con soporte para , CIDR y .
        <ul>
            <li>VLSM (Variable-Length Subnet Mask )</li>
            <li>CIDR (Classless Inter Domain Routing)</li>
            <li>sumarizaion</li>
        </ul>
    </li>
    <li>Una de las mayores ventajas de BGP es que los usuarios corporativos pueden establecer conexiones flexibles entre su red corporativa y múltiples proveedores de servicios de Internet (ISP)</li>
</ul>

   
### Desventajas 
<ul> 
       <li>los routers BGP publican las rutas conocidas de un igual BGP a todos sus otros iguales BGP. Por ejemplo, las rutas conocidas a través de EBGP con un ISP se volverán a publicar a los iguales IBGP lo cual podria ocacionar vulnerabilidades o puertas de acceso para ataques de red o conecciones malintencionada.         
 </li>
<li>Se ha descubierto que BGP es vulnerable a ataques y configuraciones incorrectas. El problema es que BGP depende de la información para actualizar las tablas de enrutamiento.</li>
</ul>
