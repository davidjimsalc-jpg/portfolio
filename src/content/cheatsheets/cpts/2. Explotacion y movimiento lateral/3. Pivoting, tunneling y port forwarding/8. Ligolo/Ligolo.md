
Ligolo-ng permite acceder desde Kali a redes internas a través de máquinas comprometidas. A diferencia de herramientas como Chisel en modo SOCKS, normalmente no necesitas `proxychains`.

https://github.com/nicocha30/ligolo-ng/releases

## 1. Topología que vamos a utilizar

![[Pasted image 20261102105849.png]]

| Equipo  | Red a la que nos permite acceder |
| ------- | -------------------------------- |
| Pivot 1 | `172.16.1.0/24`                  |
| Pivot 2 | `172.16.2.0/24`                  |
| Pivot 3 | `172.16.3.0/24`                  |

	Asumimos que ya has obtenido ejecución de comandos en las tres máquinas pivote, que sus interfaces permiten alcanzar la siguiente red y que puedes ejecutar el agente de Ligolo-ng en ellas.



## Resumen de comandos para el examen CPTS

En Kali: un único proxy

```
sudo ./proxy -selfcert
```

Pivot 1: agente conectado directamente a Kali

```
./agent -connect 10.10.14.5:11601 -ignore-cert
```

Consola Ligolo, sesión Pivot 1:

```
interface_create --name ligolo1
interface_add_route --name ligolo1 --route 172.16.1.0/24
tunnel_start --tun ligolo1
listener_add --addr 0.0.0.0:4444 --to 127.0.0.1:11601 --tcp
```

Pivot 2: agente conectado a Pivot 1

```
./agent -connect 172.16.1.10:4444 -ignore-cert
```

Consola Ligolo, sesión Pivot 2:

```
interface_create --name ligolo2
interface_add_route --name ligolo2 --route 172.16.2.0/24
tunnel_start --tun ligolo2
listener_add --addr 0.0.0.0:5555 --to 127.0.0.1:11601 --tcp
```

Pivot 3: agente conectado a Pivot 2

```
./agent -connect 172.16.2.10:5555 -ignore-cert
```

Consola Ligolo, sesión Pivot 3:

```
interface_create --name ligolo3
interface_add_route --name ligolo3 --route 172.16.3.0/24
tunnel_start --tun ligolo3
```







## 1. Pivoting simple: Kali → Pivot 1 → Red interna


![[Pasted image 20261102110054.png]]


1. En Kali, inicia el proxy: De forma predeterminada, escucha en el puerto `11601`.

```
sudo ./proxy -selfcert
```

2. En Pivot 1, ejecuta el agente: La máquina Pivot 1 se conecta directamente a Kali.

```
./agent -connect 10.10.14.5:11601 -ignore-cert
```

	`-ignore-cert` permite aceptar el certificado autofirmado. Es práctico en laboratorios, pero no verifica la identidad del servidor TLS.

3. En la consola de Ligolo-ng en Kali

```
session
```

4. Selecciona Pivot 1 y ejecuta:

```
interface_create --name ligolo1
interface_add_route --name ligolo1 --route 172.16.1.0/24
tunnel_start --tun ligolo1
```

	Esto crea una interfaz TUN, añade una ruta a la red interna y establece el túnel asociado al agente de Pivot 1. Son comandos documentados en Ligolo-ng 0.6 y posteriores.

5. Comprueba desde otra terminal de Kali

```
ip route
```

Deberías encontrar la ruta:

```
172.16.1.0/24 dev ligolo1
```

Ahora puedes enumerar un host de la primera red:

```
nmap -sT -Pn -n -p 22,80,445,3389 172.16.1.20
```

Resultado: Kali puede alcanzar los servicios de los hosts de `172.16.1.0/24` accesibles desde Pivot 1.







## 2. Doble pivoting: Kali → Pivot 1 → Pivot 2 → Red interna

Aquí aparece el comando más importante de Ligolo-ng para realizar varios saltos: `listener_add`.

Pivot 2 no puede conectar directamente con Kali, pero sí puede acceder a Pivot 1.


![[Pasted image 20261102110115.png]]


1. Mantén activo el primer túnel: Conservamos el túnel `ligolo1` hacia la red `172.16.1.0/24`.

2. Crea un listener en Pivot 1: En la consola Ligolo-ng de Kali, selecciona la sesión de Pivot 1:

```
session
```

Y ejecuta:

```
listener_add --addr 0.0.0.0:4444 --to 127.0.0.1:11601 --tcp
```

Esto significa:

- `--addr 0.0.0.0:4444`: Pivot 1 escucha en el puerto 4444 de sus interfaces disponibles.
    
- `--to 127.0.0.1:11601`: Ligolo-ng retransmite las conexiones recibidas al proxy que tenemos en Kali.
    

Importante: el `127.0.0.1` del destino del listener hace referencia al lado del proxy Ligolo-ng, no al localhost de Pivot 1.

3. Ejecuta el agente en Pivot 2:

Desde Pivot 2:

```
./agent -connect 172.16.1.10:4444 -ignore-cert
```

Se establece esta conexión:

```
Pivot 2 → Pivot 1:4444 → Kali:11601
```

Ahora tendrás dos agentes conectados al mismo proxy de Ligolo-ng.

4. Configura el segundo túnel en Kali

En la consola de Ligolo-ng:

```
session
```

Selecciona Pivot 2 y ejecuta:

```
interface_create --name ligolo2
interface_add_route --name ligolo2 --route 172.16.2.0/24
tunnel_start --tun ligolo2
```

5. Comprueba el acceso

En otra terminal de Kali:

```
ip route
```

Deberías tener:

```
172.16.1.0/24 dev ligolo1
172.16.2.0/24 dev ligolo2
```

Prueba la conectividad con un equipo de la segunda red:

```
nmap -sT -Pn -n -p 445,3389 172.16.2.20
```

Resultado: has alcanzado la segunda red interna mediante dos máquinas pivote, sin instalar un segundo proxy en Pivot 1.







## 4. Triple pivoting: Kali → Pivot 1 → Pivot 2 → Pivot 3 → Red final

Ahora queremos alcanzar `172.16.3.0/24`, pero Pivot 3 solamente puede comunicarse con Pivot 2.

![[Pasted image 20261102110259.png]]


1. Mantén los dos primeros túneles

En Kali seguimos teniendo:

```
ligolo1 → 172.16.1.0/24
ligolo2 → 172.16.2.0/24
```

2. Crea un listener en Pivot 2

En la consola de Ligolo-ng, selecciona Pivot 2:

```
session
```

Ejecuta:

```
listener_add --addr 0.0.0.0:5555 --to 127.0.0.1:11601 --tcp
```

De esta manera, Pivot 2 escucha en el puerto 5555 y retransmite las conexiones hasta el proxy de Kali, utilizando su conexión existente.

3. Ejecuta el agente en Pivot 3

En Pivot 3:

```
./agent -connect 172.16.2.10:5555 -ignore-cert
```

La conexión sigue esta cadena:

```
Pivot 3
   ↓
Pivot 2:5555
   ↓
Pivot 1:4444
   ↓
Kali:11601
```

Los listeners permiten encadenar las conexiones sin desplegar un proxy adicional en cada máquina. El principio del segundo salto está documentado oficialmente; el tercero aplica de nuevo el mismo mecanismo.


4. Configura el tercer túnel en Kali

Selecciona la nueva sesión correspondiente a Pivot 3:

```
session
```

Ejecuta:

```
interface_create --name ligolo3
interface_add_route --name ligolo3 --route 172.16.3.0/24
tunnel_start --tun ligolo3
```

5. Comprueba las rutas

En Kali:

```
ip route
```

Deberías encontrar:

```
172.16.1.0/24 dev ligolo1
172.16.2.0/24 dev ligolo2
172.16.3.0/24 dev ligolo3
```

Ahora puedes acceder a los hosts de la tercera red desde Kali, siempre que Pivot 3 tenga conectividad hacia ellos.

```
nmap -sT -Pn -n -p 22,80,445,3389 172.16.3.25
```










## 6. Comprobación y resolución de problemas

Los comandos siguientes te resultarán útiles durante el examen:

|Comando|Dónde|Función|
|---|---|---|
|`session`|Proxy|Seleccionar el agente|
|`ifconfig`|Sesión de agente|Consultar sus interfaces y redes|
|`listener_list`|Sesión de agente|Ver listeners configurados|
|`tunnel_list`|Proxy|Ver túneles activos|
|`ip route`|Kali|Verificar rutas del sistema|
|`ip route get IP`|Kali|Comprobar qué interfaz se utilizará hacia un destino|

Ten presentes tres detalles:

1. No necesitas instalar un proxy en cada pivote. Un proxy en Kali puede gestionar los agentes de los tres saltos.
    
2. Utiliza una interfaz TUN diferente para cada red en este ejemplo, evitando conflictos entre rutas.
    
3. Las rutas no sustituyen a la conectividad. Si Pivot 2 no puede alcanzar Pivot 3, añadir una ruta en Kali no resolverá el problema. Comprueba primero las interfaces, los firewalls y los puertos accesibles.
    

Además, evita rutas de subred solapadas. Si las redes de dos pivotes coinciden, necesitarás una estrategia de encaminamiento más específica.

Para el CPTS, lo fundamental es distinguir los dos propósitos de Ligolo-ng: `listener_add` permite que el siguiente agente se conecte hasta tu proxy; `tunnel_start` junto con su interfaz TUN y las rutas permite que Kali acceda a la red situada detrás de ese agente. Son operaciones diferentes y necesitas ambas cuando estás encadenando pivotes sin conectividad directa.

Puedes consultar también la [documentación oficial de pivoting avanzado de Ligolo-ng](https://docs.ligolo.ng/sample/double/?utm_source=chatgpt.com).