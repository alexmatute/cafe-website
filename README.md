# Lucas Café — Menu

Sitio estático (HTML + imágenes). No necesita build.

## Publicar en Vercel
**Opción A — arrastrar y soltar:** entra a vercel.com/new, elige *Deploy* sin repositorio y arrastra esta carpeta.

**Opción B — CLI:**
```
npm i -g vercel
cd lucas-cafe-menu
vercel --prod
```
Framework preset: **Other**. Build command: *ninguno*. Output directory: `.` (raíz).

**Opción C — GitHub:** sube esta carpeta a un repo e impórtalo en Vercel con los mismos ajustes.

## Editar el menú
Los platos, precios y alérgenos están en `index.html`, en la constante `MENU`.
Las fotos están en `/images` (el nombre del archivo coincide con el campo `img` de cada plato).
