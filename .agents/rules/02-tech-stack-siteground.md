---
trigger: always_on
description: Contrato técnico del stack Astro estático + Tailwind CSS v4 + React + TypeScript y compatibilidad estricta con SiteGround (public_html/ y PHP puntual).
---

# Stack Técnico y Despliegue en SiteGround

El código fuente reside en `code_project/` y se sincroniza con `https://github.com/SebastianT28/rutagastronomica.git`.

## 1. Arquitectura estática obligatoria (SiteGround)
- **Salida 100% estática:** Mantener `output: 'static'` y `build.format: 'directory'` en `code_project/astro.config.mjs`.
- **Cero runtime Node en producción:** SiteGround sirve archivos estáticos desde `public_html/`. No añadir adaptadores SSR de Node, rutas API de Astro (`src/pages/api/*.ts`), middleware de servidor ni dependencias que requieran un servidor Node activo.
- **Backend puntual en PHP (opcional):** Si se requiere envío de formularios u otra acción de servidor, crear scripts PHP independientes en `code_project/public/api/*.php`. Astro los copia intactos a `dist/api/` y SiteGround los ejecuta directamente.
  - Todo script PHP debe validar y sanitizar entradas, incluir protección anti-spam (honeypot + rate limit), configurar CORS restringido a `https://rutagastronomicarequipa.com` y usar SMTP autenticado (nunca `mail()` inseguro sin headers válidos ni credenciales hardcodeadas en Git).

## 2. Convenciones de código y rendimiento
- **Astro por defecto:** Construir layouts, páginas y secciones estáticas en `.astro` (0 KB de JS en cliente por defecto).
- **Islas React solo cuando aporten interactividad real:** Usar `.tsx` (React 19) únicamente para filtros interactivos, buscadores, modales complejos o formularios dinámicos, hidratando siempre de forma diferida (`client:visible` o `client:idle`; evitar `client:load` salvo que sea crítico above-the-fold).
- **Tailwind CSS v4 (CSS-first):** Definir tokens de marca en `code_project/src/styles/global.css` usando `@theme { ... }` en lugar de crear un `tailwind.config.js` heredado.
- **Imágenes optimizadas:** Guardar imágenes de proyecto en `code_project/src/assets/` y renderizarlas con `<Image />` o `<Picture />` de `astro:assets` para generar WebP/AVIF y dimensiones intrínsecas (nunca subir PNGs crudos de 2–8 MB directo a `public/`).
- **Alias de rutas:** Respetar los alias definidos en `tsconfig.json`: `@/*`, `@components/*`, `@layouts/*`, `@styles/*`, `@assets/*`, `@data/*`.
- **Datos estructurados:** Centralizar catálogos (restaurantes, categorías, beneficios B2B, FAQ) en `code_project/src/data/` con interfaces TypeScript estrictas o Content Collections de Astro.

## 3. Configuración Apache (`.htaccess`) y archivos públicos
- Preservar `code_project/public/.htaccess` (redirección HTTPS compatible con proxy Nginx de SiteGround, `ErrorDocument 404 /404.html`, bloqueo de archivos ocultos respetando `.well-known/`, cabeceras de seguridad y caché inmutable de assets).
- Nunca colocar archivos vacíos (`.gitkeep`) dentro de `code_project/public/`, ya que Astro los copiaría a `dist/`.

## 4. Puerta de verificación obligatoria
Antes de dar por terminada cualquier tarea de código o hacer commit en `code_project/`, ejecutar y confirmar 0 errores:
1. `npm run check` (`astro check` + TypeScript strict)
2. `npm run build` (verificar generación limpia en `dist/`, incluyendo `.htaccess`, `404.html`, `robots.txt` y `sitemap-index.xml`)
