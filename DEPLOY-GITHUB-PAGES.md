# Publicar "Regalos de Navidad" en GitHub Pages

Instrucciones para un agente (por ejemplo, OpenCode) con acceso a la terminal y a la cuenta de GitHub de **Johniel-droid**.

## Qué es esto
Un sitio estático: `index.html` + carpeta `audio/` (MP3). No hay que compilar nada. Se publica tal cual en la raíz del repositorio.

## Datos
- Usuario de GitHub: `Johniel-droid`
- Nombre del repositorio (cámbialo si el usuario pide otro): `villa-cuero`
- URL final esperada: `https://johniel-droid.github.io/villa-cuero/`

## Pasos

1. **Comprobar GitHub CLI y sesión**
   ```bash
   gh --version
   gh auth status
   ```
   Si no hay sesión: `gh auth login` (lo hace el usuario).

2. **Entrar a esta carpeta** (la que contiene `index.html`, `audio/`, `.nojekyll` y este archivo).

3. **Crear el repo y subir todo**
   ```bash
   REPO=villa-cuero
   git init
   git add -A
   git commit -m "Regalos de Navidad - Villa Cuero"
   git branch -M main
   gh repo create "$REPO" --public --source=. --remote=origin --push
   ```
   `index.html` tiene que quedar en la **raíz** del repo, no dentro de una subcarpeta.

4. **Activar GitHub Pages** (rama `main`, carpeta raíz)
   ```bash
   gh api -X POST "repos/Johniel-droid/$REPO/pages" \
     -f "source[branch]=main" -f "source[path]=/"
   ```
   Si responde que Pages ya existe, actualízalo:
   ```bash
   gh api -X PUT "repos/Johniel-droid/$REPO/pages" \
     -f "source[branch]=main" -f "source[path]=/"
   ```

5. **Esperar la publicación** (1–3 minutos) y comprobar
   ```bash
   gh api "repos/Johniel-droid/$REPO/pages" --jq '.status, .html_url'
   curl -sI "https://johniel-droid.github.io/$REPO/" | head -1
   curl -sI "https://johniel-droid.github.io/$REPO/audio/musica.mp3" | head -1
   ```
   Las dos deben responder `HTTP/2 200`.

6. **Entregar al usuario** el link: `https://johniel-droid.github.io/villa-cuero/`

## Notas
- `.nojekyll` evita que GitHub procese el sitio con Jekyll; déjalo.
- Los MP3 pesan unos 6 MB en total; están por debajo de los límites de GitHub, no hace falta Git LFS.
- Para actualizar el sitio después: reemplazar `index.html` (y/o archivos de `audio/`), luego `git add -A && git commit -m "Actualización" && git push`.
- No cambiar nombres de archivos de `audio/`: el código los busca por nombre (`musica.mp3`, `musica2.mp3`, `musica3.mp3`, `musica4.mp3`, `dembow.mp3`, `santa1.mp3`, `santa3.mp3`).
