**Departamento de Informática**<br/>
CPIFP Alan Turing<br/>
curso 2023|24<br/>
Docente: Alicia Vega Moreno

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
