# Instructivo
### Destinatarios: Usuarios con rol de Supervisor y Técnico.
### Tiempo de Lectura: 5 min
### Reglas del Negocio: N/A.
### Funciones eliminadas: N/A

# Cambio de Panel

## Contexto

Se presenta alguna de las siguientes condiciones:  

+ Un contrato presenta niveles bajos de radioenlace por fuera de la banda de -60dB y -70dB.
+ Un contrato presenta radios en el mismo canal interfiriendo. Se opta por el cambio a otro panel el mismo nodo y no cambiar el canal en el panel.
+ Mudanza del contrato, un cambio de dirección probablemente incluye un cambio de Panel.

## Procedimiento

### Inicio
1. Dirigir la navegación a Internet / Contrato.  
2. Buscar contrato por apellido o Razón Social.  
3. Seleccionar el icono de Editar.  
4. A la derecha del cuadro de datos de Panel se encuentra el campo de selección de nuevo panel.  
5. Hacer click en "Cambiar" se producirá:  
    + Agrega Mac Address de antena cliente en el nuevo panel.
    + Se crea ticket de cambio de panel.
    + NOTA: EL cambio en la antena cliente se debe hacer de manera manual.

### Confirmar el cambio.
1. Si el cambio de antena cliente es exitoso, se debe dejar vencer el ticket, en el cierre se producirá:  
    + Borrado del Mac Addres de la antena cliente del panel anterior.
    + Se cerrará automaticamente el ticket.
    + NOTA: En caso de que el cambio no sea definitivo no dejar vencer el ticket porque la antena cliente quedará desasociada.  

### Revertir el cambio.
1. Si el cambio no funcionó, se debe cerrar el ticket manualmente. Esto producirá:  
    + Borrado del Mac Address de la antena cliente en el panel nuevo.
    + Se cerrará el ticket con los comentarios.
    + NOTA: En caso de que el cambio sea exitoso y no se cierra el ticket manualmente, la antena cliente quedará desasociada.


Actualizado el 30-Abr-25