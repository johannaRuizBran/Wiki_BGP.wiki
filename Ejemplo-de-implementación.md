La conexión entre países puede ser bgp para intercambiar direcciones de red "LAN" que tengan los mismos. Si lo anterior se hace mediante BGP, se puede lograr tener un resultado escalable, estable y simple entre los routers porque estos se pueden mantener en comunicación de manera dinámica al pasar sus direcciones ip del uno al otro. 
## Ejemplo de configuracion simple del BGP
++R1++

enable

configure terminal

hostname 1

interface gigabitEthernet 0/0

ip address 192.168.1.1 255.255.255.0

no shutdown

interface serial 0/0/0

ip address 192.168.2.1 255.255.255.252

no shutdown

router bgp 1

network 192.168.1.0 mask 255.255.255.0

neighbor 192.168.2.2 remote-as 2



++R2++

enable

configure terminal

hostname 2

interface gigabitEthernet 0/0

ip address 192.168.3.1 255.255.255.0

no shutdown

interface serial 0/1/0

ip address 192.168.2.2 255.255.255.252

no shutdown

router bgp 2

network 192.168.3.0 mask 255.255.255.0

neighbor 192.168.2.1 remote-as 1
