
Hacemos un escaneo de puertos inicial

![[Pasted image 20261019193536.png]]

Vemos varios puertos como DNS, HTTP, Kerberos, RPC, LDAP, HTTPS, SMB y Winrm

Ademas vemos que el dominio es streamIO.htb y watch.streamIO.htb


Los metemos en el /etc/hosts

![[Pasted image 20261019193808.png]]

![[Pasted image 20261019193830.png]]![[Pasted image 20261019193845.png]]

Los 80 son default pero el 443 vemos algo:

![[Pasted image 20261019193923.png]]![[Pasted image 20261019194014.png]]

Vamos a empezar por watch.htb

![[Pasted image 20261019194157.png]]

Y en streamio.htb vemos lo siguiente:

![[Pasted image 20261019194258.png]]![[Pasted image 20261019194321.png]]

Tambien vemos esto:

![[Pasted image 20261019194858.png]]

Vamos a realizar un fuzzing de directorios y vhosts adicional

Y mientras vamos a ver registros dns donde podemos encontrar dc.streamio.htb

![[Pasted image 20261019194643.png]]


Vamos a hacer una fuerza bruta de usuarios del dominio a ver si encontramos algo:

![[Pasted image 20261019195916.png]]


Hacemos un ataque de fuerza bruta contra SMB usando a martin:

![[Pasted image 20261019195906.png]]

Mientras he estado mirando un poco el codigo fuente de las maquinas y veo esto:


![[Pasted image 20261019201144.png]]


Encontramos los siguientes  directorios:

![[Pasted image 20261019201617.png]]

![[Pasted image 20261019201626.png]]


Vamos a ir mirando a ver si encontramos algo:

En watch:

![[Pasted image 20261019201813.png]]

En streamio

![[Pasted image 20261019201947.png]]

![[Pasted image 20261019202011.png]]

	Tenemos el nombre de martin que no se nos olvide por si usa usuarios de AD

![[Pasted image 20261019202117.png]]![[Pasted image 20261019202128.png]]![[Pasted image 20261019202158.png]]

Realmente no se esta creando. Vamos hacer fuerza bruta con hydra con el usuario martin:



Nada por aqui tampoco.

![[Pasted image 20261019205549.png]]

Vamos probar a realizar ataques SQL sobre el search.php de watch.streamio.htb ahora. Al ser solo un parametro le pongo el risk y level altos para que pruebe muchas combinaciones

![[Pasted image 20261019211057.png]]

Nos esta redirigiendo a blocked asi que nos toca hacerlo manual. Tras varios intentos vemos lo siguiente:

![[Pasted image 20261019211857.png]]

Hemos encontrado el numero de columnas que tiene y vemos que podemos mostrar el las columnas en los numeros 2 y 3

Vamos a ver de que base de datos se trata pero debe ser una MSSQL

![[Pasted image 20261019212005.png]]

Recuperamos el nombre de la BBDD

![[Pasted image 20261019212037.png]]

Miramos el nombre de las tablas

```
20' union select 1,(SELECT STRING_AGG(name, ',') name FROM STREAMIO..sysobjects WHERE xtype= 'U'),3,4,5,6 -- -
```

![[Pasted image 20261019212143.png]]

Miramos el nombre de las columnas

```
20' union select 1,name,3,4,5,6 FROM syscolumns WHERE id =(SELECT id FROM sysobjects WHERE name = 'users')-- -
```

![[Pasted image 20261019212244.png]]

Miramos user y pass y vemos varios hashes que parecen ser MD5 pero vamos a comprobarlo mejor

![[Pasted image 20261019212357.png]]

https://hashes.com/es/tools/hash_identifier

![[Pasted image 20261019212452.png]]

Vamos a pasarle todos a ver cuales son crackeables

![[Pasted image 20261019212645.png]]

Los metemos en unos archivos users.txt y passwords.txt y lo usamos con hydra en el login.php de streamio.htb

![[Pasted image 20261019213157.png]]![[Pasted image 20261019213238.png]]

Una vez dentro intentamos ir a /admin a ver si podemos

![[Pasted image 20261019213320.png]]

Ahora podemos como vimos que master solo se podia mediante include podemos buscar parametros haciendo fuzzing pero tendremos que especificar la cookie actual para poder realizar fuzzing dentro del directorio admin

![[Pasted image 20261019213514.png]]
![[Pasted image 20261019213739.png]]

Podemos ahora probamos a incluirla en uno de los parametros pero como se trata de un archivo .php habra que hacer mediante php filters para poder ver el contenido y luego decodificarlo

![[Pasted image 20261019214025.png]]

Aqui lo tenemos, ahora vamos a decoficarlo

![[Pasted image 20261019214152.png]]

Tambien podemos hacer lo mismo con index.php

![[Pasted image 20261019214602.png]]

Dos cosas muy interesantes

- En index conseguimos las creds para la base de datos como db_admin:B1@hx31234567890 para una conexion local
- En master se pueden ver vulns de ejecucion de codigo mediante eval() y file_get_contents() por lo que tenemos un RFI a traves de parametros include

Con esto podriamos subir una reverse shell hacia en php con codifo cmd hacia nuestro host:

- Creamos un archivo para que descargue nc para que luego lo ejecutemos contra nuestro listener

![[Pasted image 20261019215159.png]]
![[Pasted image 20261019215127.png]]

- Capturamos una peticion con ?debug=master.php y la cambiamos a POST para poder ejecutar el RCI con un parametro include en el data

![[Pasted image 20261019215501.png]]

- Ahora cambiamos el nc.php a lo siguiente y abrimos un listener para que nos lance una reverse shell

![[Pasted image 20261019215543.png]]![[Pasted image 20261019215627.png]]![[Pasted image 20261019215638.png]]

Abremos obtenido la shell

![[Pasted image 20261019215651.png]]

Ahora podemos intentar autenticarnos en la base de datos local con las credenciales que hemos encontrado del index.php

![[Pasted image 20261019215757.png]]

Obtenemos los hashes de usuarios donde nikk37 es el unico nuevo:

![[Pasted image 20261019221025.png]]

Lo crackeamos en crackstation

![[Pasted image 20261019221128.png]]

nik37:get_dem_girls2@yahoo.com

Comprobamos que nos podamos conectar via winrm

![[Pasted image 20261019222052.png]]

![[Pasted image 20261019222134.png]]

Nos descargamos winpeas para escalar privs 

![[Pasted image 20261019222426.png]]![[Pasted image 20261019222448.png]]

Lo mas interesante es que hay un archivo .db de firefox

![[Pasted image 20261019222806.png]]

![[Pasted image 20261019222831.png]]

Ejecutamos firepwd para leer la base de datos y obtenemos varias credenciales. Las metemos en un users.txt y pass.txt las probamos

![[Pasted image 20261019223217.png]]


Encontramos nuevas credenciales validas:

![[Pasted image 20261019223414.png]]

Podemos usar bloodhound para seguir enumerando el dominio

![[Pasted image 20261019223745.png]]

![[Pasted image 20261019230650.png]]

Descargamos PowerView aunque se puede hacer con bloodyAD

- Nos unimos al grupo de Owner Stuff

![[Pasted image 20261019231113.png]]
![[Pasted image 20261019231334.png]]![[Pasted image 20261019231437.png]]

- Ahora usamos ldapsearch para extraer la pass de LAPS gracias a los privs que tiene el grupo sobre DC

![[Pasted image 20261019231618.png]]

Nos conectamos como administrator

![[Pasted image 20261019231725.png]]

No encontramos la flag en el desktop de administrator por lo que estara en el de otro usuario administrador

![[Pasted image 20261019231808.png]]

![[Pasted image 20261019231901.png]]