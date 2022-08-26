## Vistazo general

![launcher_gif_320](https://user-images.githubusercontent.com/111393321/186830662-6a3eb050-b8ab-48b1-b5b3-f1a391e8eac6.gif)

El objetivo del launcher es agrupar todos los juegos desarrollados bajo una misma interfaz de fácil manejo y que nos permita configurar los métodos de ejecución de cada uno.

Su uso será exclusivamente para los eventos de la Play Jam y lo que queremos lograr con esto es que las personas puedan pasar a jugar los juegos y que estos se ejecuten en cadena, uno tras otro, a medida que la partida termina. Buscamos modos de juegos dinámicos, simples de entender, simples de jugar, pero difíciles de dominar. Los juegos de los 80 o los arcade son un excelente ejemplo de a que apuntamos.

## Como funciona

El launcher busca un subdirectorio llamado _.games_ (si no lo tiene, lo crea la primera vez) y dentro de el busca los juegos que siguen un **patrón determinado**:

![image](https://user-images.githubusercontent.com/111393321/186831151-47daa090-da58-4201-9604-5cfbc8d4b6e8.png)

Dá un aviso al usuario si el directorio está vacío:

![image](https://user-images.githubusercontent.com/111393321/186831075-4cd042c7-c591-499f-b4d9-83dde0695e1d.png)

Los juegos deben tener la siguiente estructura:

1. Carpeta contenedora.
2. Ejecutable _.exe_.
3. Imagen _cover.png_

![image](https://user-images.githubusercontent.com/111393321/186832067-a78fa12c-ab59-47a8-b9d5-79cfbddc81b6.png)

# Ejecutando el launcher

![image](https://user-images.githubusercontent.com/111393321/186832661-dc9d1a19-adea-4c92-a806-db1970c5e38e.png)

El launcher posee diferentes partes:

1. Nombre del jugador y las vidas asignadas a esa partida.
2. Leaderboard, con el _TOP 10_ de los jugadores de la ejecución actual.
3. Listado de juegos reconocidos por el launcher.

# Ciclo de una partida

1. El jugador XXX introduce su nombre. Automáticamente, se le asignan vidas.
2. Se ejecuta un juego que el jugador seleccione o al azar, dependiendo la configuración.
3. Si el jugador pierde, el juego se cierra y se le resta 1 vida. [**Continúa en punto #5**]
4. Si el jugador gana, el juego se cierra y se le suman puntos (también configurable). [**Continúa en punto #5**]
5. Si el jugador se queda sin vidas, volvemos al **punto #1**. Caso contrario, sigue jugando indefinidamente.






