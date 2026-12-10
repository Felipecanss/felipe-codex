# Felipe Códex | Learn. Code. Build.

![HTML5](https://img.shields.io/badge/HTML5-Web-E34F26?logo=html5&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-Frontend-F7DF1E?logo=javascript&logoColor=black) ![Python](https://img.shields.io/badge/Python-Pyodide-3776AB?logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-SQLite-0891B2?logo=sqlite&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-Playground-000000?logo=rust&logoColor=white)

**Autor:** Cristian Felipe Rivera Cañas

## ¿Qué es y para qué sirve?

Felipe Códex es una aplicación web educativa en español para aprender programación, analítica de datos y aprendizaje automático mediante ejercicios interactivos, retos y proyectos. Busca reducir la distancia entre comprender un concepto y aplicarlo, sin exigir una instalación local de los lenguajes para empezar.

Está dirigida a estudiantes, docentes y personas que quieran desarrollar habilidades de programación de forma progresiva. Utiliza ejemplos contextualizados, como ventas, inventarios y consultas de datos de una tienda, con escenarios colombianos.

## Funcionalidades

| Módulo | Propósito |
|---|---|
| Python | Fundamentos, estructuras de control, colecciones y ejercicios aplicados. |
| SQL | Consultas, filtros, agregaciones y operaciones sobre una base de datos de práctica. |
| Rust | Fundamentos, control de flujo, ownership y estructuras de datos. |
| Machine Learning | Preparación de datos y modelos mediante NumPy, pandas y scikit-learn. |
| Mapa y retos | Progresión, experiencia (XP), niveles, insignias y actividades diarias. |
| Builds | Creación de proyectos web, Python, SQL y Rust; vista previa web y opciones de exportación. |
| Comunidad y Club | Feed local, retos de constancia, contenido adicional y certificados generados en el navegador según las condiciones de acceso. |

## Arquitectura técnica

```mermaid
flowchart TD
    U[Usuario] --> I[Interfaz HTML CSS JavaScript]
    I --> E[Editor CodeMirror]
    E --> P[Python: Pyodide y Web Worker]
    E --> S[SQL: sql.js y SQLite WebAssembly]
    E --> R[Rust: servicio Rust Playground]
    I --> V[Validación de ejercicios]
    V --> G[Gamificación y progreso]
    G --> L[localStorage]
```

La versión suministrada es un HTML autónomo que descomprime y abre la aplicación en el navegador. Los motores y el editor se cargan desde CDN; Rust envía el código al servicio remoto Rust Playground. No se ha identificado un backend propio en el archivo inspeccionado. La interfaz conserva el progreso en el almacenamiento local del navegador.

## Cómo probarlo (con acceso al código privado)

1. Obtén `index.html` del repositorio privado autorizado. Este repositorio público contiene solo la documentación.
2. Desde la carpeta del proyecto ejecuta `python -m http.server 8000`.
3. Abre `http://localhost:8000` en un navegador actualizado con JavaScript habilitado.
4. Selecciona un curso y ejecuta un ejercicio. Se requiere conexión a Internet para las dependencias externas y Rust Playground.

Una demo pública queda pendiente de revisar el control de acceso y las dependencias. No se ha activado GitHub Pages para el código privado.

## Alcance y limitaciones

- La comunidad y el progreso usan estado local; no equivalen a una red social multiusuario ni a sincronización entre dispositivos.
- La aplicación genera certificados en el navegador; no se presume acreditación institucional externa.
- El contenedor original usa cifrado y compresión, pero la clave de descifrado se incluye en el cliente. No constituye protección efectiva del código ni de las restricciones del Club. Para acceso comercial seguro se requiere validación en servidor. No se debe introducir información confidencial en el código enviado al servicio externo.
- La inspección estática confirmó la estructura y el descifrado del archivo; la ejecución completa de cursos y servicios externos aún requiere pruebas funcionales.

## Próximos pasos propuestos

- Pruebas de navegación, ejecución y validación por lenguaje.
- Mejorar accesibilidad y documentación de la experiencia de aprendizaje.
- Evaluar autenticación, persistencia centralizada y control de acceso seguro si se requiere operación multiusuario.
- Registrar mejoras reales en cada versión y medir resultados educativos con autorización de los participantes.

## Autoría y uso

El archivo original identifica a Cristian Felipe Rivera Cañas como autor y el recurso como de uso académico. No se asigna una licencia abierta nueva sin autorización expresa del titular.
