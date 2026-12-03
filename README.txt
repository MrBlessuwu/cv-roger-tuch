# Portafolio personal de Roger Tuch

## Archivos
- `index.html`: página principal responsive.
- `assets/`: coloca aquí tu fotografía y tus obras.
- `cv-roger.pdf`: coloca aquí tu CV en PDF (en la raíz, junto a index.html).

## Cómo añadir tu fotografía
En `index.html`, busca el comentario `Para añadir tu foto`.
Reemplaza el bloque `<div class="portrait-placeholder">...</div>` por:
```html
<img class="portrait-img" src="assets/roger.jpg" alt="Retrato de Roger Tuch">
```
Y añade esta regla CSS dentro del `<style>`:
```css
.portrait-img {
  display: block;
  width: 100%;
  min-height: 340px;
  height: 100%;
  object-fit: cover;
  border-radius: 42% 42% 17px 17px;
}
```
Guarda tu foto en `assets/roger.jpg`.

## Cómo añadir tus obras
En cada tarjeta de la sección `#arte`, reemplaza el `<div class="art-placeholder">...</div>` por una imagen:
```html
<img class="art-image" src="assets/obra-01.jpg" alt="Descripción de la obra">
```
Añade esta regla CSS:
```css
.art-image {
  display: block;
  width: 100%;
  aspect-ratio: 4 / 5;
  object-fit: cover;
}
```
Sube tus imágenes a `assets/` y cambia el nombre del archivo y el texto alternativo. Puedes cambiar los títulos y descripciones de cada tarjeta.

## Cómo publicar gratis con GitHub Pages
1. Crea un repositorio público en GitHub, por ejemplo `roger-portafolio`.
2. Sube `index.html`, la carpeta `assets/` y `cv-roger.pdf`.
3. Abre **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/ (root)`, y guarda.
6. GitHub te mostrará la dirección pública de tu página cuando termine la publicación.

## Antes de publicarlo
- Verifica que el teléfono y correo sean los que quieres hacer públicos.
- Sube una versión actualizada de tu CV y nómbrala `cv-roger.pdf`.
- Añade tus obras y una fotografía si deseas.
- Revisa que los certificados mencionados en tu CV sean correctos y estén disponibles.
