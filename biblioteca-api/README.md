# 📚 API Biblioteca

Una API REST para la gestión de una biblioteca digital, construida con Spring Boot. Permite crear, leer, actualizar y eliminar libros, así como buscar libros por palabras clave.

## 🎯 Características

- ✅ Listar todos los libros
- ✅ Obtener detalles de un libro específico
- ✅ Crear nuevos libros
- ✅ Actualizar información de libros
- ✅ Eliminar libros
- ✅ Buscar libros por palabras clave
- ✅ Validación de datos de entrada
- ✅ Base de datos H2 embebida

## 📋 Requisitos Previos

- **Java 17** o superior
- **Maven 3.8.1** o superior
- **Git** (opcional, para clonar el repositorio)

## 🚀 Instalación

### 1. Clonar el repositorio
```bash
git clone <URL-del-repositorio>
cd biblioteca-api
```

### 2. Compilar el proyecto
```bash
mvn clean install
```

### 3. Ejecutar la aplicación
```bash
mvn spring-boot:run
```

La aplicación se iniciará en `http://localhost:8080`

### Acceso a la consola H2
- **URL:** `http://localhost:8080/h2-console`
- **JDBC URL:** `jdbc:h2:mem:testdb`

## 📚 Endpoints

### 1. Listar todos los libros
**Descripción:** Obtiene una lista de todos los libros registrados en la biblioteca.

- **Método HTTP:** `GET`
- **Ruta:** `/api/libros`
- **Parámetros:** Ninguno
- **Respuesta:** Array de libros (HTTP 200)

#### Ejemplo de Respuesta:
```json
[
  {
    "id": 1,
    "titulo": "El Quijote",
    "autor": "Miguel de Cervantes",
    "isbn": "978-84-250-2543-0",
    "anioPublicacion": 1605,
    "categoria": "Novela Clásica"
  },
  {
    "id": 2,
    "titulo": "Cien Años de Soledad",
    "autor": "Gabriel García Márquez",
    "isbn": "978-84-322-0600-2",
    "anioPublicacion": 1967,
    "categoria": "Ficción"
  }
]
```

---

### 2. Obtener un libro específico
**Descripción:** Obtiene los detalles de un libro específico mediante su ID.

- **Método HTTP:** `GET`
- **Ruta:** `/api/libros/{id}`
- **Parámetros:**
  - `id` (Path Parameter): ID del libro
- **Respuesta:** Objeto libro (HTTP 200) o mensaje de error (HTTP 404)

#### Ejemplo de Respuesta:
```json
{
  "id": 1,
  "titulo": "El Quijote",
  "autor": "Miguel de Cervantes",
  "isbn": "978-84-250-2543-0",
  "anioPublicacion": 1605,
  "categoria": "Novela Clásica"
}
```

---

### 3. Crear un nuevo libro
**Descripción:** Crea un nuevo libro en la biblioteca.

- **Método HTTP:** `POST`
- **Ruta:** `/api/libros`
- **Headers:** `Content-Type: application/json`
- **Body:** Objeto libro sin el campo `id`
- **Respuesta:** Objeto libro creado (HTTP 201)

#### Ejemplo de Solicitud:
```json
{
  "titulo": "Don Juan",
  "autor": "José Zorrilla",
  "isbn": "978-84-339-0299-0",
  "anioPublicacion": 1844,
  "categoria": "Drama"
}
```

#### Ejemplo de Respuesta:
```json
{
  "id": 3,
  "titulo": "Don Juan",
  "autor": "José Zorrilla",
  "isbn": "978-84-339-0299-0",
  "anioPublicacion": 1844,
  "categoria": "Drama"
}
```

---

### 4. Actualizar un libro
**Descripción:** Actualiza la información de un libro existente.

- **Método HTTP:** `PUT`
- **Ruta:** `/api/libros/{id}`
- **Headers:** `Content-Type: application/json`
- **Parámetros:**
  - `id` (Path Parameter): ID del libro a actualizar
- **Body:** Objeto con los campos a actualizar
- **Respuesta:** Objeto libro actualizado (HTTP 200)

#### Ejemplo de Solicitud:
```json
{
  "titulo": "Don Juan (Edición Revisada)",
  "autor": "José Zorrilla",
  "isbn": "978-84-339-0299-0",
  "anioPublicacion": 1844,
  "categoria": "Drama Clásico"
}
```

#### Ejemplo de Respuesta:
```json
{
  "id": 3,
  "titulo": "Don Juan (Edición Revisada)",
  "autor": "José Zorrilla",
  "isbn": "978-84-339-0299-0",
  "anioPublicacion": 1844,
  "categoria": "Drama Clásico"
}
```

---

### 5. Eliminar un libro
**Descripción:** Elimina un libro de la biblioteca.

- **Método HTTP:** `DELETE`
- **Ruta:** `/api/libros/{id}`
- **Parámetros:**
  - `id` (Path Parameter): ID del libro a eliminar
- **Respuesta:** Sin contenido (HTTP 204)

---

### 6. Buscar libros por palabra clave
**Descripción:** Busca libros que contengan la palabra clave en título, autor o categoría.

- **Método HTTP:** `GET`
- **Ruta:** `/api/libros/buscar`
- **Parámetros:**
  - `q` (Query Parameter): Palabra clave para buscar
- **Respuesta:** Array de libros que coinciden (HTTP 200)

#### Ejemplo de Solicitud:
```
GET /api/libros/buscar?q=Zorrilla
```

#### Ejemplo de Respuesta:
```json
[
  {
    "id": 3,
    "titulo": "Don Juan",
    "autor": "José Zorrilla",
    "isbn": "978-84-339-0299-0",
    "anioPublicacion": 1844,
    "categoria": "Drama"
  }
]
```

---

## 🧪 Pruebas de los Endpoints

### Usando cURL
 Crear un libro
curl -X POST http://localhost:8080/api/libros \
 -H "Content-Type: application/json" \
 -d '{"titulo":"Clean Code","autor":"Robert C. Martin","isbn":"978-
0132350884","anioPublicacion":2008,"categoria":"Ingeniería de
Software"}'
![alt text](image.png)

# Listar todos los libros
curl http://localhost:8080/api/libros
# Buscar por palabra
curl "http://localhost:8080/api/libros/buscar?q=Clean"
# Eliminar libro con id=1
curl -X DELETE http://localhost:8080/api/libros/
## 📊 Modelo de Datos

### Libro
| Campo | Tipo | Validación | Descripción |
|-------|------|-----------|-------------|
| `id` | Long | Generado automáticamente | Identificador único del libro |
| `titulo` | String | No vacío, requerido | Título del libro |
| `autor` | String | No vacío, requerido | Autor del libro |
| `isbn` | String | No vacío, único, requerido | Código ISBN del libro |
| `anioPublicacion` | Integer | Mínimo 1800 | Año de publicación del libro |
| `categoria` | String | Opcional | Categoría o género del libro |

---

## 🏗️ Estructura del Proyecto

```
biblioteca-api/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/universidad/patrones/biblioteca_api/
│   │   │       ├── BibliotecaApiApplication.java        (Clase principal)
│   │   │       ├── Libro.java                           (Modelo de datos)
│   │   │       ├── controller/
│   │   │       │   └── LibroController.java             (Controlador REST)
│   │   │       ├── repository/
│   │   │       │   └── LibroRepository.java             (Acceso a datos)
│   │   │       └── service/
│   │   │           └── LibroService.java                (Lógica de negocio)
│   │   └── resources/
│   │       └── application.properties                   (Configuración)
│   └── test/
│       └── java/
│           └── BibliotecaApiApplicationTests.java       (Pruebas)
├── pom.xml                                               (Configuración Maven)
└── README.md                                             (Este archivo)
```

---

## 🛠️ Tecnologías Utilizadas

- **Spring Boot 4.0.6** - Framework de desarrollo
- **Spring Data JPA** - Acceso a datos con ORM
- **H2 Database** - Base de datos embebida
- **Java 17** - Lenguaje de programación
- **Maven** - Gestor de dependencias y compilación
- **Lombok** - Reducción de código boilerplate
- **Jakarta Validation** - Validación de datos

---

## 📝 Validaciones

La API valida los siguientes campos:

- **Título:** No puede estar vacío
- **Autor:** No puede estar vacío
- **ISBN:** No puede estar vacío y debe ser único
- **Año de Publicación:** Debe ser mayor o igual a 1800

### Ejemplo de Error de Validación:
```json
{
  "status": 400,
  "message": "Validation failed",
  "errors": {
    "titulo": "El título no puede estar vacío"
  }
}

---

## 📄 Licencia

Este proyecto está bajo la licencia MIT.

---

## 👨‍💻 Autor

Jhony Quintero
