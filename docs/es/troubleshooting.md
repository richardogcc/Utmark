[Inicio](../../README.es.md) · [English](../en/troubleshooting.md)

# Solución de problemas

Esta guía crece con los casos que nos cuentan quienes juegan.

## El juego no arranca

- Comprueba que tu ordenador cumple los [requisitos](installation.md#lo-que-sabemos-de-los-requisitos).
- En macOS, la primera vez tienes que [permitirlo](installation.md#la-primera-vez-en-macos).
- En el launcher, elige **Ajustes → Herramientas → Verificar la instalación** y, si falta algo, **Reparar archivos**.
- En Windows, actualiza el controlador de la tarjeta gráfica.
- Reinicia el ordenador y prueba otra vez.

## Va lento

En **Ajustes → Pantalla**, prueba en este orden:

1. Baja la **escala de resolución**. Es lo que más ayuda.
2. Pon las sombras en bajo.
3. Quita los rayos de sol, el bloom y el sombreado de contacto.
4. Pon un **límite de fotogramas** si lo que te molesta es el calor o el ventilador.

Cierra otros programas pesados. Los primeros momentos en un mundo nuevo pueden ir más lentos mientras se prepara el
terreno.

## Se ve demasiado oscuro

Sube el **brillo nocturno** en Ajustes. Dentro del juego, una antorcha ayuda bastante.

## No hay sonido

Revisa los volúmenes en Ajustes: hay uno general y otros separados para ambiente, efectos, interfaz y música. Si el
sonido se va al cambiar de ventana, desactiva **Silenciar sin foco**.

## Las teclas no responden

- Haz clic dentro de la ventana del juego para devolverle el ratón.
- Mira en **Ajustes → Asignar teclas** si algo cambió. **Restaurar todas** lo deja como al principio.

## No encuentro lo que llevaba

Si caíste, está bajo un túmulo de piedras, señalado en el mapa. En multijugador, solo tú puedes abrir el tuyo.

## Mi mundo no se abre

No borres nada. Antes que nada, copia la carpeta de ese mundo en otro sitio.

- Si se guardó con una versión más nueva del juego, necesitas esa versión.
- Si se actualizó hace poco, usa el botón **Copias** de la lista de mundos para volver a la copia anterior.
- Los mundos borrados desde el menú van a una carpeta llamada `.trash`, dentro de `worlds`, y se pueden recuperar a mano.

Dónde están las carpetas se explica en [Instalación](installation.md#dónde-se-guardan-tus-partidas).

## No puedo unirme a una partida

Mira la tabla de [Multijugador](multiplayer.md#cuando-algo-no-funciona).

## El juego se ha cerrado solo

1. Ábrelo de nuevo. Los mundos se guardan cada pocos minutos, así que deberías perder poco.
2. En la carpeta `logs` encontrarás `game.log`, `game.previous.log` y, si el juego se cortó, un archivo que empieza por
   `cut-short`.
3. [Abre un informe de cierre](https://github.com/richardogcc/Utmark/issues/new/choose) y cuenta qué estabas haciendo.

**Lee los registros antes de compartirlos.** Quita nombres, direcciones, rutas de carpetas que incluyan tu nombre de
usuario y cualquier otra cosa que no quieras hacer pública.
