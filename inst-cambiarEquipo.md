# Instructivo
### Destinatarios: Usuarios con rol de Supervisor y Técnico.
### Tiempo de Lectura: 5 min
### Reglas del Negocio: N/A.
### Funciones eliminadas: N/A
### Pre requisitos: Los Mac Address ha usar para cambio de equipo, deben haber sido cargados previamente en la seccion de equipos.

# Cambio de Equipo

## Contexto

Se presenta alguna de las siguientes condiciones:  

+ Un contrato presenta niveles bajos de radioenlace, por debajo de -70dB, en este caso, se presenta la necesidad de cambiar la antena cliente por una mas potente.
+ Problemas en funcionamiento que no se soluciona con ajustes, cambio de firmware o reorientción.
+ Mudanza del contrato, un cambio de dirección probablemente incluye un cambio de Equipo.

## Procedimiento

### Inicio
1. Dirigir la navegación a Internet / Contrato.  
2. Buscar contrato por apellido o Razón Social.  
3. Seleccionar el icono de Editar.  
4. A la derecha del cuadro de datos de Equipos se encuentra el campo ingresar el o los Mac Address a los cuales se cambiará el contrato.  
5. Hacer click en "Cambiar" se producirá:  
    + Elimina Mac Address de antena cliente antigua en panel.  
    + Agrega Mac Address de antena cliente nueva en panel.  
    + Elimina contrato completamente de Gateway (Mikrotik) con macaddress antiguo.    
    + Agrega contrato de Gateway (Mikrotik) con macaddress nuevo.  
    + Se crea y se cierra ticket de cambio de Equipo.  
    + NOTA: Antena cliente debe tener activada la opción DHCP Cliente en auto.  
    + NOTA2: Antena cliente debe tener configurarse panel y datos de manera manual.  

### Acciones segun tipo de contrato.
1. Si el tipo de tipo Standard se producirá:  
    + Cargará Mac Adrress de antena cliente en Panel.  
    + Configurá Mikrotik con MacAddress de antena cliente en todos los items.  

2. Si el tipo de tipo Antena + Router se producirá:  
    + Cargará Mac Adrress de Antena cliente en Panel.  
    + Configurá Mikrotik con MacAddress de antena cliente con:  
        + MacAddress de Antena cliente y Router clienteen DHCP Server  
        + MacAddress de Router cliente en Permiso de salida de internet.  
        + El control de ancho de banda se realizará con el IP del Router cliente.  
    + NOTA: Tanto Antena cliente como Router cliente deben tener activada la opción DHCP Cliente en auto. 
    + NOTA2: Antena cliente debe tener configurarse panel y datos de manera manual.  

1. Si el tipo de tipo Solo Router se producirá:  
    + No se cargará ningún Mac Address en Panel.  
    + Configurá Mikrotik con MacAddress de Router cliente en todos los items.  
    + NOTA: Router cliente debe tener activada la opción DHCP Cliente en auto.

### NOTAS

+ Se producirá un error en caso de dejar vacio el campo de mac address, si el contrato es de tipo Standard o Solo Router.  
+ Se producirá un error en caso de dejar vacio ambos campos de mac address, si el contrato es de tipo Antena + Router. Si se completa un campo de mac address y uno se deja en blanco, se realiza cambio en solo en el completado, el vacio se reprogramará el equipo ya cargado.  
+ En todos los casos si se completa el mac address con el mismo actual se reprogramará el contrato completo. La finalidad es poder solucionar problemas de programación tanto en panel como en mikrotik.

Actualizado el 9-Jun-25