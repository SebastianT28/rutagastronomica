---
name: website-proposal-workflow
description: Flujo estructurado previo a la propuesta, diseño y maquetación del sitio web de La Ruta Gastronómica Arequipa, combinando el Brief de marca, las decisiones abiertas del cliente y las herramientas de Better Design MCP. Usar cuando el usuario pida proponer, diseñar o empezar a construir el sitio web.
---

# Flujo de Propuesta y Diseño del Sitio Web

Ejecutar esta secuencia ordenada antes de escribir componentes o páginas en `code_project/src/`.

## Fase 1: Verificar alcance confirmado y datos vigentes
1. Leer `documentacion/Brief de Ruta gastronomica.md` (secciones 2, 4, 5, 7 y 9.2).
2. Aplicar las **decisiones confirmadas por el cliente para V1**:
   - **Enfoque:** Híbrido (experiencia principal B2C para comensales/turistas + sección/página destacada B2B *"Súmate a la Ruta"*).
   - **Restaurantes iniciales:** En proceso de recopilación; desarrollar primero la propuesta web con vitrina editorial de categorías/platos y captación B2B, sobre estructuras tipadas en `src/data/` listas para poblar con locales reales.
   - **Contacto oficial:** Correo `larutagastronomicaarequipa@gmail.com`, ubicación `Arequipa, Perú`, Instagram `@rutagastronomicaarequipa`. **Sin teléfono ni otras redes sociales por ahora** hasta que el cliente los brinde.
   - **Tipografía:** `Libre Baskerville` (titulares) + `Noto Sans` (subtítulos y cuerpo).
   - **Fotografía:** Fotos reales cuadradas de Drive en galerías/tarjetas (WebP vía `<Image />`) + fotografía editorial panorámica sin marca de agua para Hero/banners.
   - **Propuesta B2B:** Mantener los servicios del brochure **omitiendo** la cifra *"hasta 50%"*.
   - **Formularios:** Script PHP en SiteGround (`public/api/contacto.php` hacia `larutagastronomicaarequipa@gmail.com`) + soporte preparado para activar botón de WhatsApp cuando se confirme número.

## Fase 2: Preparar sistema de diseño (Better Design MCP + Marca)
1. Ejecutar `find-design-system` y cargar principios aplicables con `get-ui-principle` y `get-ux-principle` (Better Design MCP).
2. Configurar los tokens oficiales de `01-brand-identity.md` dentro de `code_project/src/styles/global.css` mediante `@theme` de Tailwind CSS v4:
   - Colores: `#9a1914`, `#da1c16`, `#231f20`, `#13110c`, `#666362`, `#e1e0e0`, `#ffffff`.
   - Tipografías: titular serif aprobado + `Noto Sans` / `Noto Sans Condensed`.
3. Sincronizar los logotipos oficiales y fotos aprobadas usando la habilidad `brand-asset-sync`.

## Fase 3: Presentar propuesta estructural antes de codificar
Presentar al usuario una propuesta clara y concisa que incluya:
- **Mapa del sitio (Sitemap)** y navegación principal (máximo 5–6 enlaces).
- **Estructura de secciones por página** (wireframe textual con jerarquía de CTAs B2C y B2B).
- **Dirección visual y tipográfica** (paleta aplicada, estilo editorial, uso de la cenefa geométrica del isotipo y tratamiento fotográfico).
- **Interactividad puntual** (qué requiere isla React y qué se mantiene 100% Astro estático).

## Fase 4: Implementación y auditoría de calidad
Solo tras la aprobación del usuario:
1. Maquetar en `code_project/src/` respetando `01-brand-identity.md`, `02-tech-stack-siteground.md` y `03-design-quality-seo.md`.
2. Revisar cada vista con `get-review-rules`, `check-comprehension` e `inspect-spacing` (Better Design MCP) en desktop y móvil (`390px` y `1440px`).
3. Ejecutar `npm run check` y `npm run build` antes de entregar o desplegar con la habilidad `siteground-deploy`.
