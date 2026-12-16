# danialvarezsoft.com

Landing personal de Daniel Álvarez Núñez. HTML estático, sin build.

- `index.html`: la página en español; `en/index.html`: versión en inglés (selector ES/EN en el menú).
- `styles.css`: estilos compartidos por las dos versiones (IBM Plex Sans/Mono desde Google Fonts).
- `foto.jpg`, `favicon.svg`: imágenes.
- `img/`: capturas de QuinIA y FamilyPoints (sacadas de sus páginas /conoce).
- `cv/CV_Daniel_Alvarez_Nunez.pdf`: CV público (sin teléfono).
- `vercel.json`: URLs limpias y redirección de www al dominio principal.
- Futuras landings: `/quinia/` y `/familypoints/` (los enlaces "Conocer…" están comentados en index.html hasta que existan).

## Despliegue
Vercel, proyecto importado desde GitHub, Framework Preset "Other", sin build command ni output directory. Dominio en Cloudflare con DNS only (nube gris).
