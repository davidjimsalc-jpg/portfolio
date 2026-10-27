
Hacemos un escaneo de puertos inicial

![[Pasted image 20261026110440.png]]![[Pasted image 20261026110449.png]]

Vemos varias cositas, vemos un AD con nombre de dominio htb.corp aunque nmap lo detecta como authority.htb, deberemos probar ambos, con DNS, Kerberos, LDAP, RPC, WinRM

Tambien vemos SMB, Microsoft IIS en el 80 y Apache Tomcat 8443

Vamos a poner el dominio en /etc/hosts

![[Pasted image 20261026111114.png]]

Revisamos los HTTP

- En el 80 vemos un default

![[Pasted image 20261026111131.png]]

- En el 443 vemos que nos redirige a /pwm/private/login

![[Pasted image 20261026111249.png]]

Lo primero es que vamos a ir intentando una fuerza bruta en segundo plano

![[Pasted image 20261026111405.png]]![[Pasted image 20261026111418.png]]
![[Pasted image 20261026111719.png]]

Vale, antes de hacer la fuerza bruta vemos que es una autenticacion PWM que envia las credenciales en JSON, vemos en la peticion un pwmFormID que puede ser dinamico

Ademas, el error es de LDAP no de PWM, no vemos errores de contraseña. No es por aqui

Entonces en segundo plano lanzaremos un fuzzing de directorios

![[Pasted image 20261026112025.png]]

Mientras si vemos la pagina web vemos que dice que la configuracion de PWM esta abierta y no es segura

Si entramos vemos que igualmente tenemos que loguearnos pero vemos algunas cosas interesantes:

![[Pasted image 20261026112116.png]]

	Autenticaciones previas de svc_pwm y acceso a la red interna 172.16.1.144

Mientras vamos a hacer otras cosas en otros puertos, vamos con el SMB. Intentamos entrar como anonimos:

![[Pasted image 20261026112354.png]]

Podemos listar al menos. Me llaman la atencion Department Shares y Development

![[Pasted image 20261026112633.png]]

Podemos entrar en Development:

![[Pasted image 20261026112711.png]]


![[Pasted image 20261026112907.png]]
![[Pasted image 20261026112918.png]]

Vemos muchisimas cosas intersantes. Ahora sabemos que hay seguramente un ADCS (luego nos aseguraremos con certipy), veo un tomcat-users y un ldap_sudo_users con .j2, junto a estos otros archivos interesantes son los de main.yml en concreto el de PWM

![[Pasted image 20261026113407.png]]

![[Pasted image 20261026113459.png]]

Cositas. Vemos 3 usuarios con lo que parecen sus contraseñas codificadas con ansible vault. Podemos usar ansible2john

Creamos un archivo solo con los hashes:

![[Pasted image 20261026113715.png]]

Tenemos que quitarles esos espacios:

![[Pasted image 20261026113926.png]]

Ahora los separamos para hacer uno a uno

![[Pasted image 20261026114141.png]]

Los volvemos a poner todos en un archivo para ahora usarlos contrar hascat

![[Pasted image 20261026114540.png]]

![[Pasted image 20261026114650.png]]

Las crackeamos con exito, las 3 son las mismas, vamos a usar esta pass para desencriptar finalmente los vaults que conseguimos del main.yml

![[Pasted image 20261026120546.png]]
![[Pasted image 20261026120525.png]]

Creds conseguidas: 
- svc_pwm
- pWm_@dm!N_!23
- DevT3st@123

Si las probamos en la configuracion de la web PWM vemos que pWm_@dm!N_!23 nos deja entrar:

![[Pasted image 20261026121452.png]]


Si nos ponemos a mirar vemos un LDAP Test de Conexion, esto tiene buena pinta encima podemos añadir valores o editarlos

![[Pasted image 20261026122207.png]]

Ponemos nuestra IP, nuestro puerto y ponemos solo ldap quitando el SSL

![[Pasted image 20261026122401.png]]
![[Pasted image 20261026122416.png]]

Hemos obtenido las claves de svc_ldap. Vamos a ver si tenemos conexion via WinRM

![[Pasted image 20261026122720.png]]
![[Pasted image 20261026123522.png]]

Para la escalada de privilegios tenemos varias opciones:

- Escalada interna mirando Winpeas
- Escalada por AD
- Escalada por ADCS que todavia no hemos mirado y podemos ver si alguna plantilla tiene alguna vuln ESC 


Vamos a ir con la de AD CS porque en el SMB vimos que seguramente hubiese AD CS y es rapido de verificar:

![[Pasted image 20261026123028.png]]![[Pasted image 20261026123048.png]]

Efectivamente tenemos una vuln ESC1en la plantilla CorpVPN. Este ESC no permite a un usuario o equipo del dominio obtener un certificado para autenticarse como otra entidad. Podriamos usarla para conseguir el certificado de un Domain Admin

En la plantilla pone que es para Computers accounts, Domain Admins o Enterprise Admins:

![[Pasted image 20261026123432.png]]

svc_ldap vimos que no pertenecia a ninguno de estos grupos pero si vimos que tiene el priv: SeMachineAccountPrivilege

Vamos a crear una cuenta maquina gracias a ese priv para luego usarala y pedir el certificado de una cuenta de administrador de dominio

![[Pasted image 20261026124212.png]]

HTB$:Password1!

Pedimos el certificado y con exito conseguimos el .pfx de administrator

![[Pasted image 20261026124521.png]]

Lo siguiente es pedir un TGT de administrator usando el pfx

![[Pasted image 20261026124750.png]]

Me da error Kerberos diciendo que el KDC no soporta el padata type, es decir no se puede usar PKINIT

Otra opcion es loguearnos con un ldap-shell

![[Pasted image 20261026125309.png]]

Desde aqui podemos hacer muchas cosas. Vamos a cambiar la pass de nuestra cuenta administrator y nos conectamos via Winrm

![[Pasted image 20261026125415.png]]![[Pasted image 20261026125528.png]]