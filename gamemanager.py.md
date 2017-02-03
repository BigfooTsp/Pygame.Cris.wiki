# gamemanager.py

Este módulo se instancia desde el objeto juego.Juego().

Está configurado aplicando el patrón singleton mediante una metaclase:  
info:  
[crysol.org/es/singleton](http://crysol.org/es/singleton)   

De esta forma solo se permite una sola instancia del objeto GameManager por muchos States  
que se creen.  

## gamemanager.GameManager()
### Inicia módulo pygame:   
Inicial el módulo pygame, el reloj y configura la pantalla de juego.  
También crea el personaje principal (_self.player_)  
Contiene una lista (_self.states_) donde se instancia las pantallas (states) del juego. Sobre  
esta lista actúan los métodos que gestionan el estado del juego.

### Dirige el loop del juego.  
* **handleEvents**:   
Recoge las entradas del teclado y ratón, las cuales envía al state para que este los procese.
* **update**:  
Actualiza el juego
* **draw**:  
Ordena dibujar la pantalla.

### Gestiona los cambios entre los diferentes states.  
* **cleanup(self)**:  
Borra el state de _self.states_ y cierra la pantalla para iniciar otra.

* **changestate(self, gameState)**:  
Borra de _self.states_ la pantalla actual e inicia otra sin salirse del bucle de  
juego iniciado por juego.Juego.

* **pushState**:  

* **popState**:  

* **quit**:  


