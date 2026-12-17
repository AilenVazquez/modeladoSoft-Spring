<div align="center">

# 🌱 API REST de Usuarios con Spring Boot

**Práctica de la materia Modelado de Software**

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Hibernate](https://img.shields.io/badge/JPA_/_Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)

### 🌐 [Ver demo online](https://modeladosoft-spring.onrender.com/usuarios.html)

</div>

---

## 📖 Sobre el proyecto

Práctica realizada en la materia **Modelado de Software** de la Tecnicatura Superior en Desarrollo de Software (IES 9-008 Manuel Belgrano). El objetivo fue aprender los fundamentos de **Spring Boot** construyendo una **API REST** que gestiona usuarios guardados en una base de datos **MySQL**.

El trabajo se centró en el **backend**: controlador REST, acceso a datos con el patrón DAO y persistencia con JPA. Para la parte visual se usó la plantilla Bootstrap **SB Admin 2** (de Start Bootstrap), que muestra los usuarios en una tabla.

La aplicación está desplegada en **Render** (con Docker) y usa una base de datos MySQL en la nube con **TiDB**.

## 🌐 Demo online

👉 **https://modeladosoft-spring.onrender.com/usuarios.html**

> [!NOTE]
> La demo corre en el plan gratuito de Render: si estuvo un rato sin visitas, la primera carga puede tardar alrededor de **1 minuto** en "despertar". Los datos son de prueba.

## 🔌 Endpoints de la API

| Método | Ruta | Descripción |
|:---:|---|---|
| 🟢 `GET` | `/api/usuarios` | Devuelve la lista de usuarios |
| 🟡 `POST` | `/api/usuarios` | Registra un usuario (datos en JSON en el cuerpo) |
| 🔴 `DELETE` | `/api/usuarios/{id}` | Elimina el usuario con el id indicado |

Los endpoints se probaron con **Postman**.

## 🛠️ Tecnologías y herramientas

| Categoría | Detalle |
|---|---|
| **Lenguaje** | Java 21 |
| **Framework** | Spring Boot 4.1.1 (Spring Web MVC) |
| **Persistencia** | Spring Data JPA + Hibernate |
| **Base de datos** | MySQL (local con XAMPP y MySQL Workbench) · TiDB (nube) |
| **Utilidades** | Lombok |
| **Gestión del proyecto** | Maven (con Maven Wrapper) |
| **Frontend** | Plantilla Bootstrap SB Admin 2 |
| **Despliegue** | Docker + Render |
| **IDE** | IntelliJ IDEA |

## 🏗️ Estructura del proyecto

```
modeladoSoft-Spring/
├── database/
│   └── modeladosof.sql              # Script de la base de datos
├── src/main/
│   ├── java/com/proyecto/
│   │   ├── controller/
│   │   │   └── UsuarioController    # Endpoints REST
│   │   ├── dao/
│   │   │   ├── UsuarioDao           # Interfaz de acceso a datos
│   │   │   └── UsuarioDaoImp        # Implementación
│   │   ├── models/
│   │   │   └── Usuario              # Entidad
│   │   └── Proyecto2026Application  # Clase principal
│   └── resources/
│       ├── static/                  # Plantilla SB Admin 2 (usuarios.html, css, js...)
│       └── application.properties   # Configuración
├── Dockerfile                       # Imagen para el despliegue en Render
├── mvnw / mvnw.cmd                  # Maven Wrapper
└── pom.xml                          # Dependencias
```

## 💻 Cómo ejecutarlo en tu computadora

**Requisitos:** JDK 21, XAMPP (o cualquier servidor MySQL) y, opcionalmente, MySQL Workbench. No hace falta instalar Maven porque el proyecto incluye el Maven Wrapper.

**1. Clonar el repositorio**

```bash
git clone https://github.com/AilenVazquez/modeladoSoft-Spring.git
cd modeladoSoft-Spring
```

**2. Crear la base de datos**

Iniciá MySQL desde XAMPP y creá la base `modeladosof`:

```sql
CREATE DATABASE modeladosof;
```

Después importá el script `database/modeladosof.sql` en esa base, ya sea con **MySQL Workbench** (*Server → Data Import*) o con **phpMyAdmin** (pestaña *Importar*).

**3. Configurar la conexión local**

El archivo `src/main/resources/application.properties` tiene dos configuraciones: una **local** (las primeras 15 líneas) y otra para **Render** (las siguientes, que leen variables de entorno).

Para ejecutarlo en tu computadora:

- ✅ **Descomentá** las primeras 15 líneas (configuración local).
- 🚫 **Comentá** todas las líneas que siguen (configuración para Render).

La configuración local queda así:

```properties
server.port=8080

spring.datasource.url=jdbc:mysql://localhost:3306/modeladosof
spring.datasource.username=root
spring.datasource.password=
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
```

**4. Ejecutar la aplicación**

```bash
./mvnw spring-boot:run
```

En Windows:

```bash
mvnw.cmd spring-boot:run
```

**5. Abrir en el navegador**

```
http://localhost:8080/usuarios.html
```

## ☁️ Despliegue en Render

La aplicación se despliega en Render como servicio web con **Docker** (usa el `Dockerfile` del proyecto). La conexión a la base de datos en la nube (TiDB) se configura con **variables de entorno**, para no guardar credenciales en el código:

| Variable | Descripción |
|---|---|
| `DB_URL` | URL JDBC de la base de datos |
| `DB_USERNAME` | Usuario de la base de datos |
| `DB_PASSWORD` | Contraseña de la base de datos |
| `PORT` | Puerto del servicio (Render lo define; por defecto `8080`) |

Para desplegar, hay que **descomentar** la configuración de Render y **comentar** la local en `application.properties`.

## 🎓 Aprendizajes

- ✅ Estructura de un proyecto Spring Boot con arquitectura en capas (controlador, DAO y modelo).
- ✅ Creación de endpoints REST para consultar, registrar y eliminar datos.
- ✅ Persistencia con Spring Data JPA y conexión con una base de datos MySQL.
- ✅ Despliegue de una aplicación Java con Docker y manejo de credenciales con variables de entorno.

## 👩‍💻 Autora

**Ailen Denis Vazquez**, estudiante de la Tecnicatura Superior en Desarrollo de Software.
Este proyecto es parte del cursado de la materia **Modelado de Software**.

[![GitHub](https://img.shields.io/badge/GitHub-AilenVazquez-181717?style=flat-square&logo=github)](https://github.com/AilenVazquez)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ailen--vazquez-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ailen-vazquez)
