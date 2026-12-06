# Tareas Casa

App web (PWA) para organizar las tareas de la casa entre Tatiane, Héctor y Lucas.

## Archivos
- index.html: la app completa
- firebase-config.js: aquí se pega la configuración de Firebase (sin ella funciona en modo local)
- manifest.json, sw.js, iconos: para instalarla en la pantalla de inicio del iPhone
- firestore.rules: reglas de la base de datos

## Puesta en marcha
1. Activa GitHub Pages: Settings > Pages > Deploy from a branch > main > / (root).
2. Sube los iconos icon-192.png, icon-512.png y apple-touch-icon.png al repositorio.
3. Crea un proyecto en https://console.firebase.google.com (plan Spark, gratis) y añade una app web.
4. Activa Firestore Database y pega el contenido de firestore.rules en la pestaña Reglas.
5. Copia la configuración de la app web en firebase-config.js.
6. En cada iPhone: abre el enlace en Safari > Compartir > Añadir a pantalla de inicio > abre desde el icono > elige tu nombre > Avisos > Activar notificaciones.

## Avisos
Los avisos aparecen dentro de la app y como notificación del móvil mientras la app está abierta o recién en segundo plano. Las notificaciones push con la app totalmente cerrada requieren un servidor (Firebase Cloud Messaging + Cloud Functions), que no está incluido.

## Seguridad
No hay contraseña: quien tenga el enlace y la configuración puede leer y escribir. No compartas el enlace fuera de la familia.
