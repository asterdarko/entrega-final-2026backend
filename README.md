# API REST de Artículos (Spring Boot + MySQL)

API REST desarrollada con Java, Spring Boot y Spring Data JPA para gestionar artículos (`Articulo`) sobre una base de datos MySQL, organizada en capas (`controller`, `service`, `repository` y `model`).

## Tecnologías utilizadas
- Java 17
- Spring Boot (Spring Web, Spring Data JPA)
- Hibernate
- MySQL
- Maven
- Postman

## Requisitos
- JDK 17 o superior
- Maven (o el wrapper `mvnw` / `mvnw.cmd` del proyecto)
- Servidor MySQL en ejecución
- Postman o un cliente HTTP similar para probar los endpoints

## Configuración de MySQL
1. Creá la base de datos `articulos_db`:
   `CREATE DATABASE articulos_db;`

2. Revisar `src/main/resources/application.properties` y dejá `spring.datasource.password=` vacío antes de subir el proyecto a GitHub:
   - `spring.datasource.url=jdbc:mysql://localhost:3306/articulos_db?useSSL=false&serverTimezone=UTC`
   - `spring.datasource.username=root`
   - `spring.datasource.password=`
   - `spring.jpa.hibernate.ddl-auto=update`
   - `spring.jpa.show-sql=true`
   - `spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect`

Al iniciar la aplicación con `ddl-auto=update`, Hibernate crea o actualiza automáticamente la tabla `articulo` (`id`, `nombre`, `precio`).

## Ejecución
Desde la carpeta raíz del proyecto (`articulo-api-mysql`), ejecutar `./mvnw spring-boot:run` (en Windows `.\mvnw.cmd spring-boot:run` o ejecutá `ArticuloApiApplication.java` desde tu editor). La API levanta en `http://localhost:8080`.

## Endpoints
URL base: `http://localhost:8080/api/articulos`

- `GET /api/articulos`: lista todos los artículos (`200 OK`).
- `GET /api/articulos/{id}`: busca un artículo por ID (`200 OK` o `404 Not Found`).
- `POST /api/articulos`: crea un artículo nuevo (`200 OK`).
- `PUT /api/articulos/{id}`: actualiza un artículo existente (`200 OK` o `404 Not Found`).
- `DELETE /api/articulos/{id}`: elimina un artículo por ID (`204 No Content` o `404 Not Found`).

Ejemplo de cuerpo JSON para `POST` y `PUT`: `{"nombre": "Teclado mecánico", "precio": 25000.0}`

## Colección de Postman
El archivo exportado de la colección (`Articulo API MySQL.postman_collection.json`) está incluido en el repositorio para importar y probar los endpoints.

## Video de demostración (subido a youtube)
https://www.youtube.com/watch?v=Y3VldTtdQIg