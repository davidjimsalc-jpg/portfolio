
![[Pasted image 20261015164916.png]]


Si entramos a la pagina principal del puerto 80 y buscamos algo como test vemos el error en la pagina web encontramos fallos de Microsoft SQL Server 2005 y su version que podria indicar vuln en sqli

![[Pasted image 20261015165341.png]]![[Pasted image 20261015165348.png]]

Si tratamos de capturar con burp la peticion al darle a search veremos que no se captura nada y es debido a que en realidad error.html esta devolviendo un PNG no es un mensaje real

![[Pasted image 20261015170532.png]]

Si hacemos fuzzing de directorios al 80 no encontramos nada

![[Pasted image 20261015170657.png]]

Vamos ahora a centrarnos en el 50000, si entramos a la raiz nos da un 404

![[Pasted image 20261015171243.png]]

Hacemos un fuzzing a ver si encontramos directorios
![[Pasted image 20261015171028.png]]

![[Pasted image 20261015171327.png]]![[Pasted image 20261015171336.png]]

Esta version es antigua y tiene muchas vulns. Una via potencial es encontrar el directorio script con una consola que permita escribir codigo en groovy y con un boton run

![[Pasted image 20261015171947.png]]![[Pasted image 20261015171954.png]]![[Pasted image 20261015172137.png]]

Ponemos un reverse shell en groovy teniendo un listener encendido:

![[Pasted image 20261015172351.png]]![[Pasted image 20261015173700.png]]

	El payload es de Payload all the things

![[Pasted image 20261015173747.png]]
![[Pasted image 20261015173815.png]]

Investigamos un poco en lo que tenemos acceso

![[Pasted image 20261015173955.png]]![[Pasted image 20261015174001.png]]

Intentamos crackearla offline

![[Pasted image 20261015174552.png]]



Mirando nuestros privs vemos SeImpersonatePrivilege

![[Pasted image 20261015174342.png]]

Antes conseguimos la flag user en C:\User\kohsuke\Desktop (al directorio Administrator no tenemos acceso aun)

![[Pasted image 20261015174506.png]]

Ahora queremos pasar PrinteSpoofer y nc pero no tenemos ni curl ni wget pero si tenemos SMB por lo que vamos a intentar pasarlos por ahi

![[Pasted image 20261015175030.png]]
![[Pasted image 20261015175021.png]]

![[Pasted image 20261015175209.png]]![[Pasted image 20261015175301.png]]


PrintSpoofer no me estaba dejando por temas de dependencias de librerias, asi que cargamos JuicyPotato

![[Pasted image 20261015181047.png]]

![[Pasted image 20261015182116.png]]

![[Pasted image 20261015182129.png]]

Vemos que la flag no esta donde normalmente deberia estar. Por la pista puede que este en un Alternate Data Stream que es una caracteristica de los archivos NTFS de Windows que permite almacenar informacion adicional dentro de un archivo pero sin que se vea al abrirlo de forma habitual

![[Pasted image 20261015183054.png]]

	Indicadores de que pudiese ser esto: las flags suelen estar en este directorio con el nombre root.txt, no existian archivos root.txt en el sistema, ya conocia estos archivos del EJPTv2

![[Pasted image 20261015183445.png]]

![[Pasted image 20261015182816.png]]![[Pasted image 20261015182821.png]]