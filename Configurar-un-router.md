### Entra a la terminal del dispositivo que se encuentre conectado al switch por un cable de consola
**Para configurar el switch necesitas entrar al modo privilegiado con el comando:**
_->enable_

**Entra al modo de configuración global con el comando:**
_->configure terminal_

**Evitar que se traduzca algo como hostnames**
_->Switch(config)#no ip domain-lookup_

**Cambiar el nombre al Switch:**
_->Switch(config)#hostname `Nombre`_

**Añadir mensaje del día:**
_->R1(config)#banner motd # `Mensaje` #_

R1(config)#line console 0
R1(config-line)#password cisco
R1(config-line)#login
R1(config-line)#exit
R1(config)#line vty 0 4
R1(config-line)#password cisco
R1(config-line)#login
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

