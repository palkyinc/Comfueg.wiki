# Tickets
### Destinatarios: Usuarios con rol de Admin, Supervisor, Técnico, Operador, Controller
### Tiempo de Lectura: 10 min
### Reglas del Negocio:
1. Por motivos de Debitos Automaticos, las bajas deben producirse entre los dias 1 y 10 de cada mes.
2. Los pedidos que se realicen entre el dia 11 y el fin de mes quedarán pendientes al primer dia del mes siguiente.
### Funciones eliminadas:
1. Titulo "Baja de Contrato" en la creación de ticket.
2. Eliminación de Iconos altas y de baja en administración de contratos. Solo estará disponibles para perfiles Admin.

# Baja de Contrato

## Procedimiento:

### Creación

1. Dirigir la navegacion a Administración de Contratos.
2. Buscar cliente que solicitó baja por apellido.
3. En la columna acciones seleccionar el icono de "Suspender por Mora". ![Alt Tex](images/cross_delete_remove_cancel_icon.png "Icono de baja.")
4. Completar ticket con los motivos de la baja, quién solicita, etc.
5. El ticket se asignará automaticamente al usuario que lo está generando.
6. Agregar usuarios en seguimiento, en caso de ser necesario.
7. Seleccionar "Crear".
8. De acuerdo a las Reglas de Negocio, Slam dará de baja el contrato automaticamente entre el día 1 y el día 10 a la 1AM. Se emitirá un email de baja para el asignado y los uauarios en seguimiento. A continuación el ticket de baja será cerrado.

### Actualización y cierre

1. Cualquier actualización agregada al ticket, o cambio de asignación, o agregado de usuario en seguimiento, no implicartá ninguna modificación en la programación de la baja.
2. El cierre manual, es decir, tildar el cerrar y luego click en Modificar, cerrará el ticket sin dar de baja el contrato.

Actualizado el 20-Sep-24