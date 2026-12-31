[Inicio](../../README.es.md) · [English](../en/multiplayer.md)

# Multijugador

> **Experimental.** Está en macOS y, desde la 0.2.0-alpha.2, también en Windows, y se puede jugar entre los dos. Se ha
> probado con varios jugadores conectados en un mismo Mac. Todavía no se ha comprobado con un ordenador con Windows,
> ni a fondo entre ordenadores distintos o por Internet.

## Cómo funciona

Una persona abre su mundo y las demás se unen. Todo el mundo juega en el mundo del **anfitrión**, y se guarda en su
ordenador. Cuando el anfitrión cierra el juego, la partida termina para todos.

De origen hay sitio para **ocho jugadores**, contando al anfitrión.

## Abrir tu mundo

1. En el menú principal elige **Jugar juntos** y escribe tu nombre.
2. Elige **Abrir una partida** y escoge el mundo.
3. Pausa con **Esc**. Verás la dirección que necesitan tus amigos, algo como `192.168.1.20:27015`.
4. Dásela.

La primera vez, el sistema puede preguntar si permites las conexiones. En Windows, permítelas en **redes privadas**.

## Unirse

1. Elige **Jugar juntos** y escribe tu nombre.
2. Selecciona una partida de la red local o haz doble clic para entrar. También puedes marcar favoritas.
3. Si no aparece, pon la dirección que te han dado en **Unirse a la dirección** y conecta. También sirve el nombre del ordenador, y `:27015` se puede omitir.

La isla del anfitrión se carga sola: no necesitas un mundo con la misma semilla.

Necesitas la **misma versión del juego** que el anfitrión y el mismo contenido. Si no coinciden, el juego te avisa.

El personaje está vinculado a la identidad de tu instalación. Usa `/nick Nombre` para cambiar el nombre.
Elige **Nuevo personaje** solo si quieres empezar otro. Conserva tu clave de identidad en privado.

La alpha.47 usa el protocolo 124 y el generador 23. El contenido de las plantas ha cambiado. Todos los jugadores y el servidor necesitan esta misma versión. Si el anfitrión usa mods, el juego enseña cuáles necesitas y qué podrán hacer sus scripts,
y pregunta antes de descargar nada. Van a un perfil aparte, así que tu selección se queda como estaba. Más en la [guía de mods](mods.md).

### Servidor dedicado y red local

El descubrimiento usa UDP 47778 en la red local. Puedes ocultar tu partida o usar `--no-lan-announce`.
La lista muestra partidas en curso. Los mundos guardados se quedan en el equipo que los aloja.

El servidor viene instalado con el juego. Desde la carpeta del juego en Windows abre PowerShell y ejecuta
`.\utmark_server.exe --content content --port 27015 --user-dir "$env:LOCALAPPDATA\Utmark-Prueba"`.
En Mac, desde la carpeta que contiene Utmark.app, usa
`./Utmark.app/Contents/MacOS/utmark_server --content Utmark.app/Contents/Resources/content --port 27015 --user-dir "$HOME/Utmark-Prueba"`.
Usa un directorio escribible aparte y detén el servidor antes de actualizar.

## Jugar desde casas distintas

En la misma red basta con la dirección del menú de pausa. Desde fuera, el anfitrión tiene que permitir la conexión en
su router: puerto **27015, UDP**, dirigido al ordenador que abre la partida. Cada router lo hace a su manera; busca en
su manual «redirección de puertos». Tus amigos necesitarán la dirección pública del anfitrión en lugar de la local.

Algunos proveedores de Internet no permiten este tipo de conexión. Utmark no ofrece servidores propios para
evitarlo.

## Jugar con seguridad

- Comparte tu dirección solo con gente de confianza, y nunca en un sitio público como una incidencia o un debate.
- Cierra el puerto del router cuando dejes de usarlo.
- El juego recuerda la identidad de cada mundo al que te unes. Si un día te avisa de que **ha cambiado**, no entres
  hasta que el anfitrión te confirme, por otra vía, que es correcto. La clave de su menú de pausa sirve para
  compararla.

## Qué se comparte

El terreno, las construcciones, los arcones, la hora y el tiempo son los mismos para todos. Cada jugador tiene su
propio morral, sus habilidades y sus necesidades. Si caes, solo tú puedes recoger lo que guarda tu túmulo.

El anfitrión decide algunas reglas, por ejemplo si se puede usar la pesca asistida.

## Cuando algo no funciona

| Mensaje | Qué hacer |
|---|---|
| Nadie responde en esa dirección | Revisa la dirección, que la partida esté abierta y el cortafuegos del ordenador del anfitrión |
| El anfitrión usa otra versión del juego | Necesitáis la misma versión |
| El anfitrión juega con otros paquetes de contenido | Usa los mismos paquetes que el anfitrión |
| La partida está llena | Espera a que salga alguien |
| Ese nombre pertenece a otro jugador | Elige otro nombre |
| Ya hay alguien jugando con ese nombre | Elige otro nombre, o espera un momento si se te acaba de cortar |
| Conexión inestable | Acércate al router todo lo que puedas o usa un cable |

Si no hay ninguna respuesta, revisa la dirección, el puerto y el cortafuegos del ordenador del anfitrión. Más en
[Solución de problemas](troubleshooting.md).
