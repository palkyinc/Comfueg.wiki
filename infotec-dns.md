# DNS server

### Destinatarios: Usuarios con rol de Admin
### Tiempo de lectura: 3 min
#### Escenario
Antenas clientes o routers reciben una configuración de DNS cuando reciben la IP. ¿Como se puede cambiar?

## Introducción
Cuando una antena cliente se asocia al panel los gateways funcionan como DHCP servers. Debido a que los gateway funcionan con Hopspot para cumplimentar con la funcionalidad de poder deshabilitar la navegación de una antena cliente y redigirlo a un portal cautivo en caso de Mora; el puerto 53 de consultas DNS se encuentra bloqueado. Para poder salvar esta situación es que se utiliza un servidor DNS externo a los gateways. El servidor DNS se encuentra en un contenedor Docker dentro del servidor de Slam. 
La configuración de DNS server indicará a los clientes a que servidor DNS deben hacer las consultas.
Esta Configuración se hace individualmente en cada DHCP server de cada gateway. 

## Configuración

1.  Dirigirse a Datos/Dispositivos. 
2.  Buscar colocando Gatreway en el campo de SSID. 
3.  Del lado derecho, entre los iconos de acciones, aparece un icono de "DNS servers", hacer click. 
4.  Se prodrá ver la lista de servidores DNS. Al lado de cada entrada se verá la cesta para eliminar la entrada. Borrar la entrada implica borrar la configuración del Gateway. 
5.  Abajo se encuentra campo de entrada para ingresar el IP de un nuevo servidor. Por defecto se configurar sin ninguna programación adicional, pero existen dos opciones adicionales: 
    - Pass Through: Habilita el paso puerto 53 a traves del gateway para servidor indicado. 
    - External: Habilita el paso del puerto 53 para cualquier cliente Autorizado en el Gateway. 
6.  La lista de servidores coincide con el orden de los servidores DNS al que consultarán los clientes. 

Actualizado el 30-May-24
