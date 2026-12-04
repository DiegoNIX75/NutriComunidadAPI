# NutriComunidadAPI

API REST de **NutriComunidad**: gestiona cuentas y roles, beneficiarios, organizaciones, comercios,
el catálogo de alimentos y recetas, las solicitudes de apoyo, las entregas, las donaciones y el
inventario con sus lotes. La consume el frontend
[NutriComunidad](https://github.com/DiegoNIX75/NutriComunidad).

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

## Requisitos previos

- JDK 17 (si no está instalado, Gradle lo descarga automáticamente)
- Git
- Una base PostgreSQL; recomendado [Neon](https://neon.tech)
- Docker, solo para construir la imagen localmente (opcional)

## Instalación

```bash
git clone https://github.com/DiegoNIX75/NutriComunidadAPI.git
cd NutriComunidadAPI
git switch develop
```

## Variables de entorno

Copia `.env.example` como `.env` en la raíz y completa los valores. El archivo `.env` no se sube al
repositorio.

| Variable | Descripción |
| --- | --- |
| `DB_URL` | URL JDBC, por ejemplo `jdbc:postgresql://<host>.neon.tech/<base>?sslmode=require` |
| `DB_USER` / `DB_PASSWORD` | Usuario y contraseña de la base |
| `JWT_SECRET` | Cadena aleatoria de **al menos 32 caracteres** (la aplicación no arranca sin ella) |
| `JWT_EXPIRACION_HORAS` | Vigencia del token (por defecto 8) |
| `CORS_ORIGENES` | Orígenes permitidos separados por coma, con protocolo y sin `/` final. Ejemplo: `http://localhost:*,https://<frontend>.vercel.app`. Si está vacío se permite `http://localhost:*` |
| `PORT` | Puerto HTTP (por defecto 8080; Render lo asigna automáticamente) |
| `ADMIN_CORREO` / `ADMIN_PASSWORD` | Opcionales: crean el primer Administrador al iniciar si el correo no existe |
| `DB_POOL_MAX` | Opcional: tamaño máximo del pool de conexiones (por defecto 5) |

## Base de datos

1. En el *SQL Editor* de Neon ejecuta `sql/schema.sql`. Crea las tablas, las llaves, las restricciones y
   los 4 roles. Es idempotente: puede ejecutarse varias veces sin perder datos.
2. En la cadena de conexión de Neon usa el host **sin `-pooler`** y conviértela al formato JDBC:
   `postgresql://usuario:contraseña@host/base?sslmode=require` → `DB_URL=jdbc:postgresql://host/base?sslmode=require`,
   con `DB_USER` y `DB_PASSWORD` por separado.

## Ejecución local

```bash
./gradlew bootRun        # Windows: gradlew.bat bootRun
```

La API queda en `http://localhost:8080`. Comprobación: `GET /api/health/db` debe responder
«Conexión a la base de datos correcta».

- Sin Neon: `./gradlew bootTestRun` levanta la API con un PostgreSQL embebido y temporal.
- Pruebas: `./gradlew test` (38 pruebas: JWT, servicios, validaciones e integración completa).
- Docker: `docker build -t nutricomunidad-api .` y `docker run --env-file .env -p 8080:8080 nutricomunidad-api`.

## Endpoints disponibles

Todos usan el prefijo `/api`. Respuestas: 200 (consulta o edición), 201 (creación), 204 (eliminación).

| Recurso | Endpoints |
| --- | --- |
| Salud | `GET /health` · `GET /health/db` (públicos) |
| Autenticación | `POST /auth/registro` · `POST /auth/login` (públicos) · `GET/PUT /auth/yo` · `PUT /auth/yo/contrasena` |
| Usuarios (Administrador) | `GET/POST /usuarios` · `GET/PUT/DELETE /usuarios/{id}` · `PATCH /usuarios/{id}/estado` · `PATCH /usuarios/{id}/rol` |
| Roles | `GET/POST /roles` · `GET/PUT/DELETE /roles/{id}` |
| Beneficiarios | `GET/POST /beneficiarios` · `GET/PUT /beneficiarios/mio` · `GET/PUT/DELETE /beneficiarios/{id}` · `GET /beneficiarios/{id}/preferencias` · `GET /beneficiarios/{id}/solicitudes` · `GET/POST /beneficiarios/{id}/alergias` · `DELETE /beneficiarios/{id}/alergias/{idPreferencias}/{idAlimento}` |
| Preferencias | `GET/POST /preferencias` · `GET/PUT/DELETE /preferencias/{id}` |
| Organizaciones | `GET/POST /organizaciones` · `GET/PUT /organizaciones/mio` · `GET/PUT/DELETE /organizaciones/{id}` · `GET /organizaciones/{id}/solicitudes` · `GET /organizaciones/{id}/inventarios` |
| Comercios | `GET/POST /comercios` · `GET/PUT /comercios/mio` · `GET/PUT/DELETE /comercios/{id}` |
| Categorías | `GET/POST /categorias` · `GET/PUT/DELETE /categorias/{id}` · `GET /categorias/{id}/alimentos` |
| Alimentos | `GET/POST /alimentos` · `GET/PUT/DELETE /alimentos/{id}` |
| Recetas | `GET/POST /recetas` · `GET/PUT/DELETE /recetas/{id}` · `POST /recetas/{id}/ingredientes` · `PUT/DELETE /recetas/{id}/ingredientes/{idDetalle}` |
| Solicitudes | `GET/POST /solicitudes` · `GET/PUT/DELETE /solicitudes/{id}` · `PATCH /solicitudes/{id}/estado` · `GET /solicitudes/{id}/entregas` |
| Entregas | `GET/POST /entregas` · `GET/PUT/DELETE /entregas/{id}` · `PATCH /entregas/{id}/estado` |
| Donaciones | `GET/POST /donaciones` · `GET/PUT/DELETE /donaciones/{id}` · `POST /donaciones/{id}/detalles` · `PUT/DELETE /donaciones/{id}/detalles/{idDetalle}` |
| Inventarios | `GET/POST /inventarios` · `GET/PUT/DELETE /inventarios/{id}` · `GET /inventarios/{id}/lotes` |
| Lotes | `GET/POST /lotes` · `GET/PUT/DELETE /lotes/{id}` |

Los listados aceptan filtros opcionales por query string (por ejemplo `?buscar=`, `?estado=`,
`?idCategoria=`, `?caducaAntesDe=AAAA-MM-DD`).

## Autenticación y seguridad

- `POST /api/auth/login` devuelve un JWT (HMAC256) con el id, el nombre, el rol y la expiración. Las demás
  peticiones lo envían en `Authorization: Bearer <token>`.
- Las contraseñas se guardan con BCrypt y nunca se devuelven.
- El registro público no permite crear Administradores.
- Permisos por rol: la consulta del catálogo está abierta a cualquier usuario autenticado; usuarios y roles
  solo los gestiona el Administrador; cada rol modifica sus propios módulos (por ejemplo, Comercio sus
  donaciones y Organización sus solicitudes e inventario). Las eliminaciones principales son solo del
  Administrador.
- Errores: 400 (validación o regla de negocio), 401 (sin token, token inválido o expirado), 403 (sin
  permiso), 404, 409 (duplicado o registro relacionado), 500/503 (sin detalles internos).

## Pruebas con Postman

Importa postman/NutriComunidad.postman_collection.json y postman/NutriComunidad.postman_environment.json.
En el entorno define baseUrl, adminCorreo y adminPassword (los de ADMIN_CORREO y ADMIN_PASSWORD).
El login guarda el token automáticamente y la colección encadena los IDs.

## Despliegue (Render)

1. New → Web Service → este repositorio → Runtime *Docker* (usa el Dockerfile).
2. Variables: las de la tabla anterior, sin PORT. CORS_ORIGENES debe incluir el dominio del frontend
   en Vercel.
3. Comprobación: https://<servicio>.onrender.com/api/health/db.