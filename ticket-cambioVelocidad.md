# Tickets
### Destinatarios: Usuarios con rol de Admin, Supervisor, Técnico, Operador, Controller
### Tiempo de Lectura: 10 min
### Reglas del Negocio:
1. Cambio definitivo: cliente informado de los costos de abono y acepta que el cambio sea permanente.
2. Cambio a prueba: se le ofrece al cliente una prueba a un abono de velocidad superior por siete dias sin cargo. Al finalizar la prueba, si el cliente acepta se pasa a cambio definitivo, si no acepta se devuelve a la velocidad original.
### Funciones eliminadas:
1. Titulo "Cambio de velocidad" en la creación de ticket.
2. Cambiar la velocidad desde editar contrato.

# Cambio de Velocidad

## Procedimiento:

### Creación

1. Dirigir la navegación a Administración de Contratos.
2. Buscar contrato por apellido de cliente.
3. En la columna acciones seleccionar el icono de "Cambio de velocidad". ![Alt Tex](images/dashboard_speed_icon.png "Icono de velocidad.")
4. Seleccionar usuario asignado.
    + En caso de que el cambio sea a prueba y pendiente de aprobación por parte del cliente, el usuario asignado debe ser quién hace el segimiento.
    + En caso de definitivo debe colocarse uno mismo, es decir, el usuario creador como usuario asignado.
5. Seleccionar Plan al cual se cambiará el contrato.
6. seleccionar alguna de estas dos opciones:
    + "A prueba": Se pasará a la velocidad seleccionada por siete días.
    + "Definitivo": Se pasará a la velocidad seleccionada y se cerrará el ticket.
7. Seleccionar usuarios en seguimiento en caso de ser necesario.
8. Seleccionar "Crear".
9. Slam cambiará a continuación la velocidad del contrato automáticamente, sin intervención adicional de un Técnico.  

### Actualización

1. Dirigir la navegacion a Administración de Contratos.
2. Buscar contrato por apellido de cliente.
3. En la columna acciones seleccionar el icono de "Cambio de velocidad". ![Alt Tex](images/dashboard_speed_icon.png "Icono de velocidad.").
4. Opciones:
    + "A prueba": Se cambiará la velocidad nuevamente a otra velocidad a prueba.
    + "Definitivo": Se cerrará el ticket sin producir ningún cambio en la velocidad en el contrato.
    + "Volver a velocidad Original": La prueba finaliza sin cambios en la velocidad, volviendola a la original contratada, por no aceptar el cliente el cambio.
5. Seleccionar "Modificar".

### Cierre automático  
Pasados los 7 dias sin prducirse cambios o novedades, Slam cerrará el ticket y devolverá la velocidad original al contrato.

Actualizado el 23-Sep-24