Welcome to the CitasMedicas wiki!

_**ACERCA DE:**_

Citas Médicas es una aplicación de gestión de citas médicas diseñada para facilitar la administración de citas entre pacientes y médicos en un entorno clínico o médico. La aplicación ofrece diversas funcionalidades que ayudan a organizar y agendar citas médicas de manera eficiente, brindando una mejor atención a los pacientes.

Características principales
Registro de Doctores: Permite a los administradores del sistema registrar y gestionar información sobre los médicos, incluyendo su nombre, especialidad y número de cédula.

Registro de Pacientes: Facilita el registro de pacientes, incluyendo detalles como nombre, fecha de nacimiento y historial médico.

Programación de Citas: Los usuarios pueden programar citas médicas seleccionando un doctor, eligiendo una fecha y hora conveniente, y asociando un paciente.

Administración de Citas: Ofrece herramientas para gestionar y modificar citas médicas existentes, así como para eliminar citas programadas si es necesario.

Exportación de Datos: Permite exportar información de doctores y pacientes a archivos CSV para su análisis o respaldo.

Cómo usar la aplicación
La aplicación se ha diseñado para ser fácil de usar, con una interfaz de línea de comandos intuitiva. Los administradores pueden iniciar sesión, agregar doctores y pacientes, programar citas y más.

Para obtener instrucciones detalladas sobre cómo configurar y utilizar la aplicación, consulta la sección de "Guías" en la documentación.

Contribuciones
Este proyecto es de código abierto y las contribuciones son bienvenidas. Si deseas colaborar, te invitamos a hacer un fork del repositorio y enviar pull requests con mejoras o correcciones.

Para obtener más información sobre el proyecto, consulta el archivo README en el repositorio oficial en GitHub.



_**PROYECTO:**_

**DIAGRAMA DE FLUJO**

![image](https://github.com/mrojasdi/CitasMedicas/assets/145088213/4ed33069-4041-43a2-89a4-7b2f24a17462)

_**CLASES DEL PROGRAMA**_

`**1. MainClass:**` Esta es la clase principal del programa. Controla la lógica principal del programa, como la autenticación de administradores, la gestión de doctores, pacientes, citas y la interacción con el usuario a través de la consola.

`**2. Administrador:**` Esta clase representa a un administrador y se utiliza para la autenticación en el sistema. Sus variables incluyen un usuario y una contraseña. Tiene métodos getter y setter para acceder y modificar estos datos.

`**3. Doctor:**` La clase Doctor representa a un médico en el sistema. Contiene información sobre el nombre, especialidad y número de cédula del doctor. Incluye métodos getter y setter para acceder y modificar estos datos.

`**4. Paciente:**` Esta clase representa a un paciente en el sistema. Almacena información sobre el nombre, fecha de nacimiento e historial médico del paciente. Incluye métodos getter y setter para acceder y modificar estos datos.

`**5. Cita:**` La clase Cita representa una cita médica programada. Contiene detalles como la fecha, hora, doctor y paciente asociados a la cita. Puede incluir métodos getter y setter para acceder y modificar estos datos.

`**6. ListaCitas:** `Esta clase gestiona la lista de citas médicas. Incluye métodos para agregar, eliminar y buscar citas por fecha y hora.

`**7. ListaDoctores:**` Esta clase gestiona una lista de médicos. Puede incluir métodos para agregar, eliminar y buscar médicos por nombre o número de cédula.

`**8. ListaPacientes:**` Similar a ListaDoctores, esta clase gestiona una lista de pacientes. Puede incluir métodos para agregar, eliminar y buscar pacientes por nombre.

`**9. CSVExporter:** `Esta clase se utiliza para exportar datos del programa a archivos CSV. Contiene métodos para exportar listas de doctores, pacientes y citas a archivos CSV.




_**PASOS PARA CONFIGURAR Y EJECUTAR EL PROGRAMA "CITASMEDICAS"**_

**Configuración Inicial:**

**Clonar el Repositorio: **Asegúrate de haber clonado el repositorio de GitHub que contiene el código fuente de "Citas Médicas" en tu máquina local.

git clone https://github.com/mrojasdi/CitasMedicas.git

Importar el Proyecto: Abre tu entorno de desarrollo integrado (IDE) preferido, como Eclipse o IntelliJ IDEA.

Importar el Proyecto: Dentro de tu IDE, importa el proyecto "CitasMedicas" como un proyecto Java existente.

**Ejecución del Programa:**
Ejecutar MainClass: Busca la clase MainClass en el explorador de paquetes de tu IDE y ábrela. Luego, ejecuta la clase MainClass para iniciar el programa.

En Eclipse, puedes hacer clic derecho en MainClass y seleccionar "Run As" > "Java Application".
En IntelliJ IDEA, puedes hacer clic derecho en MainClass y seleccionar "Run MainClass.main()".

**Interactuar con el Programa: **Una vez que el programa se haya iniciado, sigue las instrucciones en la consola para interactuar con él. Puedes realizar acciones como agregar doctores, pacientes, programar citas y más.