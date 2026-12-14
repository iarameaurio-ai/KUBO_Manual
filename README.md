# Kubo · Sistema de diseño

Manual de marca del ecosistema Kubo (CraftGrove, Grove to Life y Grove Experience), recorrido como un bosque en 3D.

## Qué hay en esta carpeta

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La página |
| `stand.js`, `cg_stand.js`, `gl_stand.js`, `ge_stand.js` | El contenido de cada stand |
| `img/` | Todas las imágenes, Brote y el favicon |
| `.nojekyll` | Le indica a GitHub Pages que sirva los archivos tal cual |

No hace falta instalar ni compilar nada. La página usa three.js, JSZip y Google Fonts desde internet.

## Cómo publicarla en GitHub Pages

1. Entrá a github.com y creá un repositorio nuevo (por ejemplo `kubo`), **público**.
2. Subí los archivos en dos tandas (la web de GitHub acepta hasta 100 archivos por vez). En la carpeta `subir-a-github` hay dos carpetas listas:
   - **Tanda 1:** abrí `tanda-1`, seleccioná todo lo que hay adentro (los archivos y la carpeta `img`) y arrastralo a **Add file → Upload files**. Hacé *Commit changes*.
   - **Tanda 2:** abrí `tanda-2`, arrastrá la carpeta `img` de la misma forma y hacé *Commit changes*. Las imágenes se suman a la misma carpeta `img` del repositorio.
   - `index.html` tiene que quedar en la raíz del repositorio, no dentro de otra carpeta.
3. En el repositorio: **Settings → Pages → Build and deployment**, elegí *Deploy from a branch*, rama `main`, carpeta `/ (root)` y **Save**.
4. En uno o dos minutos la página queda en `https://TU-USUARIO.github.io/kubo/`.

## Para actualizarla

Reemplazá los archivos que cambiaron (normalmente `index.html`) y hacé commit. GitHub Pages se actualiza solo.
