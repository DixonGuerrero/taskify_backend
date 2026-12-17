# Taskify Backend

![Taskify Logo](./assets/Taskify.svg)

![Java](https://img.shields.io/badge/Java-21-007396?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4.1-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Driver%20JDBC-4169E1?logo=postgresql&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Hexagonal-4A5568)
![License](https://img.shields.io/badge/License-MIT-blue)

Taskify es una API REST + WebSocket para gestión de proyectos y tareas en equipo: usuarios y roles, proyectos con invitación por código, tareas con prioridad/estado/archivos adjuntos, catálogo de imágenes de perfil y proyecto, y notificaciones en tiempo real.

Está construida con **arquitectura hexagonal (puertos y adaptadores)**, lo que permite cambiar de proveedor de almacenamiento, instancia de base de datos o estrategia de autenticación sin modificar la lógica de dominio.

> 🔗 **Frontend oficial:** [taskify_frontend](https://github.com/DixonGuerrero/taskify_frontend) (Angular 19 + PrimeNG + Tailwind CSS)

## Tabla de contenidos

- [Qué hace la aplicación](#qué-hace-la-aplicación)
- [Arquitectura hexagonal](#arquitectura-hexagonal)
- [Desacoplamiento en la práctica](#desacoplamiento-en-la-práctica)
- [Stack tecnológico](#stack-tecnológico)
- [Cómo ejecutar el proyecto](#cómo-ejecutar-el-proyecto)
- [Referencia de variables de entorno](#referencia-de-variables-de-entorno)
- [Configurar la base de datos](#configurar-la-base-de-datos)
- [Configurar el almacenamiento de archivos](#configurar-el-almacenamiento-de-archivos)
- [Autenticación y ejemplos de uso](#autenticación-y-ejemplos-de-uso)
- [Mapa de endpoints y roles](#mapa-de-endpoints-y-roles)
- [Docker](#docker)
- [Tests](#tests)
- [Consideraciones y limitaciones conocidas](#consideraciones-y-limitaciones-conocidas)
- [Licencia](#licencia)

## Qué hace la aplicación

- **Autenticación:** registro/login con usuario y contraseña (JWT), o login social opcional con **Google** y **GitHub** (OAuth2). El token viaja como cookie `httpOnly` para clientes web o como header `Authorization: Bearer` para clientes de escritorio/móvil (ver [Autenticación y ejemplos de uso](#autenticación-y-ejemplos-de-uso)).
- **Usuarios y roles:** `ADMIN` y `USER`, con permisos diferenciados por endpoint y método HTTP (ver `SecurityConfig`).
- **Proyectos:** creación, edición, borrado, invitación a miembros por código único, límite de 6 miembros por proyecto, estados (`IN_PROGRESS`, `COMPLETED`, `CANCELLED`).
- **Tareas:** CRUD completo dentro de un proyecto, asignación a un usuario, prioridad (`HIGH`/`MEDIUM`/`LOW`), estado (`PENDING`/`IN_PROGRESS`/`COMPLETED`), archivos adjuntos.
- **Imágenes:** catálogo para avatar de usuario e imagen de proyecto, con validación de formato (`JPEG`/`PNG`/`JPG`/`WEBP`) y tamaño máximo (`5MB`).
- **Archivos:** entidad genérica de archivo (usada por tareas e imágenes) con metadata propia (nombre, tamaño, extensión, dueño) y almacenamiento desacoplado del proveedor concreto.
- **Notificaciones en tiempo real:** al asignar una tarea se dispara una notificación que se persiste y se empuja por WebSocket (STOMP + SockJS) al usuario asignado; también hay endpoints REST para consultarlas y marcarlas como leídas.

## Arquitectura hexagonal

El código está organizado en tres capas con una dirección de dependencia estricta (siempre hacia adentro):

```mermaid
flowchart LR
    Client["Frontend Angular / Cliente REST"] --> Rest["Input Adapters<br/>REST Controllers + Security + WebSocket"]
    Rest --> InPorts["Input Ports<br/>(*ServicePort)"]
    InPorts --> Services["Application Services<br/>(Casos de uso)"]
    Services --> Domain["Domain<br/>Models, Enums, Exceptions"]
    Services --> OutPorts["Output Ports<br/>(*PersistencePort, FileStoragePort)"]
    OutPorts --> Jpa["PostgreSQL<br/>(Spring Data JPA)"]
    OutPorts --> Storage["File Storage<br/>Local | MinIO | Firebase"]
```

```text
src/main/java/com/taskify/taskifyApi/
├── domain/            # Núcleo: modelos, enums, excepciones. Cero dependencias de Spring/JPA.
├── application/       # Casos de uso (services) + puertos (interfaces)
│   ├── ports/input/    -> contratos que exponen los casos de uso ("qué puede pedir el exterior")
│   ├── ports/output/   -> contratos que el caso de uso necesita del exterior ("qué necesita el negocio")
│   └── service/        -> implementación de los casos de uso, solo habla con puertos
└── infrastructure/    # Adaptadores concretos
    ├── input/          -> controllers REST, seguridad, config WebSocket, mappers HTTP
    └── output/         -> JPA (Postgres), MinIO, Firebase, disco local, email, websocket
```

La regla de oro: **`application/service` nunca importa nada de `infrastructure`**, solo interfaces (`ports`). Ventajas concretas en este repositorio:

- **Testear sin base de datos ni red:** `LocalStorageAdapterTest` corre en milisegundos sin Spring ni Postgres.
- **Cambiar de proveedor sin tocar el dominio:** pasar de MinIO a almacenamiento local implicó añadir una clase implementando `FileStoragePort`, sin cambios en `TaskService`, `ImageService`, controllers ni DTOs.
- **Cero acoplamiento a Spring en el dominio:** `domain/model/*.java` son POJOs planos.

## Desacoplamiento en la práctica

### Almacenamiento de archivos — 3 implementaciones intercambiables

El puerto de salida `application/ports/output/FileStoragePort.java` define el contrato mínimo del negocio:

```java
public interface FileStoragePort {
    String uploadFile(InputStream fileStream, String fileName, String contentType) throws IOException;
    String getFileUrl(String storageKey) throws Exception;
    void deleteFile(String storageKey);
}
```

Existen **tres adaptadores** seleccionables mediante `STORAGE_TYPE`, sin recompilar ni modificar lógica de negocio:

| `STORAGE_TYPE` | Adaptador | Cuándo usarlo | Infra externa requerida |
|---|---|---|---|
| `local` | `LocalStorageAdapter` | Desarrollo/pruebas y entorno local | Ninguna — guarda en disco y sirve por `/uploads/**` |
| `minio` (default) | `MinioStorageAdapter` | Self-hosted, staging, producción propia | Servidor MinIO (o compatible con S3) |
| `firebase` | `FirebaseStorageAdapter` | Ecosistema Google Cloud / Firebase | Proyecto Firebase + clave de cuenta de servicio |

Ver la guía paso a paso en [Configurar el almacenamiento de archivos](#configurar-el-almacenamiento-de-archivos).

### Persistencia

`application/ports/output/*PersistencePort.java` (`UserPersistencePort`, `TaskPersistencePort`, etc.) desacopla la persistencia mediante un único adaptador actual (Spring Data JPA + Hibernate sobre **PostgreSQL**). Puedes cambiar de instancia de Postgres modificando `URL_DB`/`USER_DB`/`PASSWORD_DB`, o añadir un adaptador para otro motor implementando los mismos puertos.

## Stack tecnológico

- **Lenguaje / runtime:** Java 21
- **Framework:** Spring Boot 3.4.1
- **Persistencia:** Spring Data JPA + Hibernate, PostgreSQL
- **Seguridad:** Spring Security 6, JWT (`java-jwt` 4.5.0), OAuth2 Client (Google, GitHub)
- **Tiempo real:** WebSocket + STOMP (`spring-boot-starter-websocket` + SockJS)
- **Almacenamiento de archivos:** MinIO (`8.6.0`), Firebase Admin SDK (`9.4.3`), filesystem local
- **Mapeo y utilidades:** MapStruct (`1.6.3`), Lombok (`1.18.44`)
- **Build:** Maven (wrapper incluido, `./mvnw`)
- **Contenerización:** Docker / Docker Compose

## Cómo ejecutar el proyecto

### Requisitos previos

- JDK 21
- Maven 3.x (o usar `./mvnw`, incluido)
- Una instancia de PostgreSQL accesible (local, Docker o remota)
- Docker y Docker Compose (opcional, solo si prefieres ejecutar en contenedor)

### 1. Clonar y configurar variables de entorno

```bash
git clone https://github.com/DixonGuerrero/taskify_backend.git
cd taskify_backend
cp .env.example .env
```

Edita `.env` con tus credenciales de PostgreSQL, clave JWT y proveedor de almacenamiento (`STORAGE_TYPE=local` recomendado para desarrollo). Consulta la [Referencia de variables de entorno](#referencia-de-variables-de-entorno) para ver cada opción.

> ⚠️ **Nada carga `.env` automáticamente** al ejecutar `./mvnw spring-boot:run` desde terminal. Antes de arrancar o correr la suite completa de tests, exporta las variables a tu shell:
> ```bash
> set -a && source .env && set +a
> ```
> Si usas Docker Compose, `docker-compose.yml` ya carga `.env` con `env_file: .env`.

### 2. Construir

```bash
./mvnw clean install -DskipTests
```

> Se usa `-DskipTests` en la compilación inicial porque `TaskifyApiApplicationTests` levanta el contexto completo de Spring y requiere una base de datos accesible con `.env` exportado (mismo motivo por el cual el `Dockerfile` compila con `-DskipTests`). Para correr pruebas, revisa la sección [Tests](#tests).

### 3. Ejecutar

```bash
set -a && source .env && set +a
./mvnw spring-boot:run
```

O, tras construir el JAR:

```bash
java -jar target/taskifyApi-0.0.1-SNAPSHOT.jar
```

La API queda disponible en `http://localhost:8080`.

### 4. Primer arranque: datos semilla y archivos por defecto

En una base de datos vacía, el perfil `dev` ejecuta `DataSeeder` (`infrastructure/output/config/DataSeeder.java`) una única vez (es idempotente: si ya existen roles, no hace nada) y crea en base de datos:

- Los roles `ADMIN` y `USER`.
- El usuario administrador de desarrollo: username `admin`, email `admin@taskify.dev`, contraseña `Admin123!`.
- Dos **registros** en las tablas de archivos/imágenes (`ImageType.USER` y `ImageType.PROJECT`) apuntando a:
  - `seed/default-user-avatar.png`
  - `seed/default-project-image.png`

> ⚠️ **Importante sobre los archivos físicos:** `DataSeeder` crea únicamente los registros en PostgreSQL; **no copia ni sube los archivos PNG físicos**.
> - Con `STORAGE_TYPE=local`, asegúrate de colocar ambos archivos en `${LOCAL_STORAGE_DIR}/seed/` (por defecto `./storage-data/seed/default-user-avatar.png` y `./storage-data/seed/default-project-image.png`). Si faltan, el endpoint `/uploads/seed/...` devolverá `404` y las imágenes por defecto se verán rotas en el frontend.
> - Sin al menos un rol `USER` y una imagen de tipo `USER` en la base de datos, **el registro de nuevos usuarios falla**. En el perfil `prod` (`ddl-auto: validate`) el seeder no corre; los datos iniciales deben sembrarse aparte.

## Referencia de variables de entorno

Configuradas en `src/main/resources/application.yml` y perfiles asociados:

| Variable | Obligatoria | Default | Descripción |
|---|---|---|---|
| `SPRING_PROFILES_ACTIVE` | Recomendada | — | `dev` o `prod`; añade `,oauth2` para login social (`dev,oauth2`) |
| `URL_DB` | Sí | — | URL JDBC de PostgreSQL |
| `USER_DB` | Sí | — | Usuario de PostgreSQL |
| `PASSWORD_DB` | Sí | — | Contraseña de PostgreSQL |
| `JWT_KEY_SECRET` | Sí | — | Clave secreta para firmar/validar JWT |
| `ISSUER_GENERATOR` | Sí | — | Issuer del token JWT (ej. `TASKIFY_APP_BACKEND`) |
| `JWT_EXPIRATION` | No | `86400000` | Expiración del token en ms (24 h por defecto) |
| `COOKIE_SECURE` | No | `false` | `true` en HTTPS (`application-dev.yml` fija `false`; `application-prod.yml` fija `true`) |
| `APP_WEB_URL` | Sí | — | Origen del frontend para CORS, redirect OAuth2 y WebSocket (ej. `http://localhost:4200`) |
| `EMAIL_USERNAME` | Sí | — | Requerida por binding de `EmailProperties` (ver [Limitaciones](#consideraciones-y-limitaciones-conocidas)) |
| `EMAIL_PASSWORD` | Sí | — | Requerida por binding de `EmailProperties` |
| `STORAGE_TYPE` | No | `minio` | Backend de archivos: `local`, `minio` o `firebase` |
| `LOCAL_STORAGE_DIR` | Si `local` | `./storage-data` | Directorio local donde se guardan los archivos |
| `LOCAL_STORAGE_BASE_URL` | Si `local` | `http://localhost:8080/uploads` | URL base pública para construir los enlaces de descarga |
| `MINIO_URL` | Si `minio` | — | URL del servidor MinIO |
| `MINIO_ACCESS_KEY` | Si `minio` | — | Access key de MinIO |
| `MINIO_SECRET_KEY` | Si `minio` | — | Secret key de MinIO |
| `MINIO_BUCKET` | Si `minio` | — | Nombre del bucket (se crea si no existe) |
| `MINIO_URL_EXPIRATION` | Si `minio` | `3600` | Segundos de validez de las URLs prefirmadas |
| `FIREBASE_STORAGE_BUCKET` | Si `firebase` | — | Bucket de Firebase Storage (`*.firebasestorage.app`) |
| `GOOGLE_AUTH_ID_CLIENT` / `GOOGLE_AUTH_SECRET_CLIENT` | Si perfil `oauth2` | — | Credenciales OAuth2 de Google |
| `GITHUB_AUTH_ID_CLIENT` / `GITHUB_AUTH_SECRET_CLIENT` | Si perfil `oauth2` | — | Credenciales OAuth2 de GitHub |

## Configurar la base de datos

Cualquier instancia de PostgreSQL sirve indicando `URL_DB`, `USER_DB` y `PASSWORD_DB`:

| Escenario | Ejemplo de `URL_DB` |
|---|---|
| Postgres local | `jdbc:postgresql://localhost:5432/taskify_db` |
| Postgres en Docker (`docker run -p 5432:5432 ...`) | `jdbc:postgresql://localhost:5432/taskify_db` |
| Postgres remoto / managed | `jdbc:postgresql://mi-host.provider.com:5432/taskify_db` |

> Si conectas a un servidor remoto y ves errores de negociación SSL, puedes añadir `?sslmode=require` o `?sslmode=disable` al final de `URL_DB` (parámetro estándar del driver JDBC de PostgreSQL).

El manejo del esquema depende del perfil:
- `dev` → `ddl-auto: update` (Hibernate crea/actualiza tablas automáticamente).
- `prod` → `ddl-auto: validate` (no altera el esquema; asume tablas previamente creadas).

## Configurar el almacenamiento de archivos

Elige el proveedor con `STORAGE_TYPE` en tu `.env`.

### Opción recomendada para desarrollo: `local`

Sin dependencias externas: guarda en disco y sirve los archivos vía `/uploads/**`.

```dotenv
STORAGE_TYPE=local
LOCAL_STORAGE_DIR=./storage-data
LOCAL_STORAGE_BASE_URL=http://localhost:8080/uploads
```

Al arrancar se crea la carpeta automáticamente y cada archivo queda disponible en `http://localhost:8080/uploads/<clave>`. Recuerda colocar las imágenes semilla en `./storage-data/seed/`.

### `minio` (default en `application.yml`, self-hosted / producción propia)

1. Levanta un servidor MinIO, por ejemplo con Docker:
   ```bash
   docker run -p 9000:9000 -p 9001:9001 \
     -e MINIO_ROOT_USER=admin -e MINIO_ROOT_PASSWORD=admin12345 \
     minio/minio server /data --console-address ":9001"
   ```
2. Configura en `.env`:
   ```dotenv
   STORAGE_TYPE=minio
   MINIO_URL=http://localhost:9000
   MINIO_ACCESS_KEY=admin
   MINIO_SECRET_KEY=admin12345
   MINIO_BUCKET=taskify-storage
   MINIO_URL_EXPIRATION=3600
   ```
   El bucket se crea automáticamente si no existe. Las URLs de descarga son prefirmadas (*presigned*) y expiran según `MINIO_URL_EXPIRATION` (en segundos).

### `firebase` (Google Cloud / Firebase Storage)

1. Crea un proyecto de Firebase y habilita Cloud Storage.
2. Genera la clave privada de cuenta de servicio (Firebase Console → Configuración del proyecto → Cuentas de servicio) y guárdala en `src/main/resources/firebase/clave_privada.json` (ruta ignorada en `.gitignore`).
3. Configura en `.env`:
   ```dotenv
   STORAGE_TYPE=firebase
   FIREBASE_STORAGE_BUCKET=tu-proyecto.firebasestorage.app
   ```

## Autenticación y ejemplos de uso

- **Usuario y contraseña:** `POST /api/auth/v1/signup` y `POST /api/auth/v1/login` devuelven un `AuthResponse` con el JWT.
- **OAuth2 (opcional):** rutas `/oauth2/authorization/google` y `/oauth2/authorization/github`. Al autenticarse, crea el usuario si no existe, emite la cookie `jwt` y redirige a `${APP_WEB_URL}/auth/callback`. Solo se habilita cuando `oauth2` está incluido en `SPRING_PROFILES_ACTIVE` (`src/main/resources/application-oauth2.yml`).
- **Transporte del token (`X-Client-Type`):**
  - `X-Client-Type: WEB` (o sin header): guarda el token en cookie `httpOnly` (`SameSite=Strict`) llamada `jwt`.
  - `X-Client-Type: DESKTOP`: requiere enviar `Authorization: Bearer <token>` en las peticiones protegidas.
- **Convención JSON:** todos los DTOs utilizan **snake_case** (`spring.jackson.property-naming-strategy: SNAKE_CASE`), por ejemplo `first_name`, `due_date`, `image_id`.

### Ejemplos rápidos con `curl`

**1. Login como cliente web (guardando cookie en `cookies.txt`):**

```bash
curl -i -c cookies.txt -X POST http://localhost:8080/api/auth/v1/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"Admin123!"}'

curl -b cookies.txt http://localhost:8080/api/users/v1/session-user
```

**2. Login como cliente `DESKTOP` (usando Bearer token):**

```bash
curl -s -X POST http://localhost:8080/api/auth/v1/login \
  -H "Content-Type: application/json" \
  -H "X-Client-Type: DESKTOP" \
  -d '{"username":"admin","password":"Admin123!"}'

# Usa el access_token devuelto:
curl http://localhost:8080/api/users/v1/session-user \
  -H "X-Client-Type: DESKTOP" \
  -H "Authorization: Bearer <TU_ACCESS_TOKEN>"
```

## Mapa de endpoints y roles

Todos los endpoints REST cuelgan de `/api` (detalle completo en `infrastructure/input/controller/rest/*RestAdapter.java` y `SecurityConfig.java`):

| Recurso | Base | Operaciones principales | Acceso por rol |
|---|---|---|---|
| Auth | `/api/auth/v1` | `POST /signup`, `POST /login`, `POST /logout` | `PUBLIC` |
| OAuth2 | `/oauth2/authorization/*` | Login social con `google` / `github` (requiere perfil `oauth2`) | `PUBLIC` |
| Archivos públicos (local) | `/uploads/**` | Descarga directa cuando `STORAGE_TYPE=local` | `PUBLIC` |
| WebSocket | `/api/ws` | Handshake SockJS + STOMP; notificaciones en `/user/{userId}/notification` | `PUBLIC` (handshake) |
| Usuarios | `/api/users/v1` | `GET /` (listar) | `ADMIN` |
| | | `GET /{id}`, `GET /session-user`, `PUT /{id}`, `DELETE /{id}` | `ADMIN`, `USER` |
| Proyectos | `/api/projects/v1` | `GET /` (listar todos) | `ADMIN` |
| | | `GET /{id}`, `GET /invite-code/{code}`, `GET /creator-id/{id}`, `GET /by-ids`, `GET /by-member/{id}`, `POST /`, `POST /{id}/add-member/{id-member}`, `PUT /{id}`, `DELETE /{id}` | `ADMIN`, `USER` |
| Tareas | `/api/tasks/v1` | `GET /{id}`, `GET /project/{project-id}`, `GET /assigned/{user-assigned-id}`, `GET /project/{project-id}/status/{status}`, `POST /`, `POST /{id}/add-file`, `PUT /{id}`, `DELETE /{id}` | `ADMIN`, `USER` |
| Imágenes | `/api/images/v1` | `GET /`, `GET /{id}`, `GET /type/{type}` | `ADMIN`, `USER` |
| | | `POST /` (multipart: `image`, `metadata`), `DELETE /{id}` | `ADMIN` |
| Archivos | `/api/files/v1` | `GET /`, `POST /` (multipart: `file`) | `ADMIN` |
| | | `GET /{id}`, `DELETE /{id}` | `ADMIN`, `USER` |
| Notificaciones | `/api/notification/v1` | `GET /unread/{userId}`, `POST /mark-as-read/{notificationId}`, `POST /mark-all-as-read/{userId}` | `ADMIN`, `USER` |

## Docker

```bash
docker-compose up --build
```

Consideraciones importantes de `docker-compose.yml`:

- **Solo levanta la API:** no incluye un contenedor de PostgreSQL. Asegúrate de tener Postgres corriendo y que `URL_DB` en `.env` sea alcanzable desde el contenedor (por ejemplo `jdbc:postgresql://host.docker.internal:5432/taskify_db` en Docker Desktop si Postgres corre en tu máquina).
- **Puerto expuesto:** mapea el puerto `80` del host al `8080` del contenedor (`http://localhost`). Si conectas el [frontend](https://github.com/DixonGuerrero/taskify_frontend) contra este contenedor, ajusta `API_URL` en el frontend a `http://localhost/api` (y `LOCAL_STORAGE_BASE_URL=http://localhost/uploads` si usas storage local).
- **Persistencia local:** con `STORAGE_TYPE=local` dentro de Docker, los archivos viven en `/root/storage-data` dentro del contenedor y se pierden al recrearlo. Añade `volumes: ["./storage-data:/root/storage-data"]` al servicio en `docker-compose.yml` para persistirlos en tu host.

## Tests

**Tests unitarios sin base de datos (corren en milisegundos):**

```bash
./mvnw test -Dtest=LocalStorageAdapterTest
```

**Suite completa (incluye `TaskifyApiApplicationTests`, que requiere `.env` exportado y PostgreSQL disponible):**

```bash
set -a && source .env && set +a
./mvnw test
```

## Consideraciones y limitaciones conocidas

- **Email configurado pero no usado:** `EMAIL_USERNAME` y `EMAIL_PASSWORD` son obligatorias por el *binding* de `EmailProperties`, aunque ningún caso de uso actual envía correos todavía.
- **Cobertura de tests limitada:** actualmente hay tests unitarios para `LocalStorageAdapter` y el test de carga de contexto (`TaskifyApiApplicationTests`); los services y controllers aún no cuentan con suite unitaria/integración propia.
- **Autorización por rol, no por pertenencia:** `SecurityConfig` valida roles (`ADMIN`/`USER`), pero los endpoints no verifican si el usuario autenticado es creador o miembro del proyecto/tarea que consulta o modifica. Tenerlo en cuenta antes de desplegar fuera de un entorno de confianza.

## Licencia

Este proyecto está bajo la Licencia MIT.
