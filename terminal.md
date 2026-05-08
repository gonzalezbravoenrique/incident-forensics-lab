# Incident Response Terminal Session
## Instrucciones paso a paso
En este paso, crearé un archivo llamado report.txt que incluye una variedad de información del sistema que puede utilizarse para el análisis de incidentes. Este informe puede transferirse a una unidad USB, enviarse por correo electrónico o cargarse en un servidor en la nube para conservar la información.

### Cambiamos a usuario root
```bash
[analyst@secOps ~]$ 
[analyst@secOps ~]$ sudo su
[sudo] password for analyst:████████████
[root@secOps analyst]# 
```  

### Grabamos un encabezado y la fecha/hora de Inicio del Informe
¡¡OJO!!! Se usa **>>** para ir añadiendo información. En caso de utilizar una sola **>** la información se sobreescribiría.
```bash
[root@secOps analyst]# echo Informe de Incidente del Investigador > report.txt
[root@secOps analyst]# echo ===== Fecha y Hora de Inicio ====== >> report.txt
[root@secOps analyst]# date >> report.txt
```  

### Grabamos la información del Sistema
La opción **-a** es para grabar **toda** la información
```bash
[root@secOps analyst]# echo ===== Información del Sistema ===== >> report.txt
[root@secOps analyst]# uname -a >> report.txt
```  

### Grabamos la información de Interfaces de Red
```bash
[root@secOps analyst]# echo ===== Interfaces de red ===== >> report.txt 
[root@secOps analyst]# ifconfig -a >> report.txt 
```  

### Grabamos la información de Estadísticas de Red
El comando netstat puede recopilar todas las estadísticas de la red.  
**a** → es para grabar **toda** la información.  
**n** → es para grabar **direcciones IP** en lugar de nombres de dominio.  
**o** → es para grabar **tiempos de red**. 
```bash
[root@secOps analyst]# echo ===== Estadísticas de Red ===== >> report.txt 
[root@secOps analyst]# netstat -ano >> report.txt 
```  

### Grabamos la información de Procesos
El comando **ps** reporta una foto de los procesos actuales que se ejecutan en el sistema.  
Las opciones significan:  
**a** → procesos de todos los usuarios.  
**x** → incluye procesos sin terminal asociada.  
**u** → formato detallado orientado al usuario.  
```bash
[root@secOps analyst]# echo ===== Procesos ===== >> report.txt 
[root@secOps analyst]# ps axu >> report.txt 
```  

### Grabamos la información de Tabla de Enrutamiento
El comando **route** enumera la tabla de enrutamiento utilizada actualmente por el sistema.  
La opción **-n** es para enumerar las **direcciones IP** en lugar de intentar determinar los nombres de host.  
```bash
[root@secOps analyst]# echo ===== Tabla de Enrutamiento ===== >> report.txt 
[root@secOps analyst]# route -n >> report.txt 
```

### Grabamos la fecha/hora de Fin del Informe
```bash
[root@secOps analyst]# echo ===== Fecha y Hora de Finalización ===== >> report.txt 
[root@secOps analyst]# date >> report.txt 
```  
