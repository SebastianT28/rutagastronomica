# Ruta Gastronómica Arequipa (`rutagastronomicarequipa.com`)

Sitio web desarrollado con **Astro** (salida 100% estática), **Tailwind CSS v4**, **React** (islas interactivas bajo demanda) y **TypeScript**, optimizado para despliegue directo en **SiteGround** (`public_html/`).

## Stack tecnológico

- **Framework:** [Astro](https://astro.build/) (`output: 'static'`)
- **Estilos:** [Tailwind CSS v4](https://tailwindcss.com/) vía `@tailwindcss/vite`
- **Interactividad puntual:** [React](https://react.dev/) vía `@astrojs/react`
- **SEO:** `@astrojs/sitemap`, `robots.txt` y `BaseLayout.astro` con etiquetas canónicas y Open Graph
- **Tipado:** TypeScript (`astro/tsconfigs/strict`) + `astro check`
- **Backend puntual (opcional):** Scripts PHP dentro de `public/api/` ejecutados directamente por SiteGround

## Estructura del proyecto

```text
├── public/
│   ├── .htaccess         # Reglas Apache para SiteGround (HTTPS, 404, seguridad, caché)
│   ├── robots.txt        # Directivas de rastreo + Sitemap
│   ├── favicon.svg / .ico
│   └── api/              # Endpoints PHP opcionales (ej. contacto.php)
├── src/
│   ├── assets/           # Imágenes y recursos procesados por Astro
│   ├── components/       # Componentes Astro (.astro) e islas React (.tsx)
│   ├── data/             # Datos estructurados (restaurantes, rutas, eventos)
│   ├── layouts/          # Layouts base (BaseLayout.astro)
│   ├── pages/            # Rutas del sitio (index.astro, 404.astro, ...)
│   └── styles/           # Estilos globales (global.css con Tailwind v4)
├── astro.config.mjs
├── tsconfig.json
└── package.json
```

## Comandos locales

Requisitos: **Node.js >= 22.23.4** y **npm**.

```bash
# Instalar dependencias
npm install

# Servidor de desarrollo local (http://localhost:4321)
npm run dev

# Verificar tipos de TypeScript y Astro
npm run check

# Generar compilación estática de producción en dist/
npm run build

# Previsualizar localmente el resultado compilado de dist/
npm run preview
```

## Despliegue en SiteGround (`public_html/`)

1. Ejecuta `npm run build`. Esto genera todos los archivos listos para producción dentro de `dist/` (incluyendo `.htaccess`, `robots.txt`, `sitemap-index.xml`, `index.html`, `404.html` y `_astro/`).
2. En SiteGround (`rutagastronomicarequipa.com/public_html/`), elimina `Default.html` (solo la primera vez) o los archivos antiguos del despliegue anterior.
3. Sube **todo el contenido interno de `dist/`** (incluyendo el archivo oculto `.htaccess`) directamente a `public_html/` usando **FileZilla (SFTP/FTP)** o subiendo un `.zip` desde el Gestor de archivos de Site Tools y extrayéndolo ahí.
4. Si tienes caché activa en SiteGround, ve a **Site Tools → Velocidad → Almacenamiento en caché** y pulsa **Vaciar caché**.
