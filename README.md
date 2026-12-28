<p align="center"><img src="vicevibe.png" width="100" alt="ViceVibe"></p>

<h1 align="center">ViceVibe</h1>
<p align="center"><strong>Vídeos y LIVE en el teléfono de GTA VI</strong><br>VODKA · VISE · Windows x64 · Mando Xbox</p>

<p align="center"><a href="https://github.com/DonJatory/ViceVibe/releases/latest/download/ViceVibe-Setup.exe"><strong>Descargar el instalador para Windows</strong></a>　 · 　<a href="https://github.com/DonJatory/ViceVibe/releases">Versiones y descarga manual</a></p>

ViceVibe adapta la web de TikTok a la pantalla del teléfono del juego. Puedes explorar Para ti y Siguiendo, buscar perfiles, ver vídeos, leer comentarios y participar en un LIVE si tu cuenta y la sala lo permiten.

## Instala ViceVibe

1. Prepara VODKA para Windows x64 con VISE, el complemento Luau activo y WebView2. Cierra el juego.
2. Descarga **ViceVibe-Setup.exe** desde [Releases](https://github.com/DonJatory/ViceVibe/releases). El instalador es portátil y no tiene firma digital. Comprueba el origen y la huella publicada antes de ejecutarlo.
3. Abre el instalador. Si VODKA está en otra ubicación, elige la carpeta que contiene `vodka.exe`.
4. Revisa la versión y pulsa **Instalar** o **Actualizar**. Si ya tenías el mod, conserva la ruta del respaldo.
5. Abre el juego y toca el icono de ViceVibe en el teléfono. En **Más** puedes comprobar la versión instalada.

La configuración de referencia utiliza la compilación 1.0.2.1, VISE 0.9.10 con `xinput1_4.dll`, `vise_core.dll` y `plugins/vise-luau.asi`, Direct3D 12 y una pantalla de teléfono de 512 × 1024 en sRGB. El juego, VODKA, VISE y WebView2 se obtienen por separado.

## Actualiza cuando quieras

Guarda el instalador. La próxima vez que lo abras, comprobará la última versión estable de este repositorio. Con el juego cerrado, pulsa **Actualizar** y confirma. Si no hay conexión, solo podrás utilizar la versión incluida en el instalador. Se bloquean los retrocesos automáticos. El botón de recarga dentro de ViceVibe actualiza la página de TikTok.

## Mando Xbox

| Control | En el teléfono |
| --- | --- |
| Stick izquierdo y A | Mover el puntero y seleccionar |
| Stick derecho | Desplazar la vista |
| Cruceta ↑ / ↓ | Cambiar de vídeo o recorrer una lista |
| Y | Buscar |
| X | Abrir comentarios o escribir en LIVE. Sobre un aviso, descartarlo |
| LB / RB | Abrir LIVE o alternar el sonido |
| Menú | Abrir Más |
| B | Volver. Mantener pulsado para salir |

En el teclado virtual, usa la cruceta y A para escribir. X borra, Y añade un espacio y B cierra sin enviar. **Listo** o **Menú** puede publicar el comentario o enviar el mensaje inmediatamente. Ver un mensaje en tu propia pantalla no garantiza que otros lo hayan recibido.

## Instalación manual y reversión

Descarga el ZIP **ViceVibe-Xbox-…-x64.zip** adjunto a la versión. Las descargas automáticas *Source code* de GitHub contienen la documentación del repositorio. Para instalar el mod, utiliza el ZIP del mod o el instalador.

Con el juego cerrado, guarda una copia de los archivos existentes y copia estos tres desde el ZIP a la carpeta de VODKA, respetando las rutas.

```text
mods/vodka_tiktok.dll
scripts/tiktok.luau
scripts/tiktok/icon.png
```

Para volver atrás, cierra el juego y copia los archivos de tu carpeta `ViceVibe-Backup-…` a sus rutas originales. Si `Respaldo.txt` indica AUSENTE, retira únicamente ese archivo del mod. Para desinstalar una primera instalación, retira los tres archivos indicados. No mezcles versiones. El instalador no modifica el perfil de WebView2.

## Privacidad y ayuda

El instalador consulta GitHub para comprobar versiones y descargar el paquete elegido. No necesita contraseña de GitHub ni de TikTok. Inicia sesión únicamente en la interfaz oficial de TikTok dentro del teléfono. El perfil local puede conservar la sesión. Al compartir un equipo, ciérrala desde TikTok.

Si algo falla, abre un [issue](https://github.com/DonJatory/ViceVibe/issues/new) con las versiones de ViceVibe, VODKA y VISE, la pantalla y los pasos que lo provocaron. No adjuntes credenciales, códigos QR, datos de sesión ni capturas con mensajes privados.

## Créditos

ViceVibe es una adaptación independiente de **@DonJatory** basada en [gta6-tiktok-mod de dimovitus](https://github.com/dimovitus/gta6-tiktok-mod/tree/81de24846b9feb5e6bc358466a86fe1418df60c7). Consulta [atribuciones](ATRIBUCIONES.md) y [avisos de terceros](AVISOS.txt). Es un proyecto de la comunidad sin afiliación oficial con TikTok, Rockstar Games, VODKA ni Xbox. Este repositorio distribuye versiones compiladas y documentación.
