# Mi|Mica House Website

Una réplica moderna y responsive del sitio web de Mi|Mica House, enfocada en casas sostenibles en la naturaleza.

## Características

- ✅ Diseño responsive para móviles y desktop
- ✅ Navegación suave entre secciones
- ✅ Animaciones y efectos visuales modernos
- ✅ Paleta de colores inspirada en la naturaleza
- ✅ Optimizado para rendimiento
- ✅ Accesibilidad mejorada

## Estructura del Proyecto

```
mimica/
├── index.html          # Página principal
├── styles.css          # Estilos CSS
├── script.js           # Funcionalidad JavaScript
└── README.md           # Este archivo
```

## Integración de Fotos

Para integrar las fotos reales de Mi|Mica, reemplaza los elementos con clase `placeholder-image` en el HTML:

### 1. Hero Section
```html
<!-- Reemplazar esto: -->
<div class="placeholder-image">
    <i class="fas fa-home"></i>
    <p>Imagen de casa en la naturaleza</p>
</div>

<!-- Por esto: -->
<img src="images/hero-house.jpg" alt="Casa Mi|Mica en la naturaleza" class="hero-house-image">
```

### 2. Modelos Section
```html
<!-- Reemplazar esto: -->
<div class="placeholder-image">
    <i class="fas fa-home"></i>
    <p>Modelo Casa</p>
</div>

<!-- Por esto: -->
<img src="images/modelo-casa.jpg" alt="Modelo Casa Mi|Mica" class="model-image">
```

### 3. CSS para las imágenes
Agregar al final de `styles.css`:

```css
/* Hero Image */
.hero-house-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 20px;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
}

/* Model Images */
.model-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

/* Lazy loading */
img[data-src] {
    opacity: 0;
    transition: opacity 0.3s;
}

img[data-src].loaded {
    opacity: 1;
}
```

## Optimización de Imágenes

Para mejor rendimiento, optimiza las imágenes:

1. **Formato**: Usa WebP con fallback a JPEG
2. **Tamaños**: Crea múltiples tamaños (desktop, tablet, móvil)
3. **Compresión**: Optimiza para web (80-90% calidad)

### Ejemplo de imagen responsive:
```html
<picture>
    <source media="(min-width: 768px)" srcset="images/hero-house-desktop.webp">
    <source media="(min-width: 480px)" srcset="images/hero-house-tablet.webp">
    <img src="images/hero-house-mobile.jpg" alt="Casa Mi|Mica" class="hero-house-image">
</picture>
```

## Personalización

### Colores
Los colores principales están definidos en CSS:
- Verde principal: `#2d5a27`
- Verde secundario: `#4a7c59`
- Fondo: `#f0f8f0`

### Fuentes
- Fuente principal: Inter (Google Fonts)
- Iconos: Font Awesome

### Animaciones
- Transiciones suaves en hover
- Animaciones de entrada con Intersection Observer
- Efecto parallax en hero section

## Funcionalidades JavaScript

- Navegación móvil responsive
- Scroll suave entre secciones
- Animaciones al hacer scroll
- Sistema de notificaciones
- Lazy loading de imágenes
- Optimización de rendimiento

## Contacto

Para integrar un formulario de contacto real, reemplaza los botones de contacto con un formulario funcional que envíe datos a tu servidor.

## Despliegue

1. Sube todos los archivos a tu servidor web
2. Asegúrate de que las rutas de las imágenes sean correctas
3. Configura HTTPS para mejor rendimiento
4. Optimiza las imágenes antes del despliegue

## Soporte

El sitio es compatible con:
- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+
- Dispositivos móviles iOS/Android
