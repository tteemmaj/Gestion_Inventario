# GestorInventario

> Sistema de escritorio para administrar **productos, clientes, proveedores y ventas** de una vidriería con persistencia en **MySQL**.

> **Nota sobre autoría:** Este proyecto **no** fue realizado en su totalidad de manera individual. Es un desarrollo colaborativo del equipo con apoyo de recursos de referencia y herramientas de asistencia para estructura, pruebas y depuración, integrados y revisados para cumplir con los requisitos del curso.

---

## Descripción general

**GestorInventario** centraliza las operaciones diarias de una vidriería. Permite llevar el control de existencias, registrar clientes y proveedores, procesar ventas, consultar reportes y almacenar los datos de forma estructurada en MySQL.

---

## Capturas del sistema

### Ventana Principal
![Ventana Principal](https://i.postimg.cc/Df5Fts49/Principal.png)

### Módulo de Venta
![Módulo de Venta](https://i.postimg.cc/tRDyLPV0/Venta.png)

### Módulo de Reportes
![Módulo de Reportes](https://i.postimg.cc/SRZhCFpT/Reportes.png)

---

## Funcionalidades principales

- **Productos y existencias:** Alta, edición, consulta y control de cantidades disponibles.
- **Clientes y proveedores:** Registro y administración de contactos y relaciones comerciales.
- **Ventas y consultas:** Registro de movimientos de venta y revisión de información/reportes.
- **Persistencia:** Almacenamiento centralizado en base de datos relacional.

---

## Stack tecnológico

| Componente | Tecnología |
| :--- | :--- |
| **Lenguaje** | Java |
| **Gestión de dependencias / build** | Maven (`pom.xml`) |
| **Base de datos** | MySQL (`inventario_vidrieria`) |
| **Modelado / administración BD** | MySQL Workbench |
| **Acceso a datos** | JDBC |

---

## Estructura del repositorio

```text
GestorInventario/
├── src/          # Código fuente de la aplicación
├── BaseDatos/    # Scripts SQL de creación y estructura
├── libs/         # Bibliotecas y dependencias adicionales
├── pom.xml       # Configuración del proyecto Maven
├── README.md     # Documentación general
└── .gitignore    # Reglas de exclusión para Git
```

---

## Base de datos

- **Nombre de la base de datos:** `inventario_vidrieria`
- **Scripts:** Ubicados en el directorio `BaseDatos/`.

---

## Instalación y ejecución

1. **Clonar o descargar** este repositorio en tu equipo.
2. **Instalar** Java y Apache Maven, y verificar que el servicio de **MySQL** esté activo.
3. **Crear la base de datos** ejecutando los scripts ubicados en `BaseDatos/`.
4. **Configurar credenciales** de conexión a MySQL (`inventario_vidrieria`) según tu entorno local.
5. **Abrir el proyecto** en un IDE compatible con Maven (IntelliJ IDEA, NetBeans, VS Code, etc.).
6. **Compilar y ejecutar** la aplicación desde el IDE o mediante Maven.

---

## Acceso al sistema

Credenciales iniciales de prueba/desarrollo:

- **Usuario:** `admin_sistema`
- **Contraseña:** `1234`

> *Recomendación:* Cambiar estas credenciales en entornos distintos a pruebas locales.

---

## Instalador para Windows

El paquete de instalación para Windows se publica en la pestaña **Releases** de este repositorio.

---

## Autores y créditos

Proyecto académico desarrollado en colaboración por:

- **Jorge Orozco**
- **Juan Témaj**
- **Jeser Pérez**
- **Julián Miranda**
- **Ian García**

El trabajo se realizó de forma compartida entre integrantes y con apoyo técnico/asistido, sin corresponder a una autoría exclusivamente individual.