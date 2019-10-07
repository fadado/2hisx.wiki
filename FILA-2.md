**Autores:**
* Marc Gómez
* Jorge Pastor
* Pau Martin
* Sergi Castellà

**Explicación:**

1. Los administradores de hosts notifican al administrador master file (Jorge) por telefono **93 658 84 85** o email `jorgepastor@host.com` en horario laboral la ip que quieres añadir y modificar al archivo host con su respectivo domain name.
2. Jorge modifica el archivo general con los nuevos cambios.
3. Jorge notifica por correo que hay una nueva actualización y lo cuelga en un ftp público en la ip `10.20.30.40` usuario `anonymous` el archivo `hosts.txt`.
4. Para finalizar el administrador de host tiene que fusionar el archivo descargado con el local

```bash
cat hosts.txt /etc/hosts | sort -u > /etc/hosts
```



**Condiciones para solicitar un registro:**  

- El domain name solicitado no puede estar repetido en el archivo `hosts.txt` mas reciente, si se solicita el mismo domain name mas de una vez se dará prioridad al primero y se informara a los posteriores que actualices su solicitud.
- No se permiten alias.
- El domain name se tiene que registrar con ruta completa. Ejemplo: `www.mydomain.org` , se aceptan subdominios siempre que sean del mismo autor.
- El registro que insertamos en el archivo `hosts.txt` son con la siguiente sintaxis:

```bash
<ip>	www.mydomain.org	mydomain.org
```
**Anexo**

*Ejemplo hosts.txt:*

10.200.243.212 www.websergi.com  
10.200.243.210 www.servpau.es  
10.200.243.209 www.jorgeweb.com  
10.200.243.208 www.marcserv.com  

**Cómo** obtener el fichero hosts.txt, mediante *ssh*:

```
\# scp anonymous@10.200.243.209://home/anonymous/hosts.txt .

The authenticity of host '10.200.243.209 (10.200.243.209)' can't be established.
ECDSA key fingerprint is SHA256:aLzG....
ECDSA key fingerprint is MD5:58:....  
Are you sure you want to continue connecting (yes/no)? yes  
  
Warning: Permanently added '10.200.243.209' (ECDSA) to the list of known hosts.
anonymous@10.200.243.209's password: 
hosts.txt                                       100%  158   220.3KB/s   00:00    
\# ls  
hosts.txt
```

