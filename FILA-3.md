# Autors  
+ Adrian Narvaez  
+ Sergi Iserte  
+ Gustavo Tello

Document pel grup  de la fila 3.

# Internet sense DNS
### Distribució dels rols:  
+ i18 ADM HOST
+ i13 ADM HOST
+ i17 ADM MF


1. El i18 notifica la seva IP (10.200.243.218) via correu al ADM MF.  
2. l i13 notifica la seva IP (10.200.243.213) via correu al ADM MF.  
3. Un cop rebudes les dues IP's, el ADM MF actualitza el fitxer HOSTS.TXT per scp.  

__En el cas d'un nou usuari, s'hauria de notificar al ADM MF del nou host. I aquest l'afegiria al MF.txt i a traves de scp ho actualitzaria a la resta de hosts.__  

__Condicions dels registres:__  
+ Format dels registres: [ip] FQDN[...] [alias]
+ Un registre no pot estar repetit al MF.txt, si un client solicita un domini ja existent al nostre MF.txt li notificarem que ha de modificar el seu domini.

__Exemple local.txt:__  
10.200.243.217  i17.escoladeltreball.org


__Exemple MF.txt actualitzat:__  
10.200.243.213  i13.escoladeltreball.org  
10.200.243.214  i14.escoladeltreball.org  
10.200.243.215  i15.escoladeltreball.org  
10.200.243.216  i16.escoladeltreball.org  
10.200.243.217  i17.escoladeltreball.org  
10.200.243.218  i18.escoladeltreball.org  








