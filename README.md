# `CMS-FRONTEND` — Diego · CMS Studio (Consola Web Frontend)

Interfaz web frontend del sistema **Diego · CMS Studio**, construida con **HTML5, CSS3 modular (Tema Claro / Tema Oscuro) y JavaScript ES Modules nativo (cero dependencias de build)**, conectada por REST y WebSocket a [`CMS-API`](https://github.com/diegohdz3/CMS-API).

---

## 🌐 Instancia en Producción

- **CMS Studio en vivo (conectado a la API en Railway):** https://cms-core-api-production.up.railway.app/admin
- **Repositorio de la API Backend:** https://github.com/diegohdz3/CMS-API

---

## ✨ Características Principales de la Interfaz

- **Panel de Artículos y KPIs reales (`#/articulos`)**: listado con búsqueda instantánea, filtros por estado y categoría, y métricas reales de visitas.
- **Estudio de Redacción con Vista Dividida (`#/articulo/{id}`)**:
  - Selector de vista **`Edición · Dividida · Vista Previa`**.
  - **Vista Previa Interactiva en Vivo** con edición directa haciendo clic sobre el texto (`contenteditable` bidireccional) y sincronización en tiempo real vía WebSocket (`live-preview`).
  - **Simulador de Viewport** (`Artículo 760px`, `Completo 100%`, `Desktop 1280×860`, `Tablet 768×1024`, `Móvil 390×844` o dimensiones personalizadas).
  - **Doble apariencia de Vista Previa (`Editorial · Dev Blog`)** y **Tema Claro / Oscuro** global persistente.
  - **Bloques modulares enriquecidos**: bloques de código IDE con resaltado de sintaxis, numeración y resaltado de líneas (`1, 3-5`), callouts de 4 variantes (`Info`, `Tip`, `Advertencia`, `Peligro`), citas con autor e imágenes con anclaje estilo Word y redimensionado por arrastre.
  - **Inspector lateral derecho de 4 pestañas** (`Publicación`, `Tipografía` con importador de Google Fonts, `SEO` con vista previa de Google SERP e `Índice` con métricas 2×2) + **Exportador a Markdown / JSON**.
- **Flujo de Revisión y Publicación (`#/articulo/{id}/revisar`)**: validación de contrato editorial y dictamen del agente experto.
- **Editor de Landing Page CV (`#/pagina`)**, **Galería de Imágenes (`#/imagenes`)** y **Telemetría de Visitas Reales en Vivo (`#/visitas`)**.

---

## 🚀 Cómo Ejecutar Localmente

Requiere **Node.js >= 18** (no requiere `npm install`):

```bash
# Iniciar el frontend local en http://127.0.0.1:3000 (conectado por defecto a la API en Railway)
npm start
```

### Conectar a tu API local (`CMS-API` en puerto 4000)

Si también estás ejecutando el backend localmente en `http://127.0.0.1:4000`, puedes conectarlo de cualquiera de estas dos formas:

1. **Parámetro en la URL:**
   ```text
   http://127.0.0.1:3000/?api=http://127.0.0.1:4000
   ```
2. **Variable de entorno al iniciar:**
   ```bash
   CMS_API_URL=http://127.0.0.1:4000 npm start
   ```

---

## 🗂️ Estructura del Repositorio

```text
.
├── package.json         # Scripts nativos (start, dev)
├── server.mjs           # Servidor HTTP estático ligero sin dependencias
├── vercel.json          # Configuración lista para despliegue estático en Vercel
└── public/
    ├── index.html       # Shell principal, fuentes tipográficas y contenedores de UI
    ├── styles.css       # Sistema de diseño Studio (Tema Claro/Oscuro, Split View, Viewport Simulator)
    └── app.js           # Aplicación SPA modular, editor de bloques, vista previa bidireccional e inspector
```
