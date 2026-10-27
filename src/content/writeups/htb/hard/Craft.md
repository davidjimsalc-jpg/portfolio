
Hacemos un escaneo de puertos inicial

![[Pasted image 20261027103312.png]]![[Pasted image 20261027103323.png]]![[Pasted image 20261027103330.png]]

Vemos multiples puertos y cosas a tener en cuenta:

- FTP con anonymous login donde vemos un kdbx
- DNS
- HTTP con IIS
- Kerberos
- LDAP
- SMB
- MSSQL Server 2018
- Dominio: redelegate.vl y DC: dc.redelegate.vl
- RPC
- RDP y WinRM

Lo primero, vamos a poner el dominio y DC en /etc/hosts

![[Pasted image 20261027103653.png]]

Vamos a conectarnos al FTP via anonimo y nos descargamos todo

![[Pasted image 20261027110203.png]]
![[Pasted image 20261027110225.png]]

Miramos primeros los txt. Aqui vemos que se usan pass debiles, privilegios excesivos, objetos que no se usan de AD y ACLs peligrosas

Ademas vemos lo que puede ser una pass: `SeasonYear!`

![[Pasted image 20261027103920.png]]

Ahora vamos a abrir el kdbx y si probamos la pass encontrada vemos que no funciona

![[Pasted image 20261027104415.png]]

Vamos a hacer fuerza bruta:
 
 - Extraemos el hash

![[Pasted image 20261027104602.png]]

- Lo crackeamos primero con rockyou


No lo conseguimos. Con las pistas que tenemos solo podemos pensar que la pass encontrada es simplemente una plantilla de pass `SeasonYear!`:

```
Summer2026!
Summer2025!
Summer2024!
Summer2023!
Summer2022!
Winter2026!
Winter2025!
Winter2024!
Winter2023!
Winter2022!
Fall2026!
Fall2025!
Fall2024!
Fall2023!
Fall2022!
Spring2026!
Spring2025!
Spring2024!
Spring2023!
Spring2022!
```

Probamos con esto:

![[Pasted image 20261027110259.png]]


Entramos:

![[Pasted image 20261027110422.png]]

![[Pasted image 20261027110455.png]]

Vemos varios usuarios. El que mas llama la atencion son FS01 Administrator y SQL Guest podemos usar el de SQL para ver si tenemos primero acceso al MSSQL

![[Pasted image 20261027110831.png]]

Funciona. Nos conectamos y vamos a ver las bases de datos:

![[Pasted image 20261027111001.png]]![[Pasted image 20261027111250.png]]

No vemos nada importante por aqui. Otra cosa que podemos intentar es enumerar usurios de dominio se puede hacer manual pero msf tenia un modulo que lo hace mas sencillo:

![[Pasted image 20261027111901.png]]

![[Pasted image 20261027111912.png]]

Me da un error por el metodo emty? en el modulo ubicado en /usr/share/metasploit-framework/modules/auxiliary/admin/mssql/mssql_enum_domain_accounts.rb

Tengo que modificarlo:

- Esto

![[Pasted image 20261027112333.png]]

- Lo sustituimos por:

![[Pasted image 20261027112417.png]]

Actualizamos y lanzamos

![[Pasted image 20261027112444.png]]

Los usuarios encontrados fueron:

```
REDELEGATE\Ryan.Cooper
REDELEGATE\sql_svc
REDELEGATE\Christine.Flanders
REDELEGATE\Marie.Curie
REDELEGATE\Helen.Frost
REDELEGATE\Michael.Pontiac
REDELEGATE\Mallory.Roberts
REDELEGATE\James.Dinkleberg
```

Vamos a volver a usar las pass de antes contra estos usuarios nuevos:

![[Pasted image 20261027113215.png]]

![[Pasted image 20261027113328.png]]![[Pasted image 20261027113334.png]]

Encontramos `Marie.Curie:Fall2024!`

Vamos a usar esto para ejecutar bloodhound:

![[Pasted image 20261027113606.png]]

Miramos marie curie y sus transitive object control:

![[Pasted image 20261027113746.png]]

![[Pasted image 20261027113815.png]]

Vale ahora mismo vemos una ruta clara de movimiento lateral usando a marie.curie para cambiar la pass de helen y tener acceso remoto a DC y generic all sobre FS01. Vamos a seguir mirando si hay escalada por aqui o tendremos que hacer otra cosa

No vemos nada mas hasta llegar a helen que tiene generic all sobre FS

Vamos con ello hasta ahi y veremos los privs que tiene:

- Cambiamos la pass de Helen.frost

![[Pasted image 20261027114613.png]]

- Nos conectamos via winrm

![[Pasted image 20261027114721.png]]

Si miramos sus privs, podemos ver `SeEnableDelegationPrivilege` 

![[Pasted image 20261027114742.png]]![[Pasted image 20261027115003.png]]

Con esto en mano vamos a hacer un Kerberos Constrained Delegation:

- Habilitamos TRUSTED_TO_AUTH_FOR_DELEGATION en FS01 pueda solicitar tickets Kerberos en nombre de un usuario aunque ese usuario no se haya autenticado mediante kerberos  

![[Pasted image 20261027122209.png]]

- Permitimos delegar la identidad de DC hacia el servicio de SMB (cifs) del propio DC usando la cuenta FS01 haciendo que FS01 pueda actuar en nombre de otro usuario

![[Pasted image 20261027122217.png]]

- Obtenemos el ticket ccache solicitando el ticket de dc usando el servicio SMB (cifs) del controlador de dominio desde FS01

![[Pasted image 20261027122234.png]]

- Exportamos el ccache para usarlo

![[Pasted image 20261027122241.png]]

- Obtenemos le hash de Administrator via secretsdump y obtenemos la flag

![[Pasted image 20261027122253.png]]