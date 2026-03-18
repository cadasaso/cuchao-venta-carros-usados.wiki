# Guía de estilo de programación

En esta página se definen los lineamientos de estilo de programación que se deben seguir en el proyecto **CUCHAO** para mantener un código claro, ordenado y uniforme.

## 1. Convenciones de nombres
- Las clases deben nombrarse en **PascalCase**.  
  Ejemplo: `Carro`, `Cliente`, `Vendedor`
- Las variables y funciones deben escribirse en **snake_case**.  
  Ejemplo: `precio_total`, `registrar_cliente()`
- Los archivos deben tener nombres claros y relacionados con su contenido.

## 2. Indentación y formato
- Se deben usar **4 espacios** por nivel de indentación.
- No se debe mezclar tabulación con espacios.
- Se debe dejar una separación visual adecuada entre clases, funciones y bloques de código.

## 3. Comentarios
- Cada archivo debe incluir en la parte superior un comentario con el autor del código.
- Los comentarios deben explicar partes importantes de la lógica cuando sea necesario.
- No se deben agregar comentarios innecesarios en líneas obvias.

## 4. Organización del código
- Cada clase debe tener una responsabilidad clara.
- Se debe evitar repetir código, aplicando el principio **DRY**.
- El código debe escribirse de forma fácil de entender y mantener.
- Las funciones deben ser cortas y cumplir una tarea específica.

## 5. Templates
- Todos los templates deben estar escritos en **HTML**.
- Los templates deben extender una plantilla base cuando corresponda.
- Los nombres de los archivos deben representar claramente la vista que muestran.

## 6. Models
- Los modelos deben representar entidades del negocio en singular.
- Cada modelo debe contener únicamente los atributos y métodos necesarios.
- Las relaciones entre modelos deben estar definidas de manera clara.

## 7. Views
- Las views deben encargarse de procesar solicitudes y retornar respuestas.
- No se debe incluir lógica innecesaria dentro de las views.
- Se debe procurar que cada view tenga una sola responsabilidad.

## 8. URLs
- Cada ruta debe tener un nombre claro y descriptivo.
- Toda URL debe estar asociada a una view.
- Las rutas deben organizarse según la sección del sistema a la que pertenecen.

## 9. Principios de desarrollo
- Aplicar el principio **DRY (Don’t Repeat Yourself)**.
- Aplicar el principio **ETC (Easier To Change)**.
- Mantener el código simple, claro y fácil de modificar.