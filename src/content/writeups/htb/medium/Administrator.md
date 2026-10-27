
---
title: Administrator
platform: HTB
difficulty: Medium
summary: Enumeración, acceso inicial y escalada de privilegios.
categories:
  - Pentesting
tags:
  - Linux
  - Nmap
date: 2026-10-27
draft: false

---

Aquí empieza el writeup...

Tenemos credenciales de inicio--> Olivia:ichliebedich

Realizamos un escaneo de puertos inicial

![[Pasted image 20261022193035.png]]

Vemos puertos tipicos de AD y de un DC como Kerberos, LDAP, SMB, RPC, WinRm, FTP o SMB directamente. Tambien podemos usar bloodhound en el dominio y ver rutas desde ahi

Lo primero va a ser meter el dominio administrator.htb en /etc/hosts

![[Pasted image 20261022193258.png]]

Vamos a probar nuestras creds con netexec a ver si podemos autenticarnos al SMB con creds de  dominio y vemos que si

![[Pasted image 20261022193426.png]]

Si probamos al ftp vemos que no

![[Pasted image 20261022193512.png]]

Vamos a enumerar los shares

![[Pasted image 20261022193548.png]]

A priori no vemos nada interesante, si vemos que no conseguimos nada por otro lado podriamos mirar el NETLOGON y SYSVOL

Por ahora vamos a usar bloodhound a ver si encontramos rutas de acceso por ahi

Primero necesitamos el nombre del DC, vamos a verlo en los registros DNS

![[Pasted image 20261022194104.png]]
![[Pasted image 20261022194920.png]]

Ahora usaremos bloodhound.py

![[Pasted image 20261022194130.png]]

![[Pasted image 20261022194322.png]]![[Pasted image 20261022194427.png]]

Al ver esto la ruta que se me pasa por la cabeza sabiendo que no hemos sido capaces de acceder al FTP y viendo el nombre del grupo "SHARE MODERATORS" supongo que al llegar a obtener control sobre benjamin tendremos acceso a ese FTP y desde ahi podremos seguir movimiendonos

Cambiamos la pass de los dos usuarios usando nuestros privs de GenericAll y luego de ForceChangePassword

![[Pasted image 20261022195208.png]]

Probamos con netexec y benjamin si ahora tenemos acceso ftp

![[Pasted image 20261022195315.png]]

Tenemos acceso:

![[Pasted image 20261022195430.png]]

Tras recuperar el .psafe3 primero lo vamos a convertir en formato que john lo entienda e intentamos crackearlo

![[Pasted image 20261022195618.png]]

Lo abrimos con la pass que hemos recuperado (tekieromucho):

![[Pasted image 20261022195824.png]]![[Pasted image 20261022195903.png]]

Vamos a mirar en bloodhound a ver con cual tenemos una ruta clara para seguir

![[Pasted image 20261022200041.png]]


Emily es la unica que nos permite movernos lateralmente

Si miramos a ethan vemos que podemos usarlo para hacer un DCSync del dominio

![[Pasted image 20261022200158.png]]

Vamos hacer Keberoast contra Ethan, primero podemos mirar si tiene SPN pero tiene pinta de que no. Si no tiene le modificamos sus atributos para ponerle uno y despues pedir un ticket TGS a su nombre

![[Pasted image 20261022200711.png]]

No tiene, le creamos uno gracias a GenericWrites

![[Pasted image 20261022201237.png]]

Ahora lo pedimos (tenemos que sincronizarnos con DC para que no falle Kerberos):

![[Pasted image 20261022201305.png]]

Crackeamos offline:

![[Pasted image 20261022201400.png]]![[Pasted image 20261022201406.png]]

ethan:limpbizkit

Vamos con el DCSync para obtener creds mediante secretsdump

![[Pasted image 20261022201548.png]]

Nos conectamos via PtH y obtenemos las dos flags

![[Pasted image 20261022201721.png]]![[Pasted image 20261022201727.png]]