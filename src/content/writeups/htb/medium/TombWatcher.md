
Empezamos con credenciales para poder iniciar sesion en el sistema

![[Pasted image 20261017231648.png]]![[Pasted image 20261017231655.png]]

Vemos bastantes puertos y que es el DC y el dominio es tombwatcher.htb asi que vamos a meterlo en /etc/hosts

![[Pasted image 20261017232114.png]]


 La primera cosa que me llama la atencion directamente es que en los puertos LDAP podemos ver el indicardor `1.3.6.1.4.1.311.25.2` como unsupported. Puede que este deshabilitado pero no lo sabemos

Esta es una extension de seguridad que permite vincular de forma segura el certificado solicitado al CA con la cuenta que la solicita incorporando informacion del SID. Como esta deshabilitado podriamos conseguir un certificado de otra cuenta (priv) sin que contenga informacion del SID que lo vincule estrechamente a la cuenta que suplantamos. Pero para ello necesitamos unas credenciales de dominio validas 

Vemos un 445, 80, 5985, 53 ademas de varios puertos RPC y ADWS junto con Kerberos, Ldap y demas

Vamos a mirar el SMB de primeras de forma anonima pero nada

Vamos ahora a mirar el 80

![[Pasted image 20261017232824.png]]

Nada interesante por aqui. Vamos primero a intentar una transferencia de zona

![[Pasted image 20261017233037.png]]

Nada. Vamos a mirar tambien los registros generales

![[Pasted image 20261017233207.png]]

Encontramos aqui solamente que el contacto administratovo de la zona DNS es `hostmaster@tombwatcher.htb`

Sobre RPC anonimo no tenemos acceso

![[Pasted image 20261017233916.png]]

Nada por fuzzing de directorios ni subdominios

![[Pasted image 20261017235104.png]]![[Pasted image 20261017235114.png]]

Vamos con ldap anonimo a ver. Intentamos enumerar usuarios, pero no podemos

![[Pasted image 20261017235600.png]]

Y tambien vamos a probar ASREP Roasting sobre Kerberos a ver si encontramos alguna cuenta que tenga dehabilitada la preautenticacion Kerberos

![[Pasted image 20261017235905.png]]

Hemos encontrado un usuario existente, john pero no podemos obtener su ASREP sin preautenticacion por aqui

![[Pasted image 20261018000037.png]]
![[Pasted image 20261018000101.png]]
![[Pasted image 20261018000120.png]]
![[Pasted image 20261018000150.png]]

 lo mismo con henry, sam, alfred, administrator... Mejor que esto, vamos a hacer una enumeracion de usuario por kerbrute

![[Pasted image 20261018000339.png]]

A partir de la salida creo una lista de usuarios

![[Pasted image 20261018000555.png]]

Mientras lanzamos un ataque de fuerza bruta usando estos usuarios voy mirando los servicios RPC disponibles

![[Pasted image 20261018001456.png]]

Aqui confirmamos que existe AD CS, para un posterior ataque es posible que podamos tirar como he dicho antes por el OID encontrado en el escaneo, pero seguimos necesitando primero unas credenciales de dominio

Tambien podemos ver que la autoridad certificadora se identifica como `tombwatcher-CA-1`


Tras un buen tiempo esperando encontramos unas credenciales:

alfred:basketball

![[Pasted image 20261018003605.png]]
![[Pasted image 20261018003538.png]]

No vemos ningun share que nos llame la atencion por ahora

![[Pasted image 20261018003914.png]]

Vamos a ver ejecutar bloodhound sobre el dominio y asi tenemos una vision mas general

![[Pasted image 20261018004545.png]]

Si empezamos desde alfred podemos ver una ruta de escalada siguiendo la relacion entre los nodos

- Empezando desde alfred vemos que tiene privs de AddSelf hacia el grupo INFRAESTRUCTURE

![[Pasted image 20261018004753.png]]

- Este grupo leer la pass administrada de la gMSA de la maquina ANSIBLE_DEV 

![[Pasted image 20261018004828.png]]

- Esta tiene ForceChangePassword sobre el usuario SAM

![[Pasted image 20261018004922.png]]

- SAM tiene privs WriteOwner sobre John

![[Pasted image 20261018004958.png]]

- John pertenece a REMOTE MANAGER USERS y ADCS, por lo que seguramente poodriamos acceder a la maquina DC01 de forma remota e intentar el ataque hacia ADCS que vimos anteriormente 

![[Pasted image 20261018005007.png]]![[Pasted image 20261018005017.png]]


1. Empezamos añadiendonos al INFRAESTRUCTURE

![[Pasted image 20261018110237.png]]

2. Vamos a recuperar la pass administrada de gMSA y comprobamos que podemos hacer pth para el siguiente paso


![[Pasted image 20261018110947.png]]

8d5363f881f1bb3bff9b0d64b8b76d7a


3. Forzamos el cambio de pass de sam usando pth y comprobamos que se haya completado correctamente

![[Pasted image 20261018111155.png]]


4. Ahora aprovechando el WriteOwner de Sam vamos a cambiar la propiedad de john a sam. Una vez que somos propietarios de john nos damos GenericAll sobre John y despues le cambiamos la pass

![[Pasted image 20261018111751.png]]


Ahora podemos intentar conectarnos via winrm al host ya que el puerto 5985 estaba abierto. Obtenemos la primera flag

![[Pasted image 20261018111856.png]]
![[Pasted image 20261018111926.png]]



Si nos fijamos, ADCS esta vacia

![[Pasted image 20261018121530.png]]

Si lo hacemos desde terminal lo veremos, solo esta la maquina ADCS-LAB$ que cree yo en pruebas anteriores:

![[Pasted image 20261018121638.png]]

Si enumeramos el ADCS de nuevo y nos fijamos en sus plantillas, en una vemos permisos Enroll sobre WebServer desde un SID que no se resuelve:

![[Pasted image 20261018121746.png]]
![[Pasted image 20261018121845.png]]

Intentamos localizarlo y resolverlo pero no lo encontramos y nos da un error de IdentityNotMappedException:

![[Pasted image 20261018122011.png]]

Si ampliamos la busqueda a objetos eliminados lo encontraremos. Esto pasa porque AD guarda durante cierto tiempo informacion de objetos eliminados:

![[Pasted image 20261018122108.png]]

Ahora consultaremos los atributos del usuario y vemos que esta efectivamente eliminado y su SID se conseerva

![[Pasted image 20261018122154.png]]

Ahora podemos mirar si los privs GenericAll de John son heredables a objetos descendientes de la OU y si lo son:

![[Pasted image 20261018122255.png]]

Lo mismo con los privs del dominio, donde vemos el object `45ec5156-db7e-47bb-b53f-dbeb2d03c40f` que corresponde con Reanimate Tombstones:

![[Pasted image 20261018122427.png]]

Ahora podemos intentar restaurar a este usuario cert_admin:

![[Pasted image 20261018122514.png]]

Y verificamos los permisos heredados, donde vemos que john tiene genericall sobre cert_admin:

![[Pasted image 20261018122537.png]]

Le cambiamos la password:

![[Pasted image 20261018122643.png]]


Ahora que teneos cert_admin podemos enumerar las plantillas de AC de nuevo para ver permisos administrativos desde esta cuenta:

![[Pasted image 20261018132210.png]]

Destacan dos ESC: ESC15 y ESC17:

![[Pasted image 20261018132312.png]]

Vamos a hacer que CA emita un certificado cert_admin y plantilla WebServer pero añadiendole 'Certificate Request Agent' que nos permitira solicitar certificados en nombre de otras personas

![[Pasted image 20261018132906.png]]

Ahora realizaremos una solicitud suplantando a administrator:

![[Pasted image 20261018133457.png]]

Intentamos conseguir su TGT pero nos da error kerberos por no estar sincronizados con el KDC

![[Pasted image 20261018133632.png]]

Ahora podemos conectarnos al DC01 con  pth

![[Pasted image 20261018133741.png]]

