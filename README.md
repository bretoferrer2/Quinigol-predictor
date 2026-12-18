# Quinigol Predictor 2.0

Proyecto Android (WebView) y aplicación web/PWA para analizar una columna de seis partidos.

## Cambios de esta versión
- Proyecto Android Gradle completo: `settings.gradle`, `build.gradle`, `app/build.gradle`, manifiesto y actividad.
- `index.html` colocado en `app/src/main/assets`, ruta que utiliza la actividad Android.
- Guardado automático de los campos de la jornada en el almacenamiento local del dispositivo/navegador.
- Corregido el indicador de acertantes rivales: ya no resta un boleto adicional al total esperado.
- Conserva las tres fuentes (LAE, Real y Jugados), la importación manual de PDF y las estimaciones estadísticas.
- Workflow de GitHub Actions para compilar y publicar el APK debug como artefacto.

## Compilar el APK
Requisitos locales: JDK 17, Android SDK y Gradle 8.9 (o utilizar GitHub Actions).

```bash
gradle assembleDebug
```

El APK queda en `app/build/outputs/apk/debug/app-debug.apk`.

### Compilar con GitHub
1. Sube el contenido de esta carpeta a un repositorio GitHub.
2. Abre **Actions** y ejecuta **Build Android APK** (o haz un push a `main`/`master`).
3. Descarga el artefacto **Quinigol-Predictor-APK** de la ejecución terminada.

## Modelo y limitaciones
- Los porcentajes de LAE representan distribución de pronósticos/apuestas publicados, no probabilidades objetivas de resultado.
- La fuente Real se introduce manualmente; la aplicación no descarga cuotas ni resultados automáticamente.
- Los partidos y los goles de local/visitante se modelan como independientes; es una simplificación.
- La popularidad de una columna y los acertantes rivales son estimaciones basadas en la fuente Jugados y en la recaudación introducida.
- Los porcentajes de fondos de premios incluidos en el cálculo son supuestos orientativos del código original, no una confirmación de las reglas vigentes de cada jornada. Verifica siempre las bases y el escrutinio oficial de SELAE.
- El importador PDF carga PDF.js desde CDN y requiere conexión a Internet. La compatibilidad del lector puede variar según el PDF.
- El guardado local no sincroniza datos entre dispositivos. Borrar los datos del navegador/app puede eliminarlos.

Solo mayores de 18 años. Juega con responsabilidad.
