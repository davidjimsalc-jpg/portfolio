
Realizamos un escaneo de puertos inicial

![[Pasted image 20261018134646.png]]

Vemos puertos SSH, HTTP con Apache 2.4.56 y PHP 8.1.17 y un RDP. Se trata de una maquina Windows 


Visitamos la pagina web:

![[Pasted image 20261018134804.png]]

Abajo vemos un upload file sobre un video que tiene que ser compatible con Windows Media player:

![[Pasted image 20261018134829.png]]

Antes de seguir por aqui, voy a realizar una enumeracion de directorios:

![[Pasted image 20261018135830.png]]

Los mas interesantes estan forbidden

Vamos a subir un archivo de prueba, dandole a all files voy a intentar subir un archio que no sea de video:

![[Pasted image 20261018140220.png]]

Vemos una peticion post con los datos en diferentes datas del cuerpo. Si lo intentamos subir:

![[Pasted image 20261018140306.png]]
![[Pasted image 20261018140312.png]]

Veremos un 200OK y que HR revisara nuestro video pero no sabemos donde se sube realmente

Si subimos un .mp4 vamos a ver si tenemos otra respuesta:

![[Pasted image 20261018141123.png]]![[Pasted image 20261018141200.png]]

Mismo mensaje. Vamos a modificar en la peticion que hicimos de users.txt a users.php a ver:


![[Pasted image 20261018141655.png]]


Pero tenemos la misma respuesta. Vamos a hacer algunas comprobaciones:

- Parte de fileupload vacia = no nos devuelve el succesfully
![[Pasted image 20261018142404.png]]

- Ponemos content type de formatos binarios sin especificar el tipo = something went wrong

![[Pasted image 20261018142350.png]]

- Vamos a probar esto mismo pero ahora poniendo un nombre de archivo como test.php = successfully

![[Pasted image 20261018142459.png]]

Tras hacer una investigacion mas profunda de directorios y codigo fuente no sabemos donde se sube aunque tenga el listado de directorios activado:

![[Pasted image 20261018151503.png]]

Vamos a probar una tecnica que consiste en subir un archivo compatible con Windows Media Player que contenga un payload que tiene referencias a recursos SMB remotos y cuando la aplicacion procesa estas referencias, puede desencadenar en un intento de autenticacion NTLM

![[Pasted image 20261018151906.png]]

Creamos un archivo asx

![[Pasted image 20261018152242.png]]

Abrimos responder por la interfaz de la vpn

![[Pasted image 20261018152255.png]]

Subimos el archivo

![[Pasted image 20261018152359.png]]

Obtenemos el hash NTLM del usuario enox

![[Pasted image 20261018152423.png]]

Lo crackeamos:

![[Pasted image 20261018152558.png]]

Tenemos las creds --> enox:1234virus@

Nos conectamos via SSH

![[Pasted image 20261018152831.png]]

Dentro de documents vemos un archivo .ps1

![[Pasted image 20261018152921.png]]

Si lo miramos vemos que es el script de como se procesan los archivos subidos

- Mira todo.txt donde se encuentran los archivos para revision
- Con Get-Values extrae el nombre del archivo y una variable random
- Abre el archivo con Windows Media Player
- Finaliza el reproductor y actualiza la cola
- Podemos ver que la ubicacion de los archivos en cola es: `$todofile="C:\\Windows\\Tasks\\Uploads\\todo.txt"`
- La ubicacion de los archivos subidos es: `C:\Windows\Tasks\Uploads\<RandomVariable>\<FileName>`

Si miramos las acls que tenemos para cada ruta veremos que son muy permisivas:

![[Pasted image 20261018154450.png]]

Si miramos en C:\ veremos un directorio para xampp

![[Pasted image 20261018160358.png]]

![[Pasted image 20261018160443.png]]

Aqui podemos ver que el folderName es el MD5 de unir el nombre, el lastname y el email. Ademas vemso que sanetiza la el nombre del archivo y por eso no nos funciono el ../


Aqui vemos todos los archivos de prueba que hemos subido:

![[Pasted image 20261018160655.png]]

Una vez visto esto y sabiendo que tenemos permisos en la carpeta donde se suben los archivos `C:\Windows\Tasks\Uploads` vamos crear una Junction para redirigir la subida de archivos a esta ruta hacia el directorio web de Apache

Vamos a crear la junction y para eso primero tiene que estar la carpeta vacia:

![[Pasted image 20261018162227.png]]

Creamos el archivo y lo subimos:

![[Pasted image 20261018161714.png]]![[Pasted image 20261018161759.png]]

Ahora con la junction deberia haberse subido a la raiz del apache:

![[Pasted image 20261018162329.png]]

Podemos acceder al cmd.php desde la raiz:

![[Pasted image 20261018162446.png]]

Vamos a mandarnos una reverse shell

![[Pasted image 20261018162653.png]]

Si miramos whoami /all y vemo SeTcbPrivilege Disable

![[Pasted image 20261018162742.png]]![[Pasted image 20261018162748.png]]

Nos pasamos el PoC para explotar este priv:

![[Pasted image 20261018163202.png]]

Lo ejecutamos para meter a enox como administrator:

![[Pasted image 20261018164416.png]]
![[Pasted image 20261018164425.png]]

Volvemos a entrar en ssh como enox y recuperamos la ultima flag

![[Pasted image 20261018164603.png]]