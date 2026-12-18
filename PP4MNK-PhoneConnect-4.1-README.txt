TRIXIE64 XFCE_FUSILLI PhoneConnect 4.1 — by PP4MNK
==================================================
Release target: Trixie64_XFCE_FUSILLI / TrixiePup64 x86_64 (Debian 13).
Integration and launcher: PP4MNK. December 2026.

ESPAÑOL
-------
1. Cierra PhoneConnect y desinstala primero el PET 4.0 (o F96CE 3.0)
   con el gestor de paquetes de Puppy. Ambas versiones usan las mismas rutas.
2. Instala este archivo PET haciendo clic sobre él. No requiere apt-get,
   descarga adicional ni instalación de FFmpeg o SDL de Ubuntu Focal.
3. En Android activa Opciones de desarrollador > Depuración USB, conecta
   el móvil por USB con un cable de datos y desbloquéalo. Acepta en el
   teléfono la autorización del ordenador únicamente si es de confianza.
4. Abre menú > Utilidades > PhoneConnect 4.1 — by PP4MNK.
   Arranca directamente en ventana maximizada con barra de título de XFCE.
   Usa los botones tradicionales: minimizar, maximizar/restaurar y cerrar.
5. Para alternar ventana y pantalla completa: Alt+f o Super+f.
   Cierra la ventana para terminar. Si estás a pantalla completa, alterna
   primero el modo de pantalla y cierra después la ventana.
6. Si necesitas comprobar el motor, ejecuta en terminal:
      phoneconnect --check
   Para modo ventana: phoneconnect --windowed
   Para pantalla completa sin barra: phoneconnect --fullscreen
   Para audio (Android 11+): phoneconnect --audio
   Puedes combinar --windowed --audio.
   Si el móvil no aparece, ejecuta:
      /opt/PP4MNK/PhoneConnect/adb devices -l
   Si dice unauthorized, acepta el aviso RSA en el teléfono.
7. Si Puppy utiliza guardado de sesión manual, guarda los cambios después
   de instalar. Para desinstalar, utiliza Puppy Package Manager.

ENGLISH
-------
1. Close PhoneConnect and uninstall the 4.0 PET (or F96CE 3.0) using
   Puppy Package Manager first. Both versions use the same paths.
2. Click the new PET to install it. No apt-get, additional download or
   Ubuntu Focal FFmpeg/SDL installation is required.
3. Enable Android Developer Options > USB debugging. Connect the phone
   using a data USB cable, unlock it and authorize the trusted computer.
4. Open Menu > Utility > PhoneConnect 4.1 — by PP4MNK.
   The app starts in a maximized window with the XFCE native title bar.
   Minimize, maximize/restore and close using standard window buttons.
5. Toggle fullscreen using Alt+f or Super+f. Close the window to stop.
6. Diagnostics: phoneconnect --check
   Windowed:    phoneconnect --windowed
   Fullscreen:  phoneconnect --fullscreen
   Audio:       phoneconnect --audio (Android 11+)
   Options can be combined. If the device is not detected, run:
      /opt/PP4MNK/PhoneConnect/adb devices -l
   If unauthorized, accept the RSA prompt on the phone.
7. If using a manual Puppy save session, save changes after installation.
   Uninstall through Puppy Package Manager.

TECHNICAL NOTES / NOTAS TÉCNICAS
--------------------------------
- Upstream, unmodified Linux x86_64 portable scrcpy 3.3.4 release,
  matching Android server and ADB 36.0.0 (ADB protocol 1.0.41).
- The bundled engine is isolated in /opt/PP4MNK/PhoneConnect.
  No system scrcpy, ADB, FFmpeg or GLIBC files are overwritten.
- The upstream engine embeds FFmpeg 7.1.1 libraries (avcodec 61,
  avformat 61, avutil 59), SDL 2.32.8, libusb 1.0.29 and dav1d 1.5.0.
  It is not completely static: it uses the host glibc, libudev, libgcc
  and their runtime dependencies. The launcher checks for missing libs.
- Default: USB only, maximum 1024 px and 30 fps (same as 3.0), maximized window,
  H.264 (upstream default), audio disabled for maximum compatibility.
- Original PP4MNK phone/monitor icon preserved; separate menu entry and
  new command 'phoneconnect'. Error dialogs use zenity, yad or xmessage
  if present, with terminal fallback.
- New GPL-3.0-only X11 helper sends a single EWMH maximize request to
  the scrcpy window belonging to the current process. The normal window
  remains decorated. If the WM does not support EWMH or the helper cannot
  find the client within 120 seconds, the app stays in a normal window.
  Button appearance and placement depend on the active window-manager theme.
- No changes to apt repositories or system libraries are performed.
- Runtime versions and libraries tested on Debian 13 x86_64. The maximize
  helper was tested against XFWM4 inside a virtual X11 display with two
  test windows: targeted maximize, native frame, restore, minimize and close.
  Real Fusilli desktop and Android USB mirroring on 4.1 still require testing.

LICENSE / LICENCIA
------------------
PhoneConnect launcher, packaging and PP4MNK integration: GPL-3.0-only.
Please credit PP4MNK for this integration when adapting or redistributing it.
The independently licensed upstream components keep their own licenses.
scrcpy: Apache-2.0, Copyright Genymobile and contributors.
FFmpeg: LGPL (upstream static build configuration), SDL: zlib license,
dav1d: BSD-2-Clause, libusb: LGPL-2.1-or-later.
ADB: Android Open Source Project / Google platform-tools.
See accompanying source and notices for independent components.
Engine release: https://github.com/Genymobile/scrcpy/releases/tag/v3.3.4
Source: https://github.com/Genymobile/scrcpy/tree/v3.3.4
Upstream build scripts: app/deps and release/build_linux.sh.
Android source: https://android.googlesource.com/platform/packages/modules/adb/
Platform-tools: https://developer.android.com/tools/releases/platform-tools
See SOURCES.txt for exact upstream versions and source location.
