# Ruler App

## 1. Descripción

Ruler Web es la versión web de RulerBase. Permite cargar imágenes desde el navegador, realizar mediciones de objetos y almacenar los resultados en una base de datos SQLite.

La aplicación permite consultar, buscar, modificar y eliminar objetos guardados. También ofrece la posibilidad de realizar anotaciones sobre las imágenes.

Puede ejecutarse como aplicación web local o dentro de una ventana de escritorio mediante PyWebView.

## 2. Funcionalidades principales

- Crear mediciones a partir de imágenes.
- Detectar el folio mediante la cámara del navegador.
- Guardar los datos y resultados en SQLite.
- Consultar una biblioteca de objetos.
- Buscar por nombre o referencia.
- Ordenar los resultados por fecha o nombre.
- Consultar y modificar los datos de un objeto.
- Sustituir la imagen asociada a una medición.
- Eliminar objetos.
- Visualizar las imágenes generadas durante el procesamiento.
- Dibujar y guardar anotaciones.

## 3. Tecnologías utilizadas

- **Python 3:** lenguaje principal.
- **FastAPI:** servidor y gestión de rutas.
- **Uvicorn:** ejecución del servidor.
- **Jinja2:** generación de páginas HTML.
- **SQLite:** almacenamiento de los objetos y sus imágenes.
- **OpenCV y NumPy:** procesamiento de imágenes.
- **HTML, CSS y JavaScript:** interfaz web e interacciones.
- **PyWebView:** ejecución en ventana de escritorio.

## 4. Arquitectura del proyecto

La aplicación sigue una estructura basada en modelo, vista y controlador (MVC).

    Ruler Web
    ├── controller/
    │   ├── annotations.py
    │   └── ruler.py
    ├── model/
    │   ├── dao/
    │   │   ├── implementations/
    │   │   └── interfaces/
    │   ├── db_connection.py
    │   ├── exceptions.py
    │   ├── init__db.py
    │   ├── model.py
    │   └── schema.sql
    ├── view/
    │   ├── static/
    │   ├── templates/
    │   └── view.py
    ├── desktop.py
    ├── main.py
    └── requirements.txt

- **Controller:** gestiona operaciones relacionadas con el procesamiento y las anotaciones.
- **Model:** contiene la lógica de negocio y el acceso a la base de datos.
- **View:** gestiona las páginas web, los estilos y las interacciones del usuario.
- **main.py:** configura la aplicación FastAPI.
- **desktop.py:** permite ejecutar la aplicación en una ventana de escritorio.

## 5. Instalación y ejecución

Se necesita tener Python 3 instalado.

Crear un entorno virtual:

    python -m venv .venv

Activar el entorno virtual en Windows:

    .venv\Scripts\activate

En Linux o macOS:

    source .venv/bin/activate

Instalar las dependencias:

    pip install -r requirements.txt

### Ejecución web

Iniciar el servidor con:

    uvicorn main:app --reload

La aplicación estará disponible en:

    http://127.0.0.1:8000

También puede iniciarse mediante:

    python main.py

### Ejecución de escritorio

Para abrir la aplicación en una ventana de escritorio:

    python desktop.py

Esta opción inicia el servidor y abre la aplicación dentro de una ventana PyWebView.

## 6. Funcionamiento de la aplicación

### Nueva medición

Desde el formulario de nueva medición se introducen los datos del objeto, como el nombre, la referencia y la descripción, y se selecciona una imagen.

La imagen se procesa mediante el sistema de medición y se guardan los resultados junto con los datos del objeto.

### Biblioteca y búsqueda

La biblioteca muestra los objetos almacenados y sus principales datos: nombre, referencia, fecha y medidas.

La búsqueda permite localizar objetos por nombre o referencia y ordenar los resultados por fecha o nombre.

### Detalle y modificación

Cada objeto dispone de una página de detalle donde se pueden consultar sus datos, medidas e imágenes del procesamiento.

También es posible modificar su información, sustituir la imagen asociada o eliminar el registro.

### Cámara del navegador

La aplicación incluye una función para comprobar mediante la cámara del navegador si el folio está correctamente detectado.

### Anotaciones

Se pueden realizar dibujos sobre una pizarra de anotaciones. La imagen resultante se procesa y se guarda en formato PNG, asociada al objeto correspondiente.

## 7. Base de datos

La aplicación utiliza SQLite y una tabla principal llamada `objetos`.

En ella se almacenan:

- Identificador del objeto.
- Nombre, referencia y descripción.
- Fecha de creación.
- Dimensiones, área y perímetro.
- Coordenadas del centro y ángulo.
- Imágenes originales y resultados del procesamiento.
- Anotaciones realizadas por el usuario.

Las imágenes se almacenan como datos binarios (BLOB) dentro de la base de datos.

## 8. Rutas principales

| Método | Ruta | Función |
|---|---|---|
| GET | `/` | Página de inicio |
| GET | `/nueva` | Formulario de nueva medición |
| POST | `/nueva` | Guardar una medición |
| GET | `/biblioteca` | Consultar objetos |
| GET | `/buscar` | Buscar objetos |
| GET | `/objetos/{id}` | Consultar el detalle |
| GET / POST | `/objetos/{id}/modificar` | Modificar un objeto |
| POST | `/objetos/{id}/eliminar` | Eliminar un objeto |
| POST | `/camara/detectar` | Detectar el folio |
| POST | `/objetos/{id}/anotaciones` | Guardar anotaciones |
| GET | `/objetos/{id}/imagen/{tipo}` | Obtener imágenes |

## 9. Flujo general de trabajo

    Inicio
      |
      v
    Crear nueva medición
      |
      v
    Introducir datos y seleccionar imagen
      |
      v
    Procesar imagen
      |
      v
    Guardar datos y resultados en SQLite
      |
      v
    Consultar el objeto en la biblioteca
      |
      v
    Ver, modificar, anotar o eliminar

## 10. Código fuente

El código fuente de Ruler Web está disponible en la rama [`rulerApp`](https://github.com/eandujars/IM_OPENCV_PROJECT/tree/rulerApp).