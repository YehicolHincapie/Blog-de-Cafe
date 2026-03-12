# BlogDeCafé ☕

Blog sobre café con artículos, cursos y talleres, construido con HTML5 y CSS3 puro. Proyecto de práctica con enfoque en rendimiento web (preload, prefetch, WebP), CSS Grid, Flexbox y metodología BEM.

## 📁 Estructura del proyecto

```
blog-de-cafe/
├── css/
│   ├── nomalice.css        # Reset de estilos entre navegadores
│   └── style.css           # Estilos personalizados del proyecto
├── img/
│   ├── banner.jpg          # Imagen hero del header
│   ├── banner.webp         # Versión optimizada WebP
│   ├── nosotros.jpg        # Imagen página nosotros
│   ├── contacto.jpg        # Imagen página contacto
│   ├── blog1.jpg / blog1.webp
│   ├── blog2.jpg / blog2.webp
│   ├── blog3.jpg / blog3.webp
│   ├── curso1.jpg
│   ├── curso2.jpg
│   └── curso3.jpg
├── js/
│   └── modernizr.js        # Detección de soporte WebP
├── index.html              # Página de inicio con blog y sidebar
├── nosotros.html           # Página sobre nosotros
├── cursos.html             # Listado de cursos y talleres
├── entrada.html            # Detalle de entrada del blog
├── contacto.html           # Página de contacto con formulario
├── .gitignore
└── README.md
```

---

## 🛠️ Tecnologías usadas

- **HTML5** — Estructura semántica, etiquetas `<article>`, `<aside>`, `<picture>`
- **CSS3** — Grid Layout, Flexbox, Custom Properties, Media Queries
- **Google Fonts** — Tipografías PT Sans y Open Sans
- **Normalize.css** — Consistencia entre navegadores
- **Modernizr** — Detección de soporte WebP para imágenes optimizadas
- **WebP** — Imágenes en formato moderno para mejor rendimiento

---

## ✨ Características

- ✅ Diseño responsive (mobile y desktop)
- ✅ Layout con blog principal y sidebar usando CSS Grid
- ✅ Imágenes optimizadas con `<picture>` y formato WebP
- ✅ Carga diferida de imágenes con `loading="lazy"`
- ✅ Precarga de recursos con `preload` y `prefetch`
- ✅ Detección de soporte WebP con Modernizr
- ✅ Formulario de contacto con diseño superpuesto sobre imagen
- ✅ Metodología BEM en nombres de clases CSS

---

## 📄 Páginas

| Página | Descripción |
|---|---|
| `index.html` | Inicio con artículos del blog y sidebar de cursos |
| `nosotros.html` | Historia y descripción del blog |
| `cursos.html` | Listado de cursos y talleres disponibles |
| `entrada.html` | Detalle de una entrada del blog |
| `contacto.html` | Formulario de contacto |

---

## 🚀 Cómo verlo localmente

1. Clona el repositorio:
```bash
git clone https://github.com/YehicolHincapie/blog-de-cafe.git
```

2. Entra a la carpeta:
```bash
cd blog-de-cafe
```

3. Abre `index.html` en tu navegador o usa **Live Server** en VS Code.

> ⚠️ Para que las imágenes WebP funcionen correctamente necesitas abrirlo con Live Server, no directamente desde el archivo.

---

## 🐛 Cosas por mejorar

- [ ] Reemplazar textos Lorem ipsum por contenido real
- [ ] Crear páginas de detalle individuales para cada entrada del blog
- [ ] Conectar el formulario de contacto a un backend o servicio como Formspree
- [ ] Añadir más entradas al blog
- [ ] Corregir el `label` con comillas mal cerradas en `contacto.html`



## 📄 Licencia

Este proyecto es de uso personal y educativo. Todos los derechos reservados © BlogDeCafé - Yehicol Hincapie.
