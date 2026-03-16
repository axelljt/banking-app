# 🏦 Sistema de Gestión Bancaria (Fullstack)

Este sistema permite la administración de clientes, cuentas y movimientos bancarios. Incluye una funcionalidad avanzada para generar estados de cuenta detallados y exportarlos en formato PDF.

---

## 🏗️ Arquitectura y Tecnologías
- **Backend:** Java 21 / Spring Boot 3 / JPA / Hibernate
- **Base de Datos:** PostgreSQL 15 (Dockerizada)
- **Frontend:** Angular 17 / Bootstrap 5 / jsPDF
- **Infraestructura:** Docker / Docker Compose

---

## 🚀 Guía de Instalación y Despliegue

### 1. Requisitos Previos
* Docker Desktop.
* Node.js (v18+) y Angular CLI.
* Maven (o STS IDE para generar el compilado).

### 2. Backend y Base de Datos (Docker)
El proyecto utiliza **Docker Compose** para orquestar los servicios de API y base de datos.

1.  Genera el archivo ejecutable (`.jar`) desde la raíz del backend:
    ```bash
    mvn clean package -DskipTests
    ```
2.  Levanta los contenedores:
    ```bash
    docker-compose up --build -d
    ```
3.  **Importante:** El script `BaseDatos.sql` en la raíz se ejecutará automáticamente para crear las tablas e insertar los datos iniciales necesarios.

### 3. Frontend (Angular)
1.  Ingresa a la carpeta del frontend:
    ```bash
    cd banking-frontend
    ```
2.  Instala las librerías necesarias:
    ```bash
    npm install
    ```
3.  Inicia la aplicación:
    ```bash
    ng serve
    ```
4.  Abre tu navegador en `http://localhost:4200`.

---

## 📄 Funcionalidades del Reporte
El módulo de **Estado de Cuenta** permite:
1.  Filtrar movimientos por **ID de Cliente** y **Rango de Fechas**.
2.  Visualizar en tiempo real el saldo inicial, el monto del movimiento (en verde si es depósito, rojo si es retiro) y el saldo disponible.
3.  **Generar PDF:** Botón interactivo que utiliza `jsPDF` para descargar un documento formal con el membrete del banco.



---

## 📁 Estructura del Proyecto
- `src/`: Código fuente del Backend (Spring Boot).
- `banking-frontend/`: Proyecto Angular completo.
- `target/banking-api.jar`: Archivo compilado para Docker.
- `BaseDatos.sql`: Scripts DDL y DML para inicialización.
- `Dockerfile`: Configuración de imagen para el Backend.
- `docker-compose.yml`: Configuración de servicios PostgreSQL y API.

---

## ⚙️ Configuración del Entorno
* **API URL:** `http://localhost:8080/api`
* **Frontend URL:** `http://localhost:4200`
* **CORS:** Habilitado para comunicación local entre contenedores y host.

---

**Desarrollado para la evaluación técnica de gestión bancaria.**
