# Panadería La Nueva Ideal — Plataforma Web E-Commerce

Aplicación web integral para **Panadería La Nueva Ideal** (Aguascalientes, México), que combina una tienda en línea conectada a **Firebase**, una **landing page** promocional, autenticación de usuarios con panel de perfil y administración, carrito de compras con cálculo de cotización mediante backend en **FastAPI**, monedero electrónico y facturación **CFDI** simulada.

---

## Características Principales

- **Catálogo Dinámico con Firebase:** Secciones separadas para **Panes** y **Cafés** cargadas dinámicamente desde Firebase (`firebase` v12.18.0), junto con sección de servicios (eventos especiales, pedidos personalizados, café de especialidad y entregas a domicilio).
- **Autenticación y Gestión de Cuentas (`auth.js`):**
  - Modal integrado con pestañas de **Inicio de Sesión**, **Registro** y **Recuperación de Contraseña** por correo electrónico.
  - Validación en tiempo real de contraseñas seguras (mínimo 8 caracteres, 1 mayúscula, 1 número y 1 carácter especial).
  - Pantalla de bienvenida y acceso condicional al **Panel de Administración** (`views/admin.html`) y **Mi Perfil e Historial** (`views/user.html`).
- **Carrito de Compras y Checkout:**
  - Tabla interactiva con control de cantidades, total de productos, vaciado rápido y cotización calculada desde el servidor (**FastAPI**).
  - **Métodos de pago soportados:** Monedero electrónico (con consulta de saldo real), pago con QR (pendiente), depósito/transferencia (pendiente) y cheque contraentrega.
  - **Módulo de Donativos:** Opción integrada en el pie de página para agregar un donativo voluntario a la fundación *"Pan para Todos"*.
- **Facturación y Comprobantes:**
  - Formulario opcional de datos fiscales (**Persona Física o Moral**, RFC, Régimen Fiscal 601/605/626 y Código Postal).
  - Generación de vista previa de **Factura CFDI** (con sello digital simulado, desglose de IVA 16% y código QR) y **Recibo de Compra** con estado del pedido.
- **Landing Page Promocional (`landing.html`):** Página independiente de alto impacto visual con sección hero, beneficios de la panadería (tradición, envío express, pagos fáciles) y oferta destacada de conchas.
- **Cumplimiento y Políticas:** Banner de cookies y páginas informativas dedicadas para Términos y Condiciones, Aviso de Privacidad, Políticas de Devolución, Cancelación y Cookies (`views/`).
- **Despliegue en Firebase Hosting:** Proyecto configurado en `.firebaserc` (`weblanuevaideal`) con encabezados `Cache-Control: no-cache, no-store, must-revalidate` en archivos `.js`, `.css` y `.html`.

---

## Arquitectura y Tecnologías

| Capa | Tecnologías / Archivos |
| :--- | :--- |
| **Frontend** | HTML5, CSS3, JavaScript (ES Modules) |
| **Servicios en la Nube** | Firebase (`^12.18.0`), Firebase Hosting (`weblanuevaideal`) |
| **Backend / CRM** | FastAPI (`crm-backend/`) para cotización del carrito y monedero |
| **Vistas** | `index.html`, `landing.html`, `404.html`, `views/admin.html`, `views/user.html` |

---

## Estructura del Repositorio

```text
Panaderia_La_NuevaIdeal/
├── crm-backend/       # Servicios backend (FastAPI) para cotización y monedero
├── css/               # Hojas de estilo (styles.css)
├── data/              # Archivos de datos locales
├── images/            # Logotipos, iconos y fotografías de productos
├── js/                # Lógica modular (auth.js, script.js)
├── views/             # Vistas secundarias (admin, user y políticas legales)
├── index.html         # Tienda principal, modales de autenticación y checkout
├── landing.html       # Landing page promocional
├── 404.html           # Página de error 404 de Firebase Hosting
├── firebase.json      # Configuración de Hosting y cabeceras HTTP
├── .firebaserc        # Proyecto vinculado (weblanuevaideal)
└── package.json       # Dependencia de Firebase (^12.18.0)
