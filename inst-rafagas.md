# Instructivos
### Destinatarios: Usuarios con rol de Admin
### Tiempo de Lectura: 10 min
### Reglas del Negocio: n/a
### Funciones eliminadas: n/a

# Ráfagas

## Objetivo

Su función es mejorar la experiencia de navegación mediante el aumento del ancho de banda durante un período de tiempo al iniciar una nueva conexión. La experiencia de navegación del usuario, será que la carga de una página web o el inicio de un video se carga mas rápido.  

## Variables

1. Max Burst Time: Se asigna en segundos. Tiempo máximo que durará la ráfaga.
2. Burst rate: Se asigna un porcentaje sobre la velocidad de bajada y subida. Porcentaje en que aumentará el abono mientras estan habilitadas la ráfagas.
3. Burst Threhold: Se asigna un porcentaje sobre la velocidad de bajada y subida. El mikrotik estará evaluando un promedio del ancho de banda consumida, mientras el promedio este por debajo del Burst Threhold, las ráfagas estarán activadas.

## Funcionamiento

Suponiendo un abono de 10Mb, si seteamos en Max Burst en 30 segundos, Burst rate en 200% y Burst Threhold en 75%, el mikrotik estará evaluando el consumo de ancho de banda durante 30 segundos, si el consumo promedio es menor 7.5Mb (75%) se activan las ráfagas con un ancho de banda maximo de 20Mb (200%). Por el contrario, si el promedio de consdumo es mayor a 7.5Mb, es decir, el cliente usa todo el ancho de banda, se desactivan las ráfagas y el máximo ancho de banda será de 10Mb.

### Configuración

1. Dirigir la navegacion a Proveedores / Planes.
2. Configurar Max Burst Time, Burst Rate, Burst Threhold. Para no comfigurar ninguna ráfaga completar las tres varialbles con 0.
3. Hacer click en Modificar.
4. Una vez completada la operación, se habrán programado las ráfagas en el microtik.

Actualizado el 7-Nov-24