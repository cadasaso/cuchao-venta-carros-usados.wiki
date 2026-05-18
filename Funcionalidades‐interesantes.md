# Funcionalidades interesantes

En esta página se documentan funcionalidades del proyecto CUCHAO diferentes a las operaciones tradicionales de crear, leer, editar y eliminar. Estas funcionalidades aportan valor al usuario final y también evidencian elementos técnicos implementados para la Entrega 2.

---

## 1. Búsqueda de carros

Descripción:

El usuario puede buscar vehículos dentro del catálogo usando criterios como marca, modelo u otros datos disponibles.

Ruta:

`/`

Archivos relacionados:

- `carros/views.py`
- `templates/catalogo.html`

Aporte:

Facilita que el usuario encuentre vehículos específicos sin revisar manualmente todo el catálogo.

---

## 2. Filtros de catálogo

Descripción:

El sistema permite filtrar carros según características como precio, año, marca u otros criterios disponibles.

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

Modelo relacionado:

- `Oferta`

Archivos relacionados:

- `carros/models.py`
- `carros/views.py`
- `templates/`

Aporte:

Facilita la negociación entre comprador y vendedor dentro de la plataforma.

---

## 5. Mensajes entre usuarios

Descripción:

La aplicación permite comunicación entre usuarios para resolver dudas o negociar detalles de un vehículo.

Modelo relacionado:

- `Mensaje`

Archivos relacionados:

- `carros/models.py`
- `carros/views.py`
- `templates/`

Aporte:

Mejora la interacción entre comprador y vendedor.

---

## 6. Notificaciones

Descripción:

El sistema maneja notificaciones para informar a los usuarios sobre eventos relevantes dentro de la aplicación.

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

La aplicación permite registrar opiniones o calificaciones relacionadas con usuarios o vehículos, según la lógica implementada.

Modelo relacionado:

- `Resena`

Archivos relacionados:

- `carros/models.py`
- `carros/views.py`
- `templates/`

Aporte:

Mejora la confianza dentro de la plataforma al permitir valorar experiencias.

---

## 8. Flujo de compra con validaciones de negocio

Descripción:

El sistema permite realizar una compra simulada de un carro disponible, aplicando reglas de negocio para evitar inconsistencias.

Validaciones principales:

- El carro debe estar disponible.
- El comprador no puede ser el propietario del carro.
- La compra se procesa desde una capa de servicios.
- La operación se ejecuta de forma controlada para evitar inconsistencias.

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
- `CashPaymentProcessor`
- `PSEPaymentProcessor`
- `PaymentProcessorFactory`

Aporte técnico:

Cumple con el requisito de inversión de dependencias, ya que existe una interfaz/base y varias clases concretas.

---

## 10. API JSON de carros disponibles

Descripción:

La aplicación expone un servicio web propio en formato JSON para que otro equipo pueda consumir información relevante de CUCHAO.

Ruta:

`/api/carros-disponibles/`

Archivos relacionados:

- `carros/views.py`
- `carros/urls.py`

Aporte técnico:

Cumple con el requisito de proveer un servicio JSON propio para ser consumido por otro equipo.

---

## 11. Consumo del servicio del equipo anterior

Descripción:

La aplicación cuenta con una vista que consume información del servicio JSON del equipo anterior.

Ruta:

`/aliados/`

Variable de entorno:

`PREVIOUS_TEAM_API_URL`

Archivos relacionados:

- `carros/views.py`
- `carros/external_services.py`
- `templates/productos_aliados.html`

Aporte técnico:

Cumple con el requisito de consumir el servicio del equipo precedente. Si la URL no está configurada o el servicio no responde, la aplicación maneja el caso de forma controlada.

---

## 12. Consumo de API externa - Clima

Descripción:

La aplicación consume una API externa para mostrar información del clima.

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

Descripción:

La aplicación cuenta con soporte para dos idiomas: español e inglés.

Archivos relacionados:

- `cuchao/settings.py`
- `cuchao/urls.py`
- `templates/base.html`
- `locale/`

Aporte:

Permite que el usuario cambie el idioma visible de la interfaz.

---

## 14. Pruebas unitarias

Descripción:

El proyecto cuenta con pruebas unitarias para validar funcionalidades críticas.

Se prueban elementos como:

- Flujo de compra.
- API JSON de carros disponibles.
- Vista de aliados.
- Vista de clima.
- Validaciones de negocio.

Comando usado:

```bash
docker compose exec web python manage.py test