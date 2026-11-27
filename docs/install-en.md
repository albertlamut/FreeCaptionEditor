# FreeCaptionEditor 0.3

Local automatic video captions with word highlighting, batch MP4 export, adjustable size, position and color.

Linux tested by the author on LMDE 7. Windows and macOS ports are experimental and untested. No support, updates or feature requests are guaranteed. Third-party dependencies retain their own licenses.

## Linux

sudo dpkg -i freecaptioneditor_0.3.0_all.deb
sudo apt-get install -f
freecaptioneditor

## Windows

Install Python 3.12 with Tkinter, FFmpeg (with libass and libx264) on PATH, and DejaVu Sans. Extract ZIP and run FreeCaptionEditor.cmd.

## macOS

Install Python 3.12 from python.org with Tkinter; brew install ffmpeg; install DejaVu Sans. Extract ZIP and run bash FreeCaptionEditor.command in Terminal.

Select clips and output folder, choose language, model, size (20–160), position and highlight color, then Generate captions. First run requires Internet for dependencies and model. Review transcription before publishing; larger models may be slower. Diagnostic log is in the application data folder (Linux: ~/.local/share/freecaptioneditor/diagnostic.log; Windows: %LOCALAPPDATA%/FreeCaptionEditor; macOS: ~/Library/Application Support/FreeCaptionEditor).

Copyright © 2026 Albert Lamut — MIT.
