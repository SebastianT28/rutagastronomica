---
name: siteground-deploy
description: Prepara, verifica y empaqueta la compilación estática de Astro en code_project/dist/ para subirla sin errores a SiteGround (rutagastronomicarequipa.com/public_html/) vía FileZilla o Gestor de archivos. Usar antes de cada publicación o despliegue a producción.
---

# Despliegue Estático en SiteGround (`public_html/`)

Esta habilidad guía la validación técnica y publicación del sitio `rutagastronomicarequipa.com` en SiteGround desde `d:\Proyecto Ruta Gastronomica\code_project`.

## Paso 1: Verificación local obligatoria
Ejecutar en `d:\Proyecto Ruta Gastronomica\code_project` (PowerShell 5.1, sin usar `&&`):

```powershell
Set-Location "d:\Proyecto Ruta Gastronomica\code_project"
npm run check
if ($LASTEXITCODE -ne 0) { throw "Falló astro check" }
npm run build
if ($LASTEXITCODE -ne 0) { throw "Falló astro build" }
```

## Paso 2: Auditoría de `dist/` antes de subir
Confirmar que `code_project/dist/` contiene exactamente lo esperado para producción:
- `index.html` y `404.html` en la raíz de `dist/`.
- `.htaccess` presente en la raíz de `dist/` (con redirección HTTPS, `ErrorDocument 404 /404.html`, bloqueo de dotfiles preservando `.well-known/` y cabeceras de caché).
- `robots.txt`, `sitemap-index.xml` y `sitemap-0.xml` apuntando a `https://rutagastronomicarequipa.com`.
- Carpeta `_astro/` con CSS, JS e imágenes optimizadas con hash.
- Si existen formularios PHP, confirmar que `dist/api/*.php` esté presente y **sin** credenciales expuestas ni archivos temporales (`.gitkeep`, `.env`, `*.bak`).

Comprobación rápida en PowerShell:
```powershell
Get-ChildItem "d:\Proyecto Ruta Gastronomica\code_project\dist" -Force | Select-Object Name, PSIsContainer, Length
```

## Paso 3: Previsualización local opcional
Antes de subir cambios grandes, levantar `npm run preview` y revisar desktop (`1440px`) y móvil (`390px`), enlaces internos, imágenes y página `/404`.

## Paso 4: Subida a SiteGround (`rutagastronomicarequipa.com/public_html/`)
Existen dos vías seguras:

### Opción A — FileZilla (SFTP recomendado)
1. Conectarse por **SFTP** (puerto `18765` en SiteGround) a `rutagastronomicarequipa.com/public_html/`.
2. Habilitar **"Forzar mostrar archivos ocultos"** en FileZilla para asegurar que se transfiera `.htaccess`.
3. Solo en el primer despliegue: eliminar `Default.html` de `public_html/`.
4. Subir **el contenido interno** de `code_project/dist/` dentro de `public_html/` (no subir la carpeta `dist` como subdirectorio).

### Opción B — Gestor de archivos de Site Tools (ZIP)
1. Comprimir el **contenido interno** de `code_project/dist/` (incluyendo `.htaccess`) en un archivo `.zip`.
2. Subirlo a `public_html/`, extraerlo en la raíz de `public_html/` y eliminar el `.zip` y `Default.html`.

## Paso 5: Post-despliegue
1. En **Site Tools → Velocidad → Almacenamiento en caché**, pulsar **Vaciar caché** (Dynamic Cache / CDN si aplica).
2. Validar en navegador:
   - `https://rutagastronomicarequipa.com/` carga con candado SSL y sin errores en consola.
   - Redirección automática desde `http://` hacia `https://`.
   - Una URL inexistente (`/pagina-inexistente`) muestra el `404.html` personalizado.
   - `https://rutagastronomicarequipa.com/robots.txt` y `https://rutagastronomicarequipa.com/sitemap-index.xml` responden `200 OK`.
3. Registrar el estado en Git (`git status`, commit y push a `origin main`).
