# Usabilidad

## Arquitecto de usabilidad

Responsable: [NOMBRE REAL DEL INTEGRANTE]

## Objetivo de la revisión

La revisión de usabilidad tuvo como objetivo verificar que las vistas principales de CUCHAO mantuvieran una estructura visual coherente, navegación clara, formularios comprensibles y mensajes adecuados para el usuario.

## Aspectos revisados

| Aspecto | Estado | Evidencia |
|---|---|---|
| Consistencia visual entre vistas | Validado | Catálogo, login, registro, aliados y clima mantienen estructura visual coherente |
| Barra de navegación | Validado | Las rutas principales son accesibles desde la navegación |
| Formularios | Validado | Login, registro y formularios principales tienen estructura clara |
| Mensajes de error y éxito | Validado | La aplicación muestra mensajes controlados al usuario |
| Manejo de servicios externos | Validado | Si una API externa no responde, la aplicación no se rompe |
| Selector de idioma | Validado | Se cuenta con selector para ES/EN |
| Acceso a sección administrativa | Validado | El panel `/admin/` se encuentra disponible |
| Catálogo principal | Validado | El usuario puede visualizar y explorar vehículos |
| Servicio de aliados | Validado | La vista `/aliados/` está integrada a la aplicación |
| API JSON propia | Validado | La ruta `/api/carros-disponibles/` responde información en JSON |

## Vistas revisadas

- `/`
- `/login/`
- `/register/`
- `/admin/`
- `/api/carros-disponibles/`
- `/aliados/`
- `/clima/`

## Mejoras implementadas

- Navegación principal organizada.
- Integración de páginas nuevas a la navegación.
- Formularios principales revisados.
- Mensajes amigables cuando no hay información disponible.
- Manejo controlado cuando una API externa no responde.
- Selector de idioma visible.
- Documentación de vistas principales mediante pantallazos.
- Gestión de tareas de usabilidad mediante GitHub Projects.

## Validación final de usabilidad

La aplicación fue revisada desde el punto de vista del usuario final, verificando que las funcionalidades principales sean accesibles, que la navegación sea clara y que las páginas nuevas de la Entrega 2 estén integradas correctamente.

## Tareas gestionadas en GitHub Projects

- Revisión de consistencia visual.
- Validación de formularios.
- Prueba de navegación principal.
- Prueba del selector de idioma.
- Revisión de mensajes de error y éxito.
- Validación de vistas nuevas: `/aliados/`, `/clima/` y `/api/carros-disponibles/`.