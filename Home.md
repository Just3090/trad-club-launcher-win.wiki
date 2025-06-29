# Bienvenido a la Wiki del Tradu-Launcher

Este es el cliente de escritorio oficial de **Traduction Club!** (disponible solo para Windows), diseñado para descargar, instalar y gestionar todas nuestras traducciones y proyectos de forma centralizada.

## Características Principales

### 1. Biblioteca de Juegos
El launcher muestra todos los proyectos disponibles en una biblioteca visual.
- **Vista Principal**: Muestra una lista de todos los juegos con su imagen de portada, título y descripción.
- **Detalles del Juego**: Al hacer clic en un juego, se accede a una página con detalles completos y opciones de instalación.

### 2. Gestión de Instalaciones
- **Instalar**: Descarga y extrae los archivos del juego en la biblioteca seleccionada.
- **Jugar**: Lanza el juego directamente desde el launcher.
- **Actualizar**: Detecta si hay una nueva versión disponible y permite actualizar con un solo clic.
- **Desinstalar**: Elimina los archivos del juego de forma segura.

### 3. Múltiples Bibliotecas
Puedes configurar varias carpetas en tu sistema para instalar los juegos. Esto se gestiona desde la sección **Ajustes**.

### 4. Sistema de Cuentas
- **Login Seguro**: El launcher requiere una cuenta de Traduction Club! para acceder.
- **Login Web**: Permite iniciar sesión a través de la página web (incluyendo login con Discord) de forma automática, sin necesidad de ingresar usuario y contraseña.

### 5. Funciones Sociales
- **Lista de Amigos**: Una ventana dedicada muestra tu lista de amigos y su estado actual (fase beta).
- **Estado de Actividad**: Tu estado se actualiza automáticamente a:
  - `Conectado`: Al abrir el launcher.
  - `En juego: [Nombre del Juego]`: Al lanzar un juego.
  - `Desconectado`: Al cerrar el launcher.
- **Solicitudes de Amistad**: Puedes buscar otros usuarios y enviar/recibir solicitudes de amistad.

### 6. Actualizaciones Automáticas
El launcher comprueba si hay una nueva versión de sí mismo al iniciarse y te notifica para que puedas actualizarlo fácilmente.

### 7. Integración con Discord
Muestra tu actividad en Discord (Rich Presence), indicando si estás en el launcher o qué juego estás jugando.

### 8. Overlay en el Juego
Una superposición (overlay) opcional puede mostrar notificaciones o información útil en los juegos que se ejecutan en modo ventana. Se puede activar o desactivar en **Ajustes**.

---

## Estructura del Proyecto

- **`launcher_pyqt6.py`**: Archivo principal que contiene toda la lógica y la interfaz de usuario de la aplicación, construida con PyQt6.
- **`overlay.py`**: Script del overlay que se ejecuta junto a los juegos.
- **`*.json`**:
  - `libraries.json`: Guarda las rutas de las bibliotecas de juegos.
  - `settings.json`: Almacena las configuraciones del usuario (ej. overlay).
  - `user_token.json`: Guarda el token de sesión del usuario.
  - `proyectos_cache.json`: Caché local del catálogo de juegos para un inicio más rápido.
- **Directorios**:
  - `image_cache/`: Guarda las imágenes descargadas para no tener que volver a bajarlas.
  - `installed_games/`: Carpeta por defecto para la instalación de juegos.