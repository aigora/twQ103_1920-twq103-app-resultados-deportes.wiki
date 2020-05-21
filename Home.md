El principal objetivo del trabajo es proporcionar datos al usuario sobre resultados de diferentes deportes, así como también estadísticas.

El contenido principal se basa en un menú al que solo podrás acceder con su usuario y contraseña. Una vez haya accedido se la mostrará un menú principal para elegir entre los dos deportes que hemos introducido, que serán fútbol y baloncesto, y la opción de cerrar el programa. Todo el menú principal y sus ramificaciones están basados en switch case, para facilitar la navegación dentro del programa y sea más visual y un do while para que el programa no se cierre si el usuario no quiere y para pedir al usuario de nuevo el numero del deporte si este no está entre los seleccionables.

Una vez haya escogido el deporte, contará con un nuevo menú en el que tendrá las opciones para elegir entre las más importantes competiciones de dicho deporte. Tendrá que volver a elegir para continuar con el programa. Cuando haya elegido ya la competición volverá a tener otro menú de opciones, que ahora será de los datos y estadísticas más importantes de esa competición.

Para asignar todos los datos y estadísticas de cada deporte, hemos hecho uso de ficheros, ya que tanta información dentro del main lo hubiera saturado, y es la forma más fácil de acceder a todos los datos, como para modificarlos. Cada fichero está nombrado con el nombre de su liga o competición para que fuera más fácil organizarlos, ya que cuenta con más de 30 ficheros.

Ejemplo de apertura de fichero:

`pf=fopen("serieaasistencias.txt","r");`

Los ficheros se abrirán pero el usuario no podrá modificarlos, ya que muestran datos objetivos. 
También se usan ficheros para el inicio sesión o para registrarte con un fichero llamado usuarios.txt. Al contrario de los demás ficheros utilizados en este si se podrá escribir en él para poder registrar un usuario y contraseña nuevo. Por otro lado este fichero también será leído para comprobar el usuario y la contraseña de alguien cuando inicie sesión haciendo uso de la librería string.h. Si los datos introducidos no coinciden se vuelven a pedir hasta que sean correctos.

En este caso el fichero para poder añadir usuarios se abriría así:

`pf=fopen("usuarios.txt","a");`

Hemos hecho uso de funciones para tener un main más organizado y estas funciones se usarán para llamar a todos estos menús mencionados anteriormente. Serán de tipo void, ya que lo que devolverá sera una serie de printf, exceptuando la función donde se ubica el código del inicio de sesión donde no solo se devuelven printf sino que el usuario también interactúa en él.
Ejemplo de función dentro del trabajo:
```
void menuSerieA(){
	printf("\nSERIE A\n \n");
	printf("Escoja los datos que quiera ver:\n");
	printf(" 1. Maximos goleadores\n \n");
	printf(" 2. Maximos asistentes\n \n");
	printf(" 3. Clasificacion\n \n");
	printf(" 4. Siguiente jornada\n \n");
}
```
La función anterior será usada para cada menú que incluye el trabajo, y será llamada en su correspondiente lugar, para que el código principal pudiera estar más organizado. Y para que el programa quede más estético hicimos un banner que también está dentro de una función a la cual se llama para que se vea siempre en el programa. 