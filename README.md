# JAULA

Vuelo vectorial de dron en 3D con estética de los años 80. Cruza las puertas por la cara verde, esquiva las paredes y los bloques que deforman la jaula, y compite hasta con 3 amigos por enlace.

## Jugar

- **Web:** `https://TU-USUARIO.github.io/jaula/`
- **PC:** teclado (W/S throttle · A/D yaw · flechas pitch/roll) o mando / emisora RC (configurable en ⚙ CONTROLES).
- **Móvil:** en horizontal, dos pulgares. Desde Chrome se puede instalar con *Añadir a pantalla de inicio*.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | El juego completo, con la música incluida |
| `manifest.webmanifest`, `icon-192.png`, `icon-512.png` | Icono y nombre al instalarlo en el móvil |
| `.nojekyll` | Hace que GitHub Pages sirva los archivos tal cual |
| `package.json`, `capacitor.config.json` | Configuración para empaquetar el APK |
| `.github/workflows/apk.yml` | Compila el APK de Android en GitHub |

## Publicar en GitHub Pages

*Settings → Pages → Branch: `main` / `(root)` → Save.*

## Compilar el APK

Pestaña **Actions → Compilar APK → Run workflow**. Al terminar, el APK está en la propia ejecución, en *Artifacts → JAULA-apk*.
También se compila solo cada vez que cambia `index.html`.

## Multijugador desde el APK

Los enlaces de invitación tienen que apuntar a la web pública. En `index.html`, busca `const PUBLIC_URL='';` y pon tu dirección:

```js
const PUBLIC_URL='https://TU-USUARIO.github.io/jaula/';
```
