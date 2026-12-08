# Página web de Sondela (GitHub Pages)

Fuente de la página pública: política de privacidad (es/en), página del juego y, cuando exista la cuenta de AdMob, `app-ads.txt`. Se publica como **página de usuario** de GitHub, `https://ccorderodev.github.io`, porque AdMob busca `app-ads.txt` en la raíz del nombre de host y una página de proyecto (`ccorderodev.github.io/sondela`) no le sirve.

## URL que se usan en las tiendas

| Para                                             | URL                                                 |
| ------------------------------------------------ | --------------------------------------------------- |
| Sitio web del desarrollador (Play Console)       | `https://ccorderodev.github.io`                     |
| Política de privacidad (Play Console, App Store) | `https://ccorderodev.github.io/sondela/privacidad/` |
| Política en inglés (ficha en inglés)             | `https://ccorderodev.github.io/sondela/privacy/`    |
| `app-ads.txt`                                    | `https://ccorderodev.github.io/app-ads.txt`         |

## Publicarla (una sola vez)

1. En GitHub, con la cuenta `ccorderodev`: **New repository**, nombre exactamente `ccorderodev.github.io`, público, sin README.
2. Sube el contenido de esta carpeta `site/` (no la carpeta en sí) a la raíz de ese repositorio. Desde la web: **Add file → Upload files**, arrastra todo lo que hay dentro de `site/`, incluido el archivo oculto `.nojekyll`, y pulsa **Commit changes**.
3. **Settings → Pages**: en _Build and deployment_, origen **Deploy from a branch**, rama `main`, carpeta `/ (root)`.
4. Espera un par de minutos y abre `https://ccorderodev.github.io/sondela/privacidad/`.

Para actualizarla, sube de nuevo los archivos cambiados. La fuente de verdad es esta carpeta del repositorio de Sondela; no edites solo en el otro repositorio.

## `app-ads.txt` (cuando tengas la cuenta de AdMob)

AdMob muestra la línea exacta en **Apps → Ver todas las apps → app-ads.txt → Cómo configurar app-ads.txt**. Tiene esta forma, con tu ID de editor:

```
google.com, pub-XXXXXXXXXXXXXXXX, DIRECT, …
```

No se escribe a mano: pásamela y la añado como `site/app-ads.txt`. Requisitos (ayuda de AdMob): la app publicada en Google Play, la ficha con `https://ccorderodev.github.io` como sitio web, y hasta 24 horas para que AdMob la detecte.

## Qué no va aquí

Ningún dato que no esté ya en la política: ni teléfono ni dirección. El repositorio es público.
