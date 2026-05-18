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


# Entregable 2 - Arquitectura MVC/MVT + Servicios + DI + Docker

## Estado general de la entrega

Para la segunda entrega, el proyecto CUCHAO fue ampliado con nuevos elementos técnicos y de documentación. La aplicación cuenta con catálogo de vehículos, autenticación de usuarios, sección administrativa, compras simuladas, capa de servicios, inversión de dependencias, internacionalización, pruebas unitarias, consumo de servicios externos y ejecución con Docker.

## Requisitos de la Entrega 2

| Requisito | Estado | Evidencia |
|---|---|---|
| Correcciones de la Entrega 1 | Completado | Se ajustó el proyecto con base en las observaciones recibidas |
| Diagrama de clases actualizado | En proceso | [diagrama en proceso] |
| Diagrama de arquitectura actualizado | En proceso | [diagrama en proceso] |
| Dos idiomas ES/EN | Completado | Selector de idioma y archivos de internacionalización |
| Pruebas unitarias | Completado | Pruebas en `carros/tests.py` |
| Servicio JSON propio | Completado | Ruta `/api/carros-disponibles/` |
| Consumo del servicio del equipo anterior | Completado | Ruta `/aliados/` y variable `PREVIOUS_TEAM_API_URL` |
| Consumo de API externa | Completado | Ruta `/clima/` |
| Inversión de dependencias | Completado | Abstracción de métodos de pago |
| Docker | Completado | `Dockerfile` y `docker-compose.yml` |
| GitHub Projects | Completado | Tareas de entrega y usabilidad gestionadas en el Project |
| Usabilidad | Completado | Página de Usabilidad y validación de vistas principales |
| Commits de integrantes | Completado | Evidencia en historial de commits del repositorio |

## Correcciones y mejoras aplicadas

- Configuración sensible separada mediante variables de entorno.
- Archivo `.env.example` documentado.
- Protección del archivo `.env` mediante `.gitignore`.
- Validación de precio positivo en vehículos.
- Validación para evitar que un usuario compre su propio carro.
- Uso de capa de servicios para separar lógica de negocio.
- Uso de transacciones en el flujo de compra.
- Implementación de pruebas unitarias.
- Mejoras en navegación, formularios y mensajes visibles para el usuario.
- Soporte de internacionalización ES/EN.
- Integración de servicios externos.

## Diagramas actualizados

### Diagrama de clases y flujo

<img width="1849" height="2649" alt="diagrama de clases" src="https://github.com/user-attachments/assets/3a67e0de-9a91-4178-b2ae-09aeb6459906" />


<img width="5106" height="2821" alt="diagrama de venta de carros usados(2)" src="https://github.com/user-attachments/assets/cf837ba3-c1f4-4cd1-a213-783c49a82b32" />


### Diagrama de arquitectura

<img width="2901" height="2160" alt="modelo MVT del trabajo final" src="https://github.com/user-attachments/assets/d3fca14b-c7db-4fcc-92a7-a6dde79aec04" />


## Servicios implementados

### Servicio JSON propio

Ruta:

`/api/carros-disponibles/`

Este servicio expone información de los carros disponibles en formato JSON para que otro equipo pueda consumir información de CUCHAO desde su propia aplicación.

### Consumo del servicio del equipo anterior

Ruta:

`/aliados/`

Esta vista consume información del servicio del equipo anterior mediante la variable de entorno:

`PREVIOUS_TEAM_API_URL`

Si el servicio externo no responde o la URL no está configurada, la aplicación maneja el caso de forma controlada sin romper la navegación del usuario.

### API externa

Ruta:

`/clima/`

Esta vista consume un servicio externo para mostrar información climática, cumpliendo con el requisito de integrar una API de una compañía o servicio externo.

## Inversión de dependencias

La inversión de dependencias se implementa en la lógica de pagos. La aplicación no depende directamente de una única clase concreta para procesar pagos, sino de una abstracción que permite manejar diferentes métodos.

Elementos principales:

- Interfaz/base: `PaymentProcessor`
- Clases concretas: `CashPaymentProcessor` y `PSEPaymentProcessor`
- Fábrica: `PaymentProcessorFactory`

Esto permite agregar nuevos métodos de pago sin modificar directamente toda la lógica principal de compra.

## Internacionalización

El proyecto cuenta con soporte para dos idiomas:

- Español
- Inglés

La interfaz incluye selector de idioma y uso de archivos de traducción para evitar textos quemados en las vistas principales.

## Pruebas unitarias

El proyecto incluye pruebas unitarias para validar funcionalidades principales del sistema, incluyendo flujo de compra, servicios, APIs y validaciones de negocio.

Comando usado:

```bash
docker compose exec web python manage.py test

## Comandos de validación

docker compose up --build
docker compose exec web python manage.py check
docker compose exec web python manage.py test
docker compose exec web python manage.py makemigrations --check --dry-run