# Cómo compilar AURORA AI a APK

Este paquete ya contiene la estructura completa de Android (Gradle 8.9, Java 17, recursos XML y `AndroidManifest.xml` actualizado) lista para compilar.

> **Importante antes de compilar:** Abre `AURORA_AI/android/app/build.gradle.kts` y reemplaza `https://YOUR-SERVER.example.com` en `API_BASE_URL` por la dirección real donde desplegaste el backend (`AURORA_AI/backend/`).

---

## Opción 1: Compilar con Android Studio (Recomendada)
1. Descomprime este archivo ZIP.
2. Abre **Android Studio** y selecciona **Open** (Abrir).
3. Elige la carpeta `AURORA_AI/android/`.
4. Espera a que Android Studio descargue las dependencias y sincronice Gradle (si te pide crear `local.properties`, acepta automáticamente).
5. Ve al menú superior: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
6. El APK generado estará en:
   `AURORA_AI/android/app/build/outputs/apk/debug/app-debug.apk`

---

## Opción 2: Compilar en la nube sin instalar Android Studio (GitHub Actions)
1. Sube el contenido de este ZIP a un repositorio en **GitHub**.
2. Ve a la pestaña **Actions** en tu repositorio.
3. Ejecuta el flujo **Build Android APK** (también se ejecuta automáticamente al hacer `push` a `main`).
4. Cuando termine, descarga el archivo **`AURORA-AI-debug-apk`** desde la sección **Artifacts**.

---

## Opción 3: Compilar desde la línea de comandos (Gradle + JDK 17 + Android SDK)
```bash
cd AURORA_AI/android
gradle assembleDebug
```
El APK quedará en `app/build/outputs/apk/debug/app-debug.apk`.
