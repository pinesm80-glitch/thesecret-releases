# THE SECRET Vocal Chain — descargas / downloads

**ASTRO7K · THE SECRET**

[Español](#español) · [English](#english)

Este repositorio solo contiene las descargas oficiales. / This repository only holds the official downloads.

---

## Español

### Qué es

THE SECRET Vocal Chain es un plugin para grabar y producir voces. Es un rack modular: los 24 efectos, los cables, los buses y los presets viven dentro de un solo plugin. Tiene un modo **Mezcla** con la máxima calidad y un modo **Grabación** con latencia cero, para que el cantante se escuche sin retraso.

> **Es una versión beta.** Funciona completa, pero todavía puede tener detalles por pulir. Si encuentras algo, avísanos (ver abajo).

### Requisitos

- Windows 10 u 11 de 64 bits.
- Un DAW que cargue plugins VST3. Probado en FL Studio 2025.

### Descargar

1. Entra a [Releases](https://github.com/pinesm80-glitch/thesecret-releases/releases) y abre la versión más nueva.
2. En **Assets**, descarga `THE-SECRET-Vocal-Chain-…-Windows-Setup.exe`.

Descárgalo **solo desde esta página oficial**. Si alguien te lo pasa por otro lado, no lo uses.

### Si el navegador avisa sobre la descarga

Algunos navegadores marcan los archivos nuevos sin firma. Abre la lista de descargas, toca los tres puntos junto al archivo y elige **Conservar** (o **Conservar de todas formas**).

![El navegador pregunta si conservar la descarga](img/descarga-es.png)

### Comprobar el archivo (SHA-256)

Cada versión publica la huella SHA-256 del instalador, en las notas de la versión y en el archivo `.sha256`. Para comprobarla:

1. Abre PowerShell en la carpeta de Descargas.
2. Escribe (cambia el nombre si tu versión es otra):

   ```powershell
   Get-FileHash .\THE-SECRET-Vocal-Chain-1.0.0-beta.1-Windows-Setup.exe -Algorithm SHA256
   ```

3. El texto que aparece en **Hash** debe ser igual al publicado. Si no es igual, borra el archivo y descárgalo otra vez desde esta página.

### Instalar: el aviso de Windows

El instalador todavía **no tiene firma digital**, por eso Windows SmartScreen puede mostrar un aviso la primera vez.

1. En "Windows protegió su PC", toca **Más información**.

   ![Windows protegió su PC: tocar Más información](img/smartscreen-1-es.png)

2. Comprueba que el archivo sea el de THE SECRET y toca **Ejecutar de todas formas**.

   ![Tocar Ejecutar de todas formas](img/smartscreen-2-es.png)

3. Sigue los pasos del instalador. Cierra el DAW antes de instalar.

El plugin queda en `C:\Program Files\Common Files\VST3\`. En FL Studio: **Opciones > Administrar plugins > Buscar plugins**.

### Desinstalar

Usa **Configuración > Aplicaciones > Aplicaciones instaladas > THE SECRET Vocal Chain > Desinstalar**.

Tus presets propios, tus corazones y tus ajustes están en `Documentos\ASTRO7K\THE SECRET\`. El desinstalador pregunta antes de tocar esa carpeta y, si no dices que sí, la conserva. Instalar una versión nueva encima nunca la borra.

### Privacidad

El plugin no envía tus datos. Solo consulta una vez al día esta página para saber si hay una versión nueva, y eso se puede apagar en **Ayuda > Buscar actualizaciones una vez al día**. Nunca instala nada solo.

### Reportar un problema

Abre un aviso en la pestaña [Issues](https://github.com/pinesm80-glitch/thesecret-releases/issues). Cuenta qué hiciste, qué esperabas y qué pasó, y di tu versión de Windows y de tu DAW. Si puedes, adjunta el registro de `Documentos\ASTRO7K\THE SECRET\Logs\`.

---

## English

### What it is

THE SECRET Vocal Chain is a plugin for recording and producing vocals. It is a modular rack: the 24 effects, the cables, the buses and the presets live inside a single plugin. It has a **Mix** mode with the highest quality and a **Recording** mode with zero latency, so the singer hears themself without delay.

> **This is a beta.** It is complete, but it may still have rough edges. If you find something, let us know (see below).

### Requirements

- Windows 10 or 11, 64-bit.
- A DAW that loads VST3 plugins. Tested in FL Studio 2025.

### Download

1. Go to [Releases](https://github.com/pinesm80-glitch/thesecret-releases/releases) and open the newest version.
2. Under **Assets**, download `THE-SECRET-Vocal-Chain-…-Windows-Setup.exe`.

Download it **only from this official page**. If someone sends it to you from anywhere else, do not use it.

### If your browser warns about the download

Some browsers flag new unsigned files. Open the downloads list, click the three dots next to the file and choose **Keep** (or **Keep anyway**).

![The browser asks whether to keep the download](img/descarga-en.png)

### Check the file (SHA-256)

Every version publishes the SHA-256 fingerprint of the installer, in the release notes and in the `.sha256` file. To check it:

1. Open PowerShell in your Downloads folder.
2. Type (change the name if your version is different):

   ```powershell
   Get-FileHash .\THE-SECRET-Vocal-Chain-1.0.0-beta.1-Windows-Setup.exe -Algorithm SHA256
   ```

3. The text under **Hash** must match the published one. If it does not, delete the file and download it again from this page.

### Installing: the Windows warning

The installer has **no digital signature yet**, so Windows SmartScreen may show a warning the first time.

1. On "Windows protected your PC", click **More info**.

   ![Windows protected your PC: click More info](img/smartscreen-1-en.png)

2. Check that the file is the THE SECRET one and click **Run anyway**.

   ![Click Run anyway](img/smartscreen-2-en.png)

3. Follow the installer. Close your DAW before installing.

The plugin goes to `C:\Program Files\Common Files\VST3\`. In FL Studio: **Options > Manage plugins > Find plugins**.

### Uninstalling

Use **Settings > Apps > Installed apps > THE SECRET Vocal Chain > Uninstall**.

Your own presets, hearts and settings are in `Documents\ASTRO7K\THE SECRET\`. The uninstaller asks before touching that folder and keeps it unless you say yes. Installing a new version on top never deletes it.

### Privacy

The plugin does not send your data. It only checks this page once a day for a new version, and you can turn that off in **Help > Check for updates once a day**. It never installs anything by itself.

### Reporting a problem

Open an issue in the [Issues](https://github.com/pinesm80-glitch/thesecret-releases/issues) tab. Say what you did, what you expected and what happened, plus your Windows and DAW versions. If you can, attach the log from `Documents\ASTRO7K\THE SECRET\Logs\`.
