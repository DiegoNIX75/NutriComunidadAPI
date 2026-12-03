# NutriComunidadAPI

API REST de **NutriComunidad**, una plataforma diseñada para reducir el desperdicio de alimentos y combatir la inseguridad alimentaria. 
Gestiona cuentas, roles, beneficiarios, organizaciones, comercios, catálogos de alimentos y recetas, solicitudes de apoyo, entregas, donaciones e inventario por lotes.

Este servicio es consumido por el frontend oficial: [NutriComunidad](https://github.com/DiegoNIX75/NutriComunidad).

## Integrantes

| Autor | Contacto |
| --- | --- |
| Diego Alberto Juárez Angulo | diegoangulo967@gmail.com |
| Gael Alejandro Cerrillo Escanero | gace220106@gmail.com |

## Objetivo del backend

Exponer una API segura y documentada para que cada tipo de usuario (Administrador, Beneficiario,
Comercio y Organización) opere únicamente sobre la información que le corresponde, con los datos
guardados en PostgreSQL (Neon).

## Tecnologías

- Java 17 y Spring Boot 4.1.2 (Spring MVC, validación)
- JDBC con `JdbcTemplate` y consultas parametrizadas
- PostgreSQL (Neon) y driver `org.postgresql`
- JWT con `com.auth0:java-jwt` 4.4.0 y contraseñas con BCrypt (`spring-security-crypto`)
- Gradle (wrapper incluido) y Docker para el despliegue


## Características y funcionalidades

- Registro público (Beneficiario, Comercio u Organización) que crea la cuenta y los datos de su rol en una
  sola transacción, inicio de sesión con JWT y perfil del usuario autenticado.
- Roles **Administrador**, **Beneficiario**, **Comercio** y **Organizacion**, con permisos por endpoint.
- Acceso por propietario: cada cuenta está vinculada (`id_usuario`) a su beneficiario, comercio u
  organización, y solo puede ver y modificar lo suyo (si no, responde 403).
- CRUD con búsqueda y filtros para todos los módulos, subrecursos (por ejemplo `/beneficiarios/{id}/alergias`)
  y endpoints `/mio` para el registro propio.
- Reglas de negocio: total de cada donación calculado a partir de sus detalles, validación de lotes
  (cantidades y fechas) y alergias asociadas a preferencias del mismo beneficiario.
- Manejo centralizado de errores con respuestas `{"mensaje": "..."}` sin detalles internos.
- Administrador inicial opcional, creado a partir de variables de entorno.

## Estructura del proyecto

```
src/main/java/com/nutricomunidad/
├── controllers/   Endpoints REST (un controlador por recurso)
├── dto/           Peticiones y respuestas con validaciones
├── errors/        ManejadorErrores (@RestControllerAdvice) y fábrica de errores
├── models/        Records que representan las tablas
├── repositories/  SQL parametrizado con JdbcTemplate (BaseRepository + Filtro)
├── security/      JWT, interceptor de autenticación, @RequiereRol, roles, CORS y admin inicial
└── services/      Lógica de negocio, transacciones y acceso por propietario
src/main/resources/application.properties
src/test/java/...  Pruebas y lanzador local con PostgreSQL embebido
sql/schema.sql     Esquema de la base de datos (idempotente) y roles iniciales
postman/           Colección y entorno de Postman
Dockerfile         Imagen para el despliegue (Render)
```
