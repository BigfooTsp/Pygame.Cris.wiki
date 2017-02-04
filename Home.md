# WIKI DE PYGAME.Cris:
Engine para juegos tipo RPG que desarrollo como práctica de python y pygame.  
Utilizo Python 3.4 y Pygame 1.9.2.

## Relación entre los módulos:
![Organigrama](https://github.com/BigfooTsp/Pygame.Cris/blob/master-GameDirector/utilidades/imagenes/Wiki/m%C3%B3dulos.gif?raw=true) 

##Módulos y objetos:  

[**juego.py**](https://github.com/BigfooTsp/Pygame.Cris/wiki/juego.py)  
Inicia el juego (instanciando objeto gamemanager) y el loop principal.  
Contiene el personaje (Player) principal.
* [juego.Juego()](https://github.com/BigfooTsp/Pygame.Cris/wiki/juego.Juego()) 
 
[**singleton.py**](https://github.com/BigfooTsp/Pygame.Cris/wiki/singleton.py)  
Aporta a Gamemanager el 'patrón singleton' que impide más de una instancia de este objeto a la vez.  
* [singleton.Singleton()](https://github.com/BigfooTsp/Pygame.Cris/wiki/singleton.Singleton())

[**gamemanager.py**](https://github.com/BigfooTsp/Pygame.Cris/wiki/gamestate.py)   
Gestiona el loop y los intercambios entre las diferentes pantallas del juego. 
* [gamemanager.GameManager()](https://github.com/BigfooTsp/Pygame.Cris/wiki/gamemanager.py#gamemanagergamemanager)

[**elementos.py**](https://github.com/BigfooTsp/Pygame.Cris/wiki/elementos.py)  
Incluye clases para definir los objetos y personajes del juego.
* [elementos.Elemento()](https://github.com/BigfooTsp/Pygame.Cris/wiki/elementos.Elemento())
* [elementos.Conducta()](https://github.com/BigfooTsp/Pygame.Cris/wiki/elementos.Conducta())

[**gamestate.py**](https://github.com/BigfooTsp/Pygame.Cris/wiki/gamestate.py)  
Lo necesario para representar una pantalla en juego.   
* [gamestate.GameState()](https://github.com/BigfooTsp/Pygame.Cris/wiki/gamestate.GameState())  

[**statebase.py**](https://github.com/BigfooTsp/Pygame.Cris/wiki/statebase.py)  
[**menustatebase.py**](https://github.com/BigfooTsp/Pygame.Cris/wiki/menustatebase.py)  

[**grupo_state.py**](https://github.com/BigfooTsp/Pygame.Cris/wiki/grupo_state.py)   
Contiene un grupo de elementos del juego que gestionará el state.
* [grupo_state.GrupoState()](https://github.com/BigfooTsp/Pygame.Cris/wiki/grupo_state.GrupoState())

[**escenario.py**](https://github.com/BigfooTsp/Pygame.Cris/wiki/escenario.py)  
Diseña mapa según los parámetros y la configuración indicada.   
Utilizo el programa TiledMaps para diseñarlos y editarlos desde el que se exporta un archivo JSON   
que será el que este módulo tendrá que interpretar.
* [escenario.Mapa()](https://github.com/BigfooTsp/Pygame.Cris/wiki/escenario.Mapa())
* [escenario.Tile()](https://github.com/BigfooTsp/Pygame.Cris/wiki/escenario.Tile())

[**scrolling.py**](https://github.com/BigfooTsp/Pygame.Cris/wiki/scrolling.py)  
Calcula la coordenada que indicará el punto superior izquierda de la cámara, que será la sección     
del mapa a representar en la pantalla.     
También calculará la posición en esta pantalla de los diferentes objetos y personaje, ya que habrá   
que distinguir entre una posición para el mapa (generalmente más grande que la pantalla) y otra   
relativa la posición indicada por una variable (scroll).
* [scrolling.Camara()](https://github.com/BigfooTsp/Pygame.Cris/wiki/scrolling.Camara())

[**utils.py**](https://github.com/BigfooTsp/Pygame.Cris/wiki/utils.py)   
Módulo que contiene diferentes funciones con utilidades varias para cortar imagenes, representar texto...
