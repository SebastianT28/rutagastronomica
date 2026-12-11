# Brief de Ruta Gastronómica Arequipa — Base de Conocimiento

> **Propósito:** Documento maestro de referencia (Single Source of Truth) elaborado a partir del análisis completo de la carpeta compartida **`LINEA GRAFICA`** en Google Drive (`sinopsisprogramacion04@gmail.com`). Debe consultarse antes de proponer arquitectura de información, diseño visual, redacción (copywriting) o desarrollo del sitio web en `rutagastronomicarequipa.com`.

---

## 1. Ficha Técnica y Resumen Ejecutivo

| Campo | Detalle |
| --- | --- |
| **Nombre oficial de la marca** | **La Ruta Gastronómica Arequipa** (siglas internas: **LRGA**) |
| **Dominio web principal** | `https://rutagastronomicarequipa.com` |
| **Subdominio histórico (legado)** | `revista.rutagastronomicarequipa.com` *(aparece en brochures e invitaciones anteriores)* |
| **Ciudad / Ámbito geográfico** | Arequipa, Perú *(oficina en Yanahuara)* |
| **Agencia impulsora / creadora** | **Sinopsis Marketing** (`@sinopsismarketing.pe`) |
| **Naturaleza del proyecto** | Plataforma editorial y guía gastronómica curada de Arequipa con doble vertiente: **B2C** (descubrimiento de restaurantes, bares, cafeterías y experiencias culinarias) y **B2B** (afiliación, producción audiovisual, promoción y marketing digital para establecimientos gastronómicos). |
| **Fuente de análisis** | Google Drive — carpeta `LINEA GRAFICA` (ID: `1ltP4cSgg90JGBjXG6pjaa7jsxvbkqyFQ`) |
| **Stack web preparado** | Astro 7 (`output: 'static'`) + Tailwind CSS v4 + React 19 (islas) + TypeScript + Sitemap → desplegable en **SiteGround (`public_html/`)** con soporte opcional de scripts PHP en `public/api/`. |

---

## 2. Alerta Crítica de Gobernanza: Qué Usar y Qué Descartar del Drive

Al auditar visualmente los archivos de `LINEA GRAFICA`, se identificaron **tres categorías distintas** mezcladas dentro de la carpeta. Respetar esta separación es obligatorio para no contaminar el sitio web:

### A. Identidad Oficial Vigente — USAR SIEMPRE
- **Manual de marca oficial:** `Copia de La ruta manual de marca.pdf` (19 páginas, diseñado por Sinopsis Marketing).
- **Isotipo y logotipo oficial:** Emblema geométrico de inspiración precolombina (**mesa con cuatro sillas vista desde arriba**) + línea divisoria vertical + tipografía serif en 3 líneas (`LA RUTA / GASTRONÓMICA / AREQUIPA`).
- **Archivos listos para uso:** `only LOGO ruta gastronomica_logo LRGA 1.png`, `2.png`, `3.png`, `5.png`, `portafolio-logo-la-ruta-gastronomica.png`, `mini bran logo.ai`.
- **Fotografía editada vigente:** Carpetas `Editadas - Ruta Gastronómica` (11 fotos) y `Editadas - Logo Ruta Gastronómica` (4 fotos), todas marcadas con el logotipo oficial vigente.

### B. Material Legado (~2021) — NO USAR VISUALMENTE (Solo referencia estratégica)
- **Carpetas/archivos:** `7.- Invitaciones/`, gran parte de `06.- Finalizados/` (`1.- portada con logo`, `2.- Portada sin logo`, `Firma`, `Foto check y la ruta g business card`, `JPG/PNG - Destacados`) y los 3 archivos editables de brochure en `05.- Editables/` (`la ruta brochure*.ai`).
- **Cómo identificarlo:** Usa el **logotipo antiguo** (silueta del volcán Misti con una sartén naranja/blanca), paleta naranja vibrante (`#eb6b2d` aprox.), tipografía sans-serif redonda (`Ruta Gastronómica Arequipa`) y vigencia `08/21`.
- **Regla:** **Prohibido** reutilizar su logo, paleta naranja, firmas o invitaciones en el nuevo sitio web. Sin embargo, su **contenido comercial** (propuesta B2B de 10 beneficios, metodología de diagnóstico digital, categorías de destacados y eslóganes) sí sirve como insumo estratégico y de copywriting.

### C. Archivos Mezclados de Otro Cliente — IGNORAR POR COMPLETO
- **Carpetas/archivos:** `06.- Finalizados/Cajas book/` (5 JPGs) y `06.- Finalizados/Portada de book LRGA/portada LRGA.pdf` (5 páginas), junto a sus editables en `05.- Editables/Cajas book/` y `Portada de book/`.
- **Hallazgo:** Pese a llevar el prefijo `LRGA` en algunos nombres, contienen diseños de una **empresa de servicios de TI** (*Seguridad Informática*, *Mantenimiento y Reparación*, *Instalación de CCTV*, *Diseño y Desarrollo Web*, *Desarrollo de Marca/Marketing*) con marcador genérico `LOGO` y erratas tipográficas (`MANTENIMINETO`, `INTALACIÓN`). **No tienen relación con La Ruta Gastronómica Arequipa y deben excluirse por completo.**

---

## 3. Esencia de Marca, Personalidad y Tono de Voz

### 3.1 Concepto de Marca (Manual p. 2)
El logotipo oficial combina **tradición y modernidad**, representando la riqueza cultural y culinaria de Arequipa:
- **Simbolismo del isotipo:** Representa una **mesa con cuatro sillas vista desde arriba** con geometría de inspiración precolombina (evocación formal de la Chakana andina girada), transmitiendo **unión, comunidad, encuentro alrededor de la mesa y conexión cultural**.
- **Atributos de personalidad:**
  - Auténtica y arraigada en la identidad arequipeña.
  - Editorial, cuidada y contemporánea (sin caer en clichés folclóricos saturados).
  - Cálida, apasionada por el sabor y cercana al comensal y al anfitrión.
  - Curada y confiable: funciona como guía y vitrina selecta.

### 3.2 Tono de Voz y Mensajes Ancla
- **Idioma:** Español peruano (`es-PE`), cálido, evocador y profesional; cercano con el comensal (B2C) y consultivo/orientado a resultados con dueños de restaurantes (B2B).
- **Frases reales extraídas de las piezas de marca:**
  - *"¡Descubre la ruta gastronómica que cambiará tu forma de saborear la vida!"* *(Manual p. 18 — pauta social media).*
  - *"El camino ha sido largo, pero nuestra ilusión sigue intacta... el mapa de nuestro próximo viaje de sabor y aventura."* *(Manual p. 16 — carta de agradecimiento).*
  - *"La guía de experiencias que debes seguir."* *(Portada conceptual).*
  - *"Experiencias gastronómicas"* / *"¿Deseas ser parte de La Ruta Gastronómica?"* *(Portadas e invitaciones B2B).*

---

## 4. Sistema de Identidad Visual (Manual Oficial)

### 4.1 Paleta de Colores Oficial (Manual p. 14)

| Rol sugerido en Web | Nombre oficial | HEX | RGB | CMYK | Notas de uso y contraste (WCAG) |
| --- | --- | --- | --- | --- | --- |
| **Primario de marca / CTAs** | Rojo Gastronomía | `#9a1914` | `154, 25, 20` | `25, 100, 98, 24` | Color principal de identidad, botones primarios, enlaces destacados y bloques de énfasis. Con texto `#ffffff` logra contraste **~7.8:1 (AAA)**. |
| **Acento / Rojo sobre oscuro** | Rojo secundario | `#da1c16` | `218, 28, 22` | `5, 97, 99, 1` | Acento vibrante, estados hover/activos y versión del isotipo sobre fondo negro `#13110c`. Sobre `#ffffff` usar preferentemente en elementos grandes o iconos (~4.6:1 AA). |
| **Tinta principal / Superficie oscura** | Gris oscuro | `#231f20` | `35, 31, 32` | `72, 67, 59, 79` | Texto principal sobre fondos claros y bloques editoriales oscuros. Sobre `#ffffff` logra **~16.4:1 (AAA)**. |
| **Fondo oscuro profundo** | Negro | `#13110c` | `19, 17, 12` | `76, 69, 65, 89` | Hero oscuro, footer editorial, overlays sobre fotografía y fondo de logotipo versión negativa. |
| **Texto secundario / Metadatos** | Gris | `#666362` | `102, 99, 98` | `55, 47, 46, 35` | Textos de apoyo, volantas, pie de foto y subtítulos suaves. Sobre `#ffffff` logra **~6.0:1 (AA+)**; evitar sobre `#e1e0e0` para texto pequeño. |
| **Superficie neutra / Bordes** | Gris claro | `#e1e0e0` | `225, 224, 224` | `14, 11, 11, 0` | Fondos secundarios de sección, tarjetas neutras y divisores sutiles. |
| **Fondo base / Texto invertido** | Blanco | `#ffffff` | `255, 255, 255` | `0, 0, 0, 0` | Fondo principal limpio y texto sobre `#9a1914`, `#231f20` y `#13110c`. |

### 4.2 Tipografía Oficial (Manual p. 13)

| Nivel jerárquico | Familia oficial | Peso / Estilo | Disponibilidad web y nota técnica |
| --- | --- | --- | --- |
| **Titulares (H1, H2, Display)** | **Vera Humana 95** *(Manual)* → **`Libre Baskerville` (Web aprobado)** | Bold (700) | **Confirmado por el cliente:** Al no contar con el archivo/licencia web de `Vera Humana 95`, se adopta oficialmente **`Libre Baskerville` (Google Fonts)** como tipografía serif editorial de titulares en todo el sitio web. |
| **Subtítulos (H3, H4, etiquetas fuertes)** | **Noto Sans** | Bold (700) | Disponible gratis en Google Fonts y `@fontsource/noto-sans`. |
| **Volantas y paginación / Eyebrows** | **Noto Sans** | Regular (400) | Disponible gratis en Google Fonts y `@fontsource/noto-sans`. |
| **Texto corrido y secundarios** | **Noto Sans Condensed** | Regular (400) | Disponible vía Google Fonts (eje variable `wdth` de `Noto Sans` en 75–87.5%) o fuente condensada equivalente para lectura cómoda en párrafos. *En párrafos largos web se recomienda validar legibilidad móvil frente a `Noto Sans` normal.* |

### 4.3 Reglas del Logotipo (Manual pp. 5–11)

- **Composición oficial:** Isotipo a la izquierda + línea divisoria vertical + wordmark en 3 líneas (`LA RUTA / GASTRONÓMICA / AREQUIPA`). También está autorizado el **isotipo solo** (p. ej. favicon, avatar, sello de agua, barra compacta).
- **Área de protección (`Clear space`, p. 5):** Margen mínimo libre alrededor de los 4 lados equivalente al ancho de un módulo exterior ("silla") del isotipo. Ningún texto, borde ni botón puede invadir esa zona.
- **Tamaños mínimos (p. 6):**
  - **Logotipo horizontal:** Mínimo en pantalla `118 × 34 px` (estándar `184 × 53 px`). En impreso: `31.2 × 8.9 mm` (estándar `48.6 × 14 mm`).
  - **Isotipo solo:** Mínimo en pantalla `34 × 34 px` (estándar `53 × 53 px`). En impreso: `8.9 × 8.9 mm` (estándar `14 × 14 mm`).
- **4 Variaciones cromáticas autorizadas (p. 7) y mapeo a los PNG oficiales del Drive (`4000 × 1150 px`, fondo transparente `ARGB`):**
  1. **Principal sobre claro:** Isotipo `#9a1914` + separador y texto oscuro (`#231f20` / gris oscuro) sobre `#ffffff` o `#e1e0e0`. → Archivos: `logo LRGA 1.png` (texto gris oscuro) y `logo LRGA 2.png` (texto negro de máximo contraste).
  2. **Negativo blanco sobre Rojo Gastronomía / fotografía oscura:** Logotipo 100% `#ffffff` sobre `#9a1914` o foto de alto contraste. → Archivo: `logo LRGA 5.png`.
  3. **Monocromático rojo sobre claro:** Todo `#9a1914` sobre blanco/gris claro *(requiere exportación desde `mini bran logo.ai` o SVG si se necesita)*.
  4. **Sobre fondo negro (`#13110c`):** Isotipo y divisor en rojo (`#da1c16` / `#9a1914`) + texto en `#ffffff`. → Archivo: `logo LRGA 3.png`.
- **Nota de corrección interna del Manual (p. 8 vs. p. 9):** El párrafo descriptivo de la página 8 menciona un *"degradado a efecto dorado"* para fondos oscuros, pero el ejemplo gráfico de esa misma página muestra el logotipo blanco sólido sobre `#9a1914` y la página 9 prohíbe expresamente cualquier degradado. **Se toma como válida la normativa gráfica visual: cero degradados sobre el logotipo.**
- **Usos prohibidos (p. 9 — 9 restricciones):**
  1. No inclinar, girar ni rotar el logotipo.
  2. No voltear ni reflejar en espejo.
  3. No estirar ni comprimir desproporcionadamente.
  4. No aplicar degradados al logotipo.
  5. No usar colores fuera de la paleta oficial.
  6. No convertirlo a contorno/wireframe.
  7. No aplicar sombras paralelas (`drop-shadow`) ni efectos 3D.
  8. No colocarlo sobre fondos de bajo contraste o ruidosos.
  9. No partir, separar con guiones ni reordenar la tipografía del wordmark.
- **Uso sobre fotografía (pp. 10–11):** Usar siempre la versión blanca (`logo LRGA 5.png` o SVG blanco) exclusivamente sobre zonas oscuras, limpias y de alto contraste, en fotografías de estética cálida/editorial alineadas a la marca. Nunca sobre zonas brillantes o recargadas sin scrim/overlay oscuro.

### 4.4 Recursos Gráficos Auxiliares (Manual pp. 16–18)
- **Cenefa geométrica modular:** Banda repetitiva formada por el módulo cuadrado ("silla") del isotipo, usada en bordes de tarjetas, membretes y separadores de sección.
- **Marca de agua en esquinas:** Módulo cuadrado ampliado en muy baja opacidad como textura sutil sobre fondos blancos o gris claro.
- **Filetes finos (`1px`):** Líneas divisorias en `#9a1914` para separar metadatos, contacto y encabezados editoriales.

---

## 5. Modelo de Negocio y Propuesta de Valor (B2C y B2B)

El análisis integral de las piezas muestra que **La Ruta Gastronómica Arequipa** opera como un ecosistema de dos caras:

### 5.1 Cara B2C — Para Comensales, Arequipeños y Turistas
- **Propuesta:** Descubrir las mejores experiencias gastronómicas de Arequipa mediante una guía curada, fotográfica y confiable (*"el mapa de nuestro próximo viaje de sabor y aventura"*).
- **Tipos de establecimientos cubiertos:** Restaurantes tradicionales/picanterías, cocina de autor/fusión, carnes y parrillas, pescados y mariscos, cafeterías y bares/coctelería.
- **Categorías detectadas en piezas:**
  - Comida tradicional arequipeña (*Rocoto*, *Carapulcra*, *Revuelto de chuño*, *Chancho al palo*).
  - Pescados y mariscos (*Destacado mariscos*).
  - Carnes y parrillas (*Destacado bief*, *Carne frontal*).
  - Cocina contemporánea / saludable (*Bowls*, *Ensaladas*, *Quinua chaufa*, *Champipapa*).
  - Coctelería y bares (*Misti cocktail*, *Mojito*).

### 5.2 Cara B2B — Para Restaurantes, Cafeterías y Bares Afiliados
Del brochure comercial (`la ruta brochure 05 mayo.ai`, 13 páginas) se extrae la **propuesta de valor de 10 puntos** ofrecida a los locales que se suman a la Ruta:

1. **Diagnóstico del restaurante:** Evaluación integral del local y su presencia digital para detectar oportunidades y diseñar acciones efectivas.
2. **Sesión de fotos profesionales:** Producción fotográfica profesional de platos, bebidas y ambiente del establecimiento. *(Nota: en el brochure original p. 4 se duplicó por error el texto del punto 1; redactar copy propio para la web).*
3. **Grabación de videos profesionales:** Producción audiovisual orientada a mostrar la experiencia del restaurante y atraer nuevos clientes.
4. **Promoción del restaurante:** Visibilidad dentro de los canales de La Ruta Gastronómica (dirigido a restaurantes, cafeterías y bares de Arequipa).
5. **Mayor engagement hacia las redes del restaurante:** Tráfico cualificado y crecimiento orgánico hacia los perfiles oficiales de cada local. *(Nota: en el brochure original p. 7 también hubo texto duplicado; redactar copy limpio).*
6. **Fidelización de clientes:** Programa digital de registro, puntos y recompensas sin depender de tarjetas físicas.
7. **Crecimiento de ventas mediante dinámicas promocionales:** Impulsado mediante ofertas, sorteos y promociones interactivas. *(Confirmado por el cliente: **omitir** la cifra comercial "hasta 50%" en el sitio público).*
8. **Ofertas y cupones mediante fanpage/canales digitales:** Dinámicas promocionales para dinamizar el consumo.
9. **Conexión más cercana con los clientes:** Experiencia personalizada que facilita la interacción directa con el público objetivo.
10. **Asesoría gratuita de marketing digital:** Orientación táctica, especialmente enfocada en impulsar ventas en días de menor afluencia.

Adicionalmente, el brochure de metodología (`la ruta brochure.ai` / `copia.ai`, 21 páginas) detalla los **7 pilares de consultoría digital** que respaldan el servicio de Sinopsis Marketing:
1. Diagnóstico y análisis de presencia digital (web, blog, redes, SEO, pauta).
2. Checklist integral (sitio web, velocidad, responsive, SSL, redes, reputación online, Google Ads).
3. Benchmarking frente a competidores locales.
4. Briefing estratégico (objetivos y análisis externo).
5. Análisis de fortalezas y debilidades (Atracción, Conversión, Relación, Ventas, Resultados).
6. Plan de acción priorizado (generación de leads y sentido de urgencia).
7. Reporte de métricas y KPIs.

> **Antecedente editorial detectado:** En `05.- Editables/` existe el archivo `themeforest-EEZ35NUQ-neeon-wordpress-news-magazine-theme.zip` (tema de revista/noticias). Esto confirma que originalmente se evaluó construir un portal estilo **revista/directorio gastronómico digital** en WordPress (`revista.rutagastronomicarequipa.com`), ahora reemplazado por una arquitectura **Astro estática** mucho más rápida, segura y económica de mantener en SiteGround.

---

## 6. Dirección Fotográfica y Diagnóstico del Banco de Imágenes

### 6.1 Estilo Fotográfico de Referencia (Manual pp. 10–11, 18)
- Fotografía gastronómica **editorial, cálida y atmosférica**: llamas vivas, vajilla artesanal, mesas de madera oscura, planos detalle apetitosos y guiños arquitectónicos coloniales de Arequipa.
- Alto contraste que permita superponer tipografía blanca o el logotipo oficial en negativo sin perder legibilidad.

### 6.2 Estado Real de las Fotos en Google Drive
Se inspeccionaron muestras de `Editadas - Ruta Gastronómica` (11 archivos) y `Editadas - Logo Ruta Gastronómica` (4 archivos):
- **Formato actual:** Todas las muestras verificadas son **PNG cuadrados `1080 × 1080 px` (relación 1:1)**, optimizados para feed de Instagram, con un peso elevado de **1.7 MB a 2.2 MB** (y `Bowl con logo.png` con **8.7 MB**).
- **Marca de agua incrustada:** **Todas** (tanto en `Editadas - Logo` como en `Editadas - Ruta Gastronómica`) ya llevan incrustado el **logotipo oficial blanco** en la esquina inferior derecha.
- **Calidad visual:** Buena iluminación natural/cálida y encuadre real de platos peruanos/arequipeños (*Chancho al palo*, *Carapulcra*, *Revuelto de chuño*, *Quinua chaufa*, *Bowl mexicano*, *Misti cocktail* sobre barra de azulejos artesanales).
- **Brecha detectada para el sitio web:**
  1. Sirven muy bien para **tarjetas cuadradas, mosaicos de galería y showcase de platos**, siempre procesándolas con `<Image />` de Astro a **WebP/AVIF** para reducir su peso en >85%.
  2. **Estrategia aprobada para Hero y banners horizontales:** Se utilizarán las fotos cuadradas reales de Drive en galerías y tarjetas (optimizadas a WebP/AVIF vía `<Image />`), y se complementarán los espacios panorámicos/Hero con fotografía editorial de apoyo sin marca de agua.

---

## 7. Datos Oficiales de Contacto y Canales (Confirmados por el Cliente)

Tras revisar las discrepancias entre las piezas del Manual de Marca y el material antiguo, se fijan los **datos vigentes aprobados** para la web:

| Canal / Dato | Valor oficial vigente para la web | Estado |
| --- | --- | --- |
| **Sitio web** | `https://rutagastronomicarequipa.com` | **Confirmado** (activo en SiteGround) |
| **Ubicación** | `Arequipa, Perú` *(no publicar dirección física de oficina)* | **Confirmado** |
| **Correo electrónico** | `larutagastronomicaarequipa@gmail.com` | **Confirmado** (correo público y recepción de formularios) |
| **Teléfono / WhatsApp** | *(No publicar por ahora)* | **Pendiente** — el cliente brindará el número cuando esté definido; no colocar números del manual (`973 504 663` / `980 401 718`). |
| **Instagram** | `@rutagastronomicaarequipa` (`https://instagram.com/rutagastronomicaarequipa`) | **Confirmado** (única red activa inicial) |
| **Otras redes sociales** | Facebook / TikTok / YouTube *(por crear)* | **Pendiente** — se integrarán en cuanto el cliente entregue los enlaces oficiales. |

---

## 8. Inventario Completo de Google Drive (`LINEA GRAFICA`)

**Cuenta Drive:** `sinopsisprogramacion04@gmail.com` | **Carpeta raíz ID:** `1ltP4cSgg90JGBjXG6pjaa7jsxvbkqyFQ`

| Carpeta / Archivo | ID de Drive | Clasificación | Contenido resumido | Uso recomendado en Web |
| --- | --- | --- | --- | --- |
| `Copia de La ruta manual de marca.pdf` | `1UI_mdPbXiYHSWrgMi2xYsZePFw0b0CnI` | **OFICIAL** | Manual completo de identidad (19 pp., 16 MB). | Biblia visual obligatoria para tokens, tipografía y logo. |
| `mini bran logo.ai` | `1ulYv3rg4j4jJMJTf5E0R00PbDOxf-uQg` | **OFICIAL** | Vector editable del logotipo oficial (18.1 MB). | Fuente para exportar el logo y el isotipo en **SVG limpio** (header, footer, favicon). |
| `portafolio-logo-la-ruta-gastronomica.png` | `1oIrwScy2YBm6eNKjA8wLI3T0ImxWOnkn` | **OFICIAL** | Presentación cuadrada del logo oficial (`2000×2000 px`). | Referencia visual / Open Graph base. |
| `only LOGO ruta gastronomica_logo LRGA 1.png` | `1k7VKQTvvgSdiCSiVpp8wVR116h9jrBJD` | **OFICIAL** | `4000×1150 px` PNG transparente: isotipo `#9a1914` + texto gris oscuro. | Header sobre fondo claro. |
| `only LOGO ruta gastronomica_logo LRGA 2.png` | `16OtbOWErnppKMieBWhsPrpRd58fNwjoR` | **OFICIAL** | `4000×1150 px` PNG transparente: isotipo `#9a1914` + texto negro. | Header / documentos de máximo contraste sobre blanco. |
| `only LOGO ruta gastronomica_logo LRGA 3.png` | `1ylrJTDzaHn-qDjBBaHJ3KVjoXksVWsgC` | **OFICIAL** | `4000×1150 px` PNG transparente: isotipo `#9a1914` + texto blanco. | Footer / navbar sobre `#13110c` o `#231f20`. |
| `only LOGO ruta gastronomica_logo LRGA 5.png` | `1HyesZTVmBJ1sLGCjJLyHikvgjzy1tXzm` | **OFICIAL** | `4000×1150 px` PNG transparente: todo en `#ffffff`. | Sobre `#9a1914` o fotografía oscura. |
| `only LOGO ... 2.jpg` / `4.jpg` | `1ifb_wqMksW_F-s_UjeQGbNi01cdJEdZ8` / `1puaDkZJbl_Q1SPacFOfk08mDq2TvKgYK` | **OFICIAL** | Versiones JPG sin transparencia. | Preferir siempre SVG o los PNG transparentes anteriores. |
| `Editadas - Ruta Gastronómica/` | `1VW13rfv4vctswLAkT7A40OVCzBprrCdk` | **OFICIAL** | 11 PNG `1080×1080` con marca de agua blanca: *Carapulcra Rk, Carne Frontal, Chancho al palo, Chuño, Ensalada, Ensalada 2, Foto grupal, Misti Frontal (coctel), Mojito, Quinua Chaufa, Revuelto de chuño*. | Galería/tarjetas cuadradas (optimizar a WebP vía Astro `<Image />`). |
| `Editadas - Logo Ruta Gastronómica/` | `1U7oYYVYFaz2hgpd9Gb74VHdqItluSWuT` | **OFICIAL** | 4 PNG `1080×1080` con marca de agua blanca: *Bowl con logo (8.7 MB), Bowl Mexicano, champipapa, champipapa 2*. | Galería/tarjetas cuadradas (comprimir obligatoriamente en build). |
| `05.- Editables/` | `1zpJkU7YPMQwnoz3YxDBlpyjRvIpmsFQU` | **LEGADO** | Editables `.ai`/`.psd` (brochures B2B, portadas, posts, tarjeta, tema WP Neeon). | **No usar visualmente.** Solo referencia de textos B2B. |
| `06.- Finalizados/` *(excepto Cajas/Book)* | `1T2riMmTBjFAPQ4wxH_8ffr-MJWFbBtFM` | **LEGADO** | Portadas, firmas, fotocheck `08/21`, tarjetas, destacados (rocoto, mariscos, bief) con logo Misti+sartén. | **No usar visualmente.** Referencia de categorías y eslóganes. |
| `7.- Invitaciones /` | `1GYYTs0qNzOLoFRpl-blXCnNMoQ4xwtBo` | **LEGADO** | 6 JPG + editables de invitación B2B en 1:1 y 9:16 (logo Misti+sartén). | **No usar visualmente.** Referencia del CTA de registro de restaurantes. |
| `06.- Finalizados/Cajas book` y `Portada de book LRGA` | *(subcarpetas dentro de `06.- Finalizados`)* | **NO CORRESPONDE** | Piezas de empresa de TI (CCTV, seguridad informática, mantenimiento). | **Ignorar por completo.** |

---

## 9. Lineamientos Previos a la Propuesta y Diseño del Sitio Web

### 9.1 Arquitectura Sugerida (compatible con Astro estático en SiteGround)
Dado el posicionamiento dual de la marca, el sitio web en `rutagastronomicarequipa.com` puede estructurarse de forma limpia y modular (ya sea en formato landing editorial multipropósito o sitio multipágina estático):
1. **Inicio / Hero Editorial:** Propuesta de valor clara de La Ruta Gastronómica Arequipa + CTA principal (explorar la ruta / afiliar tu restaurante).
2. **La Ruta / Directorio o Vitrina Gastronómica (B2C):** Exploración filtrable por categoría (*Comida Arequipeña / Picanterías*, *Carnes y Parrillas*, *Pescados y Mariscos*, *Cocina Fusión y Bowls*, *Cafeterías y Bares*) y zona de Arequipa, usando islas interactivas ligeras de React solo para filtros/búsqueda.
3. **Galería / Experiencias y Sabores:** Aprovechamiento optimizado de la fotografía curada de platos y coctelería local.
4. **Súmate a la Ruta / Para Restaurantes (B2B):** Presentación limpia de los beneficios de afiliación (producción foto/video, visibilidad, fidelización, promociones, asesoría de marketing digital con respaldo de Sinopsis Marketing).
5. **Nosotros / El Proyecto:** Historia, concepto del isotipo (la mesa que une a Arequipa) y enfoque cultural.
6. **Contacto y Registro:** Formulario conectado a un endpoint PHP ligero en SiteGround (`public/api/contacto.php` hacia `larutagastronomicaarequipa@gmail.com`) con preparación modular para activar botón de WhatsApp en cuanto se defina el número oficial, más ubicación `Arequipa, Perú` e Instagram `@rutagastronomicaarequipa`.

### 9.2 Decisiones Confirmadas por el Cliente (V1)

Todas las definiciones clave previas a la propuesta web quedaron confirmadas:

1. **Enfoque principal (V1) — Híbrido:** Experiencia principal orientada a comensales y turistas (**B2C**: guía y sabores de Arequipa) combinada con una sección/página destacada para captar locales (**B2B**: *"Súmate a la Ruta / Para Restaurantes"*).
2. **Contenido inicial de restaurantes:** Actualmente se están reuniendo los locales a afiliarse. Primero se desarrolla la **propuesta web** con vitrina editorial de categorías/platos y flujo de registro B2B, dejando la estructura de datos tipada en `src/data/` lista para cargar las fichas reales apenas estén confirmadas.
3. **Datos oficiales vigentes:**
   - **Teléfono / WhatsApp:** No incluir ningún número aún (pendiente de confirmación futura).
   - **Correo oficial:** `larutagastronomicaarequipa@gmail.com`.
   - **Ubicación:** Solo `Arequipa, Perú`.
   - **Redes sociales:** Por ahora solo Instagram (`@rutagastronomicaarequipa`); las demás redes se incorporarán cuando se creen.
4. **Tipografía de titulares:** **`Libre Baskerville`** (Google Fonts, serif editorial) confirmada en reemplazo web de `Vera Humana 95 Bold`, combinada con `Noto Sans`.
5. **Estrategia fotográfica:** Usar las fotos cuadradas reales de Drive en galerías/tarjetas (optimizadas vía Astro `<Image />`) y complementar Hero y banners anchos con fotografía editorial de apoyo sin marca de agua.
6. **Propuesta comercial B2B:** Mantener los servicios y beneficios del brochure (diagnóstico, foto profesional, video, promoción, engagement, fidelización digital, ofertas/cupones, conexión cercana y asesoría gratuita de marketing digital), **omitiendo la cifra "hasta 50%"**.
7. **Recepción de formularios:** Esquema **híbrido (PHP + WhatsApp)**: formulario web mediante script PHP en SiteGround (`public/api/contacto.php` dirigido a `larutagastronomicaarequipa@gmail.com`) y soporte listo para activar el enlace directo de WhatsApp en cuanto el cliente confirme el teléfono oficial.
8. **Repositorio GitHub:** Incluir el código fuente de Astro junto con las carpetas `.agents/` y `documentacion/` en `https://github.com/SebastianT28/rutagastronomica.git`.
