# Verdad o Reto: web

Web de la app **Verdad o Reto 🔥**: https://verdad-o-reto.zuve.digital/

- `site/index.html`: página de descarga. En el teléfono redirige a su tienda; en PC muestra la info y el QR.
- `site/s/index.html`: abre los enlaces del Santa secreto (`/s/#<id>`). Lee el sorteo de Firestore; las reglas de seguridad están en el repo de la app.
- `site/app-ads.txt`: verificación de AdMob. No borrar.

Cada push a `main` que cambie `site/` se publica solo con GitHub Pages.

**Este repo tiene que seguir siendo público**: en el plan gratis de GitHub, al volverlo privado la web se cae.
La app usa este dominio en los enlaces que comparte, así que no cambies las rutas `/` ni `/s/`.
