# TURNO DE MAÑANA
**Docente: Antonio J. Sánchez**

## Requisitos Básicos
* La implementación del proyecto deberá basarse **obligatoriamente** en el patrón **MVC** (Modelo-Vista-Controlador).
* Estará constituida básicamente por tres secciones totalmente diferenciadas: una **vista genérica** para cualquier visitante, otra para **usuarios registrados** y la de **administración**.
* Se realizará en todo momento un correcto **control de sesiones**.
* Se deberá realizar una **API**. Ésta podrá implementar el _back_ de la aplicación o bien realizarse de forma independiente para que proporcione un cierto servicio a los usuarios. 

### **Laravel**
El proyecto se realizará preferentemente en **Laravel** utilizando **Laravel Breeze** con **Taildwind CSS** y teniendo en cuenta los siguientes aspectos:

  * Con objeto de cumplir los requerimientos del módulo de **Diseño de Interfaces** se utilizará CSS propio y/o SASS conjuntamente con Tailwind CSS.
  * Para el _front_ podrá utilizarse **opcionalmente** Livewire aunque también podrá hacerse uso de **React**, **Vue** o **Next.js**.
  * La aplicación deberá **internacionalizarse** convenientemente utilizando, el amenos, dos idiomas: español e inglés.
  * La base de datos deberá construirse a través de **migraciones** y poblarse utilizando **semilleros** y **factorias**. No se deberá emplear directamente PHPMyAdmin y/o consola.
  * Deberá emplearse protección de rutas a través de **middlewares**.
  * Se empleará agrupación de rutas.
  * Las vistas utilizarán **plantillas**, **herencia** y **componentes dinámicos**.
  * Deberá realizarse **paginación**.
  * Se deberá realizar **validaciones** de los datos proporcionados por los usuarios a través de formularios, para lo cual deberán utilizarse las reglas proporcionadas por Laravel y crearse aquellas **nuevas reglas** que sean necesarias.
  * Se utilizará **Laravel Sanctum** para gestionar la autenticación de usuarios a través de la API.

### Otras tecnologías de servidor
Si se desea utilizar otras tecnologías del lado del servidor, deberán indicarse en el anteproyecto y **justificar su utilización** de forma apropiada. El profesor del módulo de **Desarrollo web en Entorno Servidor** realizará una valoración de la propuesta y decidirá si el proyecto podrá desarrollarse empleando las tecnologías indicada; en otro caso, deberá realizarse utilizando Laravel.

### Persistencia de datos
Se utilizarán preferentemente los motores **MariaDB** o **MySQL**. Sea como sea, la base de datos deberá ser consistente y deberá contar con más de 3 tablas. El esquema E/R deberá estar presente en el repositorio desde la entrega del anteproyecto.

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

**Despliegue:**
Especificar el entorno de despliegue (por ejemplo, servidor Apache, Nginx) y configuraciones necesarias.

**Versionado de la API:**
Considerar un sistema de versionado para la API para futuras actualizaciones sin afectar a los clientes existentes.


