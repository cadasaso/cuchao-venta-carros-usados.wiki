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

<img width="1920" height="1032" alt="Catálogo de vehículos" src="https://github.com/user-attachments/assets/49377126-d5d2-4260-bf04-8bf95df3fd6f" />

---

## 2. Login

Ruta:

`/login/`

Descripción:

Vista que permite a los usuarios autenticarse en el sistema para acceder a funcionalidades como publicar carros, comprar, ofertar, guardar favoritos y usar el panel correspondiente.

Evidencia:

<img width="1920" height="1032" alt="Login" src="https://github.com/user-attachments/assets/b5f344ad-4fec-4828-bd93-9e6497b6a2e5" />

---

## 3. Registro de usuario

Ruta:

`/register/`

Descripción:

Vista que permite crear una cuenta de usuario dentro de la plataforma CUCHAO.

Evidencia:

<img width="1920" height="1032" alt="Registro" src="https://github.com/user-attachments/assets/5dfc2d4c-b771-4995-a57c-6c5a95d347d6" />

---

## 4. Panel de administración

Ruta:

`/admin/`

Descripción:

Panel administrativo de Django utilizado para gestionar la información principal del sistema.

Evidencia:

<img width="1920" height="1032" alt="Panel de administración" src="https://github.com/user-attachments/assets/a13f5cf4-b668-4f28-90da-bc8495941b1e" />

---

## 5. Flujo de compra

Descripción:

Vista donde el usuario realiza una compra simulada de un vehículo disponible, seleccionando un método de pago y recibiendo el comprobante correspondiente.

Evidencia:

<img width="1920" height="1032" alt="Compra" src="https://github.com/user-attachments/assets/794290cf-06a1-4361-b98e-2e7935fd723a" />

<img width="1920" height="1032" alt="Comprobante de compra" src="https://github.com/user-attachments/assets/d7fa6056-9910-4c3e-bb78-df14e2660a59" />

---

## 6. Servicio JSON propio

Ruta:

`/api/carros-disponibles/`

Descripción:

Endpoint JSON creado para que el equipo siguiente pueda consumir información de los carros disponibles publicados en CUCHAO.

Evidencia:

[PEGAR AQUÍ PANTALLAZO REAL DEL JSON EN EL NAVEGADOR]

---

## 7. Consumo del servicio del equipo anterior

Ruta:

`/aliados/`

Descripción:

Vista integrada para consumir la información del servicio JSON del equipo anterior mediante la variable de entorno `PREVIOUS_TEAM_API_URL`.

Evidencia:

[PEGAR AQUÍ PANTALLAZO REAL DE LA VISTA `/aliados/`]

---

## 8. Consumo de API externa - Clima

Ruta:

`/clima/`

Descripción:

Vista que consume una API externa pública para mostrar información del clima.

Evidencia:

[PEGAR AQUÍ PANTALLAZO REAL DE LA VISTA `/clima/`]

---

## 9. Selector de idioma ES/EN

Descripción:

La aplicación incluye soporte para español e inglés. El selector de idioma permite cambiar el idioma visible de la interfaz.

Evidencia:

[PEGAR AQUÍ PANTALLAZO REAL DEL SELECTOR DE IDIOMA]

---

## 10. Pruebas unitarias

Comando usado:

```bash
docker compose exec web python manage.py test