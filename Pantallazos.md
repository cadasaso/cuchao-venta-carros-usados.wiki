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

En esta sección se documentan las nuevas vistas y funcionalidades implementadas para el Entregable 2: servicios, API JSON, consumo de API externa, consumo del servicio del equipo anterior, internacionalización y pruebas.

## 1. Página principal / Catálogo actualizado

Ruta:

`/`

Descripción:

La ruta principal muestra el catálogo de carros usados. Desde esta vista el usuario puede explorar vehículos, aplicar filtros y acceder a las funcionalidades principales del sistema.

Evidencia:

[Agregar pantallazo de la página principal actualizada]

---

## 2. API JSON propia de carros disponibles

Ruta:

`/api/carros-disponibles/`

Descripción:

Endpoint JSON creado para que el equipo siguiente pueda consumir la información de los carros disponibles publicados en CUCHAO.

Evidencia esperada:

Pantallazo del navegador mostrando la respuesta JSON.

[Agregar pantallazo de `/api/carros-disponibles/`]

---

## 3. Vista de productos aliados

Ruta:

`/aliados/`

Descripción:

Vista preparada para consumir el servicio JSON del equipo anterior mediante la variable de entorno `PREVIOUS_TEAM_API_URL`.

Nota:

Mientras no se tenga configurada la URL real del equipo anterior, la vista muestra un mensaje amigable indicando que no hay productos aliados disponibles.

Evidencia:

[Agregar pantallazo de `/aliados/`]

---

## 4. Vista de clima

Ruta:

`/clima/`

Descripción:

Vista que consume una API externa pública para mostrar el clima actual de Medellín.

Evidencia:

[Agregar pantallazo de `/clima/`]

---

## 5. Selector de idioma

Descripción:

La aplicación incluye soporte básico para dos idiomas: español e inglés. El selector de idioma permite cambiar el idioma visible de la interfaz.

Evidencia:

[Agregar pantallazo del selector de idioma en la barra de navegación o footer]

---

## 6. Pruebas unitarias

Comando usado:

```bash
docker compose exec web python manage.py test


## Nota
Los pantallazos serán agregados una vez estas secciones estén implementadas y visibles en la aplicación.