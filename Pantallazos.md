# Pantallazos

En esta página se incluirán capturas de pantalla de las secciones más importantes del proyecto **CUCHAO**.

## Secciones principales a documentar

### 1. Catálogo de vehículos
Aquí se mostrará la sección en la que el usuario podrá visualizar los carros disponibles, sus características y aplicar filtros de búsqueda.
<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/49377126-d5d2-4260-bf04-8bf95df3fd6f" />

### 2. Login y register
Aquí se mostrará la vista inicial del sistema, donde el usuario podrá ingresar y conocer la plataforma.
Aquí se mostrará la sección en la que el usuario podrá visualizar los carros disponibles, sus características y aplicar filtros de búsqueda.
<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/b5f344ad-4fec-4828-bd93-9e6497b6a2e5" />
<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/5dfc2d4c-b771-4995-a57c-6c5a95d347d6" />

### 3. Panel de administración
Aquí se mostrará la sección administrativa del sistema, en la que se gestionarán vehículos, clientes, vendedores y ventas.
<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/a13f5cf4-b668-4f28-90da-bc8495941b1e" />

### 4. Compras
Quí se mostrará cómo el usuario puede realizar una compra, recibiendo así un comprobante sobre la cancelación del producto con su respectivo método de pago (en estos momentos disponible pse y efectivo)
<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/794290cf-06a1-4361-b98e-2e7935fd723a" />
<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/d7fa6056-9910-4c3e-bb78-df14e2660a59" />

---

# Pantallazos - Entrega 2

En esta página se documentan las capturas de pantalla de las secciones más importantes del proyecto **CUCHAO**, incluyendo las vistas principales de la aplicación y las funcionalidades agregadas para la Entrega 2.

## 1. Catálogo de vehículos

Ruta:

`/`

Descripción:

Vista principal del sistema. Permite visualizar los carros disponibles, consultar sus características y acceder a las funcionalidades principales de la aplicación.

Evidencia:

<img width="1853" height="909" alt="Captura de pantalla 2026-05-18 204956" src="https://github.com/user-attachments/assets/04c33b2e-bfa9-4918-ba87-2c6491799d34" />

---


## 2. Login

Ruta:

`/login/`

Descripción:

Vista que permite a los usuarios autenticarse en el sistema para acceder a funcionalidades como publicar carros, comprar, ofertar, guardar favoritos y usar el panel correspondiente.

Evidencia:

<img width="1857" height="912" alt="image" src="https://github.com/user-attachments/assets/023342a4-85ac-4905-aea7-05cb512b4713" />

---

## 3. Registro de usuario

Ruta:

`/register/`

Descripción:

Vista que permite crear una cuenta de usuario dentro de la plataforma CUCHAO.

Evidencia:

<img width="1852" height="909" alt="image" src="https://github.com/user-attachments/assets/25eafc23-45bc-4179-9bcf-234b93de14b7" />

---

## 4. Panel de administración

Ruta:

`/admin/`

Descripción:

Panel administrativo de Django utilizado para gestionar la información principal del sistema.

Evidencia:

<img width="1852" height="899" alt="image" src="https://github.com/user-attachments/assets/549217d8-8d88-4df6-85b6-41274e7034d4" />

---

## 5. Flujo de compra

Descripción:

Vista donde el usuario realiza una compra simulada de un vehículo disponible, seleccionando un método de pago y recibiendo el comprobante correspondiente.

Evidencia:

<img width="1861" height="970" alt="image" src="https://github.com/user-attachments/assets/241b4e5e-ac05-416b-af81-e9bd137e16f4" />

<img width="1854" height="918" alt="image" src="https://github.com/user-attachments/assets/17fde005-b715-45db-a711-ee0e4cd8caf5" />

---

## 6. Servicio JSON propio

Ruta:

`/api/carros-disponibles/`

Descripción:

Endpoint JSON creado para que el equipo siguiente pueda consumir información de los carros disponibles publicados en CUCHAO.

Evidencia:

<img width="1862" height="956" alt="image" src="https://github.com/user-attachments/assets/9c43f76e-d8ce-431c-b5d8-dfe6d38d4c2f" />

---

## 7. Mensajes / Chat entre usuarios

Ruta:

`/mensajes/`

Descripción:

Vista que permite a los usuarios comunicarse mediante mensajes asociados a un vehículo. El sistema permite enviar mensajes al vendedor, consultar conversaciones y actualizar el chat mediante endpoints internos en formato JSON.

Rutas relacionadas:

`/mensaje/enviar/<carro_id>/`  
`/chat/<carro_id>/<username>/`  
`/api/chat/<carro_id>/<username>/enviar/`  
`/api/chat/<carro_id>/<username>/poll/`

Evidencia:

<img width="1855" height="961" alt="image" src="https://github.com/user-attachments/assets/fe322185-3664-4c8c-8fd2-2f8a896feb95" />
---

## 8. API externa / Generación automática de descripción

Ruta principal:

`/agregar-carro/`

Endpoint relacionado:

`/api/generar-descripcion/`

Descripción:

La aplicación incluye una funcionalidad para generar automáticamente la descripción de un vehículo usando una API externa de inteligencia artificial. En la evidencia se muestra el módulo de generación con IA y el manejo controlado del sistema cuando la variable de entorno `COHERE_API_KEY` no está configurada.

Evidencia:

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/03dacd7e-3445-4d8f-9bcb-abd231f779e6" />
<img width="550" height="695" alt="image" src="https://github.com/user-attachments/assets/3209ea92-2518-4b62-af9d-67dde5d18ce8" />
<img width="435" height="778" alt="image" src="https://github.com/user-attachments/assets/410c8eae-cba4-470b-b7f5-09d16f8da0f0" />


---

## 9. Selector de idioma ES/EN

Descripción:

La aplicación incluye soporte para español e inglés. El selector de idioma permite cambiar el idioma visible de la interfaz.

Evidencia:


<img width="1858" height="910" alt="image" src="https://github.com/user-attachments/assets/3e88a0c9-c97d-4a7d-891d-6620918460bc" />
<img width="1853" height="905" alt="image" src="https://github.com/user-attachments/assets/7c362107-dea7-4052-b5cd-92c513739d3e" />

---

## 10. Pruebas unitarias

<img width="1078" height="329" alt="image" src="https://github.com/user-attachments/assets/b648dd63-bb27-4520-9b3e-4cab0508fc41" />

Comando usado:

```bash
docker compose exec web python manage.py test
```
---

## 11. Ejecución con Docker

Descripcion:

Este pantallazo evidencia que la aplicación CUCHAO se ejecuta correctamente mediante Docker Compose. Se observa que el contenedor de la base de datos cuchao_db está activo y saludable, y que el contenedor web cuchao_web está activo en el puerto 8000.

Evidencia:

<img width="1074" height="564" alt="Captura de pantalla 2026-05-18 200427" src="https://github.com/user-attachments/assets/69902018-4bb7-4195-bde8-1bbc984aa100" />


Comandos usados:

```bash
docker compose up -d --build
docker compose ps```