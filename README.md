# NutriSeco 🌰 — Tienda de Frutos Secos Premium

Aplicación de venta online de frutos secos construida con **React + Vite**.

## 🚀 Instalación y ejecución

```bash
# 1. Instalar dependencias
npm install

# 2. Iniciar servidor de desarrollo
npm run dev

# 3. Abrir en el navegador
http://localhost:5173
```

## 🔑 Credenciales de prueba

| Rol | Correo | Contraseña |
|-----|--------|-----------|
| Administrador | admin@nutriseco.pe | admin123 |
| Usuario | Registrate con tu correo | mínimo 8 chars |

## 📦 Estructura del proyecto

```
nutriseco/
├── index.html
├── vite.config.js
├── package.json
└── src/
    ├── main.jsx              # Punto de entrada
    ├── App.jsx               # Componente raíz + estado global
    ├── data/
    │   └── initialData.js    # Productos y usuarios iniciales
    ├── components/
    │   ├── AuthPage.jsx      # Login + Registro
    │   └── Navbar.jsx        # Barra de navegación
    ├── pages/
    │   ├── ShopPage.jsx      # Catálogo de productos
    │   ├── CartPage.jsx      # Carrito + pago Yape/Plin
    │   ├── AdminPage.jsx     # Panel de administración
    │   └── SuccessPage.jsx   # Confirmación de pedido
    └── styles/
        └── index.css         # Estilos globales
```

## ✨ Funcionalidades

### Autenticación
- ✅ Login con correo y contraseña
- ✅ Registro con validación de correo real
- ✅ Contraseña mínima de 8 caracteres
- ✅ Confirmación de contraseña
- ✅ Roles: usuario y administrador

### Tienda
- ✅ Catálogo de productos con emoji, precio, descripción
- ✅ Badge de estado de stock (alto/bajo/agotado)
- ✅ Agregar productos al carrito

### Carrito de compras
- ✅ Ver ítems, ajustar cantidades, eliminar
- ✅ Subtotal por ítem y total general
- ✅ Envío gratis

### Pagos
- ✅ Yape
- ✅ Plin
- ✅ Modal con QR simulado y monto
- ✅ Confirmación de pago

### Panel de administración
- ✅ Listar y eliminar productos
- ✅ Editar precios en tiempo real
- ✅ Agregar nuevos productos con formulario completo

## 🛠 Tecnologías

- **React 18** — UI reactiva
- **Vite 5** — Build tool ultrarrápido
- **CSS personalizado** — Sin dependencias de UI externas
- **Google Fonts** — Playfair Display + DM Sans
