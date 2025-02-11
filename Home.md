Welcome to the Evidencia-Final wiki!

Sistema para la Administración de Citas de un Consultorio Clínico

Este proyecto implementa un programa para la administración de citas en un consultorio clínico. Permite a los administradores gestionar doctores, pacientes y citas, asegurando que la información se almacene de manera persistente en archivos CSV. Ademas que permite que:



Los Doctores: Permite darse de alta con su nombre y especialidad.
Pacientes: Permite dar de alta pacientes con su nombre y edad.
Programación de Citas: Permite crear citas programadas con fecha y hora, y relacionarlas con un doctor y un paciente.
Control de Acceso: Solo los administradores autenticados pueden acceder al sistema mediante un identificador y una contraseña.
Persistencia de Datos: Los datos (doctores, pacientes y citas) se almacenan en archivos CSV dentro de una carpeta llamada db.
Regeneración Automática de Archivos: Si los archivos de datos no existen, el sistema los crea automáticamente al inicio.


Compatibilidad con FAT JAR: El sistema se puede compilar como un JAR ejecutable con todas las dependencias incluidas, asegurando su portabilidad.
Estructura del Proyecto

En esta imagen se muestra un diagrama de flujo incompleto con respecto con el programa ya que se realizaron cambios para mejorar el programa.
![image](https://github.com/user-attachments/assets/a28421cd-c53f-4362-86e1-3f7c7a52b588)