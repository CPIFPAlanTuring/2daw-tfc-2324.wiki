# TURNO DE MAÑANA
**Docente: Antonio J. Sánchez**

## Requisitos Básicos
Utilizando **Laravel 10**, desarrollar una aplicación web de temática libre que contemple, **como mínimo**, dos perfiles: **usuario** y **administrador**. Además, se desarrollará una API REST que proporcione servicios para interactuar con clientes externos.. 

## Tecnologías utilizadas
* PHP
* MySQL/MariaDB
* Laravel 10
* Laravel Breeze / Laravel Jetstream
* Blade
* Laravel Sanctum

Opcionalmente:
* Livewire / Inertia
* React / Vue.js / Next.js

## Requisitos funcionales

### Autenticación
* Se deberá implementar un adecuado control de usuarios.

### Validación de datos
* Se deberá realizar validaciones de los datos proporcionados por los usuarios a través de formularios, para lo cual deberán utilizarse las reglas proporcionadas por Laravel y crearse aquellas nuevas reglas que sean necesarias. 
* Las vistas mostrarán los mensajes de error convenientemente dependiendo del resultado de la validación de datos.

### Migraciones, semilleros y factorías
* No se deberá emplear directamente PHPMyAdmin y/o consola.
* La base de datos deberá construirse a través de migraciones y poblarse utilizando semilleros y factorías.
* El esquema E/R deberá estar presente en el repositorio desde la entrega del anteproyecto.

### Protección de rutas
* Se deberá gestionar de forma correcta los accesos a zonas privadas a través de _middlewares_ y las herramientas que Laravel ofrece para ello. Se podrán crear _middlewares_ adicionales en caso de que sea necesario.

### Agrupación y nombrado de rutas
* Se deberán nombrar aquellas rutas que lo necesiten.
* Se organizarán las rutas en grupos según su funcionalidad y/o nivel de acceso.

### Vistas y plantillas
* El front del perfil de **administración** deberá realizarse **obligatoriamente** utilizando las herramientas que proporciona Laravel para la creación de vistas: vistas con Blade, herencia, componentes y slots. Opcionalmente, podrán combinarse con tecnologías como Livewire, React, Vue.js o Next.js.
* Se deberán utilizar los mecanismos de paginación proporcionados Laravel.

### Extendiendo Laravel
* En caso necesario, se crearán y utilizaran macros, helpers y directivas que amplíen las funcionalidades del framework y doten de mayor flexibilidad a controladores y vistas.

### Internacionalización
* La aplicación deberá internacionalizarse convenientemente utilizando, el amenos, dos idiomas: español e inglés. 

### Almacenamiento
* Se utilizará el sistema de almacenamiento de Laravel para almacenar y gestionar convenientemente imágenes, documentos, audio y demás archivos de usuario que precise la aplicación, empleando el disco público definido por defecto en Laravel y creando uno más para fotos de perfil, documentos privados o cualquier otro tipo de información privada que pueda ser relevante para el usuario.

### API REST
* Se desarrollará una API REST que dará servicio al _front_ de la parte de **usuario**, que se desarrollará según las especificaciones del módulo de Desarrollo Web en Entorno Cliente. 
* Se utilizará **Laravel Sanctum** para autenticación y registro de usuarios.
* Se deberá generar una documentación completa para la API utilizando herramientas como **Swagger** o **Laravel API Documentation**, definiendo de forma concisa los _endpoints_ de la API y sus operaciones asociadas, como por ejemplo:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GET /api/users        : Obtener listado de usuarios.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;POST /api/users       : Crear un nuevo usuario.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GET /api/users/{id}   : Obtener detalles de un usuario específico.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PUT /api/users/{id}   : Actualizar información de un usuario.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DELETE /api/users/{id}: Eliminar un usuario. <br/>

## Otras tecnologías de servidor
Si se desea utilizar otras tecnologías del lado del servidor, deberán indicarse en el anteproyecto y **justificar su utilización** de forma apropiada. El profesor del módulo de **Desarrollo web en Entorno Servidor** realizará una valoración de la propuesta y decidirá si el proyecto podrá desarrollarse empleando las tecnologías indicada; en otro caso, deberá realizarse utilizando Laravel.

***

# TURNO DE TARDE
**Docente: Alicia Vega Moreno**

## **Requisitos**
Desarrollar una API REST en Laravel que proporcione servicios para interactuar con la aplicación desde clientes externos. La API deberá cumplir con los estándares RESTful y proporcionar endpoints para diversas operaciones.

## Tecnologías Utilizadas:
* Laravel
* Laravel Sanctum
* MySQL/Maria DB

### Requisitos Funcionales:
**Endpoints:**

Definir claramente los endpoints de la API y sus operaciones asociadas.

Ejemplos:
* GET /api/users: Obtener la lista de usuarios.
* POST /api/users: Crear un nuevo usuario.
* GET /api/users/{id}: Obtener detalles de un usuario específico.
* PUT /api/users/{id}: Actualizar información de un usuario.
* DELETE /api/users/{id}: Eliminar un usuario.

**Autenticación:**
Implementar un adecuado control de usuarios.
Utilizar Laravel Sanctum para gestionar la autenticación a través de tokens.

**Validación de Datos:**
Realizar validaciones de datos proporcionados en las solicitudes utilizando las reglas proporcionadas por Laravel.
Crear reglas personalizadas si es necesario.

**Migraciones y Semillas:**
Construir la base de datos a través de migraciones.
Poblar la base de datos utilizando semillas y factorías de Laravel.

**Protección de Rutas:**
Emplear middlewares para proteger las rutas sensibles.

**Agrupación de Rutas:**
Organizar las rutas en grupos según su funcionalidad y/o nivel de acceso.

**Vistas y Plantillas:**
Aunque sea una API, proporcionar respuestas en formato JSON estructurado y coherente.
Utilizar recursos para dar formato a las respuestas.

**Documentación de la API:**

Generar documentación clara y completa para la API utilizando herramientas como Swagger o Laravel API Documentation.

### Persistencia de Datos:
Preferentemente utilizar MariaDB o MySQL.
El esquema E/R deberá estar presente en el repositorio desde la entrega del anteproyecto.

**Consistencia de la Base de Datos:**
Garantizar que la base de datos sea consistente y siga buenas prácticas de diseño.

### Consideraciones Adicionales:
**Seguridad:**
Implementar medidas de seguridad como protección contra CSRF, manejo adecuado de errores, etc.

**Testing:**
Desarrollar pruebas unitarias y de integración para garantizar el buen funcionamiento de la API.

**Versionado de la API:**
Considerar un sistema de versionado para la API para futuras actualizaciones sin afectar a los clientes existentes.


