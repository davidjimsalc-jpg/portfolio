
Realizamos un primer escaneo de puertos sobre el objetivo

![[Pasted image 20261016082638.png]]

Vemos algunos puertos pero el que mas me llama la atencion es el 80 con un nginx 1.14.2

![[Pasted image 20261016082837.png]]

Vemos una opcion de enviar un email y veiamos un smtp tambien pero no es la ruta que mas me llama la atencion por ahora. Igualmente voy a hacer un test y usando burp y viendo la peticion que enviamos de prueba

![[Pasted image 20261016083047.png]]

Nada nos saca del alcance hacia una pagina externa. Vamos a hacer un fuzzing de directorios inicial

![[Pasted image 20261016083224.png]]

No encontramos nada, he mirado mientras exploits de la version del nginx y parece haber varios y el que mas me llama la atencion es este cve "https://github.com/moften/CVE-2019-20372"


![[Pasted image 20261016085641.png]]![[Pasted image 20261016085650.png]]

No funciona. Vamos ahora a tocar el DNS a ver si encontramos cositas. Primero quiero ver el dominio

![[Pasted image 20261016090932.png]]

Lo meto en /etc/hosts

![[Pasted image 20261016091018.png]]

Vamos a probar con un vhosts pero sobre todo, ya que tenemos el dns a hacer una transferencia de zona a ver si encontramos mas subdominios

![[Pasted image 20261016091445.png]]

Por aqui parece que no encontramos nada, pero al hacer una transferencia de zona si encontramos un nuevo subdominio

![[Pasted image 20261016091524.png]]

Si lo visitamos vemos un panel de login

![[Pasted image 20261016091538.png]]

Vamos a capturar una request de testeo para ver que parametros y como se pasa el POST

![[Pasted image 20261016091734.png]]
![[Pasted image 20261016092656.png]]

![[Pasted image 20261016091747.png]]

Vemos campos `username` y `password` y una respuesta fallida sobre /ajax.php?action=login. La respuesta no se incorrecta no se da en la respuesta del ajax.php, hay que tener cuidado, ajax nos devuelve un 200 OK.  Podemos probar fuerza bruta a ver poniendo como `F=3` que es lo que sale al tener un login fallido en ajax

![[Pasted image 20261016092309.png]]

Encontramos unas creds, pero son falsos positivos. Vamos a buscar mas directorios o archivos

![[Pasted image 20261016094041.png]]

Las mas interasantes:

![[Pasted image 20261016094406.png]]![[Pasted image 20261016094415.png]]![[Pasted image 20261016094423.png]]

Si miramos el codigo de la pagina users.php vemos lo siguiente:

![[Pasted image 20261016095142.png]]

Un script que si damos click a new-user nos enviaria a manage_user.php, el caso es que no funciona pero si podemos visitar este archivo

Como se ve el archivo no tiene un boton de sumbit 

![[Pasted image 20261016094804.png]]

Si miramos el codigo fuente otra vez vemos un script y vemos que se envia como peticion ajax por lo que podemos enviar una con un usuario inventado

Le ponemos type 1 para que sea administrador


![[Pasted image 20261016095518.png]]

![[Pasted image 20261016095545.png]]

Otra cosa que me ocurre al ver este contenido de users.php:

![[Pasted image 20261016100031.png]]

Vemos ahi el id de administrator que es `data-id=1` podemos probar a hacer un GET a ?id=1 sobre manage_users para ver si podemos editarlo

![[Pasted image 20261016100226.png]]

Nos salen los campos rellenados con ese usuario pero no lo puedo ver directamente. Si miramos el codigo fuente esta en texto claro

![[Pasted image 20261016100309.png]]


Enemigosss:SuperGucciRainbowCake

Estamos dentro
![[Pasted image 20261016100626.png]]![[Pasted image 20261016100406.png]]

No encontramos informacion expuesta ni subida de archivos pero si el parametro GET ?page=archivo. Tras probar LFI de muchas maneras no encontramos nada

Mucha busqueda en este subdominio y no encontramos nada, parece un rabbit hole. Sabiendo que existe el subdominio `preprod-payroll.trick.htb` podemos intentar identificar otros con el patron `preprod-FUZZ.trick.htb`

![[Pasted image 20261016110409.png]]

Hemos encontrado ahora `preprod-marketing` vamos a meterlo en /etc/hosts y seguir mirando

![[Pasted image 20261016110448.png]]![[Pasted image 20261016110529.png]]

Tras navegar un poco, no encontramos nada que nos pueda dar RCE pero si encontramos otra vez el parametro ?page= que ahora parece mas susceptible a LFI porque esta cogiendo .htmls

![[Pasted image 20261016110632.png]]

Vamos a capturar una peticion con Burp para pasarlo al repeater y hacer algunas pruebas desde ahi

Tras hacer un poco de LFI simplemente con la evasion de ....// conseguimos LFI

![[Pasted image 20261016110930.png]]

Ademas ya vemos un usuario que tiene sesion interactiva en el sistema

![[Pasted image 20261016110957.png]]

Conseguimos su id_rsa

![[Pasted image 20261016111129.png]]

Nos conectamos y conseguimos la primera flag

![[Pasted image 20261016111313.png]]
![[Pasted image 20261016112329.png]]

	Somos del grupo security

Vemos nuestros privs sudo

![[Pasted image 20261016111506.png]]

Una busqueda rapida de escalada de privs con este comando nos indica que si hay rutas de escalada

1. Miramos dentro del directorio del ejecutable, buscamos directorios o archivos que podamos escribir y miramos los permisos completos de los archivos donde configuracion

![[Pasted image 20261016112153.png]]

	Como se ve en action.d tenemos permisos w

2. Tambien miramos los privs del script que podemos ejecutar como sudo y lo estudiamos para ver que hace

![[Pasted image 20261016112530.png]]

	Vemos que no tenemos permisos de escritura. Vemos en la descripcion que dice que es un demonio que escanea los archivos de logs para banear posibles ataques

	Otra cosa que vemos es que el script usa fail-client como root de forma predeterminada, asi que ya hemos confirmado que se ejecuta como root

Miramos la configuracion de `fail2ban-client` donde podemos ver que se protege al `sshd` con umbral de 5 fallos en una ventana de 10s y con una duracion de bloqueo de 10s. Para gestionar los bloqueos usa `iptables-multiport`

![[Pasted image 20261016115405.png]]
![[Pasted image 20261016115414.png]]

Como hemos visto que ejecuta `iptables-multiport` para gestionar los bloqueos, miramos y editamos su configuracion. Para poder modificarla, primero tenemos que conseguir que sea de nuestra propiedad. Como tenemos permisos de escritura en `action.d` podemos crear una copia y luego copiar esta para que el usuario sea michael y no root. Le ponemos ahora los permisos de escritura y lectura

![[Pasted image 20261016114643.png]]

Al entrar vemos que el actionban usa iptables (firewall) asociado al jail de fail2ban (seria el sshd segun hemos visto en la configuracion de fail2ban) indicando que los paquetes de la IP origen (-s IP) seran bloqueados (-j blocktype) 

![[Pasted image 20261016114709.png]]

Cambiamos esto por una reverse shell basica que cuando nos banee nos la envie a nuestro listener

![[Pasted image 20261016114807.png]]

Comprobamos otra vez la configuracion de fail2ban y vemos que ahora en actionban realiza en comando de `nc` hacia nuestra ip

![[Pasted image 20261016121516.png]]

Realizamos fallos en la autenticacion ssh hasta que salte el ban y obtenemos la shell root

![[Pasted image 20261016122011.png]]

![[Pasted image 20261016122038.png]]

