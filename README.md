# Control de Equipos

Sistema web para registrar usuarios, administrar equipos y llevar el control de mantenimientos realizados por tecnicos. El proyecto esta desarrollado en PHP con MySQL y una interfaz basada en Bootstrap.

## Caracteristicas

- Inicio de sesion y registro de tecnicos.
- Roles de usuario: tecnico y administrador.
- Panel principal con informacion del tecnico autenticado.
- Gestion de usuarios/clientes.
- Gestion de equipos asociados a usuarios.
- Registro, edicion, consulta y eliminacion de mantenimientos.
- Relacion entre mantenimientos, equipos, usuarios y tecnicos.
- Conexion a base de datos mediante PDO.

## Tecnologias utilizadas

- PHP
- MySQL
- PDO
- HTML5
- CSS3
- Bootstrap 5
- Bootstrap Icons

## Estructura del proyecto

```text
control_equipos/
|-- assets/
|   |-- css/
|   |   `-- styles.css
|   `-- img/
|       `-- logo.png
|-- includes/
|   |-- auth.php
|   |-- config.php
|   |-- equipos_functions.php
|   |-- mantenimientos_functions.php
|   |-- register.php
|   `-- usuarios_functions.php
`-- public/
    |-- dashboard.php
    |-- login.php
    |-- logout.php
    |-- equipos/
    |-- mantenimientos/
    `-- usuarios/
```

## Requisitos

- PHP 8.0 o superior recomendado.
- MySQL o MariaDB.
- Servidor local como XAMPP, Laragon, WAMP o Apache con PHP.
- Navegador web moderno.

## Instalacion

1. Clona el repositorio:

```bash
git clone https://github.com/tu-usuario/control_equipos.git
```

2. Copia el proyecto en la carpeta publica de tu servidor local si usas XAMPP o WAMP:

```text
htdocs/control_equipos
```

3. Crea una base de datos en MySQL con el nombre:

```sql
CREATE DATABASE control_mantenimiento CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

4. Configura la conexion en `includes/config.php` segun tus credenciales locales:

```php
$host = 'localhost';
$db   = 'control_mantenimiento';
$user = 'root';
$pass = '';
```

5. Crea las tablas necesarias en la base de datos:

```sql
CREATE TABLE tecnicos (
  id_tecnico INT PRIMARY KEY,
  nombre VARCHAR(100) NOT NULL,
  apellido VARCHAR(100) NOT NULL,
  especialidad VARCHAR(100),
  telefono VARCHAR(30),
  correo VARCHAR(150) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  rol ENUM('admin', 'tecnico') DEFAULT 'tecnico'
);

CREATE TABLE usuarios (
  id_usuario VARCHAR(30) PRIMARY KEY,
  nombre VARCHAR(100) NOT NULL,
  apellido VARCHAR(100) NOT NULL,
  correo VARCHAR(150) NOT NULL,
  telefono VARCHAR(30),
  fecha_registro TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE equipos (
  id_equipo INT AUTO_INCREMENT PRIMARY KEY,
  id_usuario VARCHAR(30) NOT NULL,
  codigo_interno VARCHAR(100) NOT NULL,
  marca VARCHAR(100),
  modelo VARCHAR(100),
  fecha_ingreso DATE NOT NULL,
  estado ENUM('activo', 'en_mantenimiento', 'inactivo') DEFAULT 'activo',
  observaciones TEXT,
  FOREIGN KEY (id_usuario) REFERENCES usuarios(id_usuario)
);

CREATE TABLE mantenimientos (
  id_mantenimiento INT AUTO_INCREMENT PRIMARY KEY,
  id_equipo INT NOT NULL,
  id_tecnico INT NOT NULL,
  fecha_mantenimiento DATE NOT NULL,
  descripcion TEXT NOT NULL,
  costo DECIMAL(10,2) NOT NULL DEFAULT 0,
  estado ENUM('pendiente', 'en_proceso', 'finalizado') DEFAULT 'pendiente',
  FOREIGN KEY (id_equipo) REFERENCES equipos(id_equipo),
  FOREIGN KEY (id_tecnico) REFERENCES tecnicos(id_tecnico)
);
```

6. Abre el proyecto en el navegador:

```text
http://localhost/control_equipos/public/login.php
```

## Uso

1. Ingresa a la pantalla de inicio de sesion.
2. Registra un tecnico desde el formulario de registro.
3. Inicia sesion con el correo y la contrasena registrados.
4. Desde el panel principal puedes administrar:
   - Usuarios
   - Equipos
   - Mantenimientos

## Modulos principales

### Usuarios

Permite registrar personas o clientes asociados a los equipos. Cada usuario cuenta con cedula o identificador, nombre, apellido, correo y telefono.

### Equipos

Permite registrar equipos vinculados a un usuario. Incluye codigo interno, marca, modelo, fecha de ingreso, estado y observaciones.

### Mantenimientos

Permite registrar el historial de mantenimientos de cada equipo. Cada mantenimiento se asocia con un equipo y un tecnico, e incluye fecha, descripcion, costo y estado.

### Tecnicos

Los tecnicos pueden registrarse desde la pantalla de inicio de sesion. El sistema guarda las contrasenas usando `password_hash` y valida el acceso con `password_verify`.

## Seguridad

- Las contrasenas se almacenan cifradas con hash.
- Se utiliza PDO para consultas preparadas.
- El acceso al panel requiere una sesion activa.
- Se recomienda ocultar errores detallados en produccion.

## Notas

- Antes de subir el proyecto a produccion, cambia las credenciales de la base de datos.
- No publiques contrasenas reales ni datos sensibles en el repositorio.
- Si usas otro nombre de base de datos, actualiza `includes/config.php`.

## Autor

Proyecto academico de control de equipos y mantenimientos.
