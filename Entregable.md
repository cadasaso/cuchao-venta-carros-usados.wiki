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


# Entregable 2

## Arquitectura MVC/MVT + Servicios + DI + Docker

Para la segunda entrega se corrigieron observaciones del feedback anterior y se agregaron nuevos elementos técnicos: capa de servicios, inversión de dependencias, pruebas unitarias, API JSON propia, consumo de API externa, consumo preparado del servicio del equipo anterior, internacionalización y ejecución con Docker.

## Correcciones del feedback anterior

- `SECRET_KEY`, `DEBUG` y `ALLOWED_HOSTS` se movieron a variables de entorno.
- Se creó `.env.example`.
- Se protegió `.env` desde `.gitignore`.
- Se agregó validación de precio positivo en `Carro`.
- Se cambió `Compra.carro` a `on_delete=PROTECT`.
- Se validó que un usuario no pueda comprar su propio carro.
- Se creó `VentaService` para mover lógica de negocio fuera de las vistas.
- El flujo de compra usa `transaction.atomic`.
- El flujo de compra usa `select_for_update()`.
- Se agregaron pruebas unitarias.

## Servicios implementados

- `VentaService`: procesa compras.
- `AliadosService`: consume el servicio del equipo anterior.
- `ClimaService`: consume una API externa de clima.

## Inversión de dependencias

Se implementó una abstracción de pagos con:

- `PaymentProcessor`
- `CashPaymentProcessor`
- `PSEPaymentProcessor`
- `PaymentProcessorFactory`

## API JSON propia

Ruta:

`/api/carros-disponibles/`

Esta ruta expone los carros disponibles para que otro equipo pueda consumirlos.

## Consumo del equipo anterior

Ruta:

`/aliados/`

Variable usada:

`PREVIOUS_TEAM_API_URL`

## API externa

Ruta:

`/clima/`

Consume una API externa pública para mostrar el clima de Medellín.

## Internacionalización

La aplicación tiene soporte para:

- Español
- Inglés

## Pruebas

Resultado actual:

`Ran 10 tests - OK`

## Pendientes manuales

- Configurar la URL real del equipo anterior.
- Desplegar en GCP.
- Verificar commits de todos los integrantes.
- Compartir link del repo y de la instancia con el docente.