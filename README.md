# UP-Computacion_Aplicada
Repositorio grupal para el trabajo práctico de la materia Computación Aplicada de la Universidad de Palermo.

*Docentes*: Martín Barrios / Matias Chiesa

*Grupo 6* 

*Integrantes del grupo*: Natalia Soledad Álvarez / Micaela Cecilia Omahna

*Contenido del proyecto*

Este repositorio contiene:

1. Compresiones de directorios requeridos: /root, /etc, /opt, /www_dir, /backup_dir, /proc/particion
2. Backup de /var dividido en partes: var_part_aa y var_part_ab.

El directorio /proc no fue comprimido. Se incluye el archivo particion.txt con el contenido de /proc/partitions.

Uso del script de backup:
./backup_full.sh <origen> <destino>

Automatización de backups con cron
El script backup_full.sh se ejecuta automáticamente mediante tareas programadas (cron):
- Todos los días a las 00:00: Realiza backup de /var/log en /backup_dir.
- Lunes, miércoles y viernes a las 23:00: Realiza backup de /www_dir en /backup_dir.

El script backup_full.sh se encuentra en la máquina virtual ubicado en la ruta /opt/scripts/.
