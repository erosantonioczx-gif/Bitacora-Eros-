# BitácoraMed v2 — Bitácora Clínica e Informe Final (IMP)

Aplicación offline (PWA + APK Android vía Capacitor 6) para el Internado Médico de Pregrado.

## Qué incluye la v2
- **Base original preservada**: perfil personalizado, bitácora de atenciones, fotos comprimidas en IndexedDB, tabla mensual editable, secciones del Informe Final (`2.2`–`2.6`, `3`, `4`, `5`, `6`, `8`), exportación a Word (`.doc` Arial 12 pt), PDF/Imprimir, HTML imprimible, CSV/Excel y respaldo completo en JSON (incluye fotos, turnos, permutas y auditorías NOM-004).
- **Catálogo ampliado a 520 códigos CIE-10** (los 67 originales + 453 códigos clínicos frecuentes de atención primaria y hospital general) con buscador/explorador en vivo.
- **Bloqueo con PIN (4–6 dígitos)** opcional, con hash SHA-256 (compatible también en `file://` y WebView de Android).
- **Turnos y Guardias (`G`, `PG`, `N`, `D`, `V`, `C`)**: calendario mensual interactivo, generador automático de guardias (`ABC`, `ABCD`, `1×3`, `1×4`), resumen de horas, **permutas** y exportación **`.ics`** compatible con Google Calendar y calendario de Android.
- **Checklist NOM-004-SSA3-2012**: auditorías de expediente clínico por tipo de documento (Historia clínica, Nota de evolución, Referencia/traslado, Interconsulta, Pre/Postoperatoria, Egreso, Consentimiento informado, Hoja de urgencias, Receta médica y criterios transversales).
- **Escalas y Calculadoras Clínicas**: Apgar, Silverman-Anderson, CHA₂DS₂-VASc y Wells (TVP y TEP), con botón para copiar o enviar a una nota de atención.
- **Auto-redacción 2.2–2.4** del Informe Final desde tus registros y fotos reales.
- **Gráficas SVG offline** (sin internet ni librerías externas): barras apiladas mensuales, dona Intramural/Extramural, primera vs subsecuente, distribución por tipo, top CIE-10 y resumen mensual de turnos.
- **Compatibilidad Capacitor / Android**: `viewport-fit=cover`, `safe-area-inset-*`, Service Worker solo en HTTP(S), exportación nativa con `@capacitor/filesystem` + `@capacitor/share`.

## Cómo actualizar tu repositorio en GitHub (`Bitacora-Eros-`)
1. Sube el contenido de este ZIP reemplazando los archivos existentes en la rama `main` (incluyendo `www/index.html`, `www/sw.js`, `www/manifest.json`, `www/icon-*.png`, `package.json`, `capacitor.config.json`, `resources/icon.png`, `android-icons/` y `.github/workflows/`).
2. Ve a **Actions** en GitHub:
   - **Desplegar PWA en GitHub Pages** actualizará automáticamente tu web app.
   - **Compilar APK de BitácoraMed** generará el artefacto `BitacoraMed-v2-APK` descargable para instalar en Android.

## Respaldo antes de actualizar
Si ya tienes datos guardados en la v1, usa **Ajustes → Exportar JSON** antes de instalar o limpiar caché, y luego **Importar JSON** en la v2. La v2 lee directamente tus claves `bm_profile`, `bm_records`, `bm_report` y la base IndexedDB `BitacoraMedDB`, conservando tus registros y fotos existentes.
