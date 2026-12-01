# Tracker Rampa (Mecánica Clásica · UTP · Grupo 4)

App Android (WebView) para analizar videos del experimento de la rampa: calibración, marcado cuadro a cuadro, ajuste s = s0 + v0·t + ½·a·t², μk y exportación CSV.

## Obtener el APK sin instalar nada (GitHub Actions)
1. Crea un repositorio nuevo en GitHub y sube TODO el contenido de esta carpeta (incluida la carpeta oculta `.github`).
2. Ve a la pestaña **Actions** → "Compilar APK" (se ejecuta solo al subir; si no, botón **Run workflow**).
3. Cuando termine (~3-4 min), entra a la ejecución y descarga **TrackerRampa-APK** (zip con `app-debug.apk`).
4. Pasa el APK al celular e instálalo (permite "instalar apps de origen desconocido").

## Con Android Studio
Abrir esta carpeta → Build → Build APK(s). El APK queda en `app/build/outputs/apk/debug/`.

La app en sí está en `app/src/main/assets/index.html` (también funciona abriéndola en el navegador del celular).
