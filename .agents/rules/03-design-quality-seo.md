---
trigger: always_on
description: Estándares de diseño UI/UX (integración con Better Design MCP), accesibilidad WCAG AA, SEO local de Arequipa y calidad editorial antes y durante el desarrollo.
---

# Calidad de Diseño, UX, Accesibilidad y SEO

## 1. Flujo obligatorio antes de diseñar o construir UI
- Antes de proponer layouts, secciones o componentes, leer `documentacion/Brief de Ruta gastronomica.md` (enfoque V1 **híbrido B2C + B2B**, tipografía titular **`Libre Baskerville`** + `Noto Sans`, fotografía mixta Drive + editorial panorámica, B2B sin *"hasta 50%"* y formularios vía `public/api/contacto.php` + WhatsApp cuando se confirme número).
- Seguir siempre el flujo de **Better Design MCP** para cualquier trabajo visual, de interfaz, flujos, formularios o componentes:
  1. Iniciar con `find-design-system` (o crear/configurar sistema alineado a los tokens de marca).
  2. Cargar principios visuales y de experiencia con `get-ui-principle` y `get-ux-principle`.
  3. Antes de finalizar vistas, auditar con `get-review-rules`, `check-comprehension` e `inspect-spacing` sobre DOM renderizado.
- No contradecir los tokens oficiales de `01-brand-identity.md` (`#9a1914`, `#da1c16`, `#231f20`, `#13110c`, `#666362`, `#e1e0e0`, `#ffffff`).

## 2. Estándares de SEO (Arequipa / `es-PE`)
- Todas las páginas deben envolverse en `BaseLayout.astro` pasando `title`, `description` y `ogImage` específicos y únicos por ruta.
- Mantener exactamente un `<h1>` descriptivo por página y una jerarquía lógica (`h1` → `h2` → `h3`) sin saltos arbitrarios.
- Incluir URLs limpias en español (p. ej. `/restaurantes/`, `/afiliate/`, `/nosotros/`, `/contacto/`).
- Para páginas de directorio, artículos o negocio local, agregar datos estructurados JSON-LD (`Organization`, `WebSite`, `ItemList` o `Restaurant` / `LocalBusiness` según corresponda).
- Todas las imágenes deben llevar atributo `alt` descriptivo en español (o `alt=""` solo si son puramente decorativas).

## 3. Accesibilidad y experiencia móvil
- **Diseño mobile-first:** El público gastronómico (locales y turistas en Arequipa) navega mayoritariamente desde smartphone; validar legibilidad, objetivos táctiles (`>= 44×44 px`) y cero desbordamiento horizontal desde `390 px` hasta `1440+ px`.
- **Contraste WCAG AA mínimo:** `>= 4.5:1` en texto normal y `>= 3:1` en texto grande e iconos interactivos.
- **Navegación accesible:** Estados `:focus-visible` claros, navegación por teclado en menús/filtros/modales y etiquetas `<label>` explícitas en todos los campos de formulario.
- **Integridad de datos:** Usar únicamente los datos confirmados (`larutagastronomicaarequipa@gmail.com`, `Arequipa, Perú`, Instagram `@rutagastronomicaarequipa`). No publicar ningún número telefónico (`973 504 663` / `980 401 718`) ni redes sociales aún no creadas hasta recibir confirmación explícita del cliente.
