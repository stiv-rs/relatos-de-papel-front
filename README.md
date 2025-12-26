# 📚 Relatos de Papel - Frontend Store

Bienvenido al repositorio del Frontend de "Relatos de Papel", una librería online desarrollada como parte de un máster en Desarrollo Web. Este proyecto implementa una Single Page Application (SPA) utilizando React, simulando un e-commerce completo sin necesidad de backend.

## 📋 Descripción del Proyecto

El objetivo es crear una interfaz de usuario atractiva y funcional para una tienda de libros, cumpliendo con estándares modernos de desarrollo y una arquitectura escalable.

### ✨ Características Principales

1.  **Landing Page**: Pantalla de bienvenida con redirección automática.
2.  **Catálogo (Home)**: Visualización de libros en grid con filtrado en tiempo real.
3.  **Detalle de Producto**: Página individual para cada libro con información detallada.
4.  **Carrito de Compras**:
    *   Widget visible en navegación.
    *   Drawer (panel lateral) para gestionar ítems.
    *   Persistencia de datos (no pierdes tu carrito al recargar).
5.  **Checkout**: Simulación de proceso de pago y formulario de envío.

---

## 🛠️ Requisitos Técnicos Cumplidos

Este proyecto ha sido desarrollado siguiendo estrictamente las especificaciones de la actividad:

### 1. Stack Tecnológico
*   **React + Vite**: Inicializado con las últimas versiones estables compatibles con el entorno (Node 18).
*   **JavaScript (ES6)**: Uso de arrow functions, destructuring, modules, etc.
*   **HTML5 Semántico**: Estructura accesible y clara.

### 2. Estilos (CSS Puro + BEM)
*   **No Frameworks**: No se utilizó Tailwind ni Bootstrap. Solo CSS puro.
*   **Metodología BEM**: Todas las clases siguen la convención Bloque-Elemento-Modificador (ej. `.book-card__title`, `.btn--primary`) para asegurar mantenibilidad y evitar conflictos.
*   **Variables CSS**: Uso de `:root` para tokens de diseño (colores, espaciados).

### 3. Routing
*   **React Router V6**: Gestión de navegación declarativa con `<Routes>`, `<Route>`, `Link` y `useNavigate`.

### 4. Arquitectura de Componentes
El proyecto cuenta con más de 10 componentes funcionales distribuidos en una estructura limpia:
*   `src/components`: Layout, BookCard, SearchBar, CartWidget, CartDrawer, CartItem.
*   `src/pages`: LandingPage, HomePage, BookDetailPage, CheckoutPage.
*   `src/context`: CartContext (Estado global).
*   `src/App.jsx`: Componente raíz.

### 5. Hooks
*   **Nativos**: Uso de `useState` (estado local), `useEffect` (efectos secundarios, persistencia), `useContext` (estado global), `useMemo` (optimización de filtrado).
*   **Custom Hook**: `useAutoRedirect` implementado para manejar la lógica de redirección temporal en la Landing Page.

### 6. Datos
*   **Mock Data**: Archivo `src/data/books.js` con un array de objetos representando el inventario.

---

## 📂 Estructura del Proyecto

```bash
src/
├── components/      # Componentes UI reutilizables
│   ├── BookCard.jsx
│   ├── CartDrawer.jsx
│   ├── CartItem.jsx
│   ├── CartWidget.jsx
│   ├── Layout.jsx
│   └── SearchBar.jsx
├── context/         # Gestión de estado global
│   └── CartContext.jsx
├── data/            # Datos simulados (Mocks)
│   └── books.js
├── hooks/           # Custom Hooks
│   ├── useAutoRedirect.js
│   └── useCart.js
├── pages/           # Vistas principales (Rutas)
│   ├── BookDetailPage.jsx
│   ├── CheckoutPage.jsx
│   ├── HomePage.jsx
│   └── LandingPage.jsx
├── styles/          # Estilos globales y BEM
│   └── main.css
├── App.jsx          # Configuración de rutas
└── main.jsx         # Punto de entrada
```

---

## 🚀 Instalación y Ejecución

Sigue estos pasos para correr el proyecto en tu máquina local:

1.  **Clonar/Descargar** el repositorio.
2.  **Instalar dependencias**:
    ```bash
    npm install
    ```
3.  **Iniciar servidor de desarrollo**:
    ```bash
    npm run dev
    ```
4.  Abrir en el navegador: Generalmente en `http://localhost:5173`.

---

## ✅ Verificación

*   La aplicación redirecciona automáticamente desde `/` a `/home` después de 5 segundos.
*   El buscador filtra libros por título instantáneamente.
*   El carrito mantiene los productos seleccionados incluso si cierras la pestaña.
*   El proceso de pago limpia el carrito y confirma la orden.
