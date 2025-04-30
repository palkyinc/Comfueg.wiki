# Tickets
### Destinatarios: Usuarios con rol de Admin, Supervisor, Técnico, Operador, Controller
### Tiempo de Lectura: 10 min

## Títulos de Ticket

### Baja de Contrato

+ La baja de contrato implica la desprogramción de la antena cliente tanto en el Gateway como en el Panel. Esto implica que la antena cliente no se podrá asociar al panel.
Por regla del negocio las bajas se realizan entre el día 1 y el día 10 del mes calendario. Esto significa que si un pedido de baja se realiza entre el día 11 y el último día del mes, está se ejecutará el primer día del mes siguiente. La baja se realiza de manera automática y se emitirá mail al administrador del sistema informando la baja. Si usted desea enterarse cuando esto ocurre debe agregarse como usuario en seguimiento al crear el ticket.

### Problemas de conectividad

+ Es cuando un contrato experimenta problemas de conexión, como baja velocidad, imposibilidad de ingresar en sitio o cualquier problema, pero el cliente, SI puede navegar.

### Sin Conectividad

+ Debe completarse con este título cuando el contrato no puede navegar en ningún sitio y desde ningún dispositivo.

### Cambio de Velocidad (*)

+ Se utiliza cambiar el ancho de banda contratado. Se debe indicar si el cambio es a prueba, de ser así, será por una semana, pasado la semana y de no mediar ninguna actualización se volverá al ancho de banda original. En caso de ser definitivo el cambio, el ticket se cerrará inmediatamente. 

### Suspención por Mora (*)

+ Se interrumpe la navegacíon sin desprogramar la antena cliente como si ocurre en la baja. El contrato aparecerá como "Suspendido". Para rehabilitar la suspención por mora se debe actualizar el ticket original con el pedido, NO se debe crear un ticket nuevo con el título "Reconexión de Contrato". Al cabo de 30 dias, de no mediar ninguna actualización, se procede a la baja del contrato y al cierre del ticket.

### Deuda Técnica

+ Se utiliza para indicar un problema que debe ser solucionado pero que no ha sido reportado por el cliente.

### Reconexión de Contrato

+ Un contrato con estado de baja y que el cliente quiere reactivar nuevamente. 

### Mudanza

+ Un contrato que cambia de locación. En este ticket se debe, cambiar panel de corresponder, la dirección y la geolocalización.

### Cambio de Titularidad (*)

+ Contrato en el que cambia en titular, o mejor dicho, cuando cambia el Genesys ID. Si el titular cambia pero Genesys ID no, NO se debe cargar ticket, simplente se ingresa en Datos | Clientes, se busca el cliente, se elige editar y se cambia el nombre.

### Wispro

+ Todo pedido sobre un contrato de WISPRO, sin importar el tipo que sea. NOTA: El contrato será "Sin Contrato".

### Cambio de Panel (*)

+ Cambio por baja señal, radios interfiriendo. En caso de mudanza, se debe abrir el ticket de mudanza y al momento de implmentar el cambio se realiza el cambio de Panel.

### Cambio de Equipo (*)

+ Por necesidad de cambio de equipo de cliente, por problemas de alcance, mal funcionamiento, etc.

### Cambio de Dirección (*)

+ Complementario al ticket de mudanza. Al realizar un cambio dirección automaticamente abrirá un ticket de cambio de dirección, registrará el cambio y lo cerrará.

### Alta

+ Como un ticket se alimenta de los datos del contrato y un alta no tiene un contrato creado no puede ser cursada con un ticket.

(*) Ticket Automatico: Estos titulos no se pueden seleccionar al crear manualmente un ticket.

Actualizado el 28-Abr-25