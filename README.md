# The-Dive-Minimax
 El Laberinto del Gato y el Ratón: Un Duelo de Inteligencias en Python
imulador en Python donde un gato usa el algoritmo Minimax para cazar a un ratón que se mueve al azar. El objetivo del gato es atrapar al ratón antes de que pasen los 15 turnos límite.

- Contenido del proyecto
• minimax_lab.py: Es el archivo principal que contiene todo el código del juego.
• Creación y actualización de un tablero de 4x4.
• Función de Distancia Manhattan para calcular los pasos.
• Lógica de Minimax para que el gato tome decisiones prediciendo el futuro.
• Sistema de validación para que no choquen contra las paredes.

- Cómo probarlo
Para ejecutar la simulación, solo abre tu terminal y corre el archivo:
python minimax_lab.py

A diferencia de un juego normal con controles, aquí es una simulación paso a paso. Solo tienes que presionar "Enter" cuando la consola te lo pida para avanzar al siguiente turno y ver cómo se actualiza el tablero.

El juego termina si ocurre una de estas dos cosas:
• El gato y el ratón están en la misma coordenada (Gana el gato).
• Se alcanzan los 15 turnos de simulación (Gana el ratón).

- Características
• Tablero dinámico: Se imprime y actualiza en la consola turno por turno.
• Validación de movimientos: Ninguno de los dos personajes puede salirse de la matriz gracias a las condiciones de los límites.
• Agente autonomo: El gato usa Minimax con una profundidad de 5 para evaluar su mejor camino.
• Entorno impredecible: El ratón toma decisiones estocásticas usando la librería random, haciendo que cada partida sea diferente.

- Dependencias
• Solo necesitas tener Python instalado. 
• No requiere instalar librerías externas, solo uso la librería estándar random.

- Posibles mejoras a futuro
• Añadir una opción para que el usuario pueda jugar interactuando con el teclado.
• Modificar el tamaño de la matriz para probar tableros más grandes.
• Agregar distintos niveles de dificultad cambiando la profundidad del Minimax.
