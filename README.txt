# NEXPLAY v1 — prototipo inicial

## Qué incluye
- Interfaz responsive con identidad negra y morado neón.
- Importación de archivos de audio locales.
- Almacenamiento de canciones en IndexedDB del navegador.
- Reproductor básico con anterior, siguiente, volumen y progreso.
- Manifest PWA y service worker para cachear la interfaz.
- Sin anuncios ni carga de canciones a un servidor.

## Cómo publicarlo gratis con GitHub Pages
1. Crea un repositorio público llamado `nexplay`.
2. Sube los cuatro archivos: `index.html`, `manifest.json`, `sw.js`, `icon.svg`.
3. En el repositorio abre Settings > Pages.
4. En Build and deployment selecciona Deploy from a branch.
5. Elige la rama `main` y la carpeta `/ (root)`, luego Save.
6. Espera a que GitHub Pages publique la dirección.

## Notas importantes
- El modo offline de la interfaz requiere abrir el sitio al menos una vez con conexión para que el service worker guarde los archivos.
- La música importada se almacena localmente en el navegador/dispositivo; no se sincroniza entre dispositivos ni se exporta automáticamente a la carpeta Música.
- Si borras los datos del navegador, puedes perder las canciones guardadas. Haz copias de seguridad de tus archivos originales.
- En Android, abre la URL publicada en Chrome y usa el menú ⋮ > Instalar aplicación o Añadir a pantalla de inicio.
- Para publicar en Google Play como app nativa se necesitará un proceso adicional. Esta primera versión es una PWA instalable.
- Usa únicamente audio propio, de dominio público o con licencia que permita descargarlo y reproducirlo.
- No incluye todavía generación de música con IA, cuentas, streaming de catálogo comercial ni sincronización en la nube.
