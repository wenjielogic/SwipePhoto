# SwipePhoto para Android · 0.6.0

[English](https://github.com/wenjielogic/SwipePhoto/blob/main/README.md) · [简体中文](https://github.com/wenjielogic/SwipePhoto/blob/main/docs/README.zh-CN.md) · [Español](https://github.com/wenjielogic/SwipePhoto/blob/main/docs/README.es.md)

SwipePhoto 0.6.0 (código de versión 9) está disponible para Android 11 o posterior. Organiza fotos en el dispositivo en español, inglés o chino simplificado. Sin cuenta, anuncios ni compras dentro de la app.

**Gratis para uso personal y no comercial. Se prohíben la venta, la distribución de pago y la eliminación de la atribución sin autorización. Solo se publican el APK y la documentación, no el código fuente de la aplicación.**

## Descargar

- [GitHub · APK 0.6.0](https://github.com/wenjielogic/SwipePhoto/releases/download/v0.6.0/SwipePhoto-0.6.0.apk)
- [Lanzou · 1234](https://wwall.lanzn.com/b01gibclpg)

Código de Lanzou 1234. La versión del sitio alternativo está sin verificar. Descarga SwipePhoto-0.6.0.apk de GitHub y comprueba SHA256SUMS.txt.

## Novedades de 0.6.0

Desliza el dedo sobre una foto o un espacio vacío para clasificar una imagen. Mantén el dedo en la pantalla al terminar el gesto o mantén pulsado un botón de clasificación, incluido Más tarde. Tras medio segundo, la acción se repite hasta alcanzar un máximo de cinco fotos por segundo. Levanta el dedo para parar. Toca Deshacer para volver una foto atrás. Deslizar a la izquierda solo añade fotos a la lista de eliminación. Borrar los originales requiere confirmación.

## Instalar o actualizar

Descarga SwipePhoto-0.6.0.apk de los archivos de la versión. Ábrelo desde las descargas del navegador o el gestor de archivos y permite la instalación desde ese origen si Android lo solicita. Actualiza sobre la versión oficial anterior; no la desinstales primero. Los archivos Source code de GitHub contienen documentos de distribución, no un instalador ni el código de la app.

## Cuatro direcciones

Izquierda: dejar pendiente de eliminar; confirma el lote para enviar las fotos a la papelera del sistema. Derecha: conservar el original. Arriba: favorito dentro de la app, sin cambiar el favorito de la galería del sistema. Abajo: añadir a la cola privada persistente. Estar en cola no cifra, oculta ni elimina el original.

## Procesamiento privado por lotes

Toca Privado en la navegación inferior → Añadir fotos para abrir la cola pendiente y elige explícitamente cifrar y guardar un lote, hasta 100 fotos. Cada elemento completado recibe una copia cifrada en la app y un archivo de recuperación verificado en Download/私密相册. Revisa los elementos fallidos o interrumpidos; la cola permanece al reiniciar. Si caduca la autenticación, desbloquea y continúa.

## Eliminar originales por separado

Después de verificar las copias cifradas y los archivos de recuperación, confirma por separado la eliminación de los originales públicos. Android solicita eliminarlos permanentemente. Si cancelas, siguen visibles. Revisa aparte las copias en la nube, la papelera y otras ubicaciones. Es el álbum cifrado de SwipePhoto, no la Carpeta privada de Google Fotos ni un álbum privado del fabricante.

## Deshacer y consultar

Deshacer revierte decisiones locales recientes; no revierte una eliminación permanente ya realizada por el sistema. Toca Privado en la navegación inferior → Abrir álbum privado → Desbloquear álbum privado y verifica tu identidad en el teléfono para ver las fotos cifradas. Exportar a la galería guarda una foto verificada en Pictures/SwipePhoto y conserva la copia privada. Cambia el idioma en Ajustes → Idioma.

## Antes de desinstalar

En Ajustes → Protección al desinstalar y recuperación, verifica y guarda todas las fotos privadas. Conserva Download/私密相册 y una copia independiente en otro dispositivo. Los archivos .swpv guardados correctamente en la carpeta compartida normalmente sobreviven a la desinstalación; los datos internos de la app no. Desinstalar nunca restaura ni descifra automáticamente las fotos.

## Recuperar tras reinstalar

En Ajustes → Protección al desinstalar y recuperación, selecciona los archivos .swpv con el selector del sistema, introduce 123456 y verifica tu identidad en el teléfono. Después podrás verlos en el álbum privado o exportarlos a la galería. No se garantiza la recuperación de archivos ausentes, incompletos o dañados.

## Limitación de la contraseña

123456 es una contraseña fija y fácil de adivinar para los archivos de recuperación, distinta del bloqueo del teléfono. Solo dificulta la consulta casual. Un gestor de archivos puede ver los archivos cifrados; quien los obtenga y conozca la contraseña puede recuperar su contenido. No los borres. Perder el teléfono, restablecerlo o borrar la única copia puede causar pérdidas.

## Comunicar un problema

Escribe a ljj781325@gmail.com o abre un issue en GitHub. Incluye versión de la app, modelo, versión de Android, pasos y resultado real. No envíes fotos privadas, archivos .swpv, contraseñas, claves de firma ni registros sin ocultar información personal. Prueba primero con unas pocas fotos desechables.

## Links

- [Ayuda y recuperación](https://wenjielogic.github.io/SwipePhoto/android/es/support.html)
- [Política de privacidad](https://wenjielogic.github.io/SwipePhoto/android/es/privacy.html)
- [SHA-256](https://github.com/wenjielogic/SwipePhoto/releases/download/v0.6.0/SHA256SUMS.txt)
- [Release history](https://github.com/wenjielogic/SwipePhoto/releases)
- [iPhone / iOS information](https://wenjielogic.github.io/SwipePhoto/ios/es/index.html)

© 2026 Wenjie Lu. Android APK: `dev.local.swipephoto`, version `0.6.0`, version code `9`.
