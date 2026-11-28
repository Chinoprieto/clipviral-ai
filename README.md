# ClipViral AI

Primera versión independiente, en español y adaptable a móviles.

## Qué incluye
- Selección de archivos de video desde iPhone o computadora.
- Vista previa, selección manual de inicio y final.
- Formatos vertical 9:16, cuadrado 1:1 y horizontal 16:9.
- Ajuste de imagen para rellenar o mostrar el video completo.
- Texto/subtítulo manual superpuesto.
- Exportación local usando MediaRecorder cuando el navegador lo admite.
- Compartir el archivo mediante el menú nativo del dispositivo.
- No requiere cuentas, login, suscripciones ni API keys.

## Limitaciones honestas de esta versión
- No incluye detección automática de momentos virales con IA ni transcripción automática. Eso requiere integrar un modelo de IA/transcripción.
- Los enlaces de YouTube y Twitch se validan como referencia, pero no se descargan. Importa videos propios o con permiso.
- El formato exportado depende del navegador: MP4 si MediaRecorder lo admite; en otros navegadores puede ser WebM.
- La captura de audio depende de las capacidades del navegador. En algunos iPhone puede exportarse solo el video.
- El procesamiento ocurre localmente y puede consumir mucha memoria/batería. Empieza con videos cortos (menos de 1 minuto) y 720p.
- Compartir abre el menú del sistema; no publica automáticamente en redes sociales.

## Probar
Abre `index.html` en un servidor web HTTPS. Algunas funciones multimedia no funcionan correctamente al abrir el archivo directamente desde Files.

## Publicar gratis desde iPhone
1. Crea una cuenta gratuita en GitHub.
2. Crea un repositorio público nuevo llamado `clipviral-ai`.
3. Descomprime `ClipViral_AI.zip` en la app Archivos.
4. En GitHub, abre el repositorio y usa **Add file > Upload files** para subir `index.html` y `README.md`.
5. En Settings > Pages, configura Deploy from a branch, selecciona `main` y `/ (root)`.
6. Espera a que GitHub Pages publique el sitio. La URL será parecida a `https://TU-USUARIO.github.io/clipviral-ai/`.

También puedes usar un proveedor de hosting estático gratuito compatible con archivos HTML. Los planes y límites pueden cambiar.

## Privacidad
Los archivos de video se procesan en el navegador y no se envían intencionalmente a un servidor. El alojamiento estático solo sirve los archivos de la página.
