[Inicio](../../README.es.md) · [English](../en/installation.md)

# Instalación

> Todavía no hay una versión pública de Utmark. Esta guía describe cómo funcionará, para que todo esté listo
> cuando llegue el día. Si algo cambia con la primera versión, lo que valga será lo que digan sus notas.

## Antes de descargar

Utmark solo se publicará en la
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

Cada versión vendrá con un archivo `SHA256SUMS.txt`. Sirve para comprobar que lo que has descargado es exactamente
lo que publicamos. Es opcional, pero sencillo:

- **macOS**, en Terminal: `shasum -a 256 ` seguido del nombre del archivo.
- **Windows**, en PowerShell: `Get-FileHash ` seguido del nombre del archivo.

El número largo que obtengas tiene que coincidir con el de la lista.

## macOS

1. Descarga el archivo que termina en `macOS-arm64.zip`.
2. Haz doble clic en él para descomprimirlo.
3. Mueve Utmark a la carpeta que prefieras, por ejemplo Aplicaciones.
4. Ábrelo.

macOS comprueba las aplicaciones descargadas de Internet. Las notas de cada versión dirán si debes esperar un aviso
y qué hacer. No desactives la protección de tu sistema para abrir el juego.

## Windows

1. Descarga el archivo que termina en `Windows-x64.zip`.
2. Haz clic derecho en él y elige **Extraer todo**. No ejecutes el juego desde dentro del archivo comprimido.
3. Abre la carpeta nueva e inicia Utmark.

Si el juego no arranca, actualiza primero el controlador de la tarjeta gráfica. Hay más ideas en
[Solución de problemas](troubleshooting.md).

## Primer arranque

El juego se abre en el idioma de tu sistema si es inglés o español. Puedes cambiarlo cuando quieras en **Ajustes**,
donde también encontrarás el tamaño del texto, los subtítulos de los sonidos, los destellos suaves, el volumen, la
calidad gráfica y la asignación de teclas.

No hace falta crear ninguna cuenta.

## Dónde se guardan tus partidas

El juego guarda tus mundos en una carpeta propia, dentro de tu cuenta de usuario:

- **macOS:** dentro de `~/Library/Application Support/`. En el Finder, elige **Ir → Ir a la carpeta** y pega esa ruta.
- **Windows:** dentro de `%APPDATA%`. Pega ese texto en la barra de direcciones del Explorador de archivos.

El nombre exacto de la carpeta se confirmará con la primera versión pública. Dentro encontrarás `worlds`, con una
carpeta por cada mundo, y `logs`, con los registros que ayudan a entender un fallo.

## Copias de seguridad

1. Cierra el juego por completo.
2. Copia la carpeta `worlds` entera a otro sitio, por ejemplo un disco externo.

Para recuperar un mundo, cierra el juego y vuelve a poner su carpeta en `worlds`. No copies mundos con el juego
abierto: la copia podría quedar incompleta.

El juego guarda solo cada pocos minutos (puedes elegir la frecuencia en Ajustes) y también al salir.

## Actualizar

1. Cierra el juego y haz una copia de tus mundos.
2. Descarga la versión nueva y sustituye la antigua. Tus mundos están en una carpeta aparte y no se tocan.
3. Al abrir un mundo de una versión anterior, el juego te avisa si hay que actualizarlo, te pregunta y hace antes
   una copia de seguridad.

Un mundo guardado con una versión más nueva no se abre en una más antigua. Las notas de cada versión dirán si es
compatible con los mundos anteriores.

## Desinstalar

Borra el juego. Tus mundos se quedan en el ordenador hasta que elimines su carpeta.
