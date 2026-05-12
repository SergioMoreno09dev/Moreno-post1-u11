# Catálogo de Productos — Post-Contenido 1 | Unidad 11

**Programación Web — Ingeniería de Sistemas**  
**Universidad de Santander (UDES) — 2026**

Refactorización de una aplicación Spring Boot aplicando principios SOLID (SRP y DIP),
patrones DAO y DTO, Factory para conversión de objetos, y manejo centralizado de
excepciones con `@RestControllerAdvice`.
 
---

## Estructura del proyecto

```
src/main/java/com/empresa/catalogo/
├── controller/
│   └── ProductoController.java       # Endpoints REST
├── service/
│   ├── ProductoService.java          # Interfaz (DIP)
│   └── ProductoServiceImpl.java      # Implementación (SRP)
├── repository/
│   └── ProductoRepository.java       # DAO — acceso a datos
├── dto/
│   ├── ProductoRequestDTO.java       # Entrada: datos del cliente
│   └── ProductoResponseDTO.java      # Salida: datos hacia el cliente
├── entity/
│   └── Producto.java                 # Entidad JPA
├── factory/
│   └── ProductoFactory.java          # Conversión Entity ↔ DTO
└── exception/
    ├── ApiError.java                 # Estructura de error estándar
    ├── GlobalExceptionHandler.java   # Manejador centralizado
    └── RecursoNoEncontradoException.java
```
 
---

## Prerrequisitos

| Herramienta | Versión mínima |
|-------------|---------------|
| Java        | 17+           |
| Maven       | 3.9.x         |
| Spring Boot | 3.2.x         |

**Dependencias (pom.xml):**
- `spring-boot-starter-web`
- `spring-boot-starter-data-jpa`
- `spring-boot-starter-validation`
- `com.h2database:h2` (base de datos en memoria)
---

## Cómo ejecutar

**1. Clonar el repositorio**
```bash
git clone https://github.com/<tu-usuario>/apellido-post1-u11.git
cd apellido-post1-u11
```

**2. Compilar el proyecto**
```bash
mvn compile
```

**3. Iniciar la aplicación**
```bash
mvn spring-boot:run
```

---

### Ejemplo — Crear producto (POST)

**Request:**
```http
POST /api/productos
Content-Type: application/json
 
{
  "nombre": "Laptop",
  "precio": 3500000,
  "categoria": "ELECTRONICA"
}
```

**Response `201 Created`:**
```json
{
  "id": 1,
  "nombre": "Laptop",
  "precio": 3500000.0,
  "categoria": "ELECTRONICA"
}
```

### Ejemplo — Error 404

```http
GET /api/productos/999
```

```json
{
  "status": 404,
  "error": "Not Found",
  "mensaje": "Producto con id 999 no encontrado.",
  "timestamp": "2026-05-11T10:30:00",
  "path": "/api/productos/999"
}
```

### Ejemplo — Error 400 (validación)

```http
POST /api/productos
Content-Type: application/json
 
{}
```

```json
{
  "status": 400,
  "error": "Bad Request",
  "mensaje": "nombre: El nombre es obligatorio; precio: El precio debe ser mayor a cero",
  "timestamp": "2026-05-11T10:30:00",
  "path": "/api/productos"
}
```
 
---

## Evidencias

- mvn compile
![mvnCompile](capturas/checkpoint1_mvnCompile.png)

- Get vacio
![GetVacioPostman](capturas/postman_getVacio.png)

- Post 201
![Post201](capturas/postman_post201.png)

- Get 404
![Get404](capturas/get999_status404.png)

- Post 400
![Post400](capturas/post_status400.png)