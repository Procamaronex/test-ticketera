# test-ticketera

Página corta para el formulario público de soporte de **GDS - Tickets**.

- Dirección: https://procamaronex.github.io/test-ticketera/
- Muestra a pantalla completa el formulario de Apps Script (`?p=solicitud`), así la gente no ve el link largo de `script.google.com`.
- En el celular se puede **Agregar a pantalla de inicio** y queda con ícono y nombre "Soporte TI".

## Si cambia el link del formulario

Solo hay que editar `FORM_URL` en `index.html`. Publicar una nueva versión en Apps Script (Gestionar implementaciones → Versión nueva) **no** cambia el link.

## Requisitos

- GitHub Pages activado en *Settings → Pages* (rama `master`, carpeta `/ (root)`).
- En Apps Script, el formulario permite mostrarse dentro de otra página (`setXFrameOptionsMode(ALLOWALL)` solo para `?p=solicitud`).
