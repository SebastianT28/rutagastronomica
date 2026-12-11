# Configuración `.agents/` — La Ruta Gastronómica Arequipa

Esta carpeta centraliza las **reglas permanentes** y **habilidades operativas** que guían a los agentes de IA en todo el ciclo de propuesta, diseño, desarrollo y despliegue del sitio web `rutagastronomicarequipa.com`.

## Estructura

```text
.agents/
├── rules/                                  # Reglas activas en cada sesión (trigger: always_on)
│   ├── 01-brand-identity.md                # Paleta oficial, tipografías, logo y bloqueo de material legado
│   ├── 02-tech-stack-siteground.md         # Contrato Astro estático, Tailwind v4, React islas y SiteGround/PHP
│   └── 03-design-quality-seo.md            # Flujo Better Design MCP, WCAG AA, SEO local Arequipa y calidad
└── skills/                                 # Procedimientos especializados bajo demanda
    ├── brand-asset-sync/SKILL.md           # Descarga controlada desde Google Drive (LINEA GRAFICA) a src/assets/
    ├── siteground-deploy/SKILL.md          # Build, auditoría de dist/ y despliegue a SiteGround public_html/
    └── website-proposal-workflow/SKILL.md  # Flujo previo a propuesta, wireframe y maquetación del sitio
```

## Fuente de conocimiento vinculada
- Base de conocimiento maestra: `../documentacion/Brief de Ruta gastronomica.md`
- Código fuente del sitio web: `../code_project/`
