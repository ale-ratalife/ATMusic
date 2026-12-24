# AT Music

*Hecho por Ale Téllez.*

**Un reproductor de música para Android, Android TV y Wear OS, basado en extensiones.** El sonido viene de tus propios archivos, de Live Radio o de las extensiones que instales; las canciones, álbumes y artistas se describen con catálogos públicos (Deezer, iTunes, MusicBrainz).

> [!NOTE]
> AT Music no aloja contenido y no trae ninguna fuente de audio ni de descargas. Las extensiones las hacen y publican terceros, e instalarlas es tu decisión: tú eres responsable de las fuentes que uses y de tener derecho a usarlas. AT Music no apoya la piratería y no está afiliado a ningún servicio de streaming ni proveedor de contenido.

<p align="center">
  <img src="docs/screenshots/banner.jpg" alt="AT Music en sus dos estilos: Inicio y reproductor Immersive, reproductor Classic y una página de artista" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ale-ratalife/ATMusic/releases/tag/v1.0.0"><b>⬇ Descargar AT Music 1.0.0</b></a>
</p>

[![AT Music: 1.0.0](https://img.shields.io/badge/AT%20Music-1.0.0-blue)](https://github.com/ale-ratalife/ATMusic/releases/tag/v1.0.0)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-blue)](LICENSE)

<p align="center">
  <a href="https://www.paypal.com/ncp/payment/JUTWA7QUUUTFS"><img src="https://www.paypalobjects.com/paypal-ui/logos/svg/paypal-color.svg" alt="Donar con PayPal" height="40"></a>
</p>

## Por qué AT Music

### Hecho con extensiones
AT Music es primero un reproductor. Las letras, el sonido y las descargas pueden venir de extensiones: pequeños scripts, escritos por otras personas, que corren en una caja de seguridad y solo hacen lo que pediste al instalarlos. Tú los eliges, los ordenas y los apagas. AT Music no tiene fuente propia; los archivos de una extensión vienen de donde su autor dice, y AT Music los guarda cifrados en tu teléfono.

### 🎧 Tu música, a tu manera
Búsqueda, álbumes y artistas de catálogos públicos, tus archivos, Live Radio y Android Auto, en los estilos Classic e Immersive de AT Music, más **letras palabra por palabra**, **significado de las canciones de Genius** y AutoMix.

## Qué es

AT Music es un reproductor de música para Android que instalas tú. No necesita cuenta: reproduce los archivos de tu teléfono, Live Radio y lo que traigan las extensiones que instales. Las canciones de una búsqueda se describen con catálogos públicos (Deezer, iTunes, MusicBrainz) y suenan desde tus extensiones de audio; una canción que ninguna fuente tiene no se reproduce.

## Cómo empezar

1. Descarga el APK y ábrelo (Android 7.0 o superior). Android pide una vez permiso para instalar desde tu navegador o gestor de archivos.
2. Toca **Comenzar** y elige una cuenta de música o ninguna.
3. Elige la calidad de sonido, permite lo que quieras (notificaciones, Bluetooth, archivos locales…) y ya estás dentro.

AT Music trae dos extensiones de Melzo ya instaladas: **Melzo Extension** y **Melzo JioSaavn**. Se instalan solas unos segundos después de la primera apertura.

Las versiones nuevas se ofrecen dentro de la app: con un toque se descargan y se instalan.

Cada versión trae cuatro APK:
- `ATMusic-<versión>-ARMv8.apk`: casi cualquier teléfono de los últimos diez años (64 bits). Si dudas, usa este.
- `ATMusic-<versión>-ARMv7.apk`: teléfonos viejos o de gama baja de 32 bits (una app como CPU-Z o Device Info te dice cuál tienes; si el ARMv8 no se instala, usa este).
- `ATMusic-<versión>-universal.apk`: los dos en uno, más pesado.
- `ATMusic-<versión>-TV.apk`: Android TV y Google TV (la misma app; en un televisor abre sus pantallas de TV).

Las betas son `ATMusic-Beta-<versión>-...`. La actualización dentro de la app elige la correcta sola.

## Qué tienes

**Escuchar**
- Búsqueda, páginas de artista y de álbum desde catálogos públicos (Deezer, iTunes, MusicBrainz, en el orden que elijas en Ajustes).
- Elige cualquier canción: aleatorio (el propio de AT Music reproduce cada canción una vez antes de repetir), la cola (arrastra para reordenar), repetir (todo, la canción siempre, la canción una vez), fundido entre canciones, AutoMix, temporizador.
- Un **ecualizador** de 10 bandas con presets, velocidad de reproducción y saltar silencio; **Stats for nerds** muestra el códec, la frecuencia, la profundidad de bits, el bitrate y la salida de lo que suena.
- Bluetooth con el nombre de tus audífonos, pantalla de bloqueo, notificación, widget y Android Auto.

**Letras**
- Letras sincronizadas, palabra por palabra cuando una fuente tiene los tiempos (o línea por línea, tú eliges en Ajustes), con traducción.
- **Significado de las canciones de Genius**: un foco para la historia de la canción y un toque largo en una línea subrayada para su explicación, traducida a tu idioma.

**Sin conexión**
- Con una extensión de descargas que hayas instalado: guarda canciones, álbumes y listas en el teléfono, en los formatos que ofrezca la extensión (o recodificados a AAC pequeño en el teléfono).
- Las descargas van cifradas y se quedan en AT Music. Una lista descargada sigue los cambios de la lista.
- Tus archivos de audio locales también.

**Extensiones**
- Scripts escritos por otras personas, en una caja de seguridad: letras de otras fuentes, de dónde viene el audio o las descargas de una canción, secciones de Inicio, entradas de menú.
- Al instalar se muestra qué hará una extensión (cada acción con la razón de su autor, las críticas marcadas) y pide una marca: la instalas bajo tu responsabilidad. Una extensión recibe todas las acciones que lista, o no se instala; una actualización que pide más espera tu OK y muestra solo lo que cambia.
- Una extensión de audio reproduce canciones de un servicio o servidor al que tengas acceso; una canción que ninguna tiene no se reproduce. Usa solo fuentes que tengas derecho a usar.
- Una extensión puede traer sus propios ajustes a Ajustes, Reproducción o Descargas (su calidad, por red si quiere): la primera fuente del orden muestra los suyos.
- ¿Nuevo en extensiones? [La guía de usuario](docs/extensions/GUIDE.md): los tipos, instalar una, el orden de las fuentes y qué hacer cuando una no funciona (Android Auto y Android TV también).
- Para autores: [la API de extensiones](docs/extensions/API.md) y un ejecutor de escritorio para probar sin teléfono.

**Y además**
- Tu resumen: tus canciones, artistas y álbumes más escuchados, guardados en tu teléfono.
- **Live Radio**, apagado hasta que lo enciendas (Ajustes, Reproducción): radio por internet del directorio gratuito [Radio Browser](https://www.radio-browser.info), solo streams https, favoritos guardados en tu teléfono. Las búsquedas van a Radio Browser, y el logo y el stream de cada estación vienen del servidor de esa estación.
- 69 idiomas y variantes regionales, siguiendo el teléfono o elegidos a mano.
- Ahorro de datos, ahorro de batería, negro AMOLED, color de acento.

## Capturas

Dos estilos, se cambian en Ajustes, Pantalla.

**Immersive**

| Inicio | Reproductor |
|:---:|:---:|
| <img src="docs/screenshots/immersive-home.jpg" width="200" alt="Inicio Immersive"> | <img src="docs/screenshots/immersive-player.jpg" width="200" alt="Reproductor Immersive"> |

**Classic**

| Inicio | Reproductor | Artista | Álbum |
|:---:|:---:|:---:|:---:|
| <img src="docs/screenshots/home.jpg" width="200" alt="Inicio Classic"> | <img src="docs/screenshots/player.jpg" width="200" alt="Reproductor Classic"> | <img src="docs/screenshots/artist.jpg" width="200" alt="Artista"> | <img src="docs/screenshots/album.jpg" width="200" alt="Álbum"> |

## Preguntas

**¿De dónde viene la música?** De tus propios archivos, de Live Radio o de una extensión que instalaste. AT Music no trae ninguna fuente: el sonido o los archivos de una extensión vienen de donde dice su autor, bajo su responsabilidad y la tuya.

**¿Qué sale de mi teléfono?** Las búsquedas y las páginas a las que llevan se leen de catálogos públicos (Deezer, iTunes, MusicBrainz). Las letras se buscan en sitios de letras, los significados en Genius, las traducciones en Google Translate y las descargas en los hosts que nombre tu extensión de descargas (se muestra antes de instalarla). Live Radio, ya encendido, busca en [Radio Browser](https://www.radio-browser.info) y carga el logo y el stream de cada estación desde su propio servidor. No se envía nada al desarrollador.

## No incluye

- No evade DRM: AT Music no descifra nada para una extensión.
- No trae fuente de audio ni de descargas propia, y no aloja contenido.
- No bloquea anuncios, ni silencia, ni salta.

## Aviso

El desarrollador no se hace responsable del mal uso de AT Music ni de las extensiones que la gente instale en ella, y no está afiliado a ningún servicio de streaming ni proveedor de contenido. Usa solo fuentes que tengas derecho a usar. Si puedes, apoya a los artistas suscribiéndote a los servicios donde escuchas, o comprando su música.

## Apoyo

AT Music es gratis y se hace en el tiempo libre. Si te gusta, puedes apoyarlo por [PayPal](https://www.paypal.com/ncp/payment/JUTWA7QUUUTFS), también desde **Acerca de** en la app. Nada está bloqueado por una donación.

Ayuda, noticias e ideas: [GitHub issues](https://github.com/ale-ratalife/ATMusic/issues).

## Para desarrolladores

El proyecto de Android está en `base/`, en estos módulos de Gradle:

- **`:api`** es el contrato con el que habla la interfaz: modelos e interfaces Kotlin (reproductor, búsqueda, catálogo, biblioteca, listas, inicio, letras). Su base, `NeutralApi`, no habla con ningún servicio.
- **`:catalog`** responde búsquedas y páginas de elementos desde proveedores públicos de metadatos (Deezer, iTunes, MusicBrainz y scripts de proveedor descargables).
- **`:api-ytmusic`** y **`:api-web`**: la cuenta opcional de YouTube Music.
- **`:host-android`** es el servicio de reproducción (sesión multimedia, notificación, navegación de Android Auto) y las partes solo de Android de la app.
- **`:extensions`** es la caja de seguridad donde corren los scripts de terceros (manifiesto, permisos, catálogo), JVM puro: una extensión corre igual en un escritorio. **`:extensions-cli`** es ese ejecutor de escritorio.
- **`:automix`**, **`:pass`** (mover ajustes a otro dispositivo) y **`:wear`** (Wear OS).
- **`:app`** es la interfaz en Compose, en sus estilos Classic e Immersive.

Requisitos: JDK 17+ y el SDK de Android (compileSdk 37).

```bash
cd base
./gradlew assembleDebug
./gradlew testDebugUnitTest
```

Cada push compila y prueba en GitHub Actions. Una etiqueta `vX.Y.Z` publica un APK estable en Releases y una `vX.Y.Z-beta.N` uno beta (prerelease, `tools/check_tag.py` revisa el número).

## Créditos

### BitChord

AT Music debe mucho a [BitChord](https://github.com/kushagrasinghx/BitChord) de kushagrasinghx y sus colaboradores (GPL-3.0-or-later), en el código:
- **El estilo Immersive** está portado de ahí: el reproductor y su fondo de malla, las letras palabra por palabra, el panel de la cola, la barra de pestañas de vidrio, las barras superiores, las hojas, el movimiento y las páginas de Inicio, Búsqueda, Biblioteca, artista, álbum, lista, perfil y podcast.
- **El ecualizador** de las canciones que la app reproduce sola: sus filtros y la forma en que un cambio se desliza.

Cada archivo tomado de BitChord conserva su cabecera GPL-3.0-or-later y nombra el archivo de BitChord del que viene; la lista completa está en [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md#bitchord--gpl-30-or-later). Gracias, BitChord.

### Otros

- Interfaz derivada de [Spotui](https://github.com/Spotui/Spotui) / [Metrolist](https://github.com/MetrolistGroup/Metrolist) (GPL-3.0); Spotui también dio el remux DASH a FLAC.
- [NewPipeExtractor](https://github.com/TeamNewPipe/NewPipeExtractor) (GPL-3.0): videos musicales.
- [Reorderable](https://github.com/Calvin-LL/Reorderable) (Apache-2.0): arrastrar las filas de la cola.
- Letras: [LRCLIB](https://lrclib.net), LyricsPlus, lrc.red, Kugou y NetEase; significados: [Genius](https://genius.com).
- Extensiones de Melzo por [prakha194](https://github.com/prakha194).
- [Material Icons](https://github.com/google/material-design-icons) (Apache 2.0) y la fuente [Manrope](https://github.com/googlefonts/manrope) (SIL OFL 1.1, ver `base/licenses/`).

Avisos completos: [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

## Licencia

GPL-3.0. El código base viene de proyectos GPL-3.0 anteriores, así que sus autores conservan su copyright. Si reutilizas este código, mantén los avisos de licencia y publica tu código completo bajo GPL-3.0.
