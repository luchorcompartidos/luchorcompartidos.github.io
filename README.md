# luchorcompartidos.github.io

Repo especial de GitHub Pages: es la **raíz** del sitio `https://luchorcompartidos.github.io/`.
Las apps (notas, home, …) siguen publicándose desde sus propios repos en `https://luchorcompartidos.github.io/<repo>/`.

**No crear acá carpetas con el nombre de otro repo** (por ejemplo `notas/`): taparían la app publicada.

## Contenido
| Archivo | Para qué |
|---|---|
| `.well-known/assetlinks.json` | **App Links de ANote** (repo notas): autoriza al APK `io.github.luchorcompartidos.notas` (SHA-256 de su firma) a abrir los links `https://luchorcompartidos.github.io/notas/…`. Si cambia la firma del APK, cambiar la huella acá. Para otra app con App Links, agregar otro bloque `target` al mismo archivo. |
| `.nojekyll` | Para que GitHub Pages publique las carpetas que empiezan con punto (`.well-known`). |
