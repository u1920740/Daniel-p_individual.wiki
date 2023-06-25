## _I. Introucción_
Trabajo dedicado a la última parte individual del juego Memory en javascript.

## _II. Descripción del diseño_
El diseño ha sido bastante simple, he utilizado un contador de niveles para detectar cuando supramos un nivel para incrementar respectivamente la dificultad del juego para la siguiente partida, pudiendo hacer asi un registro de la cantidad de "fases" que superamos en cada partida.

## _III. Descripción de las partes má0s relevantes_
Boton reset: En el modo 2 hay un boton de reset que permite resetear la partida para que pueda jugar un nuevo jugador registrandose con su propio nombre y comenzando desde el principio (primera fase).

Cada vez que se supera un nivel, automaticamente aumenta la dificultad de la siguiente partida, en caso de no superarlo o salir al menú, la dificultad será la misma en volver a jugar.

## _IV. Conclusiones i problemas encontrados_
He trabajado por separado el Vue.js i el Phaser.io y están en 2 programas distintos sin unificar, he podido realizar todo lo que se pedía esceptuando el registro de ranking (básciamente por falta de tiempo, ya hice un registro de ranking de partidas en el trabajo en grupo Mirrorinth).
Por el resto, el objetivo en si no tiene excesiva dificultad, lo más dificil ha sido buscar las traducciones y pasar de Vue a Phaser. 