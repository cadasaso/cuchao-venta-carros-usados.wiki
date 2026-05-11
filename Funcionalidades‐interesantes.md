# Funcionalidades interesantes

En esta página se describen las funcionalidades interesantes del proyecto CUCHAO, diferentes a las operaciones tradicionales de crear, editar, borrar y leer.

---

## 1. Búsqueda de carros por marca o modelo

Permite al usuario encontrar vehículos específicos escribiendo o filtrando por características como marca, modelo u otros datos del carro.

Ruta:

`/`

Archivos relacionados:

- `carros/views.py`
- `templates/catalogo.html`

Aporte al usuario:

Facilita encontrar rápidamente un vehículo específico dentro del catálogo.

---

## 2. Filtrado de carros por precio, año y características

Permite al usuario aplicar filtros para encontrar vehículos según sus necesidades y presupuesto.

Ruta:

`/`

Archivos relacionados:

- `carros/views.py`
- `templates/catalogo.html`

Aporte al usuario:

Mejora la experiencia de exploración del catálogo porque el usuario puede reducir los resultados según sus preferencias.

---

## 3. Favoritos

Permite que los usuarios guarden carros de interés para consultarlos posteriormente.

Archivos relacionados:

- `carros/models.py`
- `carros/views.py`
- `templates/`

Modelo relacionado:

- `Favorito`

Aporte al usuario:

Permite guardar vehículos interesantes sin tener que buscarlos nuevamente.

---

## 4. Ofertas

Permite que un usuario realice ofertas sobre carros publicados.

Archivos relacionados:

- `carros/models.py`
- `carros/views.py`
- `templates/`

Modelo relacionado:

- `Oferta`

Aporte al usuario:

Facilita la negociación entre compradores y vendedores dentro de la plataforma.

---

## 5. Mensajes entre usuarios

Permite comunicación entre usuarios dentro de la plataforma.

Archivos relacionados:

- `carros/models.py`
- `carros/views.py`
- `templates/`

Modelo relacionado:

- `Mensaje`

Aporte al usuario:

Mejora la interacción entre comprador y vendedor antes de realizar una compra.

---

## 6. Notificaciones

El sistema maneja notificaciones para informar a los usuarios sobre eventos relevantes dentro de la aplicación.

Archivos relacionados:

- `carros/models.py`
- `carros/views.py`
- `templates/`

Modelo relacionado:

- `Notificacion`

Aporte al usuario:

Ayuda a que el usuario esté informado sobre acciones importantes relacionadas con sus publicaciones, compras u ofertas.

---

## 7. Reseñas

Permite registrar opiniones o calificaciones relacionadas con usuarios o carros, según la lógica implementada en el sistema.

Archivos relacionados:

- `carros/models.py`
- `carros/views.py`
- `templates/`

Modelo relacionado:

- `Resena`

Aporte al usuario:

Mejora la confianza dentro de la plataforma al permitir evaluar experiencias.

---

## 8. Flujo de compra con validaciones de negocio

El sistema permite comprar un carro disponible, validando reglas importantes del negocio:

- El carro no debe estar vendido.
- El comprador no puede ser el propietario del carro.
- La compra se procesa desde una capa de servicios.
- La operación usa transacción atómica.
- Se usa bloqueo con `select_for_update()` para evitar compras simultáneas del mismo carro.

Archivos relacionados:

- `carros/views.py`
- `carros/services.py`
- `carros/models.py`

Clase principal:

- `VentaService`

Aporte al usuario:

Hace que el proceso de compra sea más seguro y evita inconsistencias como vender dos veces el mismo carro.

---

## 9. Inversión de dependencias para métodos de pago

El sistema implementa una abstracción para procesar pagos, permitiendo manejar diferentes métodos sin acoplar la lógica principal de compra a una clase concreta.

Archivos relacionados:

- `carros/payment/base.py`
- `carros/payment/cash.py`
- `carros/payment/pse.py`
- `carros/payment/factory.py`

Clases principales:

- `PaymentProcessor`
- `CashPaymentProcessor`
- `PSEPaymentProcessor`
- `PaymentProcessorFactory`

Aporte técnico:

Permite agregar nuevos métodos de pago en el futuro sin modificar directamente la lógica principal de compra.

---

## 10. API JSON de carros disponibles

El sistema expone un servicio web propio en formato JSON para que otros equipos puedan consumir información de CUCHAO.

Ruta:

`/api/carros-disponibles/`

Archivos relacionados:

- `carros/views.py`
- `carros/urls.py`

Aporte técnico:

Cumple con el requisito de proveer un servicio JSON propio. Esta API puede ser consumida por el equipo siguiente para mostrar carros disponibles en su aplicación.

---

## 11. Productos aliados

El sistema cuenta con una vista preparada para consumir el servicio JSON del equipo anterior.

Ruta:

`/aliados/`

Variable de entorno:

`PREVIOUS_TEAM_API_URL`

Archivos relacionados:

- `carros/views.py`
- `carros/external_services.py`
- `templates/productos_aliados.html`

Aporte técnico:

Permite integrar información proveniente de otra aplicación. Si la URL del equipo anterior no está configurada o el servicio falla, la aplicación muestra un mensaje amigable sin romperse.

---

## 12. Clima actual de Medellín

El sistema consume una API externa para mostrar el clima actual de Medellín.

Ruta:

`/clima/`

Archivos relacionados:

- `carros/views.py`
- `carros/external_services.py`
- `templates/clima.html`

Aporte técnico:

Cumple con el requisito de consumir un servicio externo de terceros y mostrar la información dentro de la aplicación.

---

## 13. Internacionalización español / inglés

La aplicación tiene soporte básico para dos idiomas:

- Español
- Inglés

Archivos relacionados:

- `cuchao/settings.py`
- `cuchao/urls.py`
- `templates/base.html`
- `locale/`

Aporte al usuario:

Permite cambiar el idioma de la interfaz desde el selector de idioma.

---

## 14. Pruebas unitarias de funcionalidades críticas

El proyecto cuenta con pruebas unitarias para validar funcionalidades importantes:

- Flujo de compra.
- API JSON de carros disponibles.
- Vista de productos aliados.
- Vista de clima.
- Validaciones de negocio.

Comando usado:

```bash
docker compose exec web python manage.py testén implementadas en el proyecto.