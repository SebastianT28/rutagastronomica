# Instrucciones del Proyecto — La Ruta Gastronómica Arequipa

## Base de conocimiento y reglas activas
- **Brief maestro:** `documentacion/Brief de Ruta gastronomica.md`
- **Reglas permanentes:** `.agents/rules/` (`01-brand-identity.md`, `02-tech-stack-siteground.md`, `03-design-quality-seo.md`)
- **Habilidades operativas:** `.agents/skills/` (`brand-asset-sync`, `siteground-deploy`, `website-proposal-workflow`)

## Desarrollo local (Astro 7 estático para SiteGround)
- Servidor de desarrollo: `npm run dev` (o `astro dev --background` para modo segundo plano).
- Verificación obligatoria antes de commit o despliegue:
  1. `npm run check` (`astro check` + TypeScript strict)
  2. `npm run build` (genera salida 100% estática en `dist/` lista para `public_html/` en SiteGround)

## Documentación de referencia (Astro)
- [Routing y páginas](https://docs.astro.build/en/guides/routing/)
- [Componentes Astro](https://docs.astro.build/en/basics/astro-components/)
- [Islas React](https://docs.astro.build/en/guides/framework-components/)
- [Imágenes optimizadas (`astro:assets`)](https://docs.astro.build/en/guides/images/)
- [Tailwind CSS v4 en Astro](https://docs.astro.build/en/guides/styling/)
