<p align="center"><img src="fastlane/metadata/android/en-US/images/icon.png" alt="Ondara" width="128" height="128"></p>

<h1 align="center">Ondara</h1>

<p align="center">
  Tu música de YouTube Music en Android y Windows, sin anuncios.<br>
  <b>Castellano</b> · <a href="README.en.md">English</a>
</p>

<p align="center">
  <a href="https://github.com/Marietuno/Ondara/releases/latest/download/Ondara.apk"><b>⬇ Android (APK)</b></a> ·
  <a href="https://github.com/Marietuno/Ondara/releases/latest/download/Ondara-Desktop-Windows.zip"><b>⬇ Windows (ZIP)</b></a>
</p>

## Qué hace

- **Reproduce YouTube Music** con o sin cuenta, también vídeos.
- **Sin anuncios.**
- **Letras** con traducción y romanización.
- **Escuchar juntos** con otras personas en tiempo real.
- **Enviar a otros aparatos**: Google Cast, FCast, SONOS y DLNA.
- **Reconocer canciones** con Shazam.
- **Importar** copias y listas de otras apps y servicios.
- **Discord, Last.fm y ListenBrainz.**
- **Personalización** del reproductor, los fondos y las fuentes, con diseño Material 3 Expressive.
- **Se actualiza desde la propia app.**

## Instalar

**Android 7 o posterior**

1. Descarga [Ondara.apk](https://github.com/Marietuno/Ondara/releases/latest/download/Ondara.apk) y ábrelo.
2. Permite instalar desde esa app cuando Android lo pida.

**Windows 10 u 11, 64 bits**

1. Descarga [Ondara-Desktop-Windows.zip](https://github.com/Marietuno/Ondara/releases/latest/download/Ondara-Desktop-Windows.zip).
2. Descomprímelo entero en una carpeta y abre `Ondara.exe`.

Guías con más detalle, en inglés: [Android](docs/install/android.md) y [Windows](docs/install/windows.md). Todas las versiones están en
[Releases](https://github.com/Marietuno/Ondara/releases).

> [!WARNING]
> Usar Ondara para acceder a YouTube Music puede incumplir las condiciones de servicio de YouTube. La usas bajo tu responsabilidad.
> YouTube Music no está disponible en todos los países.

## ¿Un fallo o una idea?

Cuéntalo en [Issues](https://github.com/Marietuno/Ondara/issues), en castellano o en inglés, con tu versión y lo que estabas haciendo. Las vulnerabilidades, en privado:
[SECURITY.md](SECURITY.md).

## Compilar

La guía está en [docs/development.md](docs/development.md) (en inglés).

```sh
git clone --recurse-submodules https://github.com/Marietuno/Ondara.git
cd Ondara
./gradlew :androidApp:assembleDebug
```

## Autoría y licencia

Creador: **Mario Miras** ([@Marietuno](https://github.com/Marietuno)). Licencia [GPL-3.0](LICENSE): puedes usarla, cambiarla y compartirla si
conservas los avisos de autoría y publicas tus cambios con la misma licencia al distribuirlos.

[Política de privacidad](PRIVACY.md)

<sub>Ondara es una versión modificada de Metrolist. Créditos en [AUTHORS.md](AUTHORS.md). No está afiliada a YouTube ni a Google LLC; las marcas
pertenecen a sus dueños.</sub>
