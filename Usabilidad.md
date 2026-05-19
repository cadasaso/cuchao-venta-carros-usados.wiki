# Usabilidad

## Arquitecto de usabilidad

Responsable: Carlos David Sanchez Soto

## Objetivo de la revisión

La revisión de usabilidad tuvo como objetivo verificar que las vistas principales de **CUCHAO** mantuvieran una estructura visual coherente, navegación clara, formularios comprensibles y mensajes adecuados para el usuario.

## Aspectos revisados

| Aspecto | Estado | Evidencia |
|---|---|---|
| Consistencia visual entre vistas | Validado | Catálogo, login, registro, compra, chat y administración mantienen una estructura visual coherente |
| Barra de navegación | Validado | Las rutas principales son accesibles desde la navegación superior |
| Formularios | Validado | Login, registro y formularios principales tienen estructura clara |
| Mensajes de error y éxito | Validado | La aplicación muestra mensajes controlados al usuario, como confirmación de compra y errores de validación |
| Flujo de compra | Validado | El usuario puede seleccionar método de pago y recibir comprobante de compra |
| Chat entre usuarios | Validado | La vista `/chat/<carro_id>/<username>/` permite comunicación entre comprador y vendedor |
| Selector de idioma | Validado | Se cuenta con selector visible para ES/EN |
| Acceso a sección administrativa | Validado | El panel `/admin/` se encuentra disponible |
| Catálogo principal | Validado | El usuario puede visualizar, filtrar y explorar vehículos |
| Servicio JSON propio | Validado | La ruta `/api/buscar/?q=Mazda` responde información en formato JSON |
| API externa / generación de descripción | Validado | La ruta `/api/generar-descripcion/` está disponible para generar descripciones automáticas |
| Ejecución con Docker | Validado | Los contenedores `cuchao_web` y `cuchao_db` se ejecutan correctamente |

## Vistas revisadas

- `/`
- `/login/`
- `/register/`
- `/admin/`
- `/comprar/<carro_id>/`
- `/compra-exitosa/<compra_id>/`
- `/mensajes/`
- `/chat/<carro_id>/<username>/`
- `/api/buscar/?q=Mazda`
- `/api/generar-descripcion/`

## Mejoras implementadas

- Navegación principal organizada.
- Catálogo con filtros visibles.
- Formularios principales revisados.
- Mensajes amigables para el usuario.
- Flujo de compra con selección de método de pago.
- Comprobante final de compra.
- Chat entre comprador y vendedor.
- Servicio JSON propio funcionando.
- Selector de idioma ES/EN visible.
- Documentación de vistas principales mediante pantallazos.
- Ejecución validada mediante Docker Compose.
- Gestión de tareas de usabilidad mediante GitHub Projects.

## Validación final de usabilidad

La aplicación fue revisada desde el punto de vista del usuario final, verificando que las funcionalidades principales sean accesibles, que la navegación sea clara y que las vistas documentadas correspondan con rutas reales del sistema.

## Tareas gestionadas en GitHub Projects

- Revisión de consistencia visual.
- Validación de formularios.
- Prueba de navegación principal.
- Prueba del selector de idioma.
- Revisión de mensajes de error y éxito.
- Validación del catálogo principal.
- Validación del flujo de compra.
- Validación del chat entre usuarios.
- Validación del servicio JSON propio en `/api/buscar/?q=Mazda`.
- Validación de ejecución con Docker.