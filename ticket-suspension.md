# Tickets
### Destinatarios: Usuarios con rol de Admin, Supervisor, Técnico, Operador, Controller
### Tiempo de Lectura: 10 min
### Reglas del Negocio:
1. Impedir la navegación de los contratos que se encuentren con facturas adeudadas.
2. A los 30 dias de suspensión por mora, se debe cerrar el ticket y dar de baja el contrato.
### Funciones eliminadas:
1. Titulo "Suspensión por Mora" en la creación de ticket.
2. Tilde de Habilitar/Deshabilitar al editar contrato.

# Suspensión por Mora

## Procedimiento:

### Creación

1. Dirigir la navegacion a Administración de Contratos.
2. Buscar cliente a suspender por apellido.
3. En la columna acciones seleccionar el icono de "Suspender por Mora". ![Alt Tex](images/disconnect_offline_wifi_internet_off_icon.png "Icono de suspender.")
4. Completar ticket con los motivos del corte, quién solicita, etc.
5. El ticket se asignará automaticamente al usuario que lo está generando.
6. Agregar usuarios en seguimiento, en caso de ser necesario.
7. Seleccionar "Crear".
8. Slam suspenderá la cuenta inmediata y automáticamente a continuación, sin intervención adicional de un Técnico.  
Nota. Para verificar la suspensión se puede realizar una prueba de contrato, seleccionando "Test/Dashboard" en acciones de Administración de Contratos. Se debe observar "Sin Internet" en la sección de "Internet Perdidos".

### Actualización

1. Cualquier novedad que no implique la rehabilitación se puede completar el campo de "Actualización", Sin Tildar "Habilitar/Cerrar".

### ReHabilitación de servicio

1. Buscar el ticket de suspensión a traves del contrato.
2. Actualizar los motivos de la rehabilitación.
3. Tildar "Habilitar/Cerrar" y click en "Modificar".
4. Slam habilitará inmediata y automáticamente a continuación de cerrar el ticket.

### Cierre automático y baja de contrato  
Pasados los 30 dias sin prducirse ni novedades, ni rehabilitación del servicio, Slam cerrará el ticket y dará de baja el contrato. La baja del contrato implica, desprogramación Mac address de la antena cliente de Panel y gateway (Microtik).


Actualizado el 2-Sep-24