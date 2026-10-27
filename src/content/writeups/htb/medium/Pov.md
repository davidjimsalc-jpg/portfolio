
Realizamos un escaneo de puertos

![[Pasted image 20261017104653.png]]

Solo vemos un puerto HTTP abierto con un IIS 10.0

![[Pasted image 20261017104737.png]]

Vamos primero a lanzar un fuzzing de directorios. No encontramos nada

![[Pasted image 20261017105021.png]]

Si miramos el codigo de la aplicacion nos encontramos con lo siguuiente:


![[Pasted image 20261017105013.png]]

Vamos a meterlo en /etc/hosts y miramos a ver que contiene

![[Pasted image 20261017105222.png]]

![[Pasted image 20261017105257.png]]

![[Pasted image 20261017105550.png]]

Es probable que la pagina tenga alguna de estas tecnologias

Si buscamos subdominios desde aqui no encontramos nada nuevo

![[Pasted image 20261017110905.png]]![[Pasted image 20261017110945.png]]

Tampoco encontramos directorios nuevos. Vamos a pasar a buscar recursos aspx (ya que es un IIS), txt, bak etc a ver si encontramos algo nuevo

![[Pasted image 20261017112439.png]]

Si nos metemos en contact no me llama mucho la atencion para un RCE pero mirando el codigo fuente de nuevo encontramos otro dominio

![[Pasted image 20261017112530.png]]![[Pasted image 20261017112544.png]]

![[Pasted image 20261017112558.png]]

Es igual que el de pov.htb asi que no nos entretenemos mucho por aqui. Realizamos otro fuzzing de directorios ahora a `http://dev.pov.htb/portfolio/assets/`

Tras muchos intentos de fuzzing de directorios no encontramos nada 

![[Pasted image 20261017130608.png]]![[Pasted image 20261017130615.png]]![[Pasted image 20261017130626.png]]

Volvemos hacia dev.pov.htb/portolio/contact.aspx donde encontramos un form

![[Pasted image 20261017131402.png]]

Lo mandamos al repeater y lo enviamos. Si nos fijamos en la respuesta test sigue apareciendo, por lo que el servidor lo esta incorporando al html tras el post

![[Pasted image 20261017131752.png]]

Si mandamos otro contenido en formato url encode con intentando hacer un XSS (`<b>test<b>`) vemos que el objeto se ha movido a `/default.aspx?aspxerrorpath=/portfolio/contact.aspx`

El parametro `aspxerrorpath` se suele usar en asp.net para indicar que esa ruta devolvio un error

Otra cosa que merecia la pena mirar era la descarga del CV:

![[Pasted image 20261017132755.png]]

![[Pasted image 20261017133444.png]]

Parece que funciona

![[Pasted image 20261017133639.png]]

Lo mismo, es muy probable que nos este eliminando los ../ vamos a probar tecnicas de evasion para intentar leer el web.config. Empezamos con un solo ....// encodeado con URL

![[Pasted image 20261017134101.png]]

Conseguido. Vemos algunas claves de validationKey y decryptionKey. Podemos ver si podemos modificar con esto el __VIEWSTATE y llegar a RCE mediante deserializacion ASP

ysoserial.net tiene un repo que permite generar payloads de deserializacion incluso los relacionados con ASP.NET Viewstate

Ejecutamos desde una mv Windows el siguiente comando

- Primero creamos un reverse shell Base64

![[Pasted image 20261017223222.png]]

- Despues desde Windows ejecutamos el ejecutable de ysoserial con los parametros bien puestos

![[Pasted image 20261017223313.png]]


- Abrimos un listener

![[Pasted image 20261017223326.png]]

- El churro que sale se lo pondremos como valor a ViewState y le damos a sent

![[Pasted image 20261017223351.png]]


![[Pasted image 20261017223411.png]]
![[Pasted image 20261017223423.png]]

Para la escalada no vemos nada en whoami /all. Vamos a conseguir la flag 

![[Pasted image 20261017223605.png]]

No encontramos la flag pero si un archivo xml

![[Pasted image 20261017223626.png]] 
Aqui vemos un archivo con credenciales  para conexion de alaading con la pass cifrada mediante Secure String. Vamos a desencriptarla

![[Pasted image 20261017223924.png]]

Nos pasamos Runas al Windows

![[Pasted image 20261017224401.png]]![[Pasted image 20261017224410.png]]

Lo ejecutamos para obtener una shell en contexto de alaading

![[Pasted image 20261017224649.png]]![[Pasted image 20261017224655.png]]

![[Pasted image 20261017224724.png]]

Obtenemos la flag

![[Pasted image 20261017224822.png]]

He visto que desde CMD teniamos SeDebugPrivilege pero disable, probamos a ver en powershell

![[Pasted image 20261017224902.png]]

Habilitado. Nos pasamos psgetsys.ps1:

![[Pasted image 20261017225100.png]]![[Pasted image 20261017225130.png]]

Ejecutamos tasklist y buscamos un proceso que sepamos que se ejecute como SYSTEM, como winlogon.exe con PID 544

![[Pasted image 20261017225243.png]]

No se que pasa pero me esta dando errores y puede que sea por la compilacion

![[Pasted image 20261017230334.png]]

Otra opcion es migrar una shell meterpreter desde msf

![[Pasted image 20261017230450.png]]![[Pasted image 20261017230523.png]]

Nos abrimos el listener multi/handler en msf

![[Pasted image 20261017230644.png]]![[Pasted image 20261017230649.png]]

Una vez obtenida buscamos el PID de winlogon y migramos a este

![[Pasted image 20261017230832.png]]

Obtenemos la flag

![[Pasted image 20261017230931.png]]