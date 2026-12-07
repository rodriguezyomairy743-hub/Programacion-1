# Portal de Documentación — Sistema de Gestión de Residencias ITLA

Sitio web informativo y portal de documentación del **Sistema de Gestión de Residencias ITLA**, una aplicación de escritorio diseñada para facilitar al personal administrativo el control de usuarios, estudiantes, módulos, habitaciones, asignaciones e incidencias.

## Características principales

* **Navegación rápida y fluida:** Barra de menú fija en la parte superior con enlaces ancla (`Inicio`, `Sobre nosotros`, `Soporte`), desplazamiento suave (`scroll-behavior: smooth`) y ajuste de margen (`scroll-margin-top`) para que el menú no tape los títulos.
* **Manuales desplegables sin JavaScript:** Cada manual permanece oculto inicialmente y se muestra al instante al hacer clic en **"Ver manual +"** mediante enlaces internos y la pseudoclase `:target` de CSS, sin necesidad de recargar la página ni usar scripts externos.
* **Diseño adaptable (Responsive):** Maquetación construida con Flexbox, variables en `:root` y *media queries* para adaptarse tanto a pantallas de escritorio como a dispositivos móviles.
* **Identidad visual limpia:** Portada con imagen de fondo y degradado oscuro para mejorar la legibilidad, tarjetas con bordes redondeados y paleta en tonos dorados y oscuros acorde al proyecto.

## Manuales incluidos

La documentación está dividida en tres guías según el perfil de quien utiliza o mantiene el sistema:

1. **Manual de Implementación:** Detalla los requisitos técnicos del equipo (Windows 10 y entorno Java) y los pasos para configurar el proyecto y levantar la base de datos en SQL Server desde cero.
2. **Manual de Administrador:** Guía práctica dirigida al personal administrativo de la residencia para el uso diario del sistema (inicio de sesión, registro y control de usuarios, estudiantes, módulos, habitaciones, asignaciones e incidencias).
3. **Manual de Desarrollador:** Documentación técnica sobre la estructura del código en Java (NetBeans), arquitectura por capas, conexión con SQL Server mediante JDBC y patrón DAO, vistas principales, compilación, seguridad y pruebas.

## Tecnologías utilizadas

* **HTML5:** Etiquetas semánticas (`header`, `section`, `article`, `footer`), enlaces ancla internos y configuración `meta viewport`.
* **CSS3:**
  * Variables globales en `:root` para colores y tipografía (`Gill Sans` con fuentes de respaldo).
  * Organización de elementos con **Flexbox** y adaptación a móviles con **Media Queries**.
  * Interactividad nativa mediante el selector **`:target`** y manejo de estados con `display: none`.

## Cómo visualizar la página

Al estar desarrollada únicamente con HTML y CSS, no requiere instalar dependencias ni servidores:

1. Descarga o clona este repositorio en tu computadora.
2. Haz doble clic sobre el archivo `index.html` para abrirlo en tu navegador web preferido, o ábrelo con **Live Server** desde Visual Studio Code.
3.
