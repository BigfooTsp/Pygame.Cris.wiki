# gamestate.py

Contiene el objeto _**GameState**_ del cual heredan las pantallas del juego.  
A cada objeto GameState se le pasa la instancia del objeto _**GameManager**_ como argumento que solo  
permite una instancia a la vez utilizando el 'patrón singleton'.  De esta forma, cada pantalla tiene  
siempre el mismo objeto _**GameManager**_.

## Objetos:
### gamemanager.GameManager()  
**Bucle de Juego:**  
El bucle en el juego sigue la estructura _load content_ > _update_ > _draw_ mediante unos métodos que  
inician estos diferentes pasos en el state que esté activo.
**Métodos del bucle**
* **handleEvents(self, events)**  
Detecta las entradas de teclado y ratón.  

* **update(self)**  
Gestiona el reloj e inicia el update del state para actualizar eventos.

* **draw(self)**  
Dibuja el resultado en la pantalla antes de iniciarse una nueva fase en el bucle.  

**Estados del juego**
Para el intercambio entre las diferentes pantallas (states) se utiliza una lista (_self.states_) gestionada  
por los siguientes métodos:   

* **cleanUp (self)**  
Ejecuta método _clenaup()_ del state activo y lo elimina de la lista _self.states_.

* **changeState (self, gameState)**  
Ejecuta método _clenaup()_ del state activo, lo elimina de la lista _self.states_.,  
añade un state nuevo (_gameState_) e inicia su metodo (start). De esta forma introduce el  
nuevo state sin salirse del bucle while iniciado por el módulo juego.py.

* **pushState (self, gameState)**  
Pausa del juego. Introduce un state que representa la pausa del juego y mantiene la pantalla  
activa en espera en la lista _self.states_.

* **popState(self)**  
Retoma una pantalla que estaba en pausa.

* **quit(self)**  
Cierra el juego.

**Modo test:**  
El objeto tiene un método _**test(self)**_ Que representa en la pantalla de juego información   
válida para desarrollarlo, como los rectángulos de colisión, los fps, las colisiones, posición   
del ratón. Esto está controlado por la variable **self.test_mode**. Está se activa con la variable   
**test_mode** del  módulo **juego.py**