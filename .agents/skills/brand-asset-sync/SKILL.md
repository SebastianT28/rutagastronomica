---
name: brand-asset-sync
description: Descarga, clasifica y prepara activos oficiales de La Ruta Gastronómica Arequipa desde la carpeta LINEA GRAFICA en Google Drive hacia code_project/src/assets/ excluyendo material legado o de terceros. Usar cuando se necesite importar logos oficiales o fotografías editadas al proyecto web.
---

# Sincronización de Activos Oficiales desde Google Drive (`LINEA GRAFICA`)

Esta habilidad define el procedimiento seguro y repetible para traer recursos oficiales desde Google Drive sin mezclar material legado ni afectar los archivos originales en la nube.

## Requisitos previos
- **Cuenta obligatoria:** `sinopsisprogramacion04@gmail.com`. En PowerShell establecer siempre:
  ```powershell
  $env:AGY_ACCOUNT = "sinopsisprogramacion04@gmail.com"
  ```
- **Solo lectura:** Usar exclusivamente subcomandos `gdrive readonly ...`. Nunca ejecutar `gdrive mutate ...`.
- **Carpeta raíz en Drive:** `LINEA GRAFICA` (`1ltP4cSgg90JGBjXG6pjaa7jsxvbkqyFQ`).

## Lista blanca (Activos oficiales permitidos)
1. **Logotipos PNG transparentes (`4000 × 1150 px`):**
   - `only LOGO ruta gastronomica_logo LRGA 1.png` (`1k7VKQTvvgSdiCSiVpp8wVR116h9jrBJD`) — isotipo rojo + texto gris oscuro (fondo claro).
   - `only LOGO ruta gastronomica_logo LRGA 2.png` (`16OtbOWErnppKMieBWhsPrpRd58fNwjoR`) — isotipo rojo + texto negro (máximo contraste en blanco).
   - `only LOGO ruta gastronomica_logo LRGA 3.png` (`1ylrJTDzaHn-qDjBBaHJ3KVjoXksVWsgC`) — isotipo rojo + texto blanco (sobre `#13110c` / `#231f20`).
   - `only LOGO ruta gastronomica_logo LRGA 5.png` (`1HyesZTVmBJ1sLGCjJLyHikvgjzy1tXzm`) — todo blanco (sobre `#9a1914` o fotografía oscura).
2. **Vector maestro (para extraer SVG limpio):**
   - `mini bran logo.ai` (`1ulYv3rg4j4jJMJTf5E0R00PbDOxf-uQg`).
3. **Fotografías editadas vigentes (`1080 × 1080 px`, con marca de agua oficial blanca):**
   - Carpeta `Editadas - Ruta Gastronómica` (`1VW13rfv4vctswLAkT7A40OVCzBprrCdk`) — 11 PNGs.
   - Carpeta `Editadas - Logo Ruta Gastronómica` (`1U7oYYVYFaz2hgpd9Gb74VHdqItluSWuT`) — 4 PNGs.

## Lista negra (NO descargar al proyecto web)
- `7.- Invitaciones/` (logo antiguo Misti + sartén).
- `06.- Finalizados/` (piezas legadas 2021 + carpetas `Cajas book` y `Portada de book LRGA` de otro cliente TI).
- `05.- Editables/` (editables antiguos + plantilla WordPress).

## Procedimiento de descarga con reintento (Control de Rate Limit 403)
El proyecto OAuth compartido de Google Drive puede devolver `403 RATE_LIMIT_EXCEEDED` ante descargas seguidas. Usar siempre una pausa de 2 segundos entre archivos y reintento exponencial:

```powershell
$env:AGY_ACCOUNT = "sinopsisprogramacion04@gmail.com"
function Download-DriveAsset {
  param([string]$FileId, [string]$OutPath)
  for ($i = 1; $i -le 4; $i++) {
    gdrive readonly download $FileId --out $OutPath
    if ($LASTEXITCODE -eq 0) { return $true }
    Start-Sleep -Seconds (3 * $i)
  }
  return $false
}
```

## Organización y optimización dentro de `code_project/`
1. Colocar logotipos en `code_project/src/assets/brand/` con nombres en `kebab-case` (ej. `logo-lrga-light.png`, `logo-lrga-dark.png`, `logo-lrga-white.png`, y preferentemente `logo-lrga.svg` + `isotipo-lrga.svg`).
2. Colocar fotografías seleccionadas en `code_project/src/assets/gallery/` con nombres limpios en `kebab-case` sin espacios ni tildes (ej. `chancho-al-palo.png`, `carapulcra.png`, `coctel-misti.png`).
3. **Nunca** colocar las fotos crudas de 1.7–8.7 MB dentro de `code_project/public/`; importarlas siempre desde `src/assets/` con `<Image />` de `astro:assets` para que Astro las convierta a WebP/AVIF optimizados durante `npm run build`.
4. Verificar que el logotipo `favicon.svg` en `code_project/public/` se actualice al isotipo oficial de la mesa precolombina en `#9a1914`.
