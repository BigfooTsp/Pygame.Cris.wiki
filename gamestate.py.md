# gamestate.py

Contiene el objeto _**GameState**_ del cual heredan las pantallas del juego.  
A cada objeto GameState se le pasa la instancia del objeto _**GameManager**_ como argumento que solo  
permite una instancia a la vez utilizando el 'patrón singleton'.  De esta forma, cada pantalla tiene  
siempre el mismo objeto _**GameManager**_.

	# Funciones:
	#	- Instancia mapa
	# 	- Instancia scroll
	# 	- Crea instancia grupo que contiente instancias de elementos (personajes y objetos).
	# 		-crear_elementos()
	# 	- Busca eventos
	# 	- Gestiona eventos
	# 	- Dibuja elementos y pantalla.
	#----------------------------------------------------

	#----------------------------------------------------
	# Instrucciones:
		# Añadir mapa y personajes.
		# Configurar handle_events.
		# configurar colisiones.
		# configurar eventos.
	#----------------------------------------------------
