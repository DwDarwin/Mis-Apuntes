## DW NOTAS   V.1.01
--- 

Creado por: **Darwin Noriega Martinez**
---
# 1. DESCRIPCION DEL PROYECTO "DW NOTAS"

Esta aplicacion web esta orientada a la organizacion y seguimiento de las actividades tipo academicas
el objetivo principal es llevar una planificacion de las tareas, consultar materias, el progreso de las actividades 
facilitando una vision mas clara y controlada de estos compromisos academicos. 



---
# 2. ARQUITECTURA Y ORGANIZACION

El frontend de DW NOTAS está organizado mediante una estructura modular que separa los archivos de estilos, la lógica de programación y las vistas de la aplicación. Esta distribución facilita el mantenimiento, la reutilización de código y la independencia de las funcionalidades.

**frontend:**
- HTML
- CSS
- JavaScript 

**Backend**

- Java
- Spring Boot

**Base de datos**

- PostgreSQL


Contruccion del Frontend: Se construyó el frondend con Html5, CSS3 con apoyo de estilos y diseños de Bootstrap para la interfaz.
los elementos CSS se separaron segun su funcionalidad, los archivos .JS se separan por cada funcionalidad de la agenda y gestionan estas
secciones ( navegacion, tareas de hoy, todas las tareas, materias y progreso).

para la interfaz se usó una tematica oscura con un color neon como principal, se crean contrastes intuitivos con los botones y tarjetas. 

# Mis apuntes

**index.html**
La aplicación cuenta con archivos HTML como index.html y login.html, 

**Archivos CSS:**

- root.css: define las variables globales, como la paleta de colores y otros valores reutilizables.
- style.css: contiene estilos generales de la aplicación.
- main.css: reúne los estilos correspondientes a la estructura principal.
- auth/auth.css: define los estilos de autenticación.
- actividades.css: contiene los estilos de la sección de actividades.
- materias.css: establece la apariencia de la gestión de materias.
- nueva-actividad.css: contiene los estilos del formulario de creación de actividades.
- progreso.css: define los estilos de la sección de seguimiento del progreso.


**Organización de la lógica – JavaScript**
La carpeta js contiene módulos independientes que implementan el comportamiento y las funcionalidades de la aplicación:

- api.js: centraliza la comunicación con el backend mediante solicitudes a los servicios de la API REST.
- main.js: gestiona la inicialización y el comportamiento general de la aplicación.
- navegacion.js: controla los mecanismos de navegación entre las diferentes secciones.
- auth/auth.js: gestiona las funcionalidades relacionadas con la autenticación de usuarios.
- actividades.js: administra las operaciones y la lógica de las actividades académicas.
- materias.js: gestiona las materias registradas por los usuarios.
- nueva-actividad.js: controla el formulario de creación de actividades y sus validaciones.
- progreso.js: gestiona la información presentada en el seguimiento del progreso académico.
- perfil-usuario.js: contiene las funcionalidades relacionadas con el perfil del usuario.

---
# 3. ESTRUCTURA DE LA AGENDA 

Organizacion de la aplicacion 

- Actividades de hoy 
en esta seccion se muestran las tareas diarias, un resumen, un contador de actividades y prioridades. 
Dentro de esta seccion tambien cuenta con un boton para agregar una nueva actividad.  
se muestran las tarjetas de cada actividad y sus parametros adicionalmente se integró un boton para eliminar la actividad.

- Todas las actividades 
Aqui se muestra un listado general de todas la tareas registradas, barra de busqueda, filtro por prioridad, estado, materia y setear busqueda.
se muestran las tarjetas de cada actividad y sus parametros adicionalmente se integraron dos botones dentro de las tarjetas
un boton para pasar la actividad a completada y otro para eliminar la actividad.

- Mis materias 
En esta seccion se muestra las materias agregadas, un contador de materias, un boton para agregar nueva materia
Las tarjetas de cada materia muetran su nombre, descripcion, tareas asociadas y un boton para eliminar la materia. 

- Mi progreso 
Mi progreso es un dashboard que el usuario tiene para revisar su nivel de progreso en las actividades que tiene registrada
cuenta con cuatro tarjetas para visualizar (todas las actividades, completadas, pendientes y vencidas)
barra de porcentaje de cumplimiento
barra de progreso por materia 

- Boton nueva actividad (presente en "Actividades de hoy" y "Todas las actividades")
Este boton que registra las actividades cuenta con un formulario que debe diligenciarse bajo ciertos parametros de aceptacion para cada campo 

---
# 4. Comunicación entre módulos
La aplicación utiliza eventos personalizados de JavaScript para mantener sincronizadas las diferentes secciones.

Por ejemplo, cuando se crea o modifica una actividad, se emite el evento actividadesActualizadas, que permite actualizar las vistas correspondientes sin tener que duplicar la lógica de gestión.

---
# 5. PERSISTENCIA DE DATOS 

DW NOTAS cuenta con un backend desarrollado con Spring Boot, encargado de gestionar la lógica del servidor, procesar las solicitudes del frontend y administrar la información de los usuarios.
La aplicación utiliza una base de datos PostgreSQL, alojada en la plataforma Neon, donde se almacenan de manera persistente los datos del sistema.
La comunicación entre el frontend y el backend se realiza mediante una API REST, permitiendo gestionar las actividades y materias de cada usuario de forma independiente.
La arquitectura contempla múltiples cuentas de usuario, garantizando que cada estudiante tenga acceso únicamente a su propia información.

