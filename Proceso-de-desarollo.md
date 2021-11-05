Para hacer el mundo he usado contenido adicional:

https://www.unrealengine.com/marketplace/en-US/product/modular-scifi-season-2-starter-bundle

Ahora voy a explicar los commits más importantes (aunque no se ve por este github)

**Fri Oct 15 - add AI character**: En este paso, hice el "EnemyController" y el "EnemyCharacter", seguí este tutorial: https://www.vikram.codes/blog/ai/01-basic-navigation. En este momento puedo poner un EnemyCharacter en el mundo, poner unos TargetPoints y el enemigo ira al azar a los TargetPoints.

**Sat Oct 16 - make AI follow player or random**: En este commit seguí más partes del tutorial para que el AI va siguiendo el jugador si lo ve. Pero, en vez de usar la manera de detectar un enemigo del tutorial, usé el "AI Perception", que es menos complicado, ya que es una herramienta incorporada en UE4. También no tenía que implementar el "it behaviour" del tutorial.

**Sat Oct 16 - Enemies take lives from player, player recovers**: Aquí implementé cuando el robot toca el jugador, pierde una vida, después sigue dañando al jugador cada x segundos. Lo hice con un CollisionBox que es un poco más grande que lo del enemigo, para hacerlo un poco más difícil para el jugador. También puse un delay en el jugador para que cada x segundos el player recupera una vida si no tiene todas sus vidas.

**Sat Oct 16 - Make vision go dark when losing lives**: Para mostrar que el jugador está perdiendo vida, hice que su visión tiene que volverse más oscuro, como se va a perder conciencia. Eso lo hice con la cámara del jugador, cada vez que las vidas del jugador cambian, hay una función en la cámara que cambia la visión dependiendo de las vidas del jugador. La cámara pone su ColorTint más oscuro, hasta que sea negro si se muere el jugador.

**Sat Oct 16 - Add amo packages**: Esto es un commit muy simple, hice un BluePrint que se ve como munición, en tocarlo, la munición del jugador sube.

**Sat Oct 16 - Player can kill robot**: Para esto el robot tiene que reaccionar cuando le toca una bala del jugador, los robots normales tienen 3 vidas. Cuando ya no tiene vidas el robot se destruye.

**Sat Oct 16 - Add destroyable robot spawner**: Muy simple, el spawner tiene que tomar daño cuando le toca una bala del jugador.

**Sat Oct 16 - Player can't shoot if no amo**: También muy simple, deja de lanzar balas si el jugador ya no tiene munición.

**Sat Oct 16 - Doors that only open if player has card**: Esto es necesario para hacer que el jugador solo puede avanzar cuando tiene una tarjeta de entrada. Cuando el jugador se acerca a la puerta, diminuye la cantidad de tarjetas que tiene el jugador.

**Sun Oct 17 - Add chip collecting logic**: Algo muy sencillo, recoger un chip tiene que incrementar la cantidad de chips que tiene el player. Al fin del juego tiene que tener todos los chips que hay.

**Sun Oct 17 - Spawn more as level advances, specify rooms per robot**: Esto lo hice con un event dispatcher, cuando el jugador recoge una tarjeta, llama una función en el game mode. Hice un event binding en el spawner, para que cuando el jugador recoge una tarjeta, el delay entro el poner de los robots en el mundo será menos. Esto al principio era un poco más complicado, porque no sabía cuál era la mejor manera de hacerlo.

**Sun Oct 17 - Robots of same spawner call other robots**: Esta lógica decidí de ponerla en el spawner, todos los robots del mismo spawner se pueden avisar entre ellos. El spawner tiene una lista de los robots, el robot tiene una referencia del spawner, cuando el robot ve el jugador, le avisa al spawner, quien le avisa a los demás robots.

**Mon Oct 18 - fix: Add room, fix spawner and robot communication errors**: Esto era un fix para cuando un spawner está destruido, o un robot, que no salen errores. Cuando un robot está destruido, tiene que borrarse de la lista de robots del spawner. Cuando un spawner está destruido, robots ya no pueden llamar otros robots.

**Tue Oct 19 - Add comments, add new room**: Algo trivial.

**Wed Oct 20 - Add final room**: Añadir la última sala.

** Fri Oct 22- Final fixes**: Había algunos problemas con recoger de los objetos, así que tenía que añadir collisionBoxes que son más grandes que los objetos para que seguramente el jugador puede recogerlo. Después hice más correcciones pequeñas.