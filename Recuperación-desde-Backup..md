
#### Escenario: Este documento aplica para los casos de contingencia del servidor de SLAM por desastre total de la información.
#### Destinatarios: Usuarios con rol de Admin, Supervisor, Técnico, Operador, Controller
#### Tiempo de recuperación con los Prerrequitos cumplidos: 45min.
___

## Prerrequisitos

- Computadora/servidor con monitor y teclado, conectado a la red nodos (VLAN 400).
- [Alpine Linux](https://dl-cdn.alpinelinux.org/alpine/v3.12/releases/x86_64/alpine-extended-3.12.0-x86_64.iso) instalable. CD, DVD o pendrive. Para crear la unidad booteable utilizar [Rufus](https://rufus.ie/es/).
- Conexión a internet de la computadora/servidor, por lo cual debe tener cargado el mac address del nuevo servidor en todos los Mikrotiks.
- [Putty](https://the.earth.li/~sgtatham/putty/0.76/w64/putty-64bit-0.76-installer.msi) instalado en PC de Administración.
- Piedrabuena0426
___

## Instalación Alpine
1.  Bootear desde medio removible con el Alpine Linux. Loguearse con el usuario: `root`
2.  Correr: `setup-alpine`
3.  Select Keyboard: `latam`, variante: `latam`
4.  LocalHost: `alpine-slam`, DCP: `dcp-alpine-slam`
5.  Inicializar eth0: `enter`
6.  IP: `10.10.0.245`
7.  Netmask: `255.255.0.0`
8.  Gateway: `10.10.0.20`
9.  Si existen mas interfaces seleccionar: `done` y luego: `no`
10. DNS domain name: `enter`
11. DNS nameserver: `10.10.0.20`
12.  Ingresar Password. 
> **NOTA: el password será el del usuario root. Anotarlo de manera clara y guardarlo en un lugar seguro.**
13. Timezone: `America`
14. Sub_timezone: `Buenos_Aires`
15. Proxy URL: `enter`
16. NTP client: `enter`
17. Enter mirror number: `r`
18. Which SSH server: `enter`
19. Which disk: `sda`
20. How would you like use it?: `sys`
> **NOTA: si se realizan preguntas ***"Proceed anyway?"*** responder con `y` y `enter`.**  
21. Retirar el disco/pendrive de instalación. Tipear `reboot` y `enter`
___

## Descargar proyecto
22. Ingresar con `root` y contraseña seteada en el punto 12.
23. Crear la carpeta y descargar el proyecto. Tipear cada uno de los comandos en orden y luego dar `enter`:
> `mkdir /media/proyectos`  
> `cd /media/proyectos`  
> `apk add git`  
> `git clone https://github.com/palkyinc/Comfueg.git`  
> `chmod -Rf ugo+rw Comfueg`  
___

## Habilitar ssh y crear usuario "soporte" para acceso.
24. `cd Comfueg/docker`
25. `sh install-ssh.sh`
> **NOTA: Cuando lo solicite, escribir password para el usuario "soporte". Mantenerla segura y a resguardo.**
26. Pasos para la comprobación de que funcionan los permisos sudo:
> a. Iniciar conexión con Putty (IP 10.10.0.245 puerto 2233)  
> b. Login con las credenciales de soporte (punto 25).  
> c. Correr el siguiente comando: `sudo apk update`  
> d. Solicitará que se ingrese la contraseña sudo que la misma de soporte (punto 25).  
> e. Si corre sin ningún error de sudo que es que todo está OK.  
#### Importante:  
> * **A partir de ahora todo se puede trabajar a través de PuTTY. No usar mas la consola con teclado y monitor. Ventaja adicional, se puede hacer copia y pega en la consola PuTTy. Para pegar en Putty se debe utilizar "shift" + "INS".**  
> * **El usuario root no tiene permisos para conectarse por PuTTy, solo por consola. Al conectarse por Putty se deberá usar el usuario soporte.**  
___

## Habilitar Firewall
27. `sudo sh /media/proyectos/Comfueg/docker/install-awall.sh`
> **NOTA: Presionar `enter` cuando solicite ***"Press RETURN"*** para la configuración inicial.**  
> **NOTA2: Al finalizar el script reinicia automáticamente el server. Confirmar mediante un ping.**  
28. Luego del reboot loguearse nuevamente con Putty.

## Crear las imagenes y contenedores de Docker
29. `cd /media/proyectos/Comfueg/docker`
30. `sudo sh install-dockerfile.sh`
> **NOTA: tarda bastante dependiendo de la conexión de internet.**
___

## Inicializar Base de datos.
31. `sudo sh mysql.sh`
> **NOTA: Al observar la línea: ***"ready for connections. Version: '8.0.25'  socket: '/var/run/mysqld/mysqld.sock'  port: 3306  MySQL Community Server - GPL."*** Continuar con el punto 32.**
32. Abrir otra ventana con Putty.
33. `cd /media/proyectos/Comfueg/docker`
34. `sudo sh mysql2.sh`
35. Cuando finaliza el punto 34 tipear `exit` y luego `enter` en la segunda ventana.
___

## Descargar backup de la nube y restaurar Archivos y bases de datos.
36. `sudo docker-compose up -d`
37. `sudo unzip -P TuClave rclone.zip -d rclone/`
> **NOTA: Reemplazar TuClave por la password.**
38. `sudo docker exec -it slam-php-apache sh`
39. `cd app`
40. `composer update`
41. `php artisan palky:syncGdrive DOWN`
42. `ls storage/app/Comfueg-SLAM/`
43. `php artisan palky:restoreBkpSlam -f NombreDelArchivo.zip`
> **NOTA: Reemplazar ***"NombreDelArchivo.zip"*** con el archivo mas nuevo de los listados en el punto 42.**  
44. `chmod -Rf ugo+rw /app`
45. Dirigirse a `https://intranet.comfueg:9082`, loguearse con
> usuario: admincf  
> contraseña: @dmiN1234
46. Abrir la sección de "Settings" (engranajes) y luego a "Database Backup"
47. Seleccionar el backup mas nuevo de la lista y hacer click en restore.
48. La aplicación se cerrará luego de la restauración de la base de datos. Loguearse nuevamente con las siguientes credenciales:
> usuario: solover  
> contraseña: Comfueg0426@  
Confirmar que se restauró la base de datos correctamente observando paneles y PTPs online.

Fin de documento.

Actualizado el 7-May-24
