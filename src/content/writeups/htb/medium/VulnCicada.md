
Lanzamos un escaneo inicial y nos encontramos con varios puertos:

![[Pasted image 20261019154355.png]]![[Pasted image 20261019154404.png]]

Vemos DNS, HTTP, Kerberos, RPC, SMB, LDAP, RDP (donde vemos que exite NFS que podremos intentar montar) y algunos desconocidos que son RPCs dinamicos. Tambien podemos ver el nombre de dominio y el del DC

![[Pasted image 20261019154626.png]]

Vamos a meterlo en el /etc/hosts

![[Pasted image 20261019154721.png]]

Lo primero va a ser mirar la pagina web, pero vemos que s la default de IIS

![[Pasted image 20261019154805.png]]

Vamos con los fuzzings de directorios

![[Pasted image 20261019155054.png]]

No encontramos nada, asi que vamos a por subdominios. Primero hacemos consulta de transferencia de zona al DNS y buscamos cualquier registro a ver si encontramos algo

![[Pasted image 20261019155037.png]]

Nada nuevo por lo que vamos a hacer fuerza bruta a ver si encontramos vhosts:

![[Pasted image 20261019155826.png]]


No encontramos nada, por lo que vamos a intentar montar el NFS a ver si encontramos algo:

![[Pasted image 20261019155515.png]]

Aqui parece que tenemos algunos usuarios

Podemos ir lanzando un ataque de fuerza bruta contra ellos usando netexec

Primero probamos si los usuarios existen:

![[Pasted image 20261019160845.png]]

Despues lanzamos el ataque de fuerza bruta

![[Pasted image 20261019160213.png]]

Mientras se ejecuta tratamos de conectarnos a los servicios de forma anonima a ver si tenemos suerte en alguno

![[Pasted image 20261019160335.png]]

![[Pasted image 20261019160702.png]]

![[Pasted image 20261019161033.png]]

Probamos tambien un ASREP Roasting pero todos los usuarios requieren preautenticacion

![[Pasted image 20261019160952.png]]

Por ultimo mientras termina la fuerza bruta hare un dump de RPC a ver que vemos:

![[Pasted image 20261019162455.png]]

Se pueden ver varias cosas como que hay un AD CS (podremos mirar a ver si hay plantillas vulnerables de ESC), servicio de impresora activo y otras funciones del controlador del dominio

Tambien podemos mirar todos los archivos a ver si hay algo que nos hayamos saltado

![[Pasted image 20261019163415.png]]


Vemos la imagen de administrator y otra en Rosie.Powell

![[Pasted image 20261019163415.png]]

Vemos otra imagen 

![[Pasted image 20261019163710.png]]

Nos sincronizamos en hora con el KDC y prbamos la contraseña usando Kerberos

![[Pasted image 20261019164046.png]]![[Pasted image 20261019164053.png]]

Tenemos credenciales ahora. Podemos ejecutar ahora bloodhound para tener una idea del dominio de forma mas visual:

![[Pasted image 20261019164613.png]]

Si miramos a rosie solo vemos que somos miembros de cicada y domain users asi que vamos a intentar obtener otras creds

Si enumeramos los shares vemos dos interesantes que no son tan habituales como CertEnroll y profiles$

![[Pasted image 20261019165053.png]]

Como no me esta dejando autenticarme de forma normal porque solo sirve por Kerberos, voy a pedir un ticket TGT

![[Pasted image 20261019165619.png]]![[Pasted image 20261019170007.png]]

Ahora si nos podemos conectar:

![[Pasted image 20261019170054.png]]

Parece ser el nfs de antes

![[Pasted image 20261019170140.png]]

Vamos a por el otro

![[Pasted image 20261019170350.png]]

Aqui vemos certificados publicos, listas de renovacion del AD CS. Vamos a enumerar el AD CS con los permisos que tenemos ahora

Me esta dando problemas de autenticacion y es que esta solicitando a cicada.vl en vez de al KDC por lo que tengo que invertir el orden del /etc/hosts

![[Pasted image 20261019171546.png]]

Ya podemos enuemrar las plantillas habilitadas y  vulnerables de ACDS

![[Pasted image 20261019172023.png]]![[Pasted image 20261019172035.png]]

Aqui podemos ver una posible vuln ESC8 en ADCS ya que la autoridad certificadora tiene habilitada la inscripcion web mediante HTTP sin HTTPS. Tenemos que conseguir engañar al DC para que se autentique contra nosotros y conseguir una autenticacion y conseguir un certificado de la maquina

El problema esta como hemos visto que el NTLM relay esta bloqueado y la autenticacion NTLM deshabilitada por lo que vamos a hacer un Kerberos Relay 

Primero añadimos una entrada DNS que devuelva nuestra IP 

![[Pasted image 20261019174156.png]]

Despues creamos el relay via SMB donde obtendremos el certificado cuando se conecte el DC

![[Pasted image 20261019174233.png]]

Por ultimo forzamos a la maquina a autenticarse contra nosotros

![[Pasted image 20261019182110.png]]

Tras esto obtenemos el pdx

![[Pasted image 20261019182058.png]]

Obtenemos el hash de la maquina

![[Pasted image 20261019182141.png]]

Como el NTLM esta desactivado podemos usar .ccache para autenticarnos y obtener con secretsdump el hash de Administrator

![[Pasted image 20261019183238.png]]

Obtenemos el ticket kerberos

![[Pasted image 20261019184232.png]]

Nos conectamos via smb

![[Pasted image 20261019185130.png]]![[Pasted image 20261019185138.png]]