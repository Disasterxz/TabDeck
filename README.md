<p align="center">
  <img src="docs/portada.png" alt="TabDeck: tu tablet o teléfono convertido en el panel de control de tu PC" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Disasterxz/TabDeck/releases/latest"><img alt="Descargar" src="https://img.shields.io/github/v/release/Disasterxz/TabDeck?label=Descargar&style=for-the-badge&color=4fd1c5"></a>
  <img alt="Windows" src="https://img.shields.io/badge/Windows-7%20%C2%B7%2010%20%C2%B7%2011-0b0c10?style=for-the-badge&logo=windows">
  <img alt="Android" src="https://img.shields.io/badge/Android-8%2B-0b0c10?style=for-the-badge&logo=android">
  <img alt="Idioma" src="https://img.shields.io/badge/idioma-espa%C3%B1ol-0b0c10?style=for-the-badge">
</p>

<p align="center"><b>Español</b> · <a href="README.en.md">English</a></p>

# TabDeck

**TabDeck convierte una tablet o un teléfono Android en el panel de control de tu PC con Windows.** Lo pones junto al teclado y desde ahí controlas la música, el volumen y el brillo, abres juegos y programas, lanzas atajos tipo Stream Deck, ves el rendimiento de la PC en tiempo real y hasta usas la tablet como segundo monitor.

Son dos piezas que trabajan juntas:

| Pieza | Qué hace |
|---|---|
| **TabDeck para Windows** (`TabDeck-Setup.exe`) | El programa de la PC. Es el que manda: guarda tus ajustes, lee la música, los juegos y el rendimiento, y tiene la ventana donde personalizas todo. |
| **App TabDeck para Android** (`TabDeck.apk`) | La pantalla. Muestra el panel a pantalla completa y manda tus toques a la PC. El instalador de Windows la instala solo por el cable. |

> No necesitas cuenta, suscripción ni internet. La tablet solo habla con tu PC, por el cable USB o por tu Wi-Fi.

---

## Contenido

- [Qué puedes hacer](#qué-puedes-hacer)
- [Capturas](#capturas)
- [Instalación paso a paso](#instalación-paso-a-paso)
- [Conectar por Wi-Fi](#conectar-por-wi-fi)
- [Usar la tablet como monitor](#usar-la-tablet-como-monitor)
- [Copia de tus ajustes (.tabdeck)](#copia-de-tus-ajustes-tabdeck)
- [Actualizaciones](#actualizaciones)
- [Compatibilidad](#compatibilidad)
- [Privacidad y seguridad](#privacidad-y-seguridad)
- [Problemas comunes](#problemas-comunes)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Licencia](#licencia)

---

## Qué puedes hacer

### Música
- Controla **cualquier reproductor de Windows**: Spotify, YouTube en el navegador y la mayoría de reproductores modernos. Puedes pausar, ir a la anterior o la siguiente canción, adelantar, activar el modo aleatorio y repetir.
- Portada, título, artista y barra de avance. Si el reproductor no manda la portada, TabDeck la busca por internet (iTunes o Deezer).
- Si suenan varias apps a la vez, eliges cuál controlar.
- **Cola de reproducción de Spotify**: ve lo que sigue y salta a cualquier canción. Para esto conectas tu cuenta con una app de desarrollador gratuita de Spotify, y elegir canción requiere Premium.
- Estilos de portada: redondeada, círculo, vinilo o CD que gira, Polaroid, inclinada 3D y con resplandor.
- **El sonido de la PC en la tablet**: eliges dónde suena (**PC**, **Solo tablet** o **Ambos**). En *Solo tablet* la PC se queda en silencio y recupera su volumen al terminar. También al revés: lo que suena en la tablet sale por los parlantes de la PC (app de Android 10 o superior).

### Volumen y brillo
- Volumen de la PC con botones de 1 % y deslizador de 5 %. Al llegar a 0 se silencia de verdad.
- Brillo de la pantalla en laptops y en monitores que lo permiten desde Windows.

### Juegos
- Junta en un solo lugar los juegos de **Steam, Epic Games, GOG Galaxy, Heroic, Xbox (carpeta XboxGames) y LaunchBox**.
- Detecta **emuladores** (RetroArch, Dolphin, PCSX2, DuckStation, RPCS3, PPSSPP, Cemu, Ryujinx, Yuzu, Citra, melonDS, xemu, Xenia, MAME y otros), los juegos de sus listas y juegos sueltos en carpetas como `D:\Juegos` o `C:\Games`.
- Portadas, horas jugadas y la fecha en que jugaste por última vez. Un toque abre el juego. Si dejas presionado, ves más opciones.
- **Toda tu biblioteca de Steam**: filtro *Instalados / Toda mi biblioteca*. Los juegos que no tienes instalados salen marcados. Al tocar uno, la tablet te pregunta si quieres instalarlo y te muestra el avance, la velocidad y el tiempo restante. Las demás plataformas muestran solo lo instalado.
- **Atajos del juego**: botones con las teclas del juego que tengas abierto, también con el juego a pantalla completa. El chat que escribes en la tablet se envía al juego.
- **Amigos y chat de Steam**: ve quién está conectado y a qué juega, y contesta mensajes desde la tablet. Las fotos y los enlaces del chat se ven, y las fotos se pueden copiar, descargar o abrir en la PC. Las invitaciones a partidas traen un botón para unirte en la PC.

### Deck tipo Stream Deck
- Cuadrícula de botones con varias pestañas.
- Cada botón puede abrir programas o páginas, mandar combinaciones de teclas, controlar la música y el volumen, o manejar **OBS Studio** (grabar, transmitir, pausar, repetición, cámara virtual y más).
- Iconos, colores y nombres personalizados desde la PC.
- **Galería de herramientas**: 76 botones listos para agregar con un toque (atajos de Windows, programas, edición, navegador, llamadas, Game Bar, Steam, NVIDIA, AMD, música y OBS).
- Los botones de OBS solo aparecen cuando OBS está abierto.

### Sistema y procesos
- CPU, GPU, RAM, disco, red y ping, con gráficas en tiempo real.
- **Periféricos conectados**: mandos (con batería), audífonos, bocinas, micrófonos, teclado y mouse, memorias USB, cámaras y dispositivos Bluetooth.
- Lista de **procesos** agrupados por aplicación, con su consumo de CPU, memoria, disco, GPU y energía. Mantén presionada una app para traerla al frente, minimizarla, cerrarla, reiniciarla, pausarla, forzar su cierre, abrir su ubicación o cambiar su prioridad. Los procesos de Windows están protegidos.
- Página propia de **Periféricos**, agrupados (mandos, audio, teclado y mouse, almacenamiento y otros), con batería, espacio libre y tipo de conexión. Se actualiza **al instante** al conectar o desconectar algo; si un aparato va con cable o Windows no reporta su pila, lo dice. Avisa cuando la batería está baja, cambia la salida de audio y el micrófono de la PC, expulsa memorias USB, prueba la vibración del mando y guarda el historial de lo que conectas. Se activa en *Páginas*, y en *Ajustes* eliges si la tablet avisa al conectar o desconectar algo y si la tarjeta sale también en *Sistema*.

### Productividad
- **Apps**: lanzadores de los programas que elijas. Los agregas desde la tablet: programas instalados, apps de la Tienda o las que tienes abiertas, y las que instalaste hace poco salen marcadas como nuevas. Mantén presionada una app para renombrarla, moverla o quitarla.
- **Archivos**: explora las carpetas y discos de la PC. Puedes ver fotos, videos y texto, descargarlos a la tablet o abrirlos en la PC.
- **Calendario** con eventos, **notas** y **portapapeles**: lo que copias en la PC aparece en la tablet, y las imágenes se pueden descargar o copiar al portapapeles de la tablet. Las contraseñas que copian los gestores de contraseñas no se guardan.
- **Agentes de IA**: estado de tus agentes de programación mientras trabajan: sesiones, último mensaje, uso de contexto, actividad y subagentes. Opcionalmente, respondes desde la tablet los permisos que pide Claude Code. Se puede ocultar.
- **Avisos** (como «Imagen copiada»): salen abajo al centro o en la esquina que elijas en *Ajustes*.
- **Mensajes a la pantalla**: desde la PC mandas avisos a la tablet con estilo, icono y sonido. Por ejemplo, «la comida está lista».

### Modo siempre encendida (AOD)
- Pantalla negra con un reloj tenue para dejar la tablet encendida sin gastar.
- 16 temas (Pixel, Póster, Cápsula, Luz de borde, neón, analógico, órbita, retro, terminal y más) y 9 efectos (aurora, estrellas, lluvia, bokeh y más).
- Música en una cápsula con la portada en disco, anillo de avance y ecualizador, con sus controles.
- Fecha y pila de la tablet a la vista; el contenido se mueve un poco cada minuto para no marcar la pantalla.

### Modo sin PC (como una pantalla inteligente)
- En cuanto la computadora se apaga o se desconecta, la tablet cambia **al instante** a un modo de pantalla inteligente y oculta todo lo que necesita la PC (deck, juegos, sistema). Cuando la PC vuelve, regresa sola a TabDeck.
- **Reloj** con 9 estilos (clásico, grueso, neón, contorno, degradado, apilado, retro, analógico y en palabras: *«Son las diez y cuarto de la noche»*), 12 o 24 horas, segundos y tamaño.
- **Fecha** en varios formatos; al tocarla se abre el **calendario** con recordatorios por día.
- **Clima** de tu ciudad: próximas horas o próximos días, en °C o °F.
- **Música**: controla lo que suena en Spotify, YouTube Music, Apple Music, Amazon Music, Deezer, Tidal, SoundCloud o YouTube (portada, pausa, siguiente, avance y volumen), ábrelas desde ahí, o reproduce **la música guardada en la tablet**.
- **Alarmas** con días, repetición y 4 sonidos, y una **lista** para el súper o pendientes.
- **Personalización**: 9 temas (incluye dos claros), color de acento, fondos degradados, de color, animados (aurora, estrellas, ondas, lava) o **tu propia foto**, tipo de letra, estilo de tarjetas, esquinas, diseño «Solo reloj» y modo noche automático por horario.
- Si conectas la tablet por cable, la PC le da sola los permisos de música; sin cable, la app los pide una vez.

### Personalización total
- **Fondos**: predeterminados, animados, patrones, degradados, color sólido o tu propia foto.
- **Reloj**: varias fuentes y estilos, como tarjetas tipo flip, neón, dos colores, vidrio, analógico o la hora en palabras.
- Barra de progreso, indicador de páginas, transiciones, tarjetas sólidas, de vidrio o con contorno, y color de acento.
- Elige qué páginas ver y en qué orden. Con la vista previa en vivo, cada cambio aparece al instante en la tablet.

---

## Capturas

<table>
  <tr>
    <td><img src="docs/inicio.png" alt="Inicio: reloj, música, volumen, brillo y rendimiento"><br><sub><b>Inicio</b>: reloj, música, volumen, brillo y rendimiento.</sub></td>
    <td><img src="docs/musica.png" alt="Reproductor a pantalla completa"><br><sub><b>Música</b>: portada estilo Polaroid y cola de Spotify.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/deck.png" alt="Deck tipo Stream Deck con OBS"><br><sub><b>Deck</b>: botones para OBS, música y atajos.</sub></td>
    <td><img src="docs/juegos.png" alt="Biblioteca de juegos"><br><sub><b>Juegos</b>: todos tus launchers en un solo lugar.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/sistema.png" alt="Rendimiento y periféricos"><br><sub><b>Sistema</b>: rendimiento en tiempo real y periféricos.</sub></td>
    <td><img src="docs/procesos.png" alt="Procesos"><br><sub><b>Procesos</b>: qué está consumiendo tu PC.</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/perifericos.png" alt="Periféricos conectados"><br><sub><b>Periféricos</b>: mandos, audio, teclado y mouse, memorias USB y más.</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/sin-pc.png" alt="Modo sin PC"><br><sub><b>Modo sin PC</b>: reloj, clima, música, alarmas y lista cuando la computadora no está.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/aod.png" alt="Modo siempre encendida"><br><sub><b>Modo AOD</b>: tema Cápsula con aurora y música.</sub></td>
    <td><img src="docs/pc-apariencia.png" alt="Editor de apariencia en la PC"><br><sub><b>En la PC</b>: editor de apariencia con vista previa en vivo.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/pc-deck.png" alt="Editor del Deck"><br><sub><b>En la PC</b>: editor del Deck.</sub></td>
    <td><img src="docs/pc-copia.png" alt="Copia de ajustes"><br><sub><b>En la PC</b>: copia de ajustes y modo monitor.</sub></td>
  </tr>
</table>

---

## Instalación paso a paso

**Necesitas:**
- Una PC con Windows (ver [Compatibilidad](#compatibilidad)).
- Una tablet o un teléfono con **Android 8 o más nuevo**.
- Un cable USB que **pase datos**. Muchos cables solo cargan.

### 1. Descarga e instala el programa
1. Entra a **[Releases](https://github.com/Disasterxz/TabDeck/releases/latest)** y descarga `TabDeck-Setup-<versión>.exe`.
2. Ábrelo y sigue el instalador. Si Windows muestra «Windows protegió su PC», toca **Más información → Ejecutar de todas formas**. Ese aviso sale con los programas que no tienen certificado de firma de pago.
3. Al terminar, TabDeck se abre solo con el **asistente de instalación**.

> No hace falta descargar el APK aparte: viene dentro del instalador y el asistente lo pone en tu dispositivo.

### 2. Sigue el asistente
<table>
  <tr>
    <td width="50%"><img src="docs/asistente-1.png" alt="Bienvenida"></td>
    <td width="50%"><img src="docs/asistente-2.png" alt="Activar depuración USB"></td>
  </tr>
  <tr>
    <td><img src="docs/asistente-3.png" alt="Conectar el cable"></td>
    <td><img src="docs/asistente-4.png" alt="Listo"></td>
  </tr>
</table>

1. **¿Tablet o teléfono?** Elige el que vas a usar.
2. **Activa la depuración USB.** El asistente te dice dónde está según la marca: Samsung, Xiaomi, Motorola/Pixel, Huawei/Honor u otra. En resumen:
   - Abre *Ajustes → Acerca de la tablet (o del teléfono) → Información de software*.
   - Toca **7 veces** «Número de compilación» hasta que diga «Modo de desarrollador activado».
   - Regresa a *Ajustes → Opciones de desarrollador* y activa **Depuración USB**.
3. **Conecta el cable.** El asistente detecta el dispositivo solo. En la pantalla del dispositivo aparece «¿Permitir depuración USB?»: toca **Permitir** y marca *Permitir siempre desde esta computadora*.
4. **Instala la app.** El asistente instala TabDeck en el dispositivo; tarda unos segundos.
5. **Abre y enlaza.** La app se abre sola en el dispositivo, recibe sus permisos (notificaciones, actualizaciones y no dormirse) y queda enlazada con tu PC sin escribir nada.
6. **Listo.** Se abre la ventana de TabDeck en la PC para que empieces a personalizar: apariencia, páginas y Deck.

Desde entonces TabDeck **arranca con Windows** y queda en la bandeja del sistema, junto al reloj. Cerrar la ventana no lo apaga: la tablet sigue conectada. Para salir, haz clic derecho en el icono de la bandeja → *Salir de TabDeck*.

---

## Conectar por Wi-Fi

El cable solo se necesita para instalar. Después puedes usar TabDeck por Wi-Fi:

1. Conecta la PC y la tablet a la **misma red**.
2. En la tablet, toca el **nombre de tu PC** (arriba a la izquierda) y elige **Por internet (Wi-Fi)**.
3. La primera vez, la PC te pregunta si aceptas la conexión. También puedes usar el PIN de 6 dígitos que aparece en *Conexión*.

Por cable la respuesta es más rápida, y es lo recomendado para el modo monitor.

---

## Usar la tablet como monitor

Con un toque en el icono de monitor de la tablet:

- **Duplicar**: la tablet muestra lo mismo que tu pantalla y puedes tocarla para controlar la PC.
- **Extender**: Windows la reconoce como **segunda pantalla**. Para esto instalas una sola vez el controlador gratuito [Virtual Display Driver](https://github.com/VirtualDrivers/Virtual-Display-Driver/releases/latest) y en *Ajustes → Tablet como monitor* pulsas **Preparar**. Windows pide permiso una sola vez.
- **Control**: tocar como pantalla táctil, usar la tablet como **touchpad** o usar el **teclado de la tablet** para escribir en la PC.
- **Calidad**: Automática, Ahorro, Fluidez, Equilibrada o Nitidez. A menor calidad, más fluidez.

> El modo monitor usa **FFmpeg** para capturar la pantalla con la tarjeta de video (NVIDIA, AMD o Intel). Si no lo tienes, TabDeck lo **descarga solo con un botón**, desde la PC (*Ajustes → Tablet como monitor → Descargar FFmpeg*) o desde la tablet la primera vez que abres el modo monitor. Son unos 100 MB y se descargan una sola vez. Requiere Windows 8 o más nuevo.

---

## Copia de tus ajustes (.tabdeck)

Guarda **todo** en un solo archivo `.tabdeck`: páginas, apariencia, fondos, Deck, apps, juegos agregados, notas, eventos y dispositivos enlazados.

- **Guardar:** *Ajustes → Copia de tus ajustes → Guardar copia*, o clic derecho en el icono de la bandeja → *Guardar copia de mis ajustes*.
- **Restaurar:** haz **doble clic** en el archivo `.tabdeck`, o usa *Restaurar desde archivo*. Antes de aplicarla ves qué contiene.
- **Cambiar de PC:** instala TabDeck en la nueva y abre ahí tu `.tabdeck`. Tus tablets siguen enlazadas.
- **Cuentas:** puedes incluir o no tus cuentas conectadas (Steam, Spotify y la contraseña de OBS). Si las incluyes, guarda el archivo en un lugar seguro.
- **Copias automáticas:** TabDeck guarda una copia sola antes de cada actualización y antes de restaurar otra. Conserva las 10 más recientes.

---

## Actualizaciones

TabDeck **se actualiza solo, en la PC y en la tablet**:

1. El programa de Windows revisa si hay versión nueva al abrirse y cada 6 horas.
2. Si la hay, la descarga, comprueba que el archivo sea idéntico al publicado (SHA-256), guarda una copia de tus ajustes y se instala sin preguntar. Se cierra y se vuelve a abrir en un minuto. Nunca lo hace mientras usas el modo monitor.
3. En cuanto la PC tiene la versión nueva, **actualiza la app de la tablet**:
   - **por cable**: sola, sin tocar nada;
   - **por Wi-Fi**: la tablet abre el aviso de Android y solo tocas **Actualizar**.
4. **Sin la PC**: la app de la tablet también busca versiones nuevas en GitHub cada pocas horas, comprueba la huella del archivo y se actualiza sola (en algunas tablets Android pide confirmar una vez).

El programa de la PC y la app de la tablet **siempre deben tener la misma versión**; si no coinciden, la tablet lo avisa hasta que se actualicen. Puedes apagar la actualización automática, buscar una versión a mano o instalarla en *Ajustes → Actualizaciones*.

---

## Compatibilidad

| | Windows 10 / 11 (64 bits) | Windows 8.1 (64 bits) | Windows 7 SP1 (64 bits) |
|---|:-:|:-:|:-:|
| Programa, panel, Deck, juegos, sistema, archivos | ✅ | ✅ | ✅ * |
| Control de música de cualquier reproductor | ✅ | — | — |
| Tablet como monitor (duplicar) | ✅ | ✅ | — |
| Tablet como monitor (extender) | ✅ | — | — |

\* Windows 7 necesita **Windows Management Framework 5.1** (PowerShell 5.1). El control de música y el modo monitor dependen de funciones que Windows 7 no tiene. TabDeck se prueba en Windows 10; en Windows 7 y 8.1 todavía no se ha probado en un equipo real.

- **Android:** 8.0 o más nuevo. Funciona en tablets y teléfonos; se probó en una Samsung Galaxy Tab A11.
- **Windows de 32 bits:** no es compatible.

---

## Privacidad y seguridad

- **Todo se queda en tu red.** No hay servidores de TabDeck, cuentas ni estadísticas de uso.
- Lo único que sale a internet: la búsqueda de portadas (iTunes o Deezer, se puede apagar), Steam y Spotify si los conectas, y nada más.
- La ventana de configuración **solo se abre en la propia PC**. Las tablets necesitan tu aprobación o el PIN para enlazarse, y puedes quitarlas cuando quieras en *Dispositivos*.
- El portapapeles ignora lo que copian los gestores de contraseñas.
- Al terminar la instalación puedes desactivar las opciones de desarrollador. Solo las vuelves a necesitar para usar el cable de nuevo.

---

## Problemas comunes

<details>
<summary><b>El asistente no detecta mi tablet</b></summary>

- Prueba otro cable u otro puerto USB; muchos cables solo cargan.
- Desliza la barra de notificaciones, toca el aviso de USB y elige **Transferencia de archivos**.
- Revisa que **Depuración USB** siga activa (algunas marcas la apagan solas).
- Desconecta y vuelve a conectar para que salga otra vez el aviso «¿Permitir depuración USB?».
- En Xiaomi activa además **Instalar vía USB** y **Depuración USB (ajustes de seguridad)**.
</details>

<details>
<summary><b>«El dispositivo bloqueó la instalación»</b></summary>

Acepta el aviso que sale en la pantalla del dispositivo, o activa **Instalar vía USB** en Opciones de desarrollador, y pulsa *Reintentar*.
</details>

<details>
<summary><b>La tablet dice que hay que actualizar</b></summary>

La app y el programa de la PC tienen versiones distintas. Toca **Actualizar la app ahora**. Si la tablet tiene una versión más nueva que la PC, instala la última versión de TabDeck para Windows.
</details>

<details>
<summary><b>No se ve la música</b></summary>

El control de música usa la función de Windows 10/11 que muestra el reproductor al subir el volumen. Algunos reproductores no la usan. Spotify, los navegadores y la mayoría de reproductores modernos sí.
</details>

<details>
<summary><b>Windows SmartScreen no me deja instalar</b></summary>

Toca **Más información → Ejecutar de todas formas**. Sale porque el instalador no tiene un certificado de firma de pago.
</details>

---

## Preguntas frecuentes

**¿Cuesta algo?** No. TabDeck es gratis.

**¿Necesito la tablet conectada siempre por cable?** No. El cable solo hace falta para instalar; después puedes usar Wi-Fi. Por cable responde más rápido y la tablet se carga.

**¿Puedo enlazar varios dispositivos?** Sí. Desde la bandeja, *Conectar una tablet o teléfono…* abre de nuevo el asistente.

**¿Dónde se guardan mis ajustes?** En `%APPDATA%\TabDeck\data`. La bandeja tiene *Abrir carpeta de datos*.

**¿Cómo lo desinstalo?** Desde *Configuración de Windows → Aplicaciones → TabDeck → Desinstalar*. En la tablet, desinstala la app como cualquier otra.

**¿Está el código fuente?** No. Este repositorio solo publica el programa ya compilado.

---

## Licencia

TabDeck es gratis para uso personal. **Todos los derechos reservados**: no se permite vender, redistribuir modificado, descompilar ni volver a publicar el programa sin permiso. Consulta [LICENSE](LICENSE).

TabDeck no está afiliado con Valve, Spotify, Samsung, Google, Microsoft ni OBS Project. Todas las marcas pertenecen a sus dueños.
