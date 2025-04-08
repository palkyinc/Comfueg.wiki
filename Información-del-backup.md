# Información Técnica

### Destinatarios: Usuarios con rol de Admin, Supervisor
### Tiempo de lectura: 10 min.

## Carpetas a las que se le realizan copia de seguridad en la nube:

+ public/imgUsuarios
+ public/configPanels
+ storage/Crons
+ .env
+ docker/rclone/rclone.conf
+ docker/aircontrol
+ la base de datos "slam" se respaldará completa

## Horarios de ejecución
+ 04.30: Limpieza de backups antiguos
+ 05.00: Se realizá el Backup diario
+ 05.30: Sincronización de datos hacia Cloud

## Ubicación del archivos
+ config/backup.php | Configuración Backup.
+ app/Console/Commands/restoreBkpSlam.php | Comandos para el restore de archivos y base de datos.
+ app/Console/Commands/suncGdrive.php | Comandos para la sincromnización a Google Drive.

Actualizado el 7-May-24