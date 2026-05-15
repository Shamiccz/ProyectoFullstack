# Proyecto Semestral de Arquitectura de Microservicios

## Descripción del proyecto
Este proyecto corresponde al desarrollo de una solución basada en arquitectura de microservicios para la asignatura **DSY1103 Desarrollo FullStack 1**. El objetivo es construir un sistema distribuido con microservicios independientes, persistencia real, validaciones robustas, manejo de errores, endpoints REST y separación por capas bajo el patrón CSR (Controller, Service, Repository), tal como exige la pauta de evaluación [file:1].

El dominio trabajado por el equipo corresponde a una plataforma de **e-commerce**, donde cada microservicio resuelve una responsabilidad específica del negocio, como gestión de categorías, productos, órdenes, pagos, envíos y otros módulos de apoyo. La arquitectura considera bases de datos separadas por servicio, uso de DTOs, reglas de negocio, logs estructurados y comunicación entre microservicios según el contexto del sistema [file:1][cite:216].

## Estudiantes
- AGUSTIN EDUARDO FIGUEROA REYES
- [Completar nombre estudiante 2]
- [Completar nombre estudiante 3, si aplica]

## Funcionalidades implementadas
Las funcionalidades implementadas o consideradas en el proyecto incluyen:

- CRUD completo para las entidades principales de cada microservicio, con persistencia real mediante JPA/Hibernate [file:1].
- Separación de responsabilidades por capas usando el patrón CSR: controller, service y repository [file:1].
- Validaciones con Bean Validation en DTOs de entrada para proteger la integridad de los datos [file:1].
- Respuestas REST estructuradas en formato JSON usando `ResponseEntity` [file:1].
- Manejo centralizado de excepciones mediante `ControllerAdvice` [file:1].
- Logs estructurados con SLF4J para trazabilidad de operaciones clave [file:1].
- Comunicación entre microservicios mediante WebClient o Feign Client, según la necesidad del flujo de negocio [file:1].
- Reglas de negocio en la capa service, por ejemplo validación de duplicados, existencia de registros remotos y control de estados [file:1].
- Organización del proyecto en repositorio GitHub con estructura modular y paquetes según responsabilidad [file:1].

## Microservicios del proyecto
Ejemplo de microservicios contemplados en la solución:

- ms-auth
- ms-usuario
- ms-categoria
- ms-producto
- ms-inventario
- ms-carrito
- ms-orden
- ms-pago
- ms-envio
- ms-notificacion

> Ajustar este listado para que coincida exactamente con los microservicios implementados por el equipo.

## Tecnologías utilizadas
- Java 17
- Spring Boot
- Spring Web
- Spring Data JPA
- Spring Validation
- Spring Security
- WebClient / Feign Client
- MySQL
- Lombok
- Maven
- Postman
- Git y GitHub

## Pasos para ejecutar
### 1. Clonar el repositorio
```bash
git clone <URL_DEL_REPOSITORIO>
cd <NOMBRE_DEL_REPOSITORIO>
```

### 2. Crear las bases de datos
Crear una base de datos por cada microservicio en MySQL. Por ejemplo:

```sql
CREATE DATABASE ms_categoria;
CREATE DATABASE ms_producto;
CREATE DATABASE ms_inventario;
CREATE DATABASE ms_orden;
CREATE DATABASE ms_pago;
CREATE DATABASE ms_envio;
```

### 3. Configurar credenciales
Editar el archivo `application.properties` de cada microservicio y ajustar los valores de conexión a la base de datos:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/nombre_basedatos
spring.datasource.username=root
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=update
```

### 4. Instalar dependencias
Desde la carpeta de cada microservicio, ejecutar:

```bash
mvn clean install
```

### 5. Levantar los microservicios
Ejecutar cada microservicio desde IntelliJ IDEA, VS Code o con Maven:

```bash
mvn spring-boot:run
```

### 6. Probar la API
Usar Postman u otra herramienta REST para probar los endpoints disponibles en cada servicio. La pauta exige pruebas REST funcionales y respuestas JSON coherentes [file:1].

## Estructura general del proyecto
```text
microservicios-ecommerce/
├── ms-auth/
├── ms-usuario/
├── ms-categoria/
├── ms-producto/
├── ms-inventario/
├── ms-carrito/
├── ms-orden/
├── ms-pago/
├── ms-envio/
├── ms-notificacion/
└── README.md
```

## Observaciones
- Cada microservicio debe mantener independencia funcional y su propia base de datos [file:1].
- Se recomienda ejecutar primero los servicios base, como autenticación, usuarios, categorías y productos, antes de levantar servicios dependientes como pagos o envíos [file:1].
- Antes de la defensa técnica, verificar compilación, persistencia, pruebas REST y consistencia de logs y respuestas HTTP, ya que esos puntos forman parte directa de la evaluación [file:1].
