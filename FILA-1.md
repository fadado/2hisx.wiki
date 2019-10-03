# PRÁCTICA INTERNET ABANS DE DNS

### Autores:
> Miguel Amorós  
> Walid El Harrak  
> Jordi Quirós  
> Pere Canet  
> Adrián Quintero  

- Para esta práctica utilizaremos dos ficheros:
  + __HOSTS.TXT__
  + __LOCAL.TXT__

- Nuestro fichero MF(_Master File_) será el fichero __HOSTS.TXT__, que lo tendrá el administrador MF. En nuestro caso lo tendrá el host i03.

- En el fichero _LOCAL.TXT_ será donde localmente cada host añadiremos nuestra IP y FQDN, siguiendo las directrices de *hostname(7)*.

- Cada admin de host comunicará al admin MasterFile por teléfono 93 445 96 80 que tiene una nueva actualización para el `/etc/hosts`.

  + Cada admin de host en el fichero LOCAL.TXT tendrá apuntado su IP con su FQDN.
  + Ejemplo i05:  

   `10.200.243.205  miguel.barcelona.cat`

- El administrador MF se conectará con él mediante <u>SCP</u> para copiar su archivo LOCAL.TXT.
Después realizará los siguientes procesos:
  + Compará mediante un script su archivo con el archivo HOSTS.TXT
  + Actualizá el archivo con los nuevos cambios
  + Actualizará el fichero /etc/hosts
  + Contactará de nuevo con admin host para enviarle el nuevo /etc/hosts

