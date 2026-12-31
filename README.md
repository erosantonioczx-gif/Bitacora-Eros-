# BitácoraMed — Paquete APK (Capacitor + GitHub Actions) y PWA

Este paquete contiene la aplicación **BitácoraMed** 100% funcional offline (`www/index.html`) lista para:
1. **Compilar un `.apk` real para Android** gratis en la nube usando GitHub Actions (sin instalar Android Studio en una PC).
2. **Instalarla como app web (PWA)** desde Chrome en tu teléfono en 2 minutos.

---

## Opción 1: Obtener el archivo `.apk` instalable (GitHub Actions)

1. Crea una cuenta gratuita en [GitHub](https://github.com) si aún no tienes una.
2. Crea un **nuevo repositorio** llamado `BitacoraMed` (puede ser *Private* o *Public*).
3. Descomprime este `.zip` y **sube todo el contenido de la carpeta `BitacoraMed/`** a la raíz del repositorio (es decir, `package.json`, `capacitor.config.json`, la carpeta `www/`, `android-icons/` y la carpeta `.github/workflows/` deben quedar en el nivel principal del repo).
   - *Tip:* si subes archivos desde la web de GitHub, asegúrate de incluir la carpeta oculta `.github`. En PC/Mac usa **GitHub Desktop** o `git push` para que `.github` se suba sin problemas. Si prefieres subirlo desde el navegador del teléfono, crea manualmente el archivo `.github/workflows/build-apk.yml` pegando su contenido.
4. En tu repositorio, abre la pestaña **Actions**.
   - Verás ejecutarse el flujo **"Compilar APK de BitácoraMed"** (o dale a *Run workflow*).
   - Tarda unos **3 a 5 minutos**.
5. Cuando termine con palomita verde, entra a la ejecución y baja hasta **Artifacts** → descarga **`BitacoraMed-APK`**.
6. Descomprime el archivo descargado en tu teléfono (te dará `app-debug.apk`), tócalo para instalar y permite *"Instalar apps desconocidas"* cuando Android lo pida.

### Notas importantes en el APK
- Ya incluye los plugins `@capacitor/filesystem` y `@capacitor/share` conectados al botón de exportar **Word (.doc)**, **Excel/CSV**, **HTML imprimible** y **Respaldo JSON**, abriendo el menú nativo de Android para guardar o enviar por WhatsApp/Drive.
- El botón **PDF / Imprimir** intenta abrir el diálogo nativo de Android; si tu versión de WebView no lo abre, usa el botón **"HTML imprimible"**, ábrelo en Chrome y toca *Compartir → Imprimir → Guardar como PDF*.
- El ícono de la app (`android-icons/`) se aplica automáticamente al compilar el APK.

---

## Opción 2: Instalarla como PWA desde Chrome (sin compilar APK)

### Opción 2A — Netlify Drop (la más rápida, 1 minuto)
1. Entra a [app.netlify.com/drop](https://app.netlify.com/drop).
2. Arrastra únicamente la carpeta **`www/`** de este `.zip`.
3. Te dará una URL `https://...netlify.app`.
4. Ábrela en **Chrome** en tu teléfono → menú `⋮` → **Instalar aplicación** / **Agregar a la pantalla principal**.

### Opción 2B — GitHub Pages
1. En tu repositorio de GitHub ve a **Settings → Pages → Source: GitHub Actions**.
2. Ve a **Actions → "Publicar PWA en GitHub Pages" → Run workflow**.
3. Abre la URL generada en Chrome e instálala en la pantalla de inicio.

---

## ¿Prefieres conservar la versión exacta de la vista previa anterior?
Solo reemplaza el archivo `www/index.html` por tu archivo `bitacoramed.html` renombrado a **`index.html`** antes de subirlo a GitHub o Netlify.

## Migrar datos entre PWA y APK
El almacenamiento local (`localStorage` e `IndexedDB`) está aislado por app/URL. Antes de cambiar de versión, ve a **Ajustes → Respaldo completo → Exportar JSON** (incluye registros, tabla, texto del informe y **todas las fotos**) e impórtalo en la nueva instalación.

## Estructura del paquete
- `www/index.html` — Aplicación completa offline (Inicio, Bitácora, Fotos, Informe, Ajustes, Arial 12 pt)
- `www/manifest.json` y `www/sw.js` — Configuración PWA offline
- `www/icon-*.png` — Íconos de la app
- `android-icons/` — Íconos nativos Android para `mipmap-*`
- `package.json` y `capacitor.config.json` — Configuración Capacitor 6
- `.github/workflows/build-apk.yml` — Compilación automática del APK
- `.github/workflows/deploy-pwa.yml` — Despliegue opcional a GitHub Pages
