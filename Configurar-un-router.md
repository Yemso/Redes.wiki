### Entra a la terminal del dispositivo que se encuentre conectado al switch por un cable de consola
**Para configurar el switch necesitas entrar al modo privilegiado con el comando:**
->_enable_

**Entra al modo de configuración global con el comando:**
->_configure terminal_

**Evitar que se traduzca algo como hostnames**
->Switch(config)#_no ip domain-lookup_

**Cambiar el nombre al Switch:**
->Switch(config)#_hostname `Nombre`_

**Añadir mensaje del día:**
->R1(config)#_banner motd # `Mensaje` #_
(**motd** stands for **m**essage **o**f **t**he **d**ay)

**Entrar a la configuración de consola:**
->R1(config)#_line console 0_

**Establecer contraseña para acceder a consola:**
->R1(config-line)#_password `Contraseña`_

**Activar la solicitud de contraseña**
->R1(config-line)#_login_

**Entrar al modo de configuración del Virtual Teletype(vty):**
->R1(config)#_line vty 0 4_

(El vty se utiliza para acceder a dispositivos de forma remota, ponemos el 0 y el 4 ya que es el rango de lineas que queremos configurar simultaneamente, siendo este de la linea 0 a la linea 4)

**Establecer contraseña para acceder al dispositivo:**
->R1(config-line)#_password `Contraseña`_

**Activar la solicitud de contraseña:**
->R1(config-line)#_login_

R1(config-line)#transport input telnet
R1(config-line)#exit
R1(config)#enable secret class
R1(config)#interface gig0/0/0
R1(config-if)#ip address 192.168.1.1 255.255.255.0
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#exit
R1#copy running-config startup-config
Destination filename [startup-config]? 
Building configuration...

