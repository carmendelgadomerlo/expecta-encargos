# Expecta D.M. · Ilustración y arte por encargo en Granada

Muestrario web y catálogo interactivo de obra original y encargos artesanales de **Expecta D.M.** en Granada. El proyecto exhibe sus trabajos en **Art Toys de fimo**, **cuadros por encargo**, **ilustraciones originales** y **maquetas** hechas a mano.

La web está concebida con una estética artesanal de taller, permitiendo recorrer las obras de cada categoría, verlas a gran tamaño, consultar la disponibilidad de piezas originales únicas y solicitar encargos o compras directamente por WhatsApp.

---

## Tecnologías utilizadas

- **HTML5 semántico**: Estructura accesible (`header`, `nav`, `main`, `section`, `footer`, `dialog/lightbox`), un único encabezado `h1` y marcado para lectores de pantalla.
- **CSS3 encapsulado**:
  - Todo el diseño está acotado bajo la clase raíz `.expecta-encargos` para permitir su integración sin conflictos de estilos.
  - Paleta cromática oficial mediante variables CSS (`--papel`, `--papel-claro`, `--tinta`, `--teja`, `--teja-suave`, `--arena`, `--sepia`, `--oro`, `--rojo`).
  - Tipografías Google Fonts: *Cormorant Garamond* (títulos) y *Lato* (cuerpo y botones).
  - Firma SVG oficial (`img/marca/firma-expecta.svg`) en la barra de navegación y la cabecera.
  - Diseño *mobile-first*, revisado en `375px` (móvil), `768px` (tablet) y `1280px` (escritorio).
  - Soporte para accesibilidad y `prefers-reduced-motion`.
- **JavaScript (Vanilla ES6+)**:
  - Sin frameworks ni dependencias externas.
  - Lógica aislada dentro de una función autoejecutable (IIFE) en [`js/app.js`](js/app.js) para no contaminar el espacio global.
  - **Galería con una ficha por categoría**: Cada tarjeta agrupa todas las fotografías (y vídeo de proceso si existe) de las obras de su categoría, con flechas accesibles, contador (`1 / N`), soporte táctil (*swipe*) y actualización dinámica de título, descripción y estado de venta al cambiar de foto.
  - **Venta de obra original por WhatsApp**: Las piezas únicas disponibles muestran su precio en euros (IVA incluido) y un botón **«La quiero»** que abre WhatsApp con el mensaje precargado con título y precio. Las obras ya vendidas muestran una etiqueta discreta **«Vendida»**.
  - **Visor interactivo (*lightbox*) con zoom**: Muestra la fotografía a gran tamaño al pulsarla, con navegación entre las fotos de la categoría (flechas en pantalla, teclado <kbd>←</kbd> <kbd>→</kbd>, <kbd>Escape</kbd> y *swipe* móvil) y zoom hasta el 250% centrado en el punto pulsado con arrastre (*pan*) y rueda del ratón.
  - Integración segura con la API de WhatsApp (`wa.me`) mediante `encodeURIComponent`.

---

## Estructura del proyecto

```text
expecta-encargos/
├── .agents/
│   └── skills/
│       ├── estilo-expecta/SKILL.md  # Directrices visuales y paleta cromática
│       ├── voz-expecta/SKILL.md     # Pautas de tono, redacción y textos
│       └── revision-web/SKILL.md    # Checklist de calidad y accesibilidad
├── css/
│   └── estilos.css                  # Estilos completos encapsulados en .expecta-encargos
├── img/
│   ├── cuadros/                     # Fotografías en formato WebP de cuadros por encargo
│   ├── fimo/                        # Fotografías y vídeo de proceso de Art Toys
│   ├── fondo/                       # Collage de cabecera (collage.webp y collage-movil.webp)
│   ├── ilustracion/                 # Fotografías en formato WebP de ilustraciones
│   ├── marca/                       # Firma vectorial (firma-expecta.svg)
│   ├── otros/                       # Fotografías en formato WebP de maquetas y miniaturas
│   └── sobre-mi/                    # Fotografía de Expecta D.M.
├── js/
│   ├── app.js                       # Configuración y lógica interactiva de la web
│   └── trabajos.js                  # Catálogo de obras, imágenes, precios y disponibilidad
├── index.html                       # Página principal
└── README.md                        # Documentación del proyecto
```

---

## Cómo añadir un trabajo nuevo o gestionar ventas

El catálogo se alimenta de forma automática a partir del archivo [`js/trabajos.js`](js/trabajos.js). Para añadir una nueva obra, sigue estos pasos:

1. **Guarda las imágenes:**
   - Optimiza las fotografías en formato **WebP** y colócalas en la carpeta correspondiente (`img/fimo/`, `img/cuadros/`, `img/ilustracion/`, `img/otros/`, etc.).
   - Anota el ancho y alto real en píxeles de cada imagen.

2. **Añade el objeto al array en `js/trabajos.js`:**
   Abre [`js/trabajos.js`](js/trabajos.js) y añade una nueva entrada dentro de la constante `trabajos`:

```javascript
{
  titulo: "Mujer tigre",
  categoria: "ilustracion",
  descripcion: "Tinta y acuarela.",
  precio: 70,             // opcional: euros, IVA incluido
  estado: "disponible",   // opcional: "disponible" | "vendida"
  imagenes: [
    { src: "img/ilustracion/mujer-tigre.webp", ancho: 1200, alto: 1600, alt: "Ilustración a tinta y acuarela: mujer fusionada con un tigre" }
  ]
}
```

> **Detalles sobre las imágenes y la venta:**
> - Cada categoría muestra **una ficha en la galería** que recorre todas las fotos (o vídeo con `video` + `src` como póster) de las obras de esa categoría.
> - Si `estado` es `"disponible"`, la ficha muestra el `precio` y el botón **«La quiero»** hacia WhatsApp (`¡Hola! Me interesa la obra «TÍTULO» (PRECIO €). ¿Sigue disponible?`).
> - Si `estado` es `"vendida"`, la ficha muestra únicamente la etiqueta discreta **«Vendida»**.
> - Si no se incluye `estado`, la obra se enseña sin precio ni etiqueta (útil para ejemplos de encargos, Art Toys o maquetas).

> **Categorías configuradas:**
> - `fimo` (*Art Toys*)
> - `bolsos` (*Bolsos personalizados*): definida en `CONFIG.categorias` y con su mensaje de WhatsApp preparado, pero **oculta automáticamente** hasta que existan trabajos de esa categoría en `js/trabajos.js`
> - `cuadros` (*Cuadros por encargo*)
> - `ilustracion` (*Ilustraciones originales*)
> - `maquetas` (*Maquetas*)
>
> *Nota: Tanto en la sección de categorías como en la galería solo se muestran las categorías que tienen al menos una obra en `js/trabajos.js`.*

---

## Publicación en GitHub Pages

Para publicar este proyecto de forma gratuita mediante GitHub Pages:

1. Asegúrate de haber subido todos los cambios a la rama principal (`main`) en tu repositorio de GitHub:
   ```bash
   git add .
   git commit -m "Actualiza catálogo, venta de obra original y marca"
   git push origin main
   ```
2. Entra a tu repositorio en GitHub desde el navegador.
3. Dirígete a la pestaña **Settings** (Configuración) > **Pages** (en el menú lateral izquierdo).
4. En el apartado **Build and deployment**:
   - **Source:** Selecciona *Deploy from a branch*.
   - **Branch:** Selecciona `main` y en la carpeta elige `/ (root)`.
   - Haz clic en **Save**.
5. En unos instantes, GitHub Pages te facilitará la URL pública (por ejemplo: `https://carmela1988.github.io/expecta-encargos/`).

---

## Autoría
Desarrollado por [Carmen](https://github.com/carmela1988) como proyecto de portfolio, con ayuda de Google Antigravity (IA).
Todas las obras y fotografías son de Expecta D.M. y no pueden usarse sin su permiso.
