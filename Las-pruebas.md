## Los enemigos
- **Robot normal**: Estos son los robots que salen de los spawners, tiene 3 vidas así que después de dispararlos 3 veces, mueren. El material de su cuerpo da luz.
- **Robot fuerte**: Estos son los robots que tienen 10 vidas, así que son muy difíciles para matar, y es mejor guardar tus balas para otra cosas como el spawner. La mejor idea es intentar de evitar (o huir de) estos robots. El material de su cuerpo es más negro, se ve más como una capa de protección.
- **Spawner**: Esto no es un enemigo directo, pero va poniendo robots en el mundo cada x segundos. Los segundos dependen de cuanto ha avanzado el jugador. El spawner puede ser destruido, el primer spawner tiene 3 vidas. Pero cuanto más avanza el jugador, más vidas tendrá el spawner. Así que no es una idea inteligente usar las balas de arma todo el tiempo.

## Los objetos especiales
El jugador tiene que recorrer unas salas y recoger algunas cosas. Esas cosas pueden ser:
- **Tarjetas**: Son tarjetas de entrada, se usa para abrir las puertas para seguir avanzando a las próximas salas y espacios del nivel.
- **Chips**: Son los chips que tiene que colectar el jugador para ganar el juego, es la misión del jugador colectarlos todos porque contienen información importante sobre la fábrica de robots.
- **Munición**: Son balas para el arma del jugador.

Es muy importante recorrer con mucha atención todos los espacios y salas, porque hay tarjetas, chips y munición en todos lados. Si por ejemplo el jugador pierde un chip, tendrá que regresar para buscarlo.

También hay objetos con que el jugador (y los robots) puede(n) interactuar. Son cubos grandes y al dispararlos se mueven, el jugador necesitará moverlos para pasar a ciertas partes, o para interrumpir el camino de los robots.

## Los niveles
### Sala 1
El jugador empieza en un espacio justo antes de la sala de inicio. Cuando abre la puerta y entra la sala, a su izquierda hay un robot spawner. Cuando camina un poco más, a su derecha hay otro espacio con un robot más fuerte que los robots del spawner. También hay una puerta que va a la próxima sala, pero el jugador no podrá entrar si no ha encontrado la tarjeta de entrada. La tarjeta se encuentra atrás la puerta en el espacio con el robot más fuerte. Para entrar a ese espacio, tiene que mover los cubos grandes disparándolos. En ese espacio también hay un chip.

### Sala 2
Después de recoger la tarjeta en la sala anterior, el jugador puede entrar a un pasillo que termina en un espacio más grande. Hay munición en el pasillo y la sala, además hay un chip en el pasillo que está un poco escondido por la pared derecha. En la sala, a la izquierda, hay otra vez un robot más fuerte vigilando la tarjeta de entrada. Ahí también hay cubos grandes, que pueden ser útil para interrumpirle el camino al robot fuerte.

Ahora el juego se vuelve un poco más complicado. El jugador podría pensar que esa tarjeta es para la puerta que ha visto cuando entro en la sala (justo frente al jugador). Pero no es así, el jugador tiene que irse al espacio que esta a la derecha cuando entras la sala, pero con cuidado porque ahí hay un spawner de robots también. Ahí hay otro espacio con una puerta, detrás de esa puerta hay otra tarjeta de entrada y otro chip.

### Pasillo
Después de abrir la puerta principal de la sala 2, entrarás en un pasillo donde está caminando un robot fuerte. A la derecha hay un chip, a la izquierda hay la próxima sala y munición. La idea aquí es dejar que el robot pasa y va caminando a la izquierda. El jugador entra y corre a la derecha para recoger el chip, después se esconde detrás de la puerta. Cuando el robot hace otra vuelta, y da la espalda al jugador, el jugador puede correr hacia la entrada de la sala 2, otra vez esconderse ahí asta que el robot pasa, y después irse a la entrada de la sala 3. Por supuesto esta es la idea optimal, hay otras formas de hacerlo.

### Sala 3
Esta es la última sala, hay un muchos objetos para esconderse detrás, y dos chips. El spawner va superrápido, así que es mejor destruir el spawner antes de empezar a buscar los chips. Uno de los chips está escondido detrás de unos cubos grandes, así que otra vez el jugador tendrá que moverlos con cuidado. Después, el jugador podrá salir de la última puerta del juego.