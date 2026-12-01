MiRed Profesional

Gestor de Identidad Profesional y Portafolio de Talento Juvenil

---

Descripción del proyecto

MiRed Profesional es una plataforma web diseñada para que estudiantes de nivel medio superior puedan construir y administrar su identidad profesional mediante un portafolio digital.

El sistema permitirá registrar información académica, publicar proyectos, administrar habilidades técnicas y agregar certificaciones. Asimismo, incorporará herramientas para que los docentes puedan revisar y validar las competencias de los estudiantes.

El proyecto busca facilitar la presentación del talento juvenil y promover el desarrollo de una identidad profesional desde la formación académica.

Objetivo general

Desarrollar una plataforma web que permita a los estudiantes crear, administrar y compartir portafolios profesionales digitales, facilitando la identificación y validación de sus competencias mediante herramientas tecnológicas.

Funcionalidades principales

- Registro e inicio de sesión.
- Administración de perfiles estudiantiles.
- Registro y gestión de proyectos.
- Administración de habilidades técnicas.
- Registro de certificaciones.
- Validación de competencias por docentes.
- Panel de administración de usuarios.
- Directorio de perfiles profesionales públicos.

Tipos de usuarios

Usuario| Funciones
Estudiante| Crear y administrar su portafolio.
Docente| Revisar y validar competencias.
Administrador| Gestionar usuarios y supervisar el sistema.
Visitante| Consultar perfiles públicos autorizados.

Tecnologías utilizadas

Tecnología| Aplicación
HTML5| Estructura del sistema.
CSS3| Diseño y presentación.
JavaScript| Interactividad.
PHP| Desarrollo del servidor.
MySQL| Gestión de base de datos.
XAMPP| Entorno de desarrollo local.
Visual Studio Code| Editor de código.
Git y GitHub| Control de versiones y colaboración.

Metodología de desarrollo

El proyecto implementa un enfoque combinado de Scrum y Kanban para organizar las actividades, administrar las prioridades y dar seguimiento al desarrollo.

Scrum

Se utiliza para planificar el trabajo mediante Sprints, asignar responsabilidades y evaluar los resultados.

Eventos considerados:

- Sprint Planning.
- Daily Scrum.
- Sprint Review.
- Sprint Retrospective.

Kanban

Se utiliza para visualizar el estado de las actividades mediante las siguientes columnas:

- Por hacer.
- En proceso.
- Terminado.

Planificación de Sprints

Sprint| Actividades
Sprint 1| Análisis, requerimientos y diseño.
Sprint 2| Base de datos, usuarios y autenticación.
Sprint 3| Portafolios, habilidades y validaciones.
Sprint 4| Pruebas, correcciones y entrega.

Estructura del proyecto

MiRedProfesional/
│
├── config/
│   └── conexion.php
│
├── assets/
│   ├── css/
│   ├── js/
│   └── img/
│
├── auth/
│   ├── login.php
│   ├── registro.php
│   └── logout.php
│
├── estudiante/
│   ├── dashboard.php
│   ├── perfil.php
│   ├── proyectos.php
│   ├── habilidades.php
│   └── certificaciones.php
│
├── docente/
│   ├── dashboard.php
│   └── validaciones.php
│
├── administrador/
│   ├── dashboard.php
│   └── usuarios.php
│
├── publico/
│   └── directorio.php
│
├── includes/
│   ├── header.php
│   ├── footer.php
│   └── verificar_sesion.php
│
├── database/
│   └── mired_profesional.sql
│
├── index.php
└── README.md

Instalación y configuración

Requisitos previos

- Visual Studio Code.
- XAMPP.
- PHP.
- MySQL.
- Navegador web.

1. Clonar el repositorio

git clone URL_DEL_REPOSITORIO

2. Ubicar el proyecto

Colocar la carpeta dentro del directorio:

C:\xampp\htdocs\

3. Iniciar XAMPP

Activar los servicios Apache y MySQL desde el panel de control.

4. Crear la base de datos

1. Abrir "http://localhost/phpmyadmin".
2. Crear una base de datos llamada "mired_profesional".
3. Importar el archivo "database/mired_profesional.sql".

5. Configurar la conexión

Editar el archivo "config/conexion.php" con los datos de conexión correspondientes al entorno local.

6. Ejecutar el sistema

Abrir el navegador y acceder a:

http://localhost/MiRedProfesional/

Base de datos

La estructura contempla las siguientes tablas:

- usuarios
- roles
- estudiantes
- docentes
- proyectos
- habilidades
- estudiante_habilidades
- certificaciones
- validaciones

Seguridad

Se contemplan las siguientes medidas:

- Protección de contraseñas mediante funciones de hash.
- Validación de datos de entrada.
- Consultas preparadas para interactuar con MySQL.
- Control de sesiones.
- Restricción de acceso según roles.
- Protección de información privada de los estudiantes.

Equipo de desarrollo

Proyecto: MiRed Profesional

Integrante registrado:

- Calvo Lara Blanca Paolette.

Equipo: 4 integrantes.

Los demás integrantes y sus responsabilidades se incorporarán conforme se confirme la distribución del equipo.

Información del proyecto

Dato| Información
Nombre| MiRed Profesional
Tipo| Aplicación web
Metodología| Scrum y Kanban
Lenguaje backend| PHP
Base de datos| MySQL
Entorno| XAMPP
Editor| Visual Studio Code
Fecha de entrega| 8 de diciembre de 2026
Versión| 1.0

Estado del proyecto

Proyecto en etapa de planificación y desarrollo.

Las funcionalidades descritas representan los objetivos del sistema y se actualizarán conforme sean implementadas y probadas.

---

MiRed Profesional

Construyendo oportunidades, compartiendo talento.
