# Documento

### Destinatarios: Usuarios con rol de Admin, Supervisor, Técnico, Operador, Controller
### Tiempo de Lectura: 5 min.



Los datos se encuentran almacenados en la base de datos MySQL. La organización en su interior es de manera relacional, y esto significa que los datos se encuentran normalizados. Por ejemplo, los datos para construir una dirección son calle, altura, y ciudad. La calle y la ciudad son datos que pueden ser utilizados por otras direcciones, entonces dentro de la dirección no se guardará el nombre de la calle sino el numero ID que identifica a la calle elegida entre todas las calles, esto genera:
+ Evitar errores de tipeo de los nombres de calle
+ Al corregir el nombre de una calle, automaticamente se corrige para todas las direcciones que la usen.
+ Ahorro de espacio en la base de datos y mayor velocidad a la hora de acceder a los datos
+ Prohibición de borrado de una calle si está siendo usada en una dirección
+ Facilita las busquedas

Tomemos dos calles como ejemplo con los siguientes datos:
 + ID: 885, nombre: Comandante Luis Piedrabuena
 + ID: 723, nombre: Alférez Mackinlay

Dos ciudades con los siguientes datos:
 + ID: 1, nombre: Rio Grande
 + ID: 2, nombre: Usuhaia

La dirección: Piedrabuena 426, Rio Grande; se guardará en la base de datos de la siguiente manera:

+ [Campo 1] ID:2 (ID de la dirección)
+ [Campo 2] calle: 885 (ID de la calle)
+ [Campo 3] numero: 426
+ [Campo 4] ciudad: 1 (ID de la ciudad)

Esta es la manera de como los datos quedan Normalizados.
Supongamos que un operador tiene que cargar 20 direcciones con la calle "Comandante Luis Piedrabuena", es muy posible que comenta errores y no que escrita las 20 veces de manera correcta e iguales. Si luego, se quiere realizar una busqueda de todas las direcciones con la calle "Piedrabuena" las que no estan bien escritas no serán consideradas como coicidencias y se perderán resultados. Con datos normalizados simplemente se buscan todas direcciones donde la calle sea 885. Adicional es redunte escribir 20 veces el nombre de una calle.
___

## ¿Que datos están normalizados en SLAM?

Los datos Básicos, primitivos o que no dependen de otros registros para formarse son:
+ Antenas
+ Barrios
+ Calles
+ Ciudades
+ Códigos de área (Telefónicos)
+ Artículos
+ Sitios

El resto de los datos utilizan estos datos basicos para formarse, por ejemplo:
+ Direcciones necesita de: **Calles, barrios y ciudades.**
+ Equipo de: **Artículos y antenas.**
+ Dispositivos de: **Equipos y sitios.**
+ Clientes de: **Codigos de área**
+ Planes de: **Dispositivos**
+ Contratos de: **Clientes, direcciones, equipos, dispositivos, planes**

Así es que para cargar un nuevo contrato se necesita tener al Cliente previamente cargado en la tabla de clientes, lo mismo que la dirección, el equipo, el panel (dispositivo) y el plan.

Actualizado el 7-May-24
