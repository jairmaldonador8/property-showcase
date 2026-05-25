# Quinta Los Nogales · Antes y Después

Landing page editorial premium para mostrar la transformación de Quinta Los Nogales — un proyecto de restauración integral por VITA Studio.

## Stack

Sin build, sin dependencias, sin framework. Todo en un solo archivo HTML con CSS y JS inline. Las imágenes están servidas localmente desde `/assets`.

- **HTML + CSS + JS vanilla** (un solo `index.html`)
- **Imágenes:** locales en `/assets` (formato `01-before-...` / `01-after-...`)
- **Tipografías:** Playfair Display (display/serif) + Outfit (sans), vía Google Fonts
- **Deploy:** Vercel, GitHub Pages, Netlify, o cualquier servidor estático

---

## Sistema de diseño

Construido sobre el mismo lenguaje editorial premium que **Casa Alfonso Reyes**, con su propia identidad cromática:

- **Fondo:** `#F5F4F0` (crema editorial)
- **Tinta:** `#3A3E45` (grafito) · `#5A606A` (secundario) · `#8A909A` (terciario)
- **Acento:** `#C9A96E` (dorado clásico)
- **Hero / CTA:** `#1a1c20` (negro suave)
- **Display font:** Playfair Display
- **Sans font:** Outfit
- **Detalles:** noise grain overlay, drop caps editoriales, eyebrows con guión

---

## Secciones

1. **Nav** — sticky con scroll-blur
2. **Hero** — render nocturno fullscreen + animaciones de entrada escalonadas
3. **Ribbon** — 5 stats (espacios, casas, palapa, cancha, nogales)
4. **Manifiesto** — marca "N" gigante de fondo + frase editorial
5. **Antes & Después** — 8 capítulos numerados con slider drag interactivo
6. **Proceso** — grid de 4 fases
7. **Ficha técnica** — 2 columnas (Construcción / Amenidades)
8. **CTA** — fondo oscuro + WhatsApp
9. **Footer** + FAB sticky de WhatsApp

---

## El slider Before/After

Cada capítulo del compare incluye un slider con:

- **Drag** mouse y touch (funciona en desktop y mobile)
- **Click anywhere to jump** — el handle salta a donde se hace click
- **Auto-demo animation** la primera vez que entra en viewport (para que el usuario entienda que se puede arrastrar)
- **Se detiene apenas el usuario interactúa**
- **Labels** "ANTES" (negro) y "DESPUÉS" (dorado) en las esquinas
- **Hint flotante** "Desliza para comparar" que se oculta al primer toque
- **Knob central** con flechas y elevación visual

---

## Cómo intercambiar fotos

Las imágenes están organizadas como `assets/NN-before-nombre.jpg` y `assets/NN-after-nombre.jpg`. Para reemplazar una imagen, sustituir el archivo manteniendo el mismo nombre.

Mapeo actual:

| # | Espacio | Before | After |
|---|---------|--------|-------|
| 01 | Casa principal · fachada | 01-before-casa-frente.jpg | 01-after-casa-frente.jpg |
| 02 | Casa principal · perspectiva | 02-before-casa-perspectiva.jpg | 02-after-casa-perspectiva.jpg |
| 03 | Palapa · pabellón cristal | 04-before-palapa.jpg | 04-after-palapa-exterior.jpg |
| 04 | Piscina · vista frontal | 05-before-pool-frente.jpg | 05-after-pool-frente.jpg |
| 05 | Piscina · vista lateral | 06-before-pool-lateral.jpg | 06-after-pool-lateral.jpg |
| 06 | Baños exteriores | 07-before-banos.jpg | 07-after-banos.jpg |
| 07 | Cancha de fútbol | 08-before-cancha.jpg | 08-after-cancha-vista.jpg |
| 08 | Casa secundaria | 09-before-casa-secundaria.jpg | 09-after-casa-secundaria.jpg |

---

## Cómo modificar el WhatsApp

Buscar y reemplazar `528123532365` en el archivo. Aparece en:

- Botón "Agendar visita" del CTA
- Footer
- FAB sticky inferior derecho

---

## Deploy

### Vercel (recomendado)

```
npx vercel --prod
```

### GitHub Pages

1. Push a GitHub
2. Settings → Pages → Branch: `main`, folder: `/`

### Netlify

Drag & drop en https://app.netlify.com/drop

---

## Créditos

- **Diseño & desarrollo:** VITA Studio
- **Proyecto:** Quinta Los Nogales · 2026
- **Año:** 2026
