# Retro Camera — Android prototype

This repository contains the first navigable Android prototype of Retro Camera.

## What works in this version

- Home screen with shortcuts to the main sections.
- Bottom navigation between **Início**, **Câmera**, **Fotos** and **Ajustes**.
- Camera screen mock-up with selectable visual profiles (35mm, CCD, VHS and Instant).
- Effect-intensity slider and a clearly labelled demonstrative shutter action.
- Empty photo-library state with a shortcut back to the camera.
- Settings screen with the current privacy and development notes.

## What is not implemented yet

This is a UI/navigation prototype, not a finished camera app. The camera preview is illustrative: it does not open the phone camera, capture an image, apply GPU effects, save photos, record video or export media. Those features require the CameraX and image-processing implementation in later milestones.

## Requirements

- Windows 10/11 64-bit (or another supported desktop OS).
- Android Studio.
- JDK 17.
- Android SDK Platform 35 or newer.
- Gradle 8.13 (the project is configured for this Gradle version).

## Open in Android Studio

1. Download and extract this repository to a normal folder, for example `C:\dev\retro-camera`.
2. Open Android Studio and choose **Open**.
3. Select the `retro-camera` project folder (the folder containing `settings.gradle.kts`).
4. Let Gradle sync finish, then select the `app` run configuration and press **Run**.
5. Use an Android emulator or connect an Android phone with USB debugging enabled.

If Android Studio says it cannot find Gradle or the wrapper, make sure the Gradle distribution configured in `gradle/wrapper/gradle-wrapper.properties` can be downloaded. The wrapper scripts and wrapper JAR are not bundled in this source archive; Android Studio can also use a locally installed Gradle 8.13 distribution.

## Gerar APK pelo GitHub (sem Android Studio no seu celular)

O repositório inclui o workflow `.github/workflows/android-apk.yml`. Depois de enviar os arquivos para o GitHub:

1. Abra a aba **Actions** do repositório.
2. Entre na execução chamada **Build Retro Camera APK** iniciada pelo seu envio de código.
3. Confira se a etapa terminou com sucesso.
4. Na área **Artifacts**, baixe `retro-camera-debug-apk`.
5. Extraia o arquivo baixado: dentro dele estará `app-debug.apk`, que pode ser instalado em um aparelho Android.

O APK só será publicado se a compilação passar. Se a execução ficar vermelha, abra o log da etapa **Gerar APK de depuração**: ele mostra o erro concreto que ainda precisa ser corrigido.

## Build from a terminal

From the project root, with Gradle 8.13 and JDK 17 available:

```bash
gradle :app:assembleDebug
gradle :shared:allTests
```

The debug APK is generated at:

```text
app/build/outputs/apk/debug/app-debug.apk
```

## Project structure

```text
retro-camera/
├── app/                    # Android application and Jetpack Compose screens
├── shared/                 # Kotlin Multiplatform domain foundation
├── gradle/                 # Gradle version catalog and wrapper properties
├── documentation/          # Architecture decisions and roadmap
├── assets/                 # Camera-profile notes and resources
└── tools/                  # Development notes
```

## Privacy principle

The intended product behavior is local-first: user photos should remain on the device by default, and edits should be non-destructive so the original image is preserved.
