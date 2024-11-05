
La implementación de "Can't Stop" se basa en clases que representan los diferentes componentes del juego. Aquí detallamos cada una:

## 6.1 Clase Juego
Gestiona la configuración y el flujo de la partida, incluyendo la inicialización del tablero y el control de turnos.

## 6.2 Clase Dados
Permite lanzar los dados y formar las combinaciones para cada turno. Incluye métodos como mostrarDados() y elegirParejas() para gestionar las tiradas.

## 6.3 Clase Fichas
Define la gestión de las fichas y colores de cada jugador. Su método elegirColores() permite a los jugadores seleccionar sus colores y verificar la disponibilidad.

## 6.4 Clase Jugadores
Contiene la información de cada jugador y el control de sus turnos, incluyendo métodos para dar la bienvenida a los jugadores (bienvenida()) y gestionar la colocación de fichas (ponerFicha()).

## 6.5 Clase Tablero
Define el tablero de juego, con un vector tridimensional para representar cada columna y los espacios de fichas en cada una. Los métodos definirTablero() e imprimirTablero() permiten la configuración e impresión del estado actual del tablero.