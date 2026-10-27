

Empezamos con credenciales validas --> ryan.naylor / HollowOct31Nyt

Realizamos un escaneo inicial:

![[Pasted image 20261020184202.png]]
![[Pasted image 20261020184154.png]]

Vemos puertos SMB, DNS, WinRM RPC, SSH, LDAP y Kerberos. Ademas vemos el nombre del dominio "voleur.htb" que meteremos en el /etc/hosts

![[Pasted image 20261020173953.png]]

Vamos a autenticarnos via ssh

![[Pasted image 20261020173842.png]]

Vemos que no podemos porque necesitamos el id_rsa. Vamos a ver si podemos enumerar el dominio con Bloodhound. Para ello, primero necesitamos el nombre de DC

![[Pasted image 20261020174534.png]]

![[Pasted image 20261020174617.png]]

Ahora podemos lanzar bloodhound contrar el DC:

![[Pasted image 20261020175041.png]]

Vemos que nos da error y puede ser porque este deshabilitado la autenticaicon mediante NTLM. Vamos a probar mediante kerberos. Primero nos tendremos que acoplar a la hora del KDC y luego pedir un ticket TGT que exportaremos en la variable KRB5CCNAME:

![[Pasted image 20261020175149.png]]![[Pasted image 20261020175158.png]]

Ahora usamos la autenticacion Kerberos para la ejecucion Bloodhound

![[Pasted image 20261020175253.png]]

Si buscamos a nuestro usuario veremos que a parte de Domain Users somo First-Line Technicians

![[Pasted image 20261020175542.png]]


De este grupo solo podemos ver que hay otro usuario que se llama MARIE.BRYANT pero no tenemos privs sobre el. Podemos hacer una fuerza bruta mirano los usuarios del dominio:

Vemos un total de 10 usuarios:

- SVC_WINRM
- JEREMY.COMBS
- SVC_IIS
- SVC_BACKUP
- SVC_LDAP
- LACEY.MILLER
- MARIE.BRYANT
- KRBTGT
- Administrator

Vemos muchas cuentas de servicios, por lo que mientras que hacemos la fuerza bruta podemos probar Kerberoasting y ASREP Roasting 

![[Pasted image 20261020180149.png]]

Nada en el Kerberoasting ni ASREP

![[Pasted image 20261020181250.png]]

Vamos a ver los shares de SMB (recuerda usar el login con kerberos):

![[Pasted image 20261021160135.png]]

Para los siguientes pasos configuraremos krb5.conf, yo lo hare en un archivo temporal para no modificar el original:

![[Pasted image 20261021160555.png]]
![[Pasted image 20261021160546.png]]![[Pasted image 20261021160606.png]]

Nos conectamos al recurso compartido de IT y obtenemos el xlsx:

![[Pasted image 20261021160913.png]]

Abrimos el archivo y vemos que necesita una password:

![[Pasted image 20261021161044.png]]![[Pasted image 20261021161049.png]]

Podemos usar john para esto. Primero tenemos que pasarlo a un formato que pueda leer john:

![[Pasted image 20261021161212.png]]

Volvemos a abrirlo y ponemos la pass:

![[Pasted image 20261021161259.png]]
![[Pasted image 20261021161357.png]]

Aqui dentor vemos varios usuarios que hemos visto ya en blodhound pero con sus respectivos permisos y grupos. Ademas se ven unas notas y ahi podemos ver las credenciales:

Todd.Wolfe:NightT1meP1dg3on14
M1XyC9pW7qT5Vn
N5pXyW1VqM7CZ8


Si intentamos conseguir un ticket kerberos de este usuario vemos que no existe:

![[Pasted image 20261021161709.png]]

Podemos intentar hacer un password spraying a ver si hay reutilizacion de credenciales. Como son varios usuarios y varias contraseñas las encontradas vamos a usar continue on sucess para encontrar todas las posibles:

![[Pasted image 20261021162223.png]]

Encontramos las siguientes:

svc_iis:N5pXyW1VqM7CZ8 

svc_ldap:M1XyC9pW7qT5Vn

Vamos a volver a bloodhound a ver cual nos interesa mas:

- LDAP: tiene 3 cosas muy interesantes. Pertenece a RESTORE_USERS (nos puede estar dando una pista de un usuario eliminado), tiene WriteSPN sobre SVC_WINRM que pertenece a su vez a REMOTE MANAGEMENT lo que nos podria dar acceso remoto al host y pertenece al grupo y pertenece a RESTORE_USERS que tiene GenericWrite sobre el grupo SECOND-LINE SUPPORT TECHNICIANS y sobre el usuario LACEY.MILLER que pertenece a SECOND-LINE SUPPORT TECHNICIANS

![[Pasted image 20261021162418.png]]

![[Pasted image 20261021162543.png]]

![[Pasted image 20261021162529.png]]

A partir de SECOND-LINE SUPPORT TECHNICIANS no veo escalada via AD clara


- IIS: no tiene nada interesante

La mejor opcion es llegar a tener primero acceso remoto al host y tras esto mi apuesta por el nombre del grupo y porque no veo mayor acceso con la cuenta de LACEY es que hay un usuario eliminado. Igualmente vamos a conseguir los tickets TGS tanto de WINRM como de LACEY y crackeralos offline si se puede (esto lo hago por el GenericWrite y WriteSPN priv)

1. Conseguimos el ticket Keberos de ldap:

![[Pasted image 20261021164106.png]]

2. Añadimos SPNs a las dos cuentas gracias a nuestros permisos

![[Pasted image 20261021165323.png]]
![[Pasted image 20261021165312.png]]
![[Pasted image 20261021165623.png]]


![[Pasted image 20261021165508.png]]
![[Pasted image 20261021165754.png]]
![[Pasted image 20261021165810.png]]

3. Obtenemos sus tickets TGS

![[Pasted image 20261021165922.png]]

![[Pasted image 20261021170128.png]]

Ahora los crackemaos. El de lacey no tiene exito pero el de winrm si:

![[Pasted image 20261021170335.png]]
![[Pasted image 20261021170328.png]]


Ya nos podemos conectar como svc_winrm. Primero conseguimos el ticket y luego nos conectamos con kerberos:

![[Pasted image 20261021171131.png]]

Vale como hemos dicho antes por el nombre del grupo es posible que haya algun usuario que se haya eliminado y que ahora podamos restaurar pero tenemos que hacer que la terminal tenga contexto de svc_ldap. Lo hacemos con runas.exe

![[Pasted image 20261021171559.png]]

![[Pasted image 20261021171641.png]]
(uso siempre wget porque downloda de evil-winrm me suele dar fallos con algunas herramientas)


Ahora miramos los usuarios borrados:

![[Pasted image 20261021172117.png]]

Vemos a Tood Wolfe, lo restauramos y volvemos a mirar los deleted users:

![[Pasted image 20261021172353.png]]

Ya esta restaurado, en el excel ya vimos su pass:

Asi que ahora mirar privs:

![[Pasted image 20261021172821.png]]
![[Pasted image 20261021172831.png]]

No vemos mucho por aqui pero podemos probar en smb tambien a ver si tenemos privs de sobre algun recurso mas:

	Ahi que tener cuidado porque se vuelve a eliminar el usuario y hay que volver a sacarlo de eliminados


![[Pasted image 20261021173752.png]]

Vemos que tenemos acceso a  SECOND-LINE SUPPORT TECHNICIANS ahora si. Vamos a conectarnos, llegamos hasta su directorio personal:

![[Pasted image 20261021174216.png]]

Miramos a ver si tiene credenciales almacenadas para dpapi. Las tiene:

![[Pasted image 20261021174330.png]]
![[Pasted image 20261021174616.png]]

![[Pasted image 20261021174510.png]]
![[Pasted image 20261021174526.png]]

Crackeamos la masterkey y el archivo:

![[Pasted image 20261021174750.png]]


Si miramos en bloodhound jeremy es miembro de THIRD-LINE TECHNICIANS y REMOTE MANAGEMENT USERS

Obtenemos su ticket kerberos:

![[Pasted image 20261021175519.png]]

Nos conectamos via winrm:

![[Pasted image 20261021175605.png]]![[Pasted image 20261021175650.png]]

Nos metemos en third

![[Pasted image 20261021175705.png]]

Sabemos que hay un svc_backup de los usuarios que hemos visto en bloodhound anteriormente y tenemos un puerto 2222 abierto via ssh:

![[Pasted image 20261021175918.png]]

Buscamos entre los archivos

![[Pasted image 20261021180142.png]]

Encontramos acceso a backups

![[Pasted image 20261021180216.png]]

Tenemos SECURITY y SYSTEM para hacer secretsdump

![[Pasted image 20261021180744.png]]![[Pasted image 20261021180803.png]]

Nos conectamos como administrator. Primero conseguimos su ticket kerberos:

![[Pasted image 20261021180951.png]]![[Pasted image 20261021181158.png]]