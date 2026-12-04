# Sistema de Gestión de Comidas Hospitalarias

Aplicación web full-stack desarrollada para organizar y administrar la operatoria del Servicio de Alimentación de un hospital: gestión de sectores, personal y residentes, asignación de cupos diarios, revisión y autorización de pedidos de comida, registro de entregas y generación de reportes estadísticos.

## Enlaces del Sistema

* **Frontend:** https://gestion-de-comidas-hospital-dcyy2bxmm-jpacosta00s-projects.vercel.app
* **Backend API:** https://gestion-de-comidas-hospital.onrender.com

---

## ¿Qué Hace el Sistema y Cómo Funciona?

El sistema centraliza el circuito de alimentación hospitalaria, desde la definición de sectores, cupos y padrones hasta la autorización de pedidos y el seguimiento de entregas:

* **Gestión de Sectores, Personal y Residentes:** Permite administrar los sectores del hospital (como Cocina, Administración, Logística, Mantenimiento, Recepción o Quirófano) junto con sus jefes de servicio asignados, además de gestionar el alta, edición, búsqueda e importación de personal fijo y residentes con su respectivo sector y tipo de menú.
* **Definición de Cupos por Sector:** Permite establecer y actualizar cantidades de comida asignadas por sector y tipo de comida para ordenar la planificación diaria.
* **Autorización de Pedidos:** Centraliza los pedidos confirmados por los sectores para que el Servicio de Alimentación pueda revisarlos y autorizarlos. Incluye vista diaria y semanal, filtros combinados (sector, comida, menú, condición, estado), consulta de totales por sector y revisión de personas autorizadas.
* **Control de Entregas:** Registra y permite consultar las comidas entregadas filtrando por rango de fechas, sector y tipo de comida, con acceso al detalle de cada entrega.
* **Reportes y Estadísticas:** Ofrece indicadores generales y comparativas entre pedidos, autorizaciones y entregas, gráficos analíticos y exportación de reportes.
* **Seguridad, Roles y Mantenimiento:** Maneja autenticación (incluyendo ingreso con Google), control de accesos según rol y un modo mantenimiento configurable desde el sistema.

---

## Arquitectura y Estructura MVC

El sistema está organizado siguiendo una **estructura MVC (Modelo - Vista - Controlador)** apoyada en capas de servicio y endpoints REST:

* **Modelos (`src/core/modelos/` y servicios de dominio):** Representan las entidades del negocio y su persistencia mediante SQLAlchemy (usuarios, roles, permisos, sectores, personal, residentes, cupos, pedidos, menús, autorizaciones, entregas y configuración del sistema), encapsulando las reglas de negocio en la capa de servicios.
* **Vistas:** Compuestas por las interfaces interactivas desarrolladas en **Vue 3** (junto con las plantillas HTML cuando corresponde en la aplicación web), encargadas de presentar la información y capturar las acciones del usuario.
* **Controladores / API (`src/web/controllers/` y `src/web/api/`):** Gestionan las peticiones HTTP, validan entradas, coordinan con los servicios y modelos, y devuelven las respuestas o vistas correspondientes.

---

## Tecnologías Utilizadas en el Desarrollo

### Frontend
* **Vue 3** y **Vite** para la construcción de la interfaz web y el empaquetado.
* **Vue Router** para la navegación entre vistas del portal.
* **Cliente HTTP (`Axios` / `fetch`)** para el consumo de los endpoints de la API REST.
* **Interfaz con Tema Claro y Tema Oscuro** para adaptar la visualización según la preferencia o el entorno de trabajo.

### Backend
* **Python** y **Flask** estructurados mediante Blueprints, servicios de negocio, manejo de sesiones y handlers de errores y CSRF.
* **SQLAlchemy** ORM para el modelado de entidades relacionales y el acceso a datos.
* **Flask-CORS** para habilitar la comunicación segura entre el frontend y la API.
* **Gunicorn** como servidor de aplicaciones WSGI.
