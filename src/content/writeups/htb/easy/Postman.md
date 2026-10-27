
Realizamos un escaneo de puertos

![[Pasted image 20261016191049.png]]

Nos da:

- HTTP Apache 2.4.29
- Redis 4.0.9 (una BBDD NoSQL de codigo abierto)
- MiniServ 1.910 (servidor web ligero en Perl y usa por defecto en el panel de control Webmin). Este no depende de Apache o Nginx para funcionar como vemos, levante su propio puerto

El 80 parece estar en construccion

![[Pasted image 20261016191521.png]]

Y el 10000 tiene un login 

![[Pasted image 20261016191542.png]]

Si miramos su codigo fuente parece tratarse de un cgi

![[Pasted image 20261016191655.png]]![[Pasted image 20261016191706.png]]

Vamos a atrapar la solicitud del login con burp para intentar fuerza bruta 

Por lo que veo usa las credenciales del sistema no tiene unas hardcodeadas:

![[Pasted image 20261016191902.png]]

![[Pasted image 20261016191937.png]]

La fuerza bruta nos esta dando FPs

![[Pasted image 20261016193229.png]]

Mirando mientras exploits para la version de Redis encontramos que si este se encuentra sin pass y expuesto puede que consigamos RCE

![[Pasted image 20261016193309.png]]


Si intentamos conectarnos sin aportar pass conseguiremos entrar 

![[Pasted image 20261016193444.png]]

Ademas vemos que el protected mode esta deshabilitado

![[Pasted image 20261016202423.png]]

He visto en google una cadena para conseguir RCE que voy a probar:

1. Generamos un par de llaves SSH de forma local:

![[Pasted image 20261016201309.png]]

	Realizamos saltos de linea adicionales porque el formato binario de Redis es RDB para guardar en la BBDD y los saltos de linea permiten separar la clave publica del contenido binario para que OpenSSH pueda reconocerla

2. Limpiamos la base de datos de Redis para eliminar claves existentes  e insertamos nuestra clave publica en la memoria. Ademas cargamos el contenido del payload

![[Pasted image 20261016193708.png]]

	El parámetro `-x` hace que `redis-cli` lea el contenido de la entrada estándar y lo utilice como último argumento del comando

3. Verificamos que se ha subido el contenido de la clave y el lugar default

![[Pasted image 20261016203217.png]]

4. Intentamos cambiar el directorio de persistencia a /root/.ssh pero no teniamos acceso 

![[Pasted image 20261016193904.png]]

Pero vimos que Redis usaba `/var/lib/redis`

![[Pasted image 20261016203209.png]]


5. Probamos a poner el directorio de persistencia ahi, cambiamos tambiel el nombre del archivo y forzamos su guardado --> `/var/lib/redis/.ssh/authorized_keys`

![[Pasted image 20261016202056.png]]

6. Probamos y accedemos al host

![[Pasted image 20261016202103.png]]



![[Pasted image 20261016203530.png]]![[Pasted image 20261016203820.png]]![[Pasted image 20261016203826.png]]![[Pasted image 20261016205956.png]]

Al usarla contra Matt nos pide el passphrase:

![[Pasted image 20261016210015.png]]

Podemos convertirla en en hash compatible con john y tratar de hacer fuerza bruta

![[Pasted image 20261016210116.png]]

Obtuvimos la pass, ahora probemosla contra Matt:

![[Pasted image 20261016210730.png]]

Vemos que se nos cierra la sesion, si miramos por palabras clave, vemos que Matt tiene denegado el inicio de sesion por SSH

![[Pasted image 20261016210713.png]]

Podemos probar esa clave que hemos encontrado como contraseña normal de Matt por si hay reutilizacion de pass y efectivamente la hay

![[Pasted image 20261016210833.png]]

Viendo lo que era webmin antes, vimos que es una aplicacion que no usa creds hardcodeadas sino que usa la del sistema (es decir usuarios existentes en el sistema). Por eso si usamos las creds de Matt nos podremos loguear

![[Pasted image 20261016214940.png]]![[Pasted image 20261016215046.png]]

![[Pasted image 20261016215207.png]]
![[Pasted image 20261016215219.png]]

Necesitaremos poner las siguientes opciones:

![[Pasted image 20261016215219.png]]

Ademas si miramos quien esta ejecutando Webmin veremos que es root por lo que si obtenemos RCE via Webmin obtendremos acceso root

![[Pasted image 20261016215325.png]]

Lo metemos en MSF y configuramos para ejecutarlo y obtener una shell root

![[Pasted image 20261016215549.png]]

![[Pasted image 20261016215714.png]]![[Pasted image 20261016215722.png]]
![[Pasted image 20261016215804.png]]![[Pasted image 20261016215947.png]]