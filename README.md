# Día 11 - Enrutamiento.
Laboratorio de CCNA para fundamentos de enrutamiento, configurando las interfaces de los routers y sus rutas estáticas mediante la CLI de cisco.

## Enrutamiento estático.
El **router sabe cómo acceder a las direcciones de red locales** y destinos en sus redes conectadas,  mas sin embargo, **cuando una red está fuera de su alcance, no podrá alcanzar el destino** y, por lo tanto, tendrá que desechar el paquete que le llegue.
<br>
Al contrario, los **end host** o equipos conectados a una red local para **enviar paquetes primero deben enviarlos a su router, o mejor conocido como default gateway**

El default gateway es la dirección dentro de la red menos específica, significando:

<p align="center">0.0.0.0/32</p>

Esto quiere decir que dentro de esta dirección incluye todas las direcciones IP

### Rutas
Cuando dentro de la topología hay múltiples redes, el router podría tomar múltiples rutas dependiendo de la configuración.

    - Es posible tener un load balancing para las rutas
    - Usar una ruta como principal y las demás como respaldo.

Cada router necesita ser asignado dos caminos, asi asegurando que la comunicacion sea mutua.

## Lab 1 - configuración de las rutas
EL primer paso dentro de este laboratorio es asignar las IP a los endhost, con las redes asignadas dentro del laboratorio:

* RED: 192.168.1.0/24
    * PC1: 192.168.1.1
* RED: 192.168.3.0/24
    * PC1: 192.168.3.1

Ahora dentro de la CLI de cada router haremos los siguiente, primero habilitaresmo la consola de configuración usando el comando ``` en ```, seguido de eso ingresaremos al modo de configuracion de la terminal con el comando ``` conf t ```.
<br>
Una vez echo eso ingrasaremos a la confiracion de las interfaces del dispositivo, para ello usaremos el comando ``` interface interface-name ```, habilitamos la interface y agregamos una descripcion. Este paso lo repetimos con los tres routers y para cade una de sus interfaces.

```
R1>en 
R1>conf t
R1>interface g0/1
R1>ip address 192.168.1.254 255.255.255.0
R1>no shutdown
R1>desc ##TO SW1##
```

Ahora para agregar las rutas dentro de cada router, ingresamos dentro de R1, utilizaremos la direccion de la red donde se ubican los dos end host que deseamos comunicar.
Para lograr esto se hara uso de dos comandos:

* ``` ip route ip-address netmask nexthoop ```
* ``` show ip route ```

```
R1>ip route 192.168.3.0 255.255.255.0 192.168.12.2
R1>do show ip route
```

EL comando ``` show ip route ``` nos mostrara la tabla de enrutamiento del router, donde podremos revisar que la ruta se haya creado correctamente. Despues de haber verificado podremos realizar las demas rutas.

### Resultados.
<p>Rutas router 1.</p>
<p align="center">
    <img src="img/routeR1.png">
</p>

<p>Rutas router 2.</p>
<p align="center">
    <img src="img/routeR2.png">
</p>

<p>Rutas router 3.</p>
<p align="center">
    <img src="img/routeR3.png">
</p>

<p>Ping PC1 a PC2.</p>
<p align="center">
    <img src="img/pc1.png">
</p>

<p>Ping PC2 a PC1</p>
<p align="center">
    <img src="img/pc2.png">
</p>