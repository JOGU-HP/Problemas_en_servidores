# Problema 1
# Detección de procesos en Servidor

Para el primer ejercicio resuelto en la plataforma SadServers se asigna el sigueinte problema

Scenario: "Saint John": what is writing to this log file?

Level: Easy

Type: Fix

Tags: python   bash  

Access: Public

Description: A developer created a testing program that is continuously writing to a log file /var/log/bad.log and filling up disk. You can check for example with tail -f /var/log/bad.log.
This program is no longer needed. Find it and terminate it. Do not delete the log file.

Root (sudo) Access: True

Test: The log file size doesn't change (within a time interval bigger than the rate of change of the log file).

The "Check My Solution" button runs the script /home/admin/agent/check.sh, which you can see and execute.

Una vez ejecutado el ejercicio en la plataforma, de manera general se solicita encontrar el archivo que escribe logs de manera continua y detener el proceso sin eliminar el archivo.

Para iniciar, se utiliza el comando tail -f /var/log/bad.log para poder visualizar que esta recibiendo escrituras.
![Imagen de procesos de escritura](https://github.com/JOGU-HP/Problemas_en_servidores/blob/f914efa01c7e9d2068850390343e5fcb24e21d87/SadServers/Images/Codigo%20ejecutando%20regstros.png)

Al verificar que el archivo realmente está escribiendo en la carpeta de procesos (logs) se procede a identificar el proceso responsable con ayuda del comando sudo lsof /var/log/bad.log
Este comando utiliza lsof (List Open Files) que ayudan a identficar que procesos mantienen abierto un archivo.
![LSOF](https://github.com/JOGU-HP/Problemas_en_servidores/blob/f914efa01c7e9d2068850390343e5fcb24e21d87/SadServers/Images/informaci%C3%B3n%20del%20archivo.png)

Al ejecutar el comando, el resultado muestra el comando el PID, el user y FD que es el descriptor del archivo 3w que indica que está abierto para escritura.

El PID es la información que realmente importa para la detección del archivo sin su eliminación, así que se anota este número o ID de proceso para detenerlo más adelante.

Para terminar el proceso sin eliminarlo permanentemente se utiliza el comando kill PID y junto al comando ps -p PID se verifica que el proceso ya no exista.

![Terminacion del proceso](https://github.com/JOGU-HP/Problemas_en_servidores/blob/ab85a3b142ff544e45b6e741d6f66bec0e0d1af0/SadServers/Images/Terminacion%20del%20proceso.png)

Al finalizar se comprueba la respuesta y por fin se arregla el problema.
![Ejercicio Completado](https://github.com/JOGU-HP/Problemas_en_servidores/blob/ab85a3b142ff544e45b6e741d6f66bec0e0d1af0/SadServers/Images/Resolucion%20completada.png)

Con esto el ejercicio queda completado.

# Aprendizajes Obtenidos

Durante la realización de este ejercicio se adquirieron los siguientes aprendizajes:

Identificación de procesos

Navegación por la terminal de linux y directorios

Terminación de procesos sin eliminar archivos

Conocimientos de nuevos comandos en linux

Observación de escrituras 

Con ello se termina este primer ejercicio en la plataforma SadServers
