[Inicio](../../README.es.md) · [English](../en/installation.md)

# Instalación

> Utmark se instala con **Utmark Launcher**. Las versiones del juego son todavía **experimentales**.

**Launcher 1.17.1 oficial** · El juego sigue en [Alfa 0.2.0-alpha.55](https://github.com/richardogcc/Utmark/releases/tag/game-v0.2.0-alpha.55).
Si ya tienes el Launcher, ábrelo y pulsa **Actualizar** si aparece. Desde la 1.2.0 se actualiza al abrirlo. Para ver el juego, elige **Alfa** en Ajustes.
Conserva una copia de tu mundo de la alpha.2 antes de pasarlo al formato 18.

Las versiones 1.0.0, 1.1.0 y 1.2.0-alpha.1 pueden necesitar una búsqueda manual y una pulsación de **Actualizar**. En macOS abre la aplicación instalada en una carpeta con permiso de escritura y conserva el nombre original.

El Launcher tiene una única versión oficial. Con conexión, verifica la firma y los archivos, se actualiza y se reinicia. Si la nueva versión se cierra durante el arranque, recupera la anterior. Puedes jugar sin conexión con el juego instalado. Los canales Estable, Beta, Alfa y Experimental solo afectan al juego.

El canal Experimental requiere una confirmación aparte. Esta entrega se ha ejecutado en Mac M4. Windows x64 se ha compilado desde el Mac y queda pendiente de prueba nativa.

**Partidas → Actualizar** crea una copia antes de convertir. Para volver a la alpha.2 conserva aparte el mundo nuevo y usa la copia del formato 17.

## Antes de descargar

Utmark solo se publica en la
[página de versiones de este repositorio](https://github.com/richardogcc/Utmark/releases). No instales copias de
otros sitios, por favor.

### Lo que sabemos de los requisitos

| | macOS | Windows |
|---|---|---|
| **Requisito técnico confirmado** | macOS 26 o posterior, en un Mac con Apple silicon compatible con Metal 4 | Windows 10 u 11, de 64 bits, con tarjeta gráfica y controlador compatibles con Vulkan 1.3 |
| **Hardware probado** | Apple M4 con 24 GB de memoria | Windows 11, AMD Ryzen 7 5700X y NVIDIA GeForce RTX 3060 Ti, con una versión de desarrollo anterior |
| **Sin verificar** | Otros Mac con Apple silicon | Windows 10 y cualquier otra configuración |

Los Mac con procesador Intel no son compatibles. No publicamos un hardware mínimo ni recomendado porque no hemos
probado suficientes ordenadores como para hacerlo con honestidad.

Linux y las consolas portátiles no son compatibles por ahora.

### Comprobar el archivo

Cada versión viene con un archivo `SHA256SUMS.txt`. Sirve para comprobar que lo que has descargado es exactamente
lo que publicamos. Es opcional, pero sencillo:

- **macOS**, en Terminal: `shasum -a 256 ` seguido del nombre del archivo.
- **Windows**, en PowerShell: `Get-FileHash ` seguido del nombre del archivo.

El número largo que obtengas tiene que coincidir con el de la lista.

## macOS

1. Descarga [Utmark-Launcher-macOS-arm64.dmg](https://github.com/richardogcc/Utmark/releases/download/launcher-v1.17.1/Utmark-Launcher-macOS-arm64.dmg) y ábrelo.
2. Arrastra Utmark Launcher sobre Aplicaciones.
3. Ábrelo desde Aplicaciones. La primera vez macOS se negará, y tendrás que permitirlo como se explica aquí abajo.
4. Sigue en [Instalar el juego](#instalar-el-juego).

### La primera vez en macOS

Apple no ha revisado esta versión (no está *notarizada*), así que macOS la detiene. Si la descargaste de nuestra página
de versiones y quieres abrirla:

1. Abre Utmark Launcher una vez y cierra el aviso. Si te ofrece trasladarlo a la papelera, no aceptes.
2. Abre **Ajustes del Sistema → Privacidad y seguridad** y baja hasta **Seguridad**.
3. Junto a la línea que habla de Utmark Launcher, elige **Abrir igualmente**. El botón aparece durante una hora, más o menos,
   después del paso 1.
4. Confirma con tu contraseña y elige abrirlo.

macOS lo recuerda, y a partir de entonces se abre como cualquier otra aplicación. Hacer clic con la tecla Control pulsada,
que servía en sistemas anteriores, ya no funciona. Apple lo explica en
[su página de soporte](https://support.apple.com/es-es/102445).

Estás dando permiso solo a esta aplicación. No hace falta desactivar ninguna protección del sistema, y te aconsejamos no
hacerlo.

## Windows

1. Descarga [Utmark-Launcher-Windows-x64.exe](https://github.com/richardogcc/Utmark/releases/download/launcher-v1.17.1/Utmark-Launcher-Windows-x64.exe) y ábrelo.
2. Elige el idioma y la carpeta. No pide permisos de administrador.
3. Abre Utmark Launcher y sigue en [Instalar el juego](#instalar-el-juego).

Puede que Windows muestre un aviso azul diciendo que protegió tu PC, porque el programa no está firmado. Si lo
descargaste de nuestra página de versiones, elige **Más información** y luego **Ejecutar de todas formas**.

Todavía no hemos podido probar ni el launcher ni esta versión en un ordenador con Windows. Puede que no arranquen. Si los pruebas, [cuéntanos cómo ha ido](https://github.com/richardogcc/Utmark/issues/new/choose).

Si el juego no arranca, actualiza primero el controlador de la tarjeta gráfica. Hay más ideas en
[Solución de problemas](troubleshooting.md).

## Instalar el juego

1. Pulsa **Ver las versiones alfa**. Utmark todavía no tiene una versión terminada, y el launcher pregunta antes de enseñarlas.
2. Mira la carpeta y el espacio que necesita. Puedes elegir otra carpeta.
3. Pulsa **Instalar**. El launcher descarga el juego, lo comprueba y lo deja en su sitio.
4. Pulsa **Jugar**.

Si descomprimiste la 0.1.0 a mano, después puedes borrar su carpeta: tus mundos están en otro sitio y la versión nueva los encuentra.

## Primer arranque

El juego se abre en el idioma de tu sistema si es inglés o español. Puedes cambiarlo cuando quieras en **Ajustes**,
donde también encontrarás el tamaño del texto, los subtítulos de los sonidos, los destellos suaves, el volumen, la
calidad gráfica y la asignación de teclas.

No hace falta crear ninguna cuenta.

## Dónde se guardan tus partidas

El juego guarda tus mundos en una carpeta propia, dentro de tu cuenta de usuario:

- **macOS:** `~/Library/Application Support/Utmark`. En el Finder, elige **Ir → Ir a la carpeta** y pega esa ruta.
- **Windows:** `%APPDATA%\Utmark`. Pega ese texto en la barra de direcciones del Explorador de archivos.

Dentro encontrarás `worlds`, con una
carpeta por cada mundo, y `logs`, con los registros que ayudan a entender un fallo.

## Copias de seguridad

1. Cierra el juego por completo.
2. Copia la carpeta `worlds` entera a otro sitio, por ejemplo un disco externo.

Para recuperar un mundo, cierra el juego y vuelve a poner su carpeta en `worlds`. No copies mundos con el juego
abierto: la copia podría quedar incompleta.

El juego guarda solo cada pocos minutos (puedes elegir la frecuencia en Ajustes) y también al salir.

## Actualizar

1. Abre Utmark Launcher. Cuando hay una versión nueva te lo dice, con sus novedades.
2. Copia tus mundos, si les tienes cariño: en **Ajustes → Herramientas**, **Copiar tus mundos**.
3. Pulsa el botón de actualizar. Tus mundos están en una carpeta aparte y no se tocan.
4. Al abrir un mundo de una versión anterior, el juego te avisa si hay que actualizarlo, te pregunta y hace antes
   una copia de seguridad.

El launcher guarda la versión anterior, para que puedas volver a ella, y también se pone al día a sí mismo.

Un mundo guardado con una versión más nueva no se abre en una más antigua. Las notas de cada versión dirán si es
compatible con los mundos anteriores.

## Desinstalar

En el launcher, elige **Ajustes → Herramientas → Desinstalar el juego**. Después quita el launcher como cualquier otro programa. Tus mundos se quedan en el ordenador hasta que elimines su carpeta.
