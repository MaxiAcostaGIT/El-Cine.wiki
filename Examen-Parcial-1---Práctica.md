###  EJERCICIO:
Utilizando código JAVA realice un programa que permita la gestión de salas de cine, los espectadores de cada sala, los empleados del cine y los acomodadores asignados a una sala.

### El programa deberá cumplir como mínimo con las siguientes funcionalidades:
* Al crearse una sala de cine se debe cargar  la capacidad de la sala, la película que se proyecta en la misma y el nombre de la sala.
* Se debe poder asignar el listado de Espectadores a una Sala.
* En caso de que se intente asignar una Lista de Espectadores a una Sala y la misma supere la capacidad de la Sala no se debe permitir la asignación. 
* Se debe poder listar los espectadores de una Sala, pero en caso de que no haya sido asignada se debe emitiendo el mensaje "SIN ESPECTADORES CARGADOS".
* Debe existir una clase Personas de la cual hereden Espectadores y Empleados que deberá contener el Nombre y el DNI de cada persona al sea creada.
* Los Espectadores al ser cargados deben ser asignados a una butaca definida por la Fila (una letra) y la Silla (un entero entero). 
* La clase Empleados deberá contener el sueldo que cobra el empleado y permitir su posterior modificación. 
* Todas las clases deberán implementar una interface llamada Informaciones que contendrá los métodos abstractos toString() que mostrará todos los datos * de la clase y getName() que permitirá ver el nombre de la clase según corresponda. 
* El programa debe tener una clase principal llamada Cine que permitirá la carga de la Lista de Espectadores, hasta que el usuario indique que no quiere cargar más espectadores. 
* La clase Cine deberá contemplar la posibilidad de que el usuario ingrese letras en lugar de números, en donde no corresponda, y en cuyo caso el programa debe finalizar con el error: "ERROR EN EL INGRESO DE DATOS". 

### Aclaraciones: 
La entrega del examen se realizará respondiendo en al aula con la URL del repositorio donde guardó el proyecto. 
Se admite un repositorio por examen. 
