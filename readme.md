# 📦 Sistema de Inventarios de Productos - Backend

**Readme realizado por Jorge Herraiz Soler**

---

## 📝 Descripción del proyecto

Este proyecto es un **backend para un Sistema de Inventarios de Productos**, desarrollado con **Spring Boot** y **MySQL**.  
Su propósito es gestionar productos dentro de un inventario, permitiendo operaciones de **CRUD (crear, leer, actualizar y eliminar)**, así como la organización de la base de datos para mantener la información centralizada y accesible.

El sistema está pensado para servir como **API REST** que puede ser consumida desde aplicaciones web, móviles o de escritorio.

---

## ⚙️ Requerimientos técnicos y prácticos

1. **IDE**: IntelliJ IDEA 2023.3.4 (Community Edition)
   - Runtime version: `17.0.10+1-b1087.17 amd64`
   - VM: `OpenJDK 64-Bit Server VM by JetBrains s.r.o.`
   - Plugin: `Lombok (233.14475.39)`

2. **JDK**: Tener instalado `jdk-21` o superior.  
   *(En el pom.xml se especifica la versión `21` como requisito mínimo de compilación.)*

---

## ▶️ Procedimiento para iniciar el proyecto desde cero

1. **Instalar MySQL Workbench** versión 8.0.42 (Community Edition).

2. **Crear la base de datos**:
   - Abrir MySQL Workbench.
   - Crear un *Schema* con el nombre:
     ```sql
     inventarios_db;
     ```

3. **Importar la estructura de tablas y datos iniciales**:
   - En MySQL Workbench ir a: `Server > Data Import`.
   - Seleccionar la carpeta:
     ```
     src/main/java/gm/inventarios/Documentation/importarBD_inventarios
     ```  
   - Importar el archivo:
     ```
     inventarios_db_producto.sql
     ```

4. **Ejecutar el backend**:
   - Abrir el proyecto en IntelliJ IDEA.
   - Ir al archivo `InventariosApplication.java`.
   - Darle a **Run** para iniciar el servidor backend.

---

## 🛠️ Tecnologías utilizadas

- **Lenguaje**: Java 21
- **Framework**: Spring Boot 3.5.3
- **Base de datos**: MySQL 8.0.42
- **Gestor de dependencias**: Maven
- **ORM**: Spring Data JPA
- **Librería de utilidades**: Lombok

---

## 📂 Estructura del proyecto

src/main/java/gm/inventarios
│── controlador/              # Controladores REST
│    └── ProductoControlador
│
│── Documentation/            # Scripts de base de datos
│    └── importarBD_inventarios/inventarios_db_producto.sql
│
│── excepcion/                # Manejo de excepciones personalizadas
│    └── RecursoNoEncontradoException
│
│── modelo/                   # Entidades JPA
│    └── Producto
│
│── repositorio/              # Interfaces de persistencia
│    └── ProductoRepositorio
│
│── servicio/                 # Lógica de negocio
│    ├── IProductoServicio
│    └── ProductoServicio
│
└── InventariosApplication    # Clase principal de Spring Boot




---

## 📦 Dependencias principales (`pom.xml`)

```xml
<dependencies>
    <!-- Spring Boot Web -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- Spring Data JPA -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <!-- Conector MySQL -->
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <scope>runtime</scope>
    </dependency>

    <!-- Lombok -->
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <version>${lombok.version}</version>
        <optional>true</optional>
    </dependency>

    <!-- Testing -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```
---

## 🚀 Endpoints principales

- **GET** `/productos` → Listar productos
- **GET** `/productos/{id}` → Obtener producto por ID
- **POST** `/productos` → Crear nuevo producto
- **PUT** `/productos/{id}` → Actualizar producto
- **DELETE** `/productos/{id}` → Eliminar producto

---

## 🧪 Pruebas con Postman

Puedes probar los endpoints con **Postman** siguiendo estos ejemplos:

### 1️⃣ Listar productos
- **Método:** `GET`
- **URL:** `http://localhost:8080/inventario-app/productos`
- **Body:** *(no requerido)*

---

### 2️⃣ Obtener un producto por ID
- **Método:** `GET`
- **URL:** `http://localhost:8080/inventario-app/productos/10`
- **Body:** *(no requerido)*

---

### 3️⃣ Crear un nuevo producto
- **Método:** `POST`
- **URL:** `http://localhost:8080/inventario-app/productos`
- **Headers:**
   - `Content-Type: application/json`
- **Body (raw / JSON):**
```json
{
  "nombre": "Teclado Mecánico",
  "precio": 49.99,
  "cantidad": 15
}
```

### 4️⃣ Actualizar un producto existente
- **Método:** `PUT`
- **URL:** `http://localhost:8080/inventario-app/productos/10`
- **Headers:**
   - `Content-Type: application/json`
- **Body (raw / JSON):**
```json
{
  "nombre": "Teclado Mecánico RGB",
  "precio": 59.99,
  "cantidad": 20
}
```

### 5️⃣ Eliminar un producto
- **Método:** `DELETE`
- **URL:** `http://localhost:8080/inventario-app/productos/10`
- **Body:** *(no requerido)*

---

## 📥 Importar colección de Postman

En la carpeta `Documentation` puedes incluir (opcionalmente) un archivo `Inventarios.Documentation.postman_collection.json`  
para importar directamente en Postman y tener todas las peticiones listas.

En Postman:
1. Ir a `File > Import`.
2. Seleccionar el archivo `.json`.
3. Ejecutar las peticiones contra `http://localhost:8080/inventario-app`.




## 👤 Autor
### Proyecto desarrollado por Jorge Herraiz Soler este tiene todos los derechos y permisos, sin autorización de este no se pueden realizar cambios, copias o mejoras.