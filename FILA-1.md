# PRÁCTICA INTERNET ANTES DE DNS

## Autores:

+ Miguel Amorós
+ Walid El Harrak
+ Jordi Quirós
+ Pere Canet
+ Adrià Quintero

Para esta práctica utilizaremos dos ficheros:
  + _HOSTS.TXT_
  + _LOCAL.TXT_

Nuestro fichero MF(_Master File_) será el fichero _HOSTS.TXT_, que lo tendrá el administrador MF. En nuestro caso lo tendrá el host i03.

En el fichero _LOCAL.TXT_ será donde localmente cada host añadiremos nuestra IP y FQDN, siguiendo las directrices de *hostname(7)*.

Cada admin de host comunicará al admin MasterFile por teléfono (93 445 96 80) que tiene una nueva actualización para el fichero _/etc/hosts_.

Cada admin de host en el fichero _LOCAL.TXT_ tendrá apuntado su IP con su FQDN.

Ejemplo i05: 

    10.200.243.205  miguel.barcelona.cat

El administrador MF se conectará con él mediante SCP para copiar su archivo _LOCAL.TXT_.
Después realizará los siguientes procesos:

  1. Comparará mediante un script su archivo con el archivo _HOSTS.TXT_
  1. Actualizá el archivo con los nuevos cambios
  1. Actualizará el fichero _/etc/hosts_
  1. Contactará de nuevo con admin host para enviarle el nuevo _/etc/hosts_
