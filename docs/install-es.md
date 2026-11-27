# FreeCaptionEditor 0.3

Subtítulos automáticos locales con resaltado de palabras, exportación MP4 por lotes, tamaño, posición y color ajustables.

Linux probado por el autor en LMDE 7. Las adaptaciones Windows y macOS son experimentales y no probadas. No se garantiza soporte, actualizaciones ni nuevas funciones. Las dependencias conservan sus propias licencias.

## Linux

sudo dpkg -i freecaptioneditor_0.3.0_all.deb
sudo apt-get install -f
freecaptioneditor

## Windows

Instala Python 3.12 con Tkinter, FFmpeg (con libass y libx264) en PATH y DejaVu Sans. Extrae el ZIP y ejecuta FreeCaptionEditor.cmd.

## macOS

Instala Python 3.12 desde python.org con Tkinter; brew install ffmpeg; instala DejaVu Sans. Extrae el ZIP y ejecuta bash FreeCaptionEditor.command en Terminal.

Selecciona clips y carpeta de salida, idioma, modelo, tamaño (20–160), posición y color; pulsa Generate captions. La primera ejecución requiere Internet para dependencias y modelo. Revisa la transcripción antes de publicar; los modelos grandes pueden tardar más. Registro en la carpeta de datos (Linux: ~/.local/share/freecaptioneditor/diagnostic.log; Windows: %LOCALAPPDATA%/FreeCaptionEditor; macOS: ~/Library/Application Support/FreeCaptionEditor).

Copyright © 2026 Albert Lamut — MIT.
