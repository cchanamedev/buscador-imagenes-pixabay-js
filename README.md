# 🔎 Buscador de Imágenes con Pixabay

Aplicación web desarrollada con **HTML5, CSS3, Tailwind CSS y JavaScript** que permite buscar imágenes utilizando la API de Pixabay. Los resultados se muestran en una galería dinámica con información de cada imagen y un sistema de paginación.

Este proyecto forma parte de mi aprendizaje de JavaScript y está enfocado en reforzar la programación asíncrona mediante `async/await`, el consumo de APIs y el uso de generadores de JavaScript.

## 🚀 Demo

🔗 [Ver aplicación en GitHub Pages](https://cchanamedev.github.io/buscador-imagenes-pixabay-js/)

> La búsqueda requiere una clave válida de Pixabay.

## 📸 Vista previa

![Vista previa del Buscador de Recetas](./img/preview.png)

## ✨ Funcionalidades

- **Búsqueda de imágenes:** permite buscar imágenes mediante palabras clave.
- **Integración con Pixabay API:** obtiene imágenes a partir de los términos de búsqueda ingresados.
- **Galería de imágenes:** muestra los resultados en una cuadrícula adaptable a diferentes dispositivos.
- **Información de imágenes:** presenta la cantidad de likes y visualizaciones de cada imagen.
- **Visualización de imagen original:** permite abrir la imagen en tamaño completo en una nueva pestaña.
- **Paginación dinámica:** permite navegar entre los resultados mediante botones generados dinámicamente.
- **Validación del formulario:** evita realizar búsquedas con campos vacíos.
- **Manejo de errores:** gestiona posibles errores durante las solicitudes a la API mediante `try...catch`.

## 🛠️ Tecnologías utilizadas

- **HTML5:** estructura de la aplicación.
- **CSS3:** estilos personalizados.
- **Tailwind CSS:** diseño adaptable y utilidades de estilos.
- **JavaScript (ES6+):** lógica de la aplicación y manipulación del DOM.
- **Fetch API:** realización de solicitudes HTTP a Pixabay.
- **Pixabay API:** servicio externo para la búsqueda y obtención de imágenes.

## 🧠 Conceptos de JavaScript aplicados

- Programación asíncrona con `async/await`.
- Promesas y funciones asíncronas.
- Manejo de errores con `try...catch`.
- Consumo de APIs mediante Fetch API.
- Procesamiento de respuestas JSON.
- Manipulación del DOM.
- Gestión de eventos con `addEventListener` y `onclick`.
- Generadores de JavaScript mediante `function*` y `yield`.
- Iteradores y método `next()`.
- Métodos de arreglos como `forEach()`.
- Desestructuración de objetos.
- Template literals.
- Generación dinámica de elementos HTML.
- Validación de formularios.
- Lógica de paginación.
- Temporizadores mediante `setTimeout()`.

## 🌐 Integración con Pixabay API

La aplicación utiliza la [API de Pixabay](https://pixabay.com/api/docs/) para realizar búsquedas de imágenes.

### Endpoint utilizado

```text
https://pixabay.com/api/
```

### Parámetros principales

| Parámetro | Descripción |
|---|---|
| `key` | Clave de acceso a la API de Pixabay. |
| `q` | Término de búsqueda de imágenes. |
| `per_page` | Cantidad de imágenes por página. |
| `page` | Número de página de los resultados. |

La información obtenida permite mostrar:

- URL de la imagen de vista previa.
- URL de la imagen en tamaño completo.
- Cantidad de likes.
- Cantidad de visualizaciones.

## ⚙️ Instalación y ejecución

### Requisitos

- Navegador web actualizado.
- Visual Studio Code (recomendado).
- Extensión Live Server (recomendada).

### 1. Clonar el repositorio

```bash
git clone https://github.com/cchanamedev/buscador-pixabay-async-await.git
```

### 2. Acceder a la carpeta del proyecto

```bash
cd buscador-imagenes-pixabay-js
```

### 3. Configurar la API Key

Crea una cuenta en Pixabay y obtén tu clave de acceso desde su [documentación oficial](https://pixabay.com/api/docs/).

En el archivo `js/app.js`, configura tu clave:

```javascript
const key = 'TU_PIXABAY_API_KEY';
```

### 4. Ejecutar la aplicación

Abre el archivo `index.html` directamente en tu navegador o utiliza la extensión Live Server de Visual Studio Code.

No se requiere instalar dependencias adicionales ni iniciar un servidor backend.

## 📂 Estructura del proyecto

```text
buscador-imagenes-pixabay-js/
├── css/
│   ├── custom.css
│   └── tailwind.min.css
├── css/
│   └── preview.png
├── js/
│   └── app.js
├── index.html
├── .gitignore
└── README.md
```

## 📌 Aprendizajes

Este proyecto me permitió reforzar mis conocimientos sobre programación asíncrona en JavaScript mediante el uso de `async/await`, así como comprender el manejo de errores durante las solicitudes HTTP utilizando `try...catch`.

Asimismo, practiqué la implementación de generadores para construir un sistema de paginación dinámica, fortaleciendo mis conocimientos sobre iteradores, manipulación del DOM e integración con APIs externas.

## 👨‍💻 Autor

Proyecto desarrollado como parte de mi proceso de aprendizaje y formación en JavaScript y desarrollo web.

**Cristhian Chanamé**  
Estudiante de Ingeniería de Software.