# Feliz Día del Padre 2026 🟡

Una página web interactiva de una sola columna, hecha como regalo para el Día del Padre.
Es un archivo **`index.html` autocontenido** (HTML + CSS + JS inline, sin frameworks),
con una *timeline* (línea de tiempo) de fotos que se animan al hacer scroll.

## Características

- **Hero** a pantalla completa con eyebrow, nombre, subtítulo y flecha de scroll.
- **Timeline** vertical con 37 fotos en formato polaroid, alternadas izquierda/derecha,
  con animaciones de aparición (`IntersectionObserver`) y una línea que se dibuja con el scroll.
- **Tema** azul marino / negro con acentos amarillos.
- Iconos decorativos temáticos en SVG: mando de PlayStation, cámara, bicicleta,
  código `</>`, claqueta y carrete de cine.
- **Reproductor de música** flotante (play/pausa) con disco giratorio.
- **Responsive**: en móvil (≤ 680px) la timeline se alinea a la izquierda.

## Estructura

```
index.html          ← la página (raíz del repo)
images/             ← 1.jpeg … 37.jpeg
audio/              ← canción de fondo
.nojekyll           ← evita el procesado Jekyll en GitHub Pages
```

## Personalización

Busca los comentarios `EDIT:` dentro de `index.html`:

- **Textos**: eyebrow, nombre (`PAPÁ`), subtítulo, título de sección,
  mensaje de cierre y firma.
- **Momentos** (`moments` en el `<script>`): el campo `year` ya viene relleno
  con el año real de cada foto (EXIF). Solo tienes que rellenar
  `title`, `description` y `caption`.
- **Música**: cambia el `<source>` del `<audio>` por tu canción.

## Ver en local

Abre `index.html` en el navegador, o sirve la carpeta:

```bash
python3 -m http.server 8000
# luego abre http://localhost:8000
```

## Publicar en GitHub Pages

1. Sube el repo a GitHub.
2. En **Settings → Pages**, selecciona la rama `main` y la carpeta `/ (root)`.
3. La página quedará disponible en `https://<usuario>.github.io/<repo>/`.
