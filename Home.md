# WIKI DE PYGAME.Cris:
Engine para juegos tipo RPG que desarrollo como práctica de python y pygame.  
Utilizo Python 3.4 y Pygame 1.9.2.

[Aquí imagen del organigrama]  
##Módulos:  
### juego.py
Inicia el juego (instanciando objeto gamemanager) y el loop principal.  
Contiene el personaje (Player) principal.
### singleton.py
Aporta a Gamemanager el 'patrón singleton' que impide más de una instancia de este objeto a la vez.  
### gamemanager.py
Gestiona el loop y los intercambios entre las diferentes pantallas del juego.  
### gamestate.py
Lo necesario para representar una pantalla en juego.  
### elementos.py
Incluye clases para definir los objetos y personajes del juego.
### grupo_state.py
Contiene un grupo de elementos del juego que gestionará el state.
### escenario.py
Diseña mapa según los parámetros y la configuración indicada.   
Utilizo el programa TiledMaps para diseñarlos y editarlos desde el que se exporta un archivo JSON   
que será el que este módulo tendrá que interpretar.
### scrolling.py
Calcula la coordenada que indicará el punto superior izquierda de la cámara, que será la sección     
del mapa a representar en la pantalla.     
También calculará la posición en esta pantalla de los diferentes objetos y personaje, ya que habrá   
que distinguir entre una posición para el mapa (generalmente más grande que la pantalla) y otra   
relativa la posición indicada por una variable (scroll).   
### utils.py
Módulo que contiene diferentes funciones con utilidades varias para cortar imagenes, representar texto...




