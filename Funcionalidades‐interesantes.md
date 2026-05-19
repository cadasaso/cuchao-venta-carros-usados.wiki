# Funcionalidades interesantes

En esta página se documentan funcionalidades del proyecto **CUCHAO** diferentes a las operaciones tradicionales de crear, leer, editar y eliminar. Estas funcionalidades aportan valor al usuario final y también evidencian elementos técnicos implementados para la Entrega 2.

---

## 1. Búsqueda de carros

Descripción:

El usuario puede buscar vehículos dentro del catálogo usando criterios como marca, modelo u otros datos disponibles.

Ruta:

`/`

Ruta JSON relacionada:

`/api/buscar/?q=Mazda`

Archivos relacionados:

- `carros/views.py`
- `carros/urls.py`
- `templates/catalogo.html`

Aporte:

Facilita que el usuario encuentre vehículos específicos sin revisar manualmente todo el catálogo.

---

## 2. Filtros de catálogo

Descripción:

El sistema permite filtrar carros según características como marca, categoría, transmisión, combustible, precio y año.

Ruta:

`/`

Archivos relacionados:

- `carros/views.py`
- `templates/catalogo.html`

Aporte:

Mejora la experiencia de exploración y permite encontrar opciones ajustadas a las necesidades del usuario.

---

## 3. Favoritos

Descripción:

Los usuarios pueden guardar carros de interés para consultarlos posteriormente.

Ruta:

`/favorito/<carro_id>/`

Modelo relacionado:

- `Favorito`

Archivos relacionados:

- `carros/models.py`
- `carros/views.py`
- `templates/`

Aporte:

Permite al usuario conservar opciones importantes sin tener que buscarlas nuevamente.

---

## 4. Ofertas

Descripción:

Los usuarios pueden realizar ofertas sobre vehículos publicados.

Ruta:

`/ofertar/<carro_id>/`

Modelo relacionado:

- `Oferta`

Archivos relacionados:

- `carros/models.py`
- `carros/views.py`
- `templates/`

Aporte:

Facilita la negociación entre comprador y vendedor dentro de la plataforma.

---

## 5. Mensajes / Chat entre usuarios

Descripción:

La aplicación permite comunicación entre usuarios para resolver dudas o negociar detalles de un vehículo.

Rutas relacionadas:

`/mensajes/`  
`/mensaje/enviar/<carro_id>/`  
`/chat/<carro_id>/<username>/`  
`/api/chat/<carro_id>/<username>/enviar/`  
`/api/chat/<carro_id>/<username>/poll/`

Modelo relacionado:

- `Mensaje`

Archivos relacionados:

- `carros/models.py`
- `carros/views.py`
- `templates/`

Aporte:

Mejora la interacción entre comprador y vendedor, permitiendo conversaciones asociadas a un carro específico.

---

## 6. Notificaciones

Descripción:

El sistema maneja notificaciones para informar a los usuarios sobre eventos relevantes dentro de la aplicación.

Rutas relacionadas:

`/notificaciones/`  
`/api/notificaciones/`  
`/api/notificaciones/<notificacion_id>/leida/`

Modelo relacionado:

- `Notificacion`

Archivos relacionados:

- `carros/models.py`
- `carros/views.py`
- `templates/`

Aporte:

Ayuda a que el usuario esté informado sobre compras, ofertas, mensajes u otros eventos importantes.

---

## 7. Reseñas

Descripción:

La aplicación permite registrar opiniones o calificaciones relacionadas con usuarios vendedores.

Ruta:

`/perfil/<username>/resena/`

Modelo relacionado:

- `Resena`

Archivos relacionados:

- `carros/models.py`
- `carros/views.py`
- `templates/`

Aporte:

Mejora la confianza dentro de la plataforma al permitir valorar experiencias entre usuarios.

---

## 8. Flujo de compra con validaciones de negocio

Descripción:

El sistema permite realizar una compra simulada de un carro disponible, aplicando reglas de negocio para evitar inconsistencias.

Rutas relacionadas:

`/comprar/<carro_id>/`  
`/procesar-compra/<carro_id>/`  
`/compra-exitosa/<compra_id>/`  
`/mis-compras/`

Validaciones principales:

- El carro debe estar disponible.
- El comprador no puede ser el propietario del carro.
- La compra se procesa desde una capa de servicios.
- La operación se ejecuta de forma controlada para evitar inconsistencias.
- El sistema genera un comprobante final de compra.

Archivos relacionados:

- `carros/views.py`
- `carros/services.py`
- `carros/models.py`

Aporte:

Hace que el proceso de compra sea más seguro y evita errores como vender dos veces el mismo vehículo.

---

## 9. Inversión de dependencias para métodos de pago

Descripción:

El sistema implementa una abstracción para procesar pagos, permitiendo manejar diferentes métodos sin acoplar la lógica principal de compra a una clase concreta.

Elementos principales:

- `PaymentProcessor`
- `CashProcessor`
- `PSEProcessor`
- `CardProcessor`
- `FinanceProcessor`
- `PaymentProcessorFactory`

Aporte técnico:

Cumple con el requisito de inversión de dependencias, ya que existe una interfaz/base y varias clases concretas para manejar diferentes métodos de pago.

---

## 10. API JSON propia de búsqueda de carros

Descripción:

La aplicación expone un servicio web propio en formato JSON para consultar información de carros registrados en el sistema.

Ruta:

`/api/buscar/?q=Mazda`

Ejemplo de información retornada:

- `id`
- `titulo`
- `precio`
- `anio`
- `imagen`
- `url`

Archivos relacionados:

- `carros/views.py`
- `carros/urls.py`

Aporte técnico:

Evidencia la implementación de un servicio JSON propio dentro del proyecto CUCHAO.

---

## 11. Comparación de carros

Descripción:

La aplicación permite comparar vehículos para revisar sus características de forma más clara.

Ruta:

`/comparar/`

Archivos relacionados:

- `carros/views.py`
- `templates/`

Aporte:

Ayuda al usuario a tomar mejores decisiones al comparar diferentes opciones de vehículos.

---

## 12. Generación automática de descripción con API externa

Descripción:

La aplicación cuenta con una funcionalidad para generar descripciones automáticas de vehículos usando una API externa de inteligencia artificial.

Ruta:

`/api/generar-descripcion/`

Archivos relacionados:

- `carros/views.py`
- `carros/urls.py`
- `templates/`

Aporte técnico:

Evidencia el consumo de un servicio externo dentro de la aplicación.

---

## 13. Internacionalización español / inglés

Descripción:

La aplicación cuenta con soporte para dos idiomas: español e inglés.

Elementos relacionados:

- Selector de idioma ES/EN en la barra de navegación.
- Configuración de idioma en Django.
- Textos preparados para internacionalización.

Archivos relacionados:

- `cuchao/settings.py`
- `cuchao/urls.py`
- `templates/base.html`
- `locale/`

Aporte:

Permite que el usuario cambie el idioma visible de la interfaz y evita depender únicamente de textos quemados.

---

## 14. Modo claro / oscuro

Descripción:

La aplicación permite cambiar el tema visual entre modo claro y modo oscuro.

Ruta relacionada:

`/toggle-tema/`

Archivos relacionados:

- `carros/views.py`
- `templates/base.html`
- `static/`

Aporte:

Mejora la experiencia visual del usuario y permite personalizar la interfaz.

---

## 15. Historial de visualización

Descripción:

La aplicación registra carros vistos por el usuario, permitiendo mantener un historial de navegación.

Ruta:

`/historial/`

Modelo relacionado:

- `HistorialVista`

Archivos relacionados:

- `carros/models.py`
- `carros/views.py`
- `templates/`

Aporte:

Permite al usuario volver a consultar vehículos revisados anteriormente.

---

## 16. Pruebas unitarias

Descripción:

El proyecto cuenta con pruebas unitarias para validar funcionalidades críticas.

Se prueban elementos como:

- Flujo de compra.
- Validaciones de negocio.
- Servicio JSON propio.
- Funcionalidades principales del sistema.

Comando usado:

```bash
docker compose exec web python manage.py test