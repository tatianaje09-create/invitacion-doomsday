# Invitación Doomsday para Delan Rivera

Página web animada (HTML, CSS y JavaScript, sin dependencias). Se ve bien en celular y computador.

## Subir a GitHub
1. Crea un repositorio nuevo en github.com.
2. Sube los archivos de esta carpeta (`index.html`, `render.yaml`, `README.md`) con "Add file > Upload files".

## Publicar en Render
1. En render.com: New + > Static Site, y conecta el repositorio.
2. Build Command: déjalo vacío. Publish Directory: `.`
3. Create Static Site. Render te da el enlace para compartir.

## Cambiar datos
La fecha de la cuenta regresiva está en `index.html`, en la línea `const goal=new Date(2026,11,19,0,0,0);` (el mes empieza en 0, así que 11 es diciembre).
