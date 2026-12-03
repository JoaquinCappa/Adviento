# 🎁 Nuestro Adviento

Calendario de adviento del **1 de diciembre de 2026 al 1 de enero de 2027**: 32 puertitas, una por día.
Cada puerta se desbloquea en su fecha (según la hora del celular de ella), recuerda cuáles ya abrió y
guarda sus respuestas a las preguntas.

## Personalizar (todo está en `index.html`, al principio del `<script>`)

- `PARA` → cómo le decís (ej. `"Sofi"`, `"mi vida"`).
- `DE` → tu nombre o apodo, sale como firma.
- `DIAS` → el contenido de cada día. Campos opcionales:
  - `vale: { titulo, detalle }` → cupón canjeable.
  - `pregunta: "..."` → caja para que ella conteste.
  - `cancion: "https://open.spotify.com/track/..."` → botón para escuchar.
  - `foto: "fotos/dia-05.jpg"` → foto dentro de la carta (subí la imagen a la carpeta `fotos/`).

Ideas para hacerlo más tuyo: cambiá el 12 de diciembre por cómo se conocieron de verdad, poné el link
de “su” canción el día 5 y sumá fotos de ustedes.

## Probar antes de mandárselo

- `index.html?preview` → desbloquea todas las puertas.
- `index.html?hoy=2026-12-24` → simula que es esa fecha.
- Para “cerrar” de nuevo las puertas que abriste probando: en la consola del navegador,
  `localStorage.clear()`.

## Publicarlo

Es un solo archivo HTML, sin dependencias. Opciones:
- **GitHub Pages**: Settings → Pages → Deploy from branch → elegí la rama y `/ (root)`.
- **Vercel / Netlify**: importá el repo, sin build.
