### Flujo ‘Empezar juego’
1. Pulsar play
2. Definir número de caracteres a utilizar
3. Selección de caracteres en paralelo 
4. Compra de munición en paralelo
5. (Opcional) Selección del mapa
6. Comienzo de la partida

### Flujo ‘Ronda’ – 2 topos
1. Empieza la Ronda n
2. Se selecciona un topo aleatorio del jugador 1
3. Jugador 1 hace su turno
4. Se selecciona un topo aleatorio del jugador 2
5. Jugador 2 hace su turno
6. Se selecciona un topo aleatorio del jugador 1 que no ha sido seleccionado en esta ronda
6. Jugador 1 hace su turno
7. Se selecciona un topo aleatorio del jugador 2 que no ha sido seleccionado en esta ronda
8. Jugador 2 hace su turno
9. Acaba la Ronda n
10. Caída de ítems o desastre natural
11. Empieza la Ronda n + 1

### Flujo ‘Turno’
1. Se inicializa el temporizador a n segundos
2. El jugador realiza una o más de las siguientes acciones:
3. Salta turno – acaba el turno
4. Se mueve
5. Ataca – acaba el turno
5.1. Puede mirar el inventario para cambiar el arma por defecto
6. Si el temporizador acaba se ‘Salta turno’

### Diagrama de Clases (Provisional)
![](https://i.imgur.com/mBJ2skK.jpg)