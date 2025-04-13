# Instructivo
### Destinatarios: Todos Usuarios
### Tiempo de Lectura: 10 min
### Reglas del Negocio: N/A.
### Funciones eliminadas: N/A
### Pre requisitos: Las calles y barrios deben estar cargados según datos oficiales de municipalidad y/o gobierno.  

# Crear Dirección en Slam


## Contexto
Las Direcciones en SLAM se organizan como datos relaciones. [Ver Documento](https://github.com/palkyinc/Comfueg/wiki/Organizaci%C3%B3n-de-los-datos). Una dirección puede existir una sola vez en la base de datos. El criterio de crear una nueva dirección es cuando no existe ya cargada en la base de datos. Slam evalua la calle y la altura para determinar si existe la dirección en base de datos. Una misma dirección puede ser usada por mas de un contrato, ya que en el mismo domicilio puede haber mas de un servicio.

## Procedimiento

### Crear Dirección en Slam
1. Dirigir la navegación a Datos / Direcciones / Agregar.
2. Seleccionar la calle. Las mismas se encuentran ordenadas alfabeticamente de manera descendente.
3. Ingresar altura.  
4. Seleccionar entrecalles. Datos no obligatorios.  
5. Seleccionar Barrio.
6. Ingresar coordenadas de geolocalizacion. Dato no obligatorio.
7. Comentarios, cualquier aclaración con respecto a la dirección. Dato obligatorio.
8. Click en Guardar.

Actualizado el 12-Abr-25