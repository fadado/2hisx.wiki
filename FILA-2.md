1.  Los administradores de hosts notifican al administrador master file (Jorge) por telefono **93 658 84 85** o email `jorgepastor@host.com` en horario laboral la ip que quieres añadir y modificar al archivo host con su respectivo domain name.
    
2.  Jorge modifica el archivo general con los nuevos cambios.
    
3.  Jorge notifica por correo que hay una nueva actualización y lo cuelga en un ftp público en la ip `10.20.30.40` usuario `anonymous` el archivo `hosts.txt`.
    
4.  Para finalizar el administrador de host tiene que fusionar el archivo descargado con el local

```bash
cat hosts.txt /etc/hosts | sort -u > /etc/hosts
```