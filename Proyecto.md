# Proyecto

La aplicación sigue el patrón de diseño MVC (Modelo–Vista–Controlador).

## Arquitectura

- **Modelo:** Clases Java que representan los datos y la lógica de negocio.
- **Vista:** Páginas JSP que muestran la información al usuario.
- **Controlador:** Servlets que reciben las peticiones, procesan la lógica y redirigen a las vistas.

## Estructura del proyecto (Maven)

El proyecto está estructurado como una aplicación web Maven, con las carpetas:
- `src/main/java` para el código fuente
- `src/main/webapp` para las vistas (JSP) y recursos web
- `pom.xml` para la configuración de dependencias y plugins

## Recursos y endpoints

La aplicación expone recursos relacionados con:
- Usuarios (registro y login)
- Cálculo de IMC

Cada recurso utiliza métodos HTTP adecuados (GET, POST) y puede manejar representaciones JSON y XML según los requerimientos.

## Manejo de excepciones

Se manejan errores y excepciones para evitar fallos en tiempo de ejecución y proporcionar mensajes adecuados al usuario.