
Hacemos un escaneo de puertos inicial

![[Pasted image 20261026144608.png]]

Vemos varias cosas. Vemos un SSH por el 22 y otro puerto SSH de Golang y un 443 donde vemos que el certificado nos dice que el commonName es craft.htb

Vamos a añadirlo a /etc/hosts

![[Pasted image 20261026144749.png]]

Si entramos al 443 vemos una pagina web

![[Pasted image 20261026144846.png]]

Dice que craft tiene como objetivo ser uno de los repositorios mas grandes accesibles via REST. En el futuro haran una app con interface para movil usando una REST API pero por ahora checkea su API

![[Pasted image 20261026145025.png]]

Estos dos botones nos redirigen hacia 2 subdominios que no somos capaces de resolver, por lo que los vamos a meter en el /etc/hosts

![[Pasted image 20261026145059.png]]![[Pasted image 20261026145107.png]]![[Pasted image 20261026145144.png]]

- api.craft.htb: vemos que nos dice algunos endpoints donde se realizan acciones de la api. Como validar el token de autorizaciones, crear el token de autenticacion entre otros

![[Pasted image 20261026145208.png]]

- gogs.craft.htb: aqui vemos una plataforma de selfthosted git service

![[Pasted image 20261026145349.png]]

Si vamos al explore vemos un repositorio donde se encuentra la api parece ser ademas de contener una notificacion en issues:

![[Pasted image 20261026145413.png]]![[Pasted image 20261026145425.png]]

Vamos a clonar esto en local para verlo mejor:

![[Pasted image 20261026145620.png]]

Miramos algunos endpoints para entender el funcionamiento del auth y brew

- auth: 
	- Para la autorizacion necesitaremos un token en forma de apikey que viene en el header en el campo X-Craft-Api-Token
	- Verifica que el user introducido sea el mismo que en la base de datos y lo mismo la pass
	- Si es correcto crea el token usando el user, el datetime y un secret
	- Si el tiken no es correcto o no esta nos devuelve un 403

![[Pasted image 20261026145834.png]]
![[Pasted image 20261026145853.png]]

- brew: 
	- Busca que el api sea el esperado
	- Devuelve una lista de brews cogiendola de la base de datos
	- Para hacer un post mira si el abv es mayor que uno y mira que el abv sea decimal, si es asi, crea un brew
		- No hay sanetizacion por lo que podriamos usar eval para que mediante python ejecutar codigo

![[Pasted image 20261026145931.png]]![[Pasted image 20261026145947.png]]

Si miramos el issue vemos lo que parece ser un token valido y una conversacion para sanetizar la entrada antes de llegar al DB

![[Pasted image 20261026151235.png]]


Por ultimo miramos test.py

![[Pasted image 20261026151731.png]]

Podemos modificar este de la siguiente forma:

- En auth tendremos que poner un username y token validos
- En abv el cual no esta sanetizado podremos meter un codigo reverse shell por ejemplo

Si miramos commits anteriores y vemos uno con un auth valido encontramos uno para dinesh:

![[Pasted image 20261026152633.png]]
![[Pasted image 20261026152622.png]]


Modificamos test.py para que contenga lo que queremos:

![[Pasted image 20261026153241.png]]

Ejecutamos test.py mientras tenemos un listener

![[Pasted image 20261026153318.png]]
![[Pasted image 20261026153257.png]]


No encontramos nada. SI miramos en / vemos .dockerenv por lo que podremos suponer que estamos en un contenedor:

![[Pasted image 20261026153538.png]]

Encontramos el script dbtest.py:

![[Pasted image 20261026153706.png]]
![[Pasted image 20261026153723.png]]

Como vemos los settings se cargan desde craft_api

![[Pasted image 20261026153847.png]]

Encontramos aqui las creds que usa el scritp para conectarse a la BBDD

Con esto podremos crear un nuevo script con la base de dbtest.py para ir consultando la base de datos

![[Pasted image 20261026154956.png]]

	Cambiamos la consulta SQL y cambiamos el fetchone a fetchall para que nos muestre todo

![[Pasted image 20261026154609.png]]![[Pasted image 20261026154647.png]]
![[Pasted image 20261026155056.png]]

Vamos ver todo de user cambiando el script de nuevo:

![[Pasted image 20261026155148.png]]

![[Pasted image 20261026155644.png]]

Solo me muestra una linea por lo que modificamos el script de nuevo

![[Pasted image 20261026155626.png]]![[Pasted image 20261026155732.png]]

Probamos a usarlas para ssh:

![[Pasted image 20261026160043.png]]

Con todos nos da denegado necesitamos publickey. Probamos a loguearnos entonces dentro de gogs y si tenemos exitos con gilfoyle

![[Pasted image 20261026160151.png]]

![[Pasted image 20261026160201.png]]

Entramos en el repositorio y donde vemos el directorio .ssh:

![[Pasted image 20261026160343.png]]![[Pasted image 20261026160427.png]]

Me copio todo el repositorio y usamos el id_rsa para autenticarnos como gilfoyle

![[Pasted image 20261026160635.png]]

![[Pasted image 20261026161210.png]]

Nos ha pedido una passphrase y usamos la pass del usuario que encontramos en la base de datos

![[Pasted image 20261026161403.png]]

SI miramos archivos ocultos vemos un vault-token

![[Pasted image 20261026161424.png]]

En el repositorio de este usuario teniamos un directorio llamado vault:

![[Pasted image 20261026161458.png]]![[Pasted image 20261026161510.png]]

Aqui podemos ver que secrets.sh:

- Activa el motor de secretos SSH de Vault
- Crea una configuracion llamada ssh/roles/root_otp
- key_type=otp: significa que genera una contraseña de un solo cada vez que intentemos conectarnos via vault
- El usuario defecto es root
- Permite solicitar OTP para cualquier dirección IPv4, según esta restricción de rol

Comprobamos que este vault funciona

![[Pasted image 20261026162246.png]]

Existe y lo usamos. Genera el otp que tendremos que copiar y pegar en el apartado password:

![[Pasted image 20261026162304.png]]
![[Pasted image 20261026162330.png]]