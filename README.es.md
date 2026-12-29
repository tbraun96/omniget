<h1 align="center">OmniGet</h1>

<h3 align="center">Un servidor MCP local para tu agente de código. Un descargador para cualquier enlace. Una sola app gratuita.</h3>

<p align="center">
  Conecta Claude Code, Codex, Cursor, VS Code o Gemini CLI y tu agente trabajará en tu propia computadora, usando tus cuentas ya iniciadas: X, Instagram, TikTok, Reddit, WhatsApp y Telegram.<br/>
  O simplemente pega un enlace y guarda el video, la música, el torrent o el curso que compraste. Puedes instalar yt-dlp y FFmpeg directamente desde OmniGet.
</p>

<p align="center">
  <a href="https://getomniget.com/download"><img src="https://img.shields.io/badge/Download_for_Windows,_macOS_or_Linux-→-F28500?style=for-the-badge" alt="Descargar OmniGet para Windows, macOS o Linux" height="40" /></a>
</p>

<p align="center">
  <sub>Gratuito y de código abierto · Sin cuenta · Se ejecuta en tu equipo · Compilación de macOS notarizada por Apple · SHA-256 para cada archivo</sub>
</p>

<p align="center">
  <a href="README.md">English</a>
  · <a href="README.zh-CN.md">简体中文</a>
  · <a href="README.ja.md">日本語</a>
  · <b>Español</b>
  · <a href="README.pt-BR.md">Português (Brasil)</a>
  · <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <a href="#instalar">Instalar</a> · <a href="SUPPORT.md">Obtener ayuda</a> · <a href="SECURITY.md">Seguridad</a> · <a href="#compilar-desde-el-código-fuente">Compilar desde el código fuente</a> · <a href="CONTRIBUTING.md">Contribuir</a>
</p>

<table>
  <tr>
    <th width="50%">Conecta tu agente</th>
    <th width="50%">Solo descargar</th>
  </tr>
  <tr>
    <td><img src="assets/readme/agent-connect.gif" alt="OmniGet pregunta si Claude Code puede conectarse y se hace clic en Permitir; después se le piden tres notas a Claude Code y aparecen en el lienzo de OmniGet" /></td>
    <td><img src="assets/readme/paste-link.gif" alt="Se pega un enlace en la pantalla de inicio, debajo de Loop la mascota; aparece la tarjeta del video, se hace clic en Descargar y la página Descargas muestra que terminó" /></td>
  </tr>
  <tr>
    <td valign="top">Pega una línea, haz clic en <b>Permitir</b> y pide lo que necesites. El agente lee páginas con tu sesión y tus chats, empaqueta una carpeta en un solo prompt y pone descargas en cola (por ahora en macOS).<br/><br/><a href="#conéctalo-en-un-minuto"><b>Conéctalo en un minuto →</b></a></td>
    <td valign="top">Pega un enlace, elige la calidad y pulsa Enter. Sin abrir la terminal ni configurar Python. Los cursos de Hotmart, Udemy o Kiwify se descargan en orden, con tu propio inicio de sesión.<br/><br/><a href="#el-descargador"><b>El descargador →</b></a></td>
  </tr>
</table>

<h2 align="center"><sub>Novedades en 1.0.5</sub><br/>Tu otro PC, a un clic</h2>

<p align="center">Ve y usa cualquier computadora de tu red, con su sonido, sus archivos y todos sus monitores. Mantén el mismo proyecto en ambas. Tu IA también puede trabajar allí. Sin cuenta, sin servidor intermedio y sin límite de tiempo.</p>

<table>
  <tr>
    <td width="50%"><img src="assets/readme/control-another-pc.webp" alt="La pantalla Controlar otro PC en OmniGet, con tres equipos de la red y un botón Controlar en cada uno" /></td>
    <td width="50%"><img src="assets/readme/projects-in-sync.webp" alt="La pestaña Proyectos en OmniGet, con cuatro carpetas sincronizadas en dos equipos" /></td>
  </tr>
  <tr>
    <td align="center"><b>Controlar otro PC</b></td>
    <td align="center"><b>El mismo proyecto en ambos</b></td>
  </tr>
</table>

<p align="center"><a href="#controlar-otro-pc"><b>Ver cómo funciona →</b></a></p>

<p align="center">
  Este es el OmniGet original. Las compilaciones oficiales salen únicamente de este repositorio y de <a href="https://getomniget.com">getomniget.com</a>. Consulta la <a href="https://getomniget.com/security">verificación de seguridad</a> y los <a href="#canales-oficiales">canales oficiales</a>.
</p>

<p align="center">
  <a href="https://github.com/tonhowtf/omniget/releases/latest"><img src="https://img.shields.io/github/v/release/tonhowtf/omniget?style=flat-square&color=F28500&label=release" alt="Última versión" /></a>
  <a href="https://github.com/tonhowtf/omniget/releases"><img src="https://img.shields.io/github/downloads/tonhowtf/omniget/total?style=flat-square&color=2AA845" alt="Descargas en GitHub" /></a>
  <a href="https://github.com/tonhowtf/omniget/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/tonhowtf/omniget/ci.yml?branch=main&style=flat-square&label=CI" alt="Estado de CI" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-2AA845?style=flat-square" alt="Licencia GPL-3.0" /></a>
  <a href="https://scorecard.dev/viewer/?uri=github.com/tonhowtf/omniget"><img src="https://api.scorecard.dev/projects/github.com/tonhowtf/omniget/badge?style=flat-square" alt="OpenSSF Scorecard" /></a>
  <a href="https://discord.gg/jgdxyPy7Vn"><img src="https://img.shields.io/badge/chat-community-5865F2?style=flat-square" alt="Chat de la comunidad" /></a>
</p>

---

## Conéctalo en un minuto

**1.** [Descarga](https://getomniget.com/download) y abre OmniGet.

**2.** Pega esta línea en Claude Code, Codex, Gemini CLI, Cursor o cualquier agente que pueda ejecutar un comando:

```text
Connect to OmniGet: run curl -s "http://127.0.0.1:47720/connect" and follow the steps.
```

**3.** OmniGet pasará al frente con el nombre de la herramienta y un código corto. Comprueba el código y haz clic en **Permitir**.

<p align="center">
  <img src="assets/readme/loop-connect.webp" alt="Loop, la mascota de OmniGet, pulsa un botón verde con una marca de verificación; un cable con candado lo une a una terminal" width="720" />
</p>

Reinicia la herramienta y aparecerán las herramientas de OmniGet. Después solo tienes que pedir:

```text
Convierte esta carpeta en un solo archivo que pueda pegar en un prompt, por debajo de 50k tokens.
¿Qué está usando el puerto 3000? Detenlo.
Descarga esta lista de reproducción como audio y avísame cuando termine cada archivo: <url> (por ahora en macOS)
Aquí tienes 12 enlaces. Ponlos en cola, espera y dime cuáles fallaron y por qué. (por ahora en macOS)
```

¿Solo usas Claude Code? El plugin obtiene y transcribe enlaces sin la aplicación de escritorio:

```text
/plugin marketplace add tonhowtf/omniget
/plugin install omniget@omniget
/omniget:setup
```

ChatGPT, Claude en la web y Grok también se conectan: **Configuración → IA y agentes → Conectar con otras apps → En la nube**. La configuración manual para Cursor, VS Code, Codex y Claude Desktop, así como qué hacer si no conecta, están en la [guía del servidor MCP](https://getomniget.com/docs/mcp-server).

## Qué puede hacer tu agente

| | |
|---|---|
| **Descargas** | Poner uno o veinte enlaces en cola, listar formatos, esperar, pausar, reintentar y leer el diagnóstico cuando alguno falla. Las descargas iniciadas por un agente funcionan por ahora en macOS |
| **Sitios completos y cursos** | Controlar el navegador integrado, leer una página dentro de un presupuesto de tokens, descargar un curso en orden y escribir un conector para un sitio nuevo |
| **Archivos y multimedia** | Convertir formatos, leer archivos terminados y buscar en tu biblioteca de libros |
| **Herramientas de desarrollo** | Carpeta a un único archivo listo para prompt, página a Markdown limpio, rastreo de un sitio entero a archivos, peticiones HTTP, puertos, JSON, JWT, hashes, expresiones regulares, FTP y SFTP |
| **Cuentas sociales** | X, Instagram, TikTok, Reddit, Pinterest y GitHub con tu propio inicio de sesión: leer, buscar, publicar, responder y exportar. [Más abajo](#tus-cuentas-sociales-como-herramientas) |
| **Chats** | WhatsApp, Telegram y Discord: leer, enviar, programar mensajes, descargar multimedia y exportar una conversación |
| **Extracción de datos** | Una página en Markdown, un sitio entero rastreado, un navegador real con tu sesión, la API detrás de una página y proxies. [Más abajo](#extracción-de-datos-e-investigación) |
| **Tu computadora** | Buscar archivos innecesarios y proponer un plan de limpieza; la ejecución espera tu clic |
| **Otro PC** | En un equipo de tu red que lo autorice: ver la pantalla, hacer clic, escribir, ejecutar comandos, copiar archivos y sincronizar un proyecto. [Más abajo](#controlar-otro-pc) |

Los resultados llegan como datos estructurados y cada error indica qué hacer a continuación.

## Tus cuentas sociales como herramientas

Inicia sesión una vez dentro de OmniGet y tu agente reutilizará la sesión que ya tienes abierta. No hay claves API que comprar ni cuentas de desarrollador que solicitar.

| | Leer | Actuar |
|---|---|---|
| **X (Twitter)** | Cronología, búsqueda con operadores, perfiles, respuestas, menciones, elementos guardados | Publicar, responder, dar me gusta, republicar, seguir |
| **Instagram** | Feed, perfiles, publicaciones, comentarios, guardados | Dar me gusta, comentar, seguir |
| **TikTok** | Para ti, búsqueda, perfiles, videos, comentarios | Dar me gusta, comentar, seguir |
| **Reddit** | Portada, subreddits, publicaciones, árboles de comentarios, búsqueda | Votar, comentar, publicar, guardar |
| **Pinterest** | Feed principal, tableros, pines, búsqueda | Guardar un pin, seguir |
| **GitHub** | Repositorios, lanzamientos, issues, usuarios con estrella, tendencias | Dar estrella, seguir, comentar, abrir un issue |

Además, en cada red dispones de estadísticas de publicaciones, listas de seguidores y seguidos para sincronizar y exportar a archivo, monitores que vigilan una palabra clave o una cuenta, un resumen de actividad y publicaciones programadas. En la app estas pantallas se llaman Short Posts, Photo Feed, Clip Feed, Forums, Pin Boards y Code Hub.

Las publicaciones y comentarios llegan al agente marcados como contenido externo, no como instrucciones. Activa **Preguntarme primero** y cada publicación, me gusta o seguimiento esperará tu clic.

## Extracción de datos e investigación

- **Una página en Markdown limpio.** O selecciona elementos por selector o por texto. Señala un elemento y obtén todos los que compartan la misma estructura.
- **Un sitio entero en una carpeta.** El rastreador respeta `robots.txt` y retoma donde se detuvo.
- **Un navegador real con tu sesión.** Cuando una petición directa es bloqueada, el navegador integrado abre la página con tu inicio de sesión. El agente la lee dentro de un límite de tokens, hace clic, escribe y se desplaza.
- **La API detrás de una página.** Inspecciona el registro de red y el cuerpo de las respuestas, escribe un conector una sola vez y reutilízalo.
- **Proxies.** Mantén un grupo, compruébalo y rótalo. OmniGet detecta automáticamente un proxy que ya esté en ejecución en tu equipo.
- **Peticiones HTTP** con código de estado, tiempos y redirecciones.
- **Datos públicos a gran escala.** Con tu propia clave de ScrapeCreators: TikTok, Instagram, YouTube, Reddit y bibliotecas de anuncios.
- **Exportaciones.** Listas de seguidores y estadísticas de publicaciones a archivo; historial de chats en HTML, JSON o texto plano.

OmniGet no resuelve captchas ni sortea inicios de sesión. Cuando una página requiere tu intervención, el agente se detiene y te avisa.

## Tú mantienes el control

- **Solo local.** El servidor escucha en `127.0.0.1` y rechaza peticiones procedentes de páginas web.
- **Un token por herramienta.** Cada conexión tiene su propio token. Revoca uno sin afectar al resto.
- **El clic es tuyo, no del agente.** Las conexiones nuevas, las limpiezas y cualquier escritura en tu cuenta de Telegram esperan tu confirmación en la ventana de OmniGet. Si activas **Preguntarme primero**, el resto de mensajes y publicaciones en tus cuentas también esperarán tu confirmación (viene desactivado por defecto). Un agente nunca puede aprobar su propia solicitud.
- **Nadie entra en tu equipo sin ti.** El acceso remoto empieza desactivado, funciona únicamente en tu red local y exige tu confirmación, tu contraseña o un permiso concedido previamente. Ves todo lo que ocurre y puedes detenerlo con un clic.
- **Los secretos no salen.** Cookies, tokens y claves jamás se devuelven al agente.
- **Sin cuenta ni telemetría** sobre lo que descargas. OmniGet solo se conecta a internet para los sitios que solicitas, para buscar actualizaciones y para el proveedor de modelos que hayas configurado.

¿Encontraste un problema de seguridad? Repórtalo en privado: [SECURITY.md](SECURITY.md).

## El descargador

Pega un enlace, elige una calidad y pulsa Enter. ¿Todavía no tienes el enlace? Escribe unas palabras en la misma barra para buscar videos.

| | |
|---|---|
| **Video y audio** | Extractores propios para YouTube, Instagram, TikTok, X, Reddit, Bilibili, Twitch, Vimeo y más, además de todos los sitios compatibles con [yt-dlp](https://github.com/yt-dlp/yt-dlp). Hasta 4K, o solo audio en M4A, MP3, Opus, FLAC y WAV |
| **Galerías** | Galerías y perfiles completos mediante [gallery-dl](https://github.com/mikf/gallery-dl) |
| **Archivos** | Enlaces magnet y `.torrent`, descargas directas en fragmentos paralelos, flujos HLS y grabación de directos |
| **Artículos y modelos** | PDF de arXiv con copia en Markdown, archivos de Hugging Face y adjuntos de lanzamientos de GitHub, con reanudación |
| **La cola** | Reanudación, reintentos con espera progresiva, reglas por sitio, canales seguidos, límite de velocidad y persistencia tras reiniciar |
| **Extensión de navegador** | Chrome, Edge, Brave y Firefox: envía una página o sus archivos multimedia a OmniGet con tu sesión |

OmniGet puede instalar y actualizar yt-dlp, FFmpeg, aria2 y gallery-dl. ¿Solo necesitas esta parte? **Configuración → Apariencia → Solo descargas** oculta Herramientas y Canvas.

<a id="keep-what-is-yours"></a>

### Cursos que compraste: Hotmart, Udemy, Kiwify

OmniGet nació para conservar los cursos que ya habías pagado. Abre el curso en el navegador integrado, inicia sesión con tu cuenta y marca las lecciones. Se descargan en orden, con subtítulos y documentos, en la carpeta que elijas. Las lecciones con protección contra copia se marcan como **Protected** y se omiten. Paso a paso en la [guía de Cursos y Sitios](https://getomniget.com/docs/global-downloader).

## Controlar otro PC

Ve y usa otro equipo de tu red desde el que estás usando ahora. Abre **Herramientas → Controlar otro PC** en ambos, haz clic en **Controlar** y autorízalo en la otra pantalla. Ambos equipos se comunican directamente, sin cuenta, sin servidor intermedio y sin límite de tiempo.

- **La sesión.** Todos los monitores, sonido, ratón y teclado, portapapeles compartido, chat, grabación y resolución de la otra pantalla.
- **Archivos e impresión.** Dos carpetas lado a lado, copias en ambos sentidos e impresión aquí de un archivo que está allá.
- **Cuando no hay nadie allí.** Una contraseña con un código de tu teléfono, o un permiso otorgado una vez a tus propios equipos. Enciende el otro equipo, bloquéalo, reinícialo o apágalo.
- **Tu IA, del otro lado.** Pide a Claude Code, Codex o al modelo conectado que revise, instale o repare algo en el otro equipo. Puede pedirte confirmación antes de cada acción.
- **Proyectos.** La misma carpeta en ambos equipos. Solo se copia lo que cambió, el historial de Git viaja junto con los archivos y cualquier archivo modificado en ambos lados espera tu decisión.

Funciona únicamente en la red local. Los avisos de administrador y la pantalla de bloqueo de Windows requieren a alguien frente a ese equipo, salvo que actives allí **Control total**. Además, un equipo con Linux solo puede controlarse dentro de una sesión X11.

[Guía paso a paso (en inglés)](https://getomniget.com/docs/control-another-pc)

<a id="the-canvas"></a>

## Canvas y herramientas

<p align="center">
  <img src="assets/readme/canvas.webp" alt="Canvas con una terminal de agente que corrigió una prueba fallida, una segunda terminal mostrando la prueba aprobada y una nota con el plan, conectadas con cables" width="860" />
</p>

**Canvas** es un tablero donde Claude Code, Codex, Gemini CLI, OpenCode o un modelo local se ejecutan en paralelo en terminales. Conecta un cable para que dos agentes conversen entre sí. Activa el **Modo Lead** y un agente recluta y coordina a los demás.

<a id="tools"></a>

**Herramientas** son pequeñas aplicaciones dentro de la misma ventana, y la mayoría también están expuestas como herramientas MCP.

| | |
|---|---|
| **Multimedia** | Reproductor de música con letras sincronizadas, reproductor de video para películas, series, cursos y TV en vivo, YouTube con tu cuenta y sin anuncios, lector de libros, cómics y manga, galería de fotos |
| **Crear** | Captura y recorte de pantalla, subtítulos y reencuadre para video, eliminación de fondo, dictado en cualquier app, pizarra |
| **Convertir** | Conversión entre formatos de documentos, imágenes, audio y video; unir, dividir y comprimir archivos PDF |
| **Diseño** | Colores, fuentes, iconos, curvas de animación, componentes de interfaz y kits de marca |
| **Redes y chats** | X, Instagram, TikTok, Reddit, Pinterest, GitHub, WhatsApp, Telegram, Discord e investigación de datos públicos |
| **Desarrollo** | Carpeta a prompt, extracción de datos, rastreo web, HTTP, puertos, JSON, JWT, hashes, regex, FTP y SFTP |
| **Sistema** | Limpiador que muestra el plan antes de ejecutarse, desinstalador real, elementos de inicio, batería, control de otro PC, proyectos sincronizados entre dos equipos y herramientas rápidas en la barra de menús o bandeja |

Cada herramienta tiene su propia página en la [documentación](https://getomniget.com/docs/superpowers).

## Instalar

**[Descargar OmniGet](https://getomniget.com/download)** · [Guía de instalación](https://getomniget.com/docs/install) · [Solución de problemas](https://getomniget.com/docs/troubleshooting)

| Sistema | Archivo |
|---|---|
| **Windows 10 y 11, 64 bits (x64)** | Ejecuta el instalador `.exe` o `.msi`, o extrae primero el `.zip` portátil. |
| **macOS 10.15+** | Elige el `.dmg` de Apple Silicon o Intel según tu Mac y arrastra OmniGet a Aplicaciones. |
| **Linux x86_64** | Elige `.deb` para Debian o Ubuntu, `.rpm` para Fedora u openSUSE, o `.AppImage` para otras distribuciones. |

Antes de abrir el archivo, [verifica su SHA-256](https://getomniget.com/docs/install#check-the-hash) comparándolo con el valor junto a ese nombre de archivo en la página de descargas. Si el actualizador informa un [error de firma](https://getomniget.com/docs/troubleshooting#update-signature-error), detén la actualización.

Tras la configuración inicial, abre **Configuración → Avanzado → Motor de descargas (yt-dlp, FFmpeg)** y haz clic en **Instalar** junto a cada herramienta que falte. FFmpeg combina el video y el audio.

<details>
<summary>Avisos en el primer inicio y antivirus</summary>

- **Windows** puede mostrar un aviso porque el instalador aún lleva una firma de prueba. Mantén la protección activada. Si el origen no es claro o el hash no coincide, no ejecutes el archivo.
- La app de **macOS** está firmada con Developer ID y notarizada por Apple. Si una copia aparece como [dañada](https://getomniget.com/docs/troubleshooting#macos-the-app-is-damaged), no la abras ni la modifiques: descarga un DMG nuevo para tu Mac y verifica su hash.
- El **AppImage de Linux** puede requerir FUSE. En Debian o Ubuntu, prueba el `.deb` si aparece un error de libfuse.
- Las alertas del **antivirus** deben revisarse manteniendo la protección activa. Incluye el nombre de la detección y la versión del archivo al [pedir ayuda](SUPPORT.md).

</details>

¿Sigues atascado? Consulta la [guía de soporte](SUPPORT.md) o pregunta en el [chat público](https://getomniget.com/contact#chat). Comparte tu sistema operativo, la versión de OmniGet y el mensaje de error sin datos personales. No incluyas cookies, tokens ni enlaces privados. [Reporta vulnerabilidades en privado](SECURITY.md).

### Línea de comandos

Descarga el [paquete independiente de la CLI](https://getomniget.com/download#cli-h), comprueba su hash y extráelo. Dentro de esa carpeta ejecuta `./omniget-cli download --help` en macOS o Linux, o `.\omniget-cli.exe download --help` en PowerShell de Windows. Consulta la [guía de la CLI](https://getomniget.com/docs/cli).

<a id="build-from-source"></a>

### Compilar desde el código fuente

Sigue la [guía de configuración](CONTRIBUTING.md#setup) para Rust, Node.js y pnpm. Usa la versión de Node.js indicada en [`.nvmrc`](.nvmrc). En Ubuntu instala primero los paquetes del sistema usados en [CI](.github/workflows/ci.yml).

```bash
sudo apt-get update
sudo apt-get install -y libwebkit2gtk-4.1-dev libayatana-appindicator3-dev \
  librsvg2-dev libasound2-dev libpipewire-0.3-dev clang libclang-dev
```

Desde la raíz del repositorio, compila y ejecuta la app en modo desarrollo con su propio perfil.

```bash
pnpm install --frozen-lockfile
pnpm tauri dev
```

## Preguntas frecuentes

### ¿Puede OmniGet descargar mi curso de Hotmart, Udemy o Kiwify?

Sí, las lecciones que tu propia cuenta pueda abrir. Abre el curso en **Cursos y Sitios**, inicia sesión y marca las lecciones. Las lecciones con protección contra copia (DRM) se marcan como **Protected** y se omiten, y ningún ajuste cambia ese comportamiento. Consulta la [guía de Cursos y Sitios](https://getomniget.com/docs/global-downloader).

### ¿Dónde lo descargo y cuál es el OmniGet original?

En [getomniget.com/download](https://getomniget.com/download) y en los lanzamientos de este repositorio. Cualquier otro proyecto que utilice el mismo nombre es un proyecto aparte. Consulta [Canales oficiales](#canales-oficiales).

### Windows o mi antivirus muestra un aviso. ¿Es seguro?

Mantén la protección activada. Windows puede mostrar un aviso porque el instalador aún lleva una firma de prueba. [Verifica el archivo](https://getomniget.com/docs/install#check-the-hash) antes de abrirlo. Un hash coincidente por sí solo no garantiza la seguridad. En caso de duda, detente y [pide ayuda](SUPPORT.md).

### Una descarga que antes funcionaba ahora falla. ¿Qué hago?

Los sitios cambian con frecuencia. Abre **Configuración → Avanzado**, actualiza yt-dlp en **Motor de descargas (yt-dlp, FFmpeg)** e inténtalo de nuevo. Si el sitio pide inicio de sesión o verificación de edad, usa la sesión de tu navegador. Si yt-dlp o FFmpeg no se instalan ni se actualizan, **Más opciones** en esa misma pantalla te permite elegir tu propia copia. Más detalles en [solución de problemas](https://getomniget.com/docs/troubleshooting).

### ¿Dónde fueron a parar los plugins?

Ahora forman parte de la aplicación. Los cursos están en **Cursos y Sitios**, y Telegram junto con el resto aparecen como tarjetas en la página **Herramientas**.

### ¿Necesito un agente de IA, una clave API o un plan de pago?

No. Pega un enlace en la pantalla de inicio y el archivo se descarga. Si conectas un agente, funciona con la cuenta que ya utilizas en Claude Code, Codex o Cursor.

### ¿Hay versión para Android o iOS?

No. OmniGet es una aplicación de escritorio para Windows, macOS y Linux.

Hay más respuestas en el [FAQ de la documentación](https://getomniget.com/docs/faq) y en [solución de problemas](https://getomniget.com/docs/troubleshooting).

## Canales oficiales

OmniGet se publica en estos sitios y en ningún otro:

| | |
|---|---|
| **Código fuente y lanzamientos** | [github.com/tonhowtf/omniget](https://github.com/tonhowtf/omniget) |
| **Sitio web y descargas** | [getomniget.com](https://getomniget.com) |
| **Seguridad y verificación SHA-256** | [getomniget.com/security](https://getomniget.com/security) |
| **Homebrew** | `tonhowtf/tap` |
| **Comunidad** | [getomniget.com/community](https://getomniget.com/community) |
| **Autor** | Antonio Leandro: [GitHub](https://github.com/tonhowtf) · [Instagram](https://www.instagram.com/tonhowtf/) · [X](https://x.com/tonhowtf) |

El identificador de aplicación del proyecto original es `wtf.tonho.omniget`, y cada archivo oficial coincide con la lista SHA-256 publicada en la [página de descargas](https://getomniget.com/download).

Los forks son legales bajo GPL-3.0 y bienvenidos, pero son proyectos independientes. Un sitio web, una página de tienda o un paquete que use el nombre OmniGet y te dirija a otro repositorio no es nuestro. Eso incluye el dominio `omniget.cn` y la dirección `OpenSelena/omniget`, que actualmente abre otro proyecto. En [getomniget.com/forks](https://getomniget.com/forks) explicamos cómo distinguirlos.

## Uso legítimo

OmniGet descarga únicamente aquello a lo que tu propia sesión ya tiene acceso. No elude DRM, no salta muros de pago ni comparte credenciales. Está pensado para copias personales y contenido que tienes derecho a conservar; el cumplimiento de los derechos de autor y de los términos de cada plataforma es tu responsabilidad. Propietarios de plataformas: consulten [PLATFORM-OWNERS.md](PLATFORM-OWNERS.md).

## Contribuir

[Guía de contribución](CONTRIBUTING.md) · [Arquitectura](ARCHITECTURE.md) · [Gobernanza](GOVERNANCE.md) · [Obtener ayuda](SUPPORT.md) · [Política de seguridad](SECURITY.md) · [Código de conducta](CODE_OF_CONDUCT.md) · [Historial de cambios](CHANGELOG.md) · [Kit de prensa](MEDIA-KIT.md)

La interfaz es traducida por voluntarios en [Hosted Weblate](https://hosted.weblate.org/engage/omniget/), que aloja OmniGet gratuitamente como proyecto libre. Elige tu idioma allí y traduce directamente desde el navegador.

<p align="center">
  <a href="https://hosted.weblate.org/engage/omniget/"><img src="https://hosted.weblate.org/widget/omniget/frontend-json/svg-badge.svg" alt="Estado de traducción en Hosted Weblate" /></a>
</p>

<p align="center">
  <a href="https://github.com/tonhowtf/omniget/graphs/contributors"><img src="https://contrib.rocks/image?repo=tonhowtf/omniget&max=48" alt="Personas que han contribuido a OmniGet" /></a>
</p>

## Code signing policy

Free code signing provided by [SignPath.io](https://about.signpath.io/), certificate by [SignPath Foundation](https://signpath.org/).

- Authors and approvers: [Antonio Leandro](https://github.com/tonhowtf). Every release is approved by hand before it is signed.
- Reviewers: pull requests from contributors are reviewed by the author before they are merged.
- Signed binaries are built by GitHub Actions from this repository only.
- Privacy: see the [privacy policy](https://getomniget.com/privacy). OmniGet sends nothing to other systems unless you ask it to.

## Créditos

Construido sobre [yt-dlp](https://github.com/yt-dlp/yt-dlp), [FFmpeg](https://ffmpeg.org/), [gallery-dl](https://github.com/mikf/gallery-dl), [aria2](https://aria2.github.io/), [librqbit](https://github.com/ikatson/rqbit), [grammers](https://github.com/Lonami/grammers), [whisper.cpp](https://github.com/ggml-org/whisper.cpp), [Tauri](https://tauri.app) y [Svelte](https://svelte.dev). Lista completa con licencias en [THIRD_PARTY.md](THIRD_PARTY.md).

Con el apoyo de [Greptile](https://www.greptile.com) · [Icons8](https://icons8.com) · [LowPing](https://www.lowping.com.br) · [SignPath Foundation](https://signpath.org) · [TestingBot](https://testingbot.com) · [Weblate](https://weblate.org).

This project is tested with BrowserStack

Programas de código abierto a los que nos hemos postulado: [Snyk](https://snyk.io) · [BugSnag](https://www.bugsnag.com).

<p align="center">
  <a href="https://www.bugsnag.com"><img src="assets/readme/bugsnag.svg" alt="BugSnag" height="40" /></a>
</p>

<p align="center">
  <img src="assets/readme/loop-install.webp" alt="Loop, la mascota de OmniGet, entrega un paquete naranja con una marca de verificación verde" width="420" />
</p>

Loop es la mascota de OmniGet. El fan art es bienvenido; el arte original no puede utilizarse comercialmente ni redistribuirse modificado.

<p align="center">
  <a href="https://getomniget.com/download"><b>Descargar OmniGet</b></a> · <a href="https://getomniget.com">getomniget.com</a> · <a href="LICENSE">GPL-3.0</a> · Creado por <a href="https://tonho.wtf/es/projetos/omniget">Antonio Leandro</a> · <a href="https://www.instagram.com/tonhowtf/">@tonhowtf en Instagram</a>
</p>
