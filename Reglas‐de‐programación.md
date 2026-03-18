# Reglas de programación

En esta página se establecen las reglas esenciales de programación que deben seguirse en el proyecto **CUCHAO**. Si algún integrante realiza cambios que no cumplan estas reglas, deberá corregirlos antes de integrarlos al repositorio principal.

## 1. Reglas para modelos
- Todo modelo debe representar una entidad real del negocio.
- Los modelos deben escribirse en singular.
- Toda relación entre modelos debe definirse de forma clara.
- Los modelos no deben contener lógica que pertenezca a las views o templates.

## 2. Reglas para views
- Toda view debe estar asociada a una URL.
- Cada view debe tener una única responsabilidad.
- Las views deben retornar una respuesta válida al usuario.
- No se debe duplicar lógica entre diferentes views.

## 3. Reglas para templates
- Todos los templates deben ser archivos **HTML**.
- Las vistas del usuario final no deben compartirse con las vistas del administrador.
- Toda plantilla principal debe extender de una plantilla base cuando corresponda.
- Los templates deben tener nombres claros y relacionados con su función.

## 4. Reglas para URLs
- Toda ruta debe estar asociada a una view.
- Las rutas deben tener nombres claros, descriptivos y ordenados.
- Debe mantenerse separada la navegación del usuario final y la del administrador.

## 5. Reglas para base de datos
- Todos los cambios en la base de datos deben registrarse mediante **migrations** de Django.
- No se deben hacer cambios manuales a la base de datos sin dejar registro en migrations.
- La base de datos utilizada en el proyecto será **PostgreSQL**.

## 6. Reglas para autenticación
- El sistema debe contar con login funcional.
- Debe existir separación entre la sección del usuario final y la sección de administración.
- Solo los usuarios autorizados podrán acceder a la administración del sistema.

## 7. Reglas para organización del código
- Cada archivo debe incluir en la parte superior el autor del código como comentario.
- El código debe mantenerse limpio, claro y ordenado.
- Se deben aplicar los principios **DRY** y **ETC**.
- No se debe subir código innecesario, repetido o desordenado al repositorio.

## 8. Reglas para el repositorio
- Todo cambio importante debe subirse mediante commits claros y descriptivos.
- El arquitecto del proyecto revisará los cambios antes de aceptar que formen parte de la versión estable.
- Si un cambio no sigue las reglas definidas, podrá ser corregido o revertido.

## 9. Reglas generales del proyecto
- El proyecto debe desarrollarse con **Django**.
- La base de datos oficial del proyecto será **PostgreSQL**.
- El sistema debe estar preparado para ejecutarse con **Docker**.
- Se deben implementar todas las clases definidas en el diagrama de clases.
- El proyecto debe incluir al menos 4 funcionalidades interesantes diferentes a crear, editar, borrar y leer.