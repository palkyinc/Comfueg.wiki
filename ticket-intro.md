# Tickets

### Destinatarios: Usuarios con rol de Admin, Supervisor, Técnico, Operador, Controller
### Tiempo de Lectura: 10 min

## Aspectos generales

### Objetivos
+ Registrar, medir para su estadistica, generar un historial o base de conocimiento de los incidentes generados por los clientes por problemas de servicio u opraciones administrativas de los contratos.

### Conceptos de generación, manipulación y cierre

#### General

+ Para cumplimentar los objetivos, esta herramienta debe tomarse como la historia clínica de un paciente en un hospital. El paciente ingresa al nosocomio con una dolencia y se le abre un documento en donde se registra todo su transito, detallando: motivo de ingreso, estudios realizados, medicaciones administradas, conclusiones sobre la forma en la que se resolvió la dolencia. Al salir el paciente recuperado ese documento se agrega a una historia clinica general del paciente que puede ser consultada por otros médicos sin necesidad de hablar con nadie mas ya que la historia clínica estará registrado todo lo necesario.

#### Generación

+ ¿Cuando debe generarse un ticket? Todo reclamo técnico, o pedido de modificación de un Contrato debe ser registrado con el fin de que quede en la historia del contrato. Si la resolución del problema lleva menos tiempo que la generacion de un ticket no debe ser cargado, ya que la harramienta no debe entorpecer el normal desarrollo laboral, ni convertirse en un procedimiento burocrático.

#### Concepto de generación

+ Los ticket son guiados por problemas. Por ejemplo: si un contrato tiene un problema de navegación y a la vez el cliente quiere aumentar la velocidad, se deben cargar dos ticket separdos con el titulo correspondiente al problema. Son temas distintos, resoluciones distintas, las personas que intervendrán son distintas, los tiempos de resolución son distintos, es por eso que no pueden ir en mismo pedido.

#### Campo de Contrato

+ Un cliente puede tener varios contratos, es decir puede tener varios servicios de internet en varias locaciones. Para poder indentificar inequivacamente al contrato por el cual se realiza un pedido de asistencia técnica es impresindible completar este campo correctamente. Por defecto aparecerá "Sin Contrato", está opción es solo aceptada para el titulo de "Wispro", por lo cual es necesario abrir la pestaña y seleccionar el contrato. En caso de haber mas de uno seleccionar cuidadosamente mediante la dirección.

#### Campo de Título

+ Son datos normalizados. El listado completo se puede encontrar en Sistema | Títulos de tickets. Con el Titulo se debe categorizar el tipo de problema o pedido. A traves de los Títulos se ralizaran una variedad de seguimientos y estadisticas. No categorizar correctamente el ticket ayudará a, no cumplir con el Tiempo Máximo de Reparación, no tener una correcta estadisticas de tipos de problema, entre otros.

#### Campo de Asignado

+ El usuario asignado en el ticket es el encargado de realizar la acción para resolver la problematica o cumplimentar los cambios en el Contrato. Es por eso que se debe observar con cuidado a quien se lo envia, asegurarse de cambiar el asignado, si corresponde, al actualizar.

#### Campo de Descripción de la problematica

+ Campo de texto con 500 caracteres. Se debe completar con una descripción breve y clara del problema reportado. Este campo será la guía que el técnico usará para la resolución del problema. Atento a esto último, no es importante ningún dato que no sea de descripción del problema técnico, como por ejemplo que, el cliente está enojado o que quiere un descuento.

#### Campo de Usuarios en seguimiento

+ Pueden agregarse o quitarse usuarios en seguimiento tildando o destildando otros usuarios en la parte inferior del ticket en cualquier actualización, y estos recibiran un email cada vez que se produzca una novedad en el ticket. Estar en seguimiento no implica de ninguna manera estar a cargo de la resolución.

#### Emails de advertencia

+ En cada generación, actualización o cierre, se enviará un email al asignado u los usuarios en seguimiento. No se enviará email cuando la actualización la realice el asignado, ya que es redundante que el sistema envie un aviso de una actualización que el mismo usuario acaba de hacer.

### Tiempo Máximo de Resolución Respuesta (TMR)

+ Es el tiempo máximo en el que debería ser solucionado un problema. Mientras un ticket se encuentra dentro del TMR aparerá en verde el Estado. Por el contrario si el ticket se encuentra vencido el estado se verá en rojo. Para conocer el TMR de cada Título de ticket, se debe ir a Sistema | Títulos de ticket, columna de TMR. Estos datos pueden ser modificados por un usuario que tenga el rol de administradores.

#### Cierre

+ Un ticket debe ser cerrado una vez cumplimentado la solución al problema original o resuelto la modificación de contrato solicitado. Es muy importante cerrar el ticket con el correspondiente informe técnico de la solución al problema, con el objetivo que cuando el ticket sea consultado en futuro, poder entender claramente la situación y lo mas importante, su solución.

#### Cierre automaticos de Ticket vencidos

+ Los ticket vencidos y sin actualizaciones son candidatos a ser cerrados ya que no pueden permanecer abiertos indefinidamente. Previo al cierre, el sistema realizará una actualización indicando que en dos dias se cerrará definitivamente de no mediar ninguna actualización. Luego del cierre, si el problema se reporta nuevamente, se deberá generar un nuevo ticket.

Actualizado el 7-May-24