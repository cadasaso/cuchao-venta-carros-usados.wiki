# Entregable

En esta página se presentan los elementos principales del entregable inicial del proyecto **CUCHAO**.

## 1. Logo del proyecto
El proyecto cuenta con un logo representativo de la empresa **CUCHAO**, orientada a la venta de carros usados.

<img width="921" height="601" alt="image" src="https://github.com/user-attachments/assets/a73195ae-fdf2-415e-826e-d0c01181605c" />

## 2. Modelo verbal
CUCHAO es una empresa dedicada a la venta de carros usados, buscando siempre ayudar al cliente a encontrar el carro que desea al mejor precio. Nuestra idea es que los clientes puedan hallar su vehículo ideal sin pasar por tantos problemas, como inconvenientes con el papeleo, con la transferencia o con la confiabilidad del carro.

El objetivo de nuestro sistema es ofrecer una plataforma donde los usuarios puedan ver de manera organizada los carros disponibles, conocer sus características y tener una búsqueda más fácil y segura al momento de escoger un vehículo.

En nuestro sistema, el usuario podrá conocer más a fondo las características del carro que va a adquirir, revisar varias opciones disponibles y usar filtros para encontrar con mayor facilidad el vehículo que necesita. Además, si tiene alguna duda o inconveniente, podrá comunicarse con nosotros por medio del servicio de atención al cliente.

Este sistema traerá beneficios tanto para los clientes como para la empresa, ya que permitirá una mejor organización de la información, hará más fácil la búsqueda de vehículos y brindará mayor confianza durante el proceso de compra. Finalmente, este proyecto busca que CUCHAO sea reconocida como una empresa confiable y comprometida con ofrecer un buen servicio en la venta de carros usados.


## 3. Diagrama de clase y flujo

Este diagrama permite visualizar la estructura principal del sistema y la relación entre sus componentes.

![WhatsApp Image 2026-02-08 at 6 31 31 PM](https://github.com/user-attachments/assets/9aa75388-97b5-4918-b331-927a269850c7)

![WhatsApp Image 2026-02-03 at 11 19 50 AM(1)](https://github.com/user-attachments/assets/314e29c4-6132-4f9a-b39d-ae6a2d8642da)

## 4. Diagrama de arquitectura MVT
El proyecto cuenta con un diagrama de arquitectura MVT enfocado en la relación entre el cliente y el servidor en Django.

<img width="2211" height="2181" alt="modelo MVT del trabajo drawio(1)" src="https://github.com/user-attachments/assets/3d0cd99e-7e76-44f9-9cd7-1198335e30ee" />


La arquitectura muestra cómo el cliente realiza una solicitud al servidor, cómo esta es procesada por las vistas y modelos, y cómo finalmente la información es presentada al usuario mediante los templates.


# Entregable 2 - Arquitectura MVC + Servicios + DI + Docker

## Estado general

CUCHAO es una aplicación Django para la venta de carros usados. El sistema cuenta con catálogo, login, administración, favoritos, comparador, chat, ofertas, notificaciones, compras simuladas, dashboard de vendedor, internacionalización ES/EN, Docker, PostgreSQL, pruebas unitarias, API propia, consumo de API aliada, API externa con Cohere e inversión de dependencias en la capa de servicios.

## Requisitos de la Entrega 2

| Requisito | Estado | Evidencia |
|---|---|---|
| Correcciones de Entrega 1 | Completado | Proyecto actualizado con funcionalidades principales |
| Diagrama de clases actualizado | En proceso | [diagrama en proceso] |
| Diagrama de arquitectura actualizado | En proceso | [diagrama en proceso] |
| Dos idiomas ES/EN | Completado | Selector de idioma y archivos de traducción |
| Pruebas unitarias | Completado | `carros/tests.py` |
| Servicio JSON propio | Completado | `/api/carros-disponibles/` |
| Consumo servicio equipo anterior | Completado | `/productos-aliados/` y `PREVIOUS_TEAM_API_URL` |
| Consumo API externa | Completado | Cohere API para generar descripciones |
| Inversión de dependencias | Completado | Servicios de pago con interfaz y clases concretas |
| Docker | Completado | `Dockerfile` y `docker-compose.yml` |
| GitHub Projects | Completado | Project Backlog del repositorio |
| Usabilidad | Completado | Página Usabilidad e issues de validación |

## Diagrama de clases actualizado

[diagrama en proceso]

## Diagrama de arquitectura actualizado

[diagrama en proceso]

## Servicios implementados

### Servicio JSON propio

Ruta:

`/api/carros-disponibles/`

Este servicio expone información de los carros disponibles para que otro equipo pueda consumir datos de CUCHAO en formato JSON.

### Consumo del servicio del equipo anterior

Ruta:

`/productos-aliados/`

Esta vista consume información del servicio del equipo anterior mediante la variable de entorno:

`PREVIOUS_TEAM_API_URL`

### API externa

El sistema consume Cohere API para apoyar la generación de descripciones de vehículos.

## Inversión de dependencias

La inversión de dependencias se implementa en la capa de servicios de pago.

Elementos principales:

- Interfaz/base: `PaymentProcessor`
- Clases concretas: procesadores de pago como efectivo, PSE, tarjeta y financiamiento.
- Servicio principal: capa de servicios usada por las vistas para evitar acoplar la lógica de negocio directamente al controlador.

## Pruebas unitarias

El proyecto incluye pruebas unitarias en:

`carros/tests.py`

Estas pruebas validan funcionalidades principales del sistema y elementos agregados para la Entrega 2.

## Internacionalización

El proyecto cuenta con soporte para dos idiomas:

- Español
- Inglés

La aplicación usa archivos de traducción y selector de idioma para permitir el cambio entre ES/EN.

## Comandos de validación

```bash
docker compose up --build
docker compose exec web python manage.py check
docker compose exec web python manage.py test
docker compose exec web python manage.py makemigrations --check --dry-run